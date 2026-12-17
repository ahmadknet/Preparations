# Temp Tables (`#Temp`) vs. Table Variables (`@Table`) vs. CTEs (`WITH`)

**Temp Tables (`#Temp`), Table Variables (`@Table`), and Common Table Expressions (CTEs) differ primarily in their scope, storage mechanism, indexing capabilities, and how the query optimizer estimates their row counts.**

## Side-by-Side Comparison

| Feature | Temp Table (`#Temp`) | Table Variable (`@Table`) | CTE (`WITH ... AS`) |
| :--- | :--- | :--- | :--- |
| **Scope** | Current session (or nested stored procedures). Drops automatically when the session ends. | Current batch or stored procedure only. | Single query immediately following the `WITH` clause. |
| **Storage** | Physically stored in `tempdb` (cached in memory, spilled to disk if needed). | Physically stored in `tempdb` (not purely in-memory, despite the name). | Virtual/logical construct; no physical storage (acts like an inline view). |
| **Statistics** | **Yes.** SQL Server creates and updates column statistics, aiding execution plans. | **No.** Historically assumed 1 row; modern SQL Server uses deferred compilation for basic row counts, still lacks column stats. | **Uses underlying table statistics** because the optimizer expands the query inline. |
| **Indexing** | Full support (`CREATE INDEX` after creation, constraints, clustered/non-clustered). | Inline constraints only (`PRIMARY KEY`, `UNIQUE`, `INDEX` defined during `DECLARE`). | **None** directly on the CTE (relies on base table indexes). |
| **Transactions** | Participates in transactions (changes roll back on `ROLLBACK`). | **Does not roll back** if a transaction is rolled back. | N/A (not a physical table). |
| **Recompilations** | Can trigger stored procedure recompilations when schema or statistics change. | Rarely causes recompilations. | N/A (compiled as part of the main query). |

## When to Use Each

* **Temp Tables (`#Temp`):** Best for **large datasets** (thousands of rows or more), when you need to reuse the data across multiple queries or stored procedures, or when you need complex indexes and accurate statistics for heavy joins.
* **Table Variables (`@Table`):** Best for **small datasets** (generally under a few hundred rows), inside user-defined functions (where `#Temp` is disallowed), or when you need data to persist even after a transaction rolls back (such as error logging).
* **CTEs (`WITH`):** Best for **readability and modularizing complex queries**, writing **recursive queries** (like hierarchical org charts), or performing quick transformations where you only need to reference the result once. *(Note: Referencing a CTE multiple times in the same query causes SQL Server to execute its underlying logic multiple times).*
