# The 7 Checks Every Data Tester Runs

## Contents

<!-- TOC start -->
- [The 7 checks at a glance](#the-7-checks-at-a-glance)
- [One SQL for each check](#one-sql-for-each-check)
- [Which checks first? (risk-based)](#which-checks-first-risk-based)
- [How to use this sheet](#how-to-use-this-sheet)
- [Download PDF](#download-pdf)
<!-- TOC end -->

A one-page checklist for any ETL pipeline: 7 questions, one SnapKart example and one SQL for each.

## The 7 checks at a glance

Run them in this order. Each check zooms to one level: rows, fields, links, values, then totals.

| # | Check | The tester asks | SnapKart example | Level |
|---|---|---|---|---|
| 1 | **Completeness** | Did everything arrive? | 2 customers in source -> 2 persons in target | Rows |
| 2 | **Duplicates** | Did anything arrive twice? | Alice has ONE current address, not two | Rows |
| 3 | **Nulls** | Is anything empty that must not be? | Every address has a ZIP code | Fields |
| 4 | **Referential integrity** | Does every child have a parent? | Every order belongs to a real person | Links |
| 5 | **Transformations** | Was the rule applied right? | `"Alice, Johnson"` -> `Alice` and `Johnson` | Values |
| 6 | **Accuracy** | Did copied values stay the same? | Order 23001: `Apple iPhone`, qty `25` in both | Values |
| 7 | **Reconciliation** | Do the totals tie back? | Total quantity 35 in source = 35 in target | Totals |

> [!TIP]
> Completeness counts **rows**. Reconciliation adds up **business numbers**. Two tables can have the same row
> count and still have a different total.

[↑ Go to TOC](#contents)

## One SQL for each check

The SQL uses the SnapKart lab from Lesson 1.3. Source tables: `customer`, `onlineorder`. Target tables:
`persons`, `addresses`, `orders`, `mfa_codes`.

> [!NOTE]
> The source and the target are two different databases. For checks 1, 6 and 7, run one query on each
> side, then compare the two results.

<details>
<summary>1. Completeness: did everything arrive?</summary>

```sql
-- source
SELECT COUNT(*) FROM customer;   -- 2
-- target
SELECT COUNT(*) FROM persons;    -- 2
```

Catches: rows that were filtered, failed or skipped on the way.

</details>

<details>
<summary>2. Duplicates: did anything arrive twice?</summary>

```sql
SELECT person_id, COUNT(*)
FROM addresses
WHERE is_current
GROUP BY person_id
HAVING COUNT(*) > 1;             -- expect 0 rows
```

Catches: re-runs, and updates that add a row instead of replacing it.

</details>

<details>
<summary>3. Nulls: is anything empty that must not be?</summary>

```sql
SELECT COUNT(*)
FROM addresses
WHERE zip_code IS NULL;          -- expect 0
```

Catches: a column that is not mapped, or an API that returned nothing.

</details>

<details>
<summary>4. Referential integrity: does every child have a parent?</summary>

```sql
SELECT o.id
FROM orders o
LEFT JOIN persons p ON p.id = o.person_id
WHERE p.id IS NULL;              -- expect 0 rows
```

Catches: orphans, for example an order loaded without its customer.

</details>

<details>
<summary>5. Transformations: was the rule applied right?</summary>

Rule (mapping sheet): split `customer.full_name` at the comma into `first_name` and `last_name`.

```sql
SELECT first_name, last_name
FROM persons
WHERE id = 9830323;              -- Alice | Johnson
```

Catches: a wrong split, extra spaces, swapped values, or a rule that is only half applied.

</details>

<details>
<summary>6. Accuracy: did copied values stay the same?</summary>

```sql
-- source
SELECT item_name, quantity FROM onlineorder WHERE id = 23001;   -- Apple iPhone | 25
-- target
SELECT item_name, quantity FROM orders      WHERE id = 23001;   -- Apple iPhone | 25
```

Catches: cut-off text, rounding, or the wrong column mapped.

</details>

<details>
<summary>7. Reconciliation: do the totals tie back?</summary>

```sql
-- source
SELECT SUM(quantity) FROM onlineorder;   -- 35
-- target
SELECT SUM(quantity) FROM orders;        -- 35
```

Catches: the dashboard that shows £2M when the real figure is £1.4M.

</details>

[↑ Go to TOC](#contents)

## Which checks first? (risk-based)

You cannot test every column with the same depth. Ask two questions for each table or rule:

- **Impact: how bad if it breaks?** Does it touch money, customers or the law?
- **Likelihood: how likely is it to break?** Is it a complex rule, new, from an outside API, or did it break before?

Then use the grid to choose the depth:

| | Low likelihood | High likelihood |
|---|---|---|
| **High impact** | 🟠 **Guard:** reconciliation and spot checks (order totals, email) | 🔴 **Test first, test deep:** all 7 checks, every row (delivery ZIP from the address API) |
| **Low impact** | 🟢 **Light touch:** counts and nulls only (`created_datetime`) | 🟠 **Sample:** rule checks on a sample (name split) |

Test red first, then amber, then green.

[↑ Go to TOC](#contents)

## How to use this sheet

1. List the tables and the mapping rules of your pipeline.
2. Put each one on the risk grid.
3. Run the 7 checks, red items first.
4. Write each failed check as a bug: the expected result, the actual result and the SQL.

[↑ Go to TOC](#contents)

## Download PDF
[SEVEN-CHECKS.pdf](https://github.com/user-attachments/files/36698942/SEVEN-CHECKS.pdf) (click to download)
