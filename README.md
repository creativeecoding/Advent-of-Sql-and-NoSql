# Advent of SQL & NoSQL 2026

My solutions and notes for the four tracks in [Visualeaf's Advent of SQL](https://visualeaf.com/advent-of-sql/). I'm keeping all of them in a single repo to compare how different database engines handle similar problems—from lightweight SQLite to analytical SQL and MongoDB pipelines.

## Structure

* `advent-of-sql/` — Classic SQL on Turso (SQLite syntax)
* `advent-of-duckdb/` — DuckDB
* `advent-of-postgres/` — PostgreSQL
* `advent-of-mongodb/` — MongoDB (`mongosh` scripts)

## Notes & Differences

A few observations on how these four differ in practice (will add more as I go through the days):

* **SQL vs. MongoDB:** With SQLite, DuckDB, and Postgres, you write declarative `SELECT` queries and let the planner handle execution. In MongoDB (`mongosh`), everything is structured as a step-by-step aggregation pipeline (`$match` → `$lookup` → `$unwind` → `$group`). Translating multi-table `JOIN`s or recursive queries (`$graphLookup`) into pipeline stages requires a pretty different way of thinking about the data.
* **DuckDB:** Easily the most convenient syntax for data wrangling. `QUALIFY` lets you filter directly on window functions without wrapping everything in a CTE, `GROUP BY ALL` cuts down a lot of boilerplate, and `ASOF JOIN` solves nearest-timestamp matching in one line.
* **PostgreSQL:** Great for stricter relational logic. `DISTINCT ON` paired with `ORDER BY` is a clean shortcut for grabbing the first row per group, and `COUNT(*) FILTER (WHERE ...)` is much easier to read than nested `CASE WHEN` blocks.
* **Turso (SQLite):** Much more minimal than Postgres or DuckDB—there are no native array or range types, so you have to stick to standard SQL patterns and basic date/time functions.

## Progress

| Day | Turso (SQLite) | DuckDB | PostgreSQL | MongoDB |
| :---: | :---: | :---: | :---: | :---: |
| 01 | [todo](./advent-of-sql/day-01.sql) | [todo](./advent-of-duckdb/day-01.sql) | [todo](./advent-of-postgres/day-01.sql) | [todo](./advent-of-mongodb/day-01.js) |
| 02 | [todo](./advent-of-sql/day-02.sql) | [todo](./advent-of-duckdb/day-02.sql) | [todo](./advent-of-postgres/day-02.sql) | [todo](./advent-of-mongodb/day-02.js) |
| 03 | [todo](./advent-of-sql/day-03.sql) | [todo](./advent-of-duckdb/day-03.sql) | [todo](./advent-of-postgres/day-03.sql) | [todo](./advent-of-mongodb/day-03.js) |
| 04 | [todo](./advent-of-sql/day-04.sql) | [todo](./advent-of-duckdb/day-04.sql) | [todo](./advent-of-postgres/day-04.sql) | [todo](./advent-of-mongodb/day-04.js) |
| 05 | [todo](./advent-of-sql/day-05.sql) | [todo](./advent-of-duckdb/day-05.sql) | [todo](./advent-of-postgres/day-05.sql) | [todo](./advent-of-mongodb/day-05.js) |
| 06 | [todo](./advent-of-sql/day-06.sql) | [todo](./advent-of-duckdb/day-06.sql) | [todo](./advent-of-postgres/day-06.sql) | [todo](./advent-of-mongodb/day-06.js) |
| 07 | [todo](./advent-of-sql/day-07.sql) | [todo](./advent-of-duckdb/day-07.sql) | [todo](./advent-of-postgres/day-07.sql) | [todo](./advent-of-mongodb/day-07.js) |
| 08 | [todo](./advent-of-sql/day-08.sql) | [todo](./advent-of-duckdb/day-08.sql) | [todo](./advent-of-postgres/day-08.sql) | [todo](./advent-of-mongodb/day-08.js) |
| 09 | [todo](./advent-of-sql/day-09.sql) | [todo](./advent-of-duckdb/day-09.sql) | [todo](./advent-of-postgres/day-09.sql) | [todo](./advent-of-mongodb/day-09.js) |
| 10 | [todo](./advent-of-sql/day-10.sql) | [todo](./advent-of-duckdb/day-10.sql) | [todo](./advent-of-postgres/day-10.sql) | [todo](./advent-of-mongodb/day-10.js) |
| 11 | [todo](./advent-of-sql/day-11.sql) | [todo](./advent-of-duckdb/day-11.sql) | [todo](./advent-of-postgres/day-11.sql) | [todo](./advent-of-mongodb/day-11.js) |
| 12 | [todo](./advent-of-sql/day-12.sql) | [todo](./advent-of-duckdb/day-12.sql) | [todo](./advent-of-postgres/day-12.sql) | [todo](./advent-of-mongodb/day-12.js) |
| 13 | [todo](./advent-of-sql/day-13.sql) | [todo](./advent-of-duckdb/day-13.sql) | [todo](./advent-of-postgres/day-13.sql) | [todo](./advent-of-mongodb/day-13.js) |
| 14 | [todo](./advent-of-sql/day-14.sql) | [todo](./advent-of-duckdb/day-14.sql) | [todo](./advent-of-postgres/day-14.sql) | [todo](./advent-of-mongodb/day-14.js) |
| 15 | [todo](./advent-of-sql/day-15.sql) | [todo](./advent-of-duckdb/day-15.sql) | [todo](./advent-of-postgres/day-15.sql) | [todo](./advent-of-mongodb/day-15.js) |
| 16 | [todo](./advent-of-sql/day-16.sql) | [todo](./advent-of-duckdb/day-16.sql) | [todo](./advent-of-postgres/day-16.sql) | [todo](./advent-of-mongodb/day-16.js) |
| 17 | [todo](./advent-of-sql/day-17.sql) | [todo](./advent-of-duckdb/day-17.sql) | [todo](./advent-of-postgres/day-17.sql) | [todo](./advent-of-mongodb/day-17.js) |
| 18 | [todo](./advent-of-sql/day-18.sql) | [todo](./advent-of-duckdb/day-18.sql) | [todo](./advent-of-postgres/day-18.sql) | [todo](./advent-of-mongodb/day-18.js) |
| 19 | [todo](./advent-of-sql/day-19.sql) | [todo](./advent-of-duckdb/day-19.sql) | [todo](./advent-of-postgres/day-19.sql) | [todo](./advent-of-mongodb/day-19.js) |
| 20 | [todo](./advent-of-sql/day-20.sql) | [todo](./advent-of-duckdb/day-20.sql) | [todo](./advent-of-postgres/day-20.sql) | [todo](./advent-of-mongodb/day-20.js) |
| 21 | [todo](./advent-of-sql/day-21.sql) | [todo](./advent-of-duckdb/day-21.sql) | [todo](./advent-of-postgres/day-21.sql) | [todo](./advent-of-mongodb/day-21.js) |
| 22 | [todo](./advent-of-sql/day-22.sql) | [todo](./advent-of-duckdb/day-22.sql) | [todo](./advent-of-postgres/day-22.sql) | [todo](./advent-of-mongodb/day-22.js) |
| 23 | [todo](./advent-of-sql/day-23.sql) | [todo](./advent-of-duckdb/day-23.sql) | [todo](./advent-of-postgres/day-23.sql) | [todo](./advent-of-mongodb/day-23.js) |
| 24 | [todo](./advent-of-sql/day-24.sql) | [todo](./advent-of-duckdb/day-24.sql) | [todo](./advent-of-postgres/day-24.sql) | [todo](./advent-of-mongodb/day-24.js) |
