```SQL
-- 2.1 - Did Everything Arrive - Count & Completeness Checks
-- @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
SELECT COUNT(*) AS onlineorder_rows FROM public.onlineorder;   -- expect 2182 | 2494 (new orders) : 312 New orders


-- [stagingrepdb]                             -- [targetdb]: same, FROM public.orders
SELECT created_datetime::date AS order_day, COUNT(*) AS orders
FROM public.onlineorder
WHERE created_datetime >= '2024-05-06' AND created_datetime < '2024-05-13'
GROUP BY order_day
ORDER BY order_day;

-- [stagingrepdb]
SELECT COUNT(*) AS orders_in_week
FROM public.onlineorder
WHERE created_datetime >= '2024-05-06' AND created_datetime < '2024-05-13';   -- 2492

-- [targetdb]
SELECT COUNT(*) AS orders_in_week
FROM public.orders
WHERE created_datetime >= '2024-05-06' AND created_datetime < '2024-05-13';   -- 2180

SELECT COUNT(*) AS orders_in_week
FROM public.orders
WHERE created_datetime >= '2024-05-06' AND created_datetime < '2024-05-13'; -- 312 New orders missing. total=2180


-- [targetdb]
SELECT 'TC-2.1 week orders (target)' AS test_case, COUNT(*) AS actual, NOW() AS run_at
FROM public.orders
WHERE created_datetime >= '2024-05-06' AND created_datetime < '2024-05-13';


-- 2.2 - Find the Missing and the Extra Rows
-- @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
-- [stagingrepdb]
CREATE EXTENSION IF NOT EXISTS dblink;
CREATE SCHEMA IF NOT EXISTS recon;
DROP TABLE IF EXISTS recon.target_persons;

CREATE TABLE recon.target_persons AS
SELECT *, NOW() AS snapshot_at
FROM dblink('host=host.docker.internal port=54321 dbname=targetdb user=targetqauser password=targetqapass',
            'SELECT id, first_name, last_name, email_id FROM public.persons')
         AS t(id INTEGER, first_name VARCHAR(50), last_name VARCHAR(50), email_id VARCHAR(100));
-- 3 rows


------------------------------------------------------------------------------------------------------------------------


-- [stagingrepdb]
SELECT id FROM public.customer
EXCEPT
SELECT id FROM recon.target_persons;
-- 9830326

-- [stagingrepdb]
SELECT id FROM recon.target_persons
EXCEPT
SELECT id FROM public.customer;
-- 9830325

------------------------------------------------------------------------------------------------------------------------


-- Lesson 2.3 - Duplicates, Nulls & Orphans
-- @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
-- Download. Open it in DBeaver or DataGrip. Run EVERY block on the targetdb connection (localhost:54321).
--
-- These checks need only ONE database: they test the target against its own rules.
-- Before you start: Lab Prep in STORY-2.3.md (fresh lab + 2.3.1 + 2.3.2).
-- Expected results below are for a fresh lab after the Lab Prep.
-- ------------------------------------------------------------------------------------------


-- ==========================================================================================
-- STEP 0 - Bug Hunt #3: the checks from 2.1 and 2.2 say everything is fine
-- ==========================================================================================

SELECT 'persons' AS table_name, COUNT(*) AS row_count FROM public.persons
UNION ALL
SELECT 'addresses', COUNT(*) FROM public.addresses
UNION ALL
SELECT 'orders', COUNT(*) FROM public.orders;
-- expect: persons 3 (= 3 customers), addresses 3, orders 4 (= 4 onlineorders). Three problems hide here.


-- ==========================================================================================
-- STEP 1 - Duplicates: GROUP BY the business key, HAVING COUNT(*) > 1
-- Rule: one CURRENT address per person (Mapping Sheet, tab "customer", rows 6 and 18)
-- ==========================================================================================

SELECT person_id, COUNT(*) AS current_addresses
FROM public.addresses
WHERE is_current
GROUP BY person_id
HAVING COUNT(*) > 1;
-- expect 1 row: 9830323 | 2

-- Drill down: show the duplicate rows
SELECT id, person_id, address_line1, zip_code, is_current, last_updated_datetime
FROM public.addresses
WHERE person_id = 9830323
ORDER BY id;
-- expect 2 rows, both is_current = true: 42 Baker Street (303 987, old) and 49 Braverly Street (509 393, new)

-- Why it matters: which zip did Alice's new order get?
SELECT id, person_id, item_name, delivery_zip_code
FROM public.orders
WHERE id = 23003;
-- expect 303 987 = the OLD house (it should be 509 393).
-- The API query has no ORDER BY. If you see 509 393, the order was lucky. The duplicate is still a defect.


-- ==========================================================================================
-- STEP 2 - Nulls on a mandatory column, and the null rate
-- Rule: orders.delivery_zip_code is NOT NULL (target DDL) and must hold a real zip (tab "onlineorder", row 8)
-- ==========================================================================================

-- The naive check
SELECT COUNT(*) AS null_zip_codes
FROM public.orders
WHERE delivery_zip_code IS NULL;
-- expect 0 -> looks clean. The NOT NULL rule makes sure of that. Now look for nulls in disguise.

-- Nulls in disguise: empty text, or the WORD None / null
SELECT id, person_id, delivery_zip_code
FROM public.orders
WHERE delivery_zip_code IS NULL
   OR TRIM(delivery_zip_code) IN ('', 'None', 'null');
-- expect 1 row: 23004 | 9830327 | None
-- You may also see 23001 | 9830323 | None: a race in the replication job (STORY-2.3.md, Lab Prep).

-- The null rate: how big is the problem?
WITH flagged AS (
    SELECT delivery_zip_code IS NULL OR TRIM(delivery_zip_code) IN ('', 'None', 'null') AS is_missing
    FROM public.orders
)
SELECT COUNT(*)                                                 AS total_orders,
       COUNT(*) FILTER (WHERE is_missing)                       AS missing_zip,
       ROUND(100.0 * COUNT(*) FILTER (WHERE is_missing) / COUNT(*), 1) AS null_rate_pct
FROM flagged;
-- expect 4 | 1 | 25.0   (or 4 | 2 | 50.0 with the 23001 race)


-- ==========================================================================================
-- STEP 3 - Orphans: a child row with no parent (anti-join, as in Lesson 2.2)
-- ==========================================================================================

-- 3a. Orders with no person
SELECT o.id, o.person_id
FROM public.orders o
LEFT JOIN public.persons p ON p.id = o.person_id
WHERE p.id IS NULL;
-- expect 0 rows. EXPECTED: the target has FOREIGN KEY (person_id) REFERENCES persons.
-- Keep the check: the Mapping Sheet target is Redshift (tab "Summary", row 7), and Redshift does NOT enforce
-- foreign keys.

-- 3b. Orders with no current delivery address (tab "onlineorder", row 8 needs one)
SELECT o.id, o.person_id, o.delivery_zip_code
FROM public.orders o
LEFT JOIN public.addresses a ON a.person_id = o.person_id AND a.is_current
WHERE a.id IS NULL;
-- expect 1 row: 23004 | 9830327 | None
-- Root cause: the address API did not know Emma's address -> channel-transformer/logs/customer_to_addresses_error.dlq


-- ==========================================================================================
-- STEP 4 - Defect or expected? A repeat is a duplicate only if the BUSINESS KEY says one row.
-- ==========================================================================================

SELECT person_id, COUNT(*) AS orders
FROM public.orders
GROUP BY person_id
HAVING COUNT(*) > 1;
-- expect 1 row: 9830323 | 2 -> EXPECTED. A customer can order many times (2 different order ids).

SELECT person_id, mfa_code, COUNT(*) AS rows_per_code
FROM public.mfa_codes
GROUP BY person_id, mfa_code
HAVING COUNT(*) > 1;
-- expect 0 rows. The target has UNIQUE (person_id, mfa_code): 2 orders from Alice = 1 mfa_codes row.


-- ==========================================================================================
-- STEP 5 - Template query #2: the health check, one row. Screenshot it with the run time and report as BUG.
-- Expect 0 | 0 | 0 on a healthy load.
-- ==========================================================================================

SELECT 'TC-2.3 target health check' AS test_case,
       (SELECT COUNT(*)
        FROM (SELECT person_id
              FROM public.addresses
              WHERE is_current
              GROUP BY person_id
              HAVING COUNT(*) > 1) AS dup) AS duplicate_current_addresses,
       (SELECT COUNT(*)
        FROM public.orders
        WHERE delivery_zip_code IS NULL
           OR TRIM(delivery_zip_code) IN ('', 'None', 'null')) AS missing_zip_codes,
       (SELECT COUNT(*)
        FROM public.orders o
        LEFT JOIN public.addresses a ON a.person_id = o.person_id AND a.is_current
        WHERE a.id IS NULL) AS orders_without_address,
       NOW() AS run_at;
-- expect 1 | 1 | 1 -> FAIL   (or 1 | 2 | 1 with the 23001 race)

```