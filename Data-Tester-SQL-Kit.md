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

```