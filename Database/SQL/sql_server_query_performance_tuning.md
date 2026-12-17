# SQL Server Query Performance Tuning & Optimization

Optimizing SQL Server queries comes down to **measuring resource bottlenecks, designing effective indexes, and writing SARGable T-SQL** so the query optimizer can choose the fastest execution plan.

---

## 1. Diagnosis & Measurement Tools

Before changing code or indexes, establish a baseline to see where time and I/O are spent.

* **Actual Execution Plans:** Enable **Include Actual Execution Plan** (`Ctrl + M`) in SQL Server Management Studio (SSMS) to spot expensive operators like Table Scans, Index Scans, Key Lookups, and TempDB spills.
* **Statistics IO & Time:** Run `SET STATISTICS IO, TIME ON;` before executing a query. Focus on **logical reads** (pages read from memory)—reducing logical reads is the most reliable way to improve concurrency and CPU efficiency.
* **Query Store:** Enable **SQL Server Query Store** to track historical query execution plans, identify regressions, and force stable plans without modifying application code.
* **Dynamic Management Views (DMVs):** Query `sys.dm_exec_query_stats` and `sys.dm_os_wait_stats` to find high-CPU queries and identify whether the server is waiting on I/O, locks, or memory.

---

## 2. Indexing Strategy

Indexes are the highest-leverage tool for turning slow scans into fast seeks.

* **Aim for Seeks over Scans:** Ensure predicates in `WHERE`, `JOIN`, and `ORDER BY` clauses align with the leading columns of your indexes.
* **Use Covering Indexes (`INCLUDE`):** Add non-key columns to a non-clustered index using the `INCLUDE` clause so SQL Server can satisfy the query entirely from the index without performing expensive Key Lookups back to the base table.
* **Keep Statistics Updated:** The query optimizer relies on data distribution statistics to estimate row counts. Ensure Auto Update Statistics is enabled and schedule maintenance for heavily modified tables.
* **Avoid Over-Indexing:** Every index slows down `INSERT`, `UPDATE`, and `DELETE` operations. Regularly audit unused or duplicate indexes and drop them.

---

## 3. Writing Efficient T-SQL

How you structure a query directly determines whether the optimizer can use available indexes.

* **Keep Predicates SARGable:** Avoid wrapping indexed columns in functions (e.g., use `OrderDate >= '2026-01-01'` instead of `YEAR(OrderDate) = 2026`) and avoid leading wildcards (`LIKE '%term'`).
* **Select Only Needed Columns:** Replace `SELECT *` with explicit column names to reduce network traffic, memory grants, and I/O.
* **Prefer Set-Based Logic:** Replace row-by-row processing (cursors or `WHILE` loops) with standard set-based `UPDATE`, `INSERT`, or `DELETE` statements.
* **Filter Early:** Use `WHERE` to filter rows before aggregation rather than relying on `HAVING`.
* **Use `EXISTS` Over `IN` or `LEFT JOIN` for Existence Checks:** `WHERE EXISTS` stops scanning as soon as the first matching row is found, whereas `LEFT JOIN ... WHERE IS NULL` may evaluate every matching row.

---

## 4. Common Pitfalls & Concurrency

* **Parameter Sniffing:** When a stored procedure compiles a plan for an atypical parameter value, subsequent executions may suffer. Address this with `OPTION (RECOMPILE)` for dynamic workloads, local variables, or Query Store plan forcing.
* **Implicit Conversions:** Ensure data types match between variables/parameters and table columns (e.g., `VARCHAR` vs. `NVARCHAR`). Mismatches force SQL Server to convert every row, preventing index seeks.
* **Minimize Locking & Blocking:** Keep transactions as short as possible, access tables in a consistent order, and consider `READ_COMMITTED_SNAPSHOT` (RCSI) to prevent readers from blocking writers.
