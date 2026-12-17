# SQL Server Identity Functions: `SCOPE_IDENTITY()`, `@@IDENTITY`, and `IDENT_CURRENT()`

In SQL Server, **`SCOPE_IDENTITY()`**, **`@@IDENTITY`**, and **`IDENT_CURRENT()`** all retrieve the last generated identity value, but they differ by **session (connection)**, **scope (execution context)**, and **specific table**.

---

## Quick Comparison

| Feature | `SCOPE_IDENTITY()` | `@@IDENTITY` | `IDENT_CURRENT('TableName')` |
| :--- | :--- | :--- | :--- |
| **Session-specific?** | Yes (Current session only) | Yes (Current session only) | **No** (All sessions/users) |
| **Scope-specific?** | **Yes** (Current batch/proc only) | **No** (Includes triggers) | **No** (Table-level only) |
| **Table-specific?** | No (Any table in scope) | No (Any table in session) | **Yes** (Requires table name) |
| **Safe with Triggers?** | **Yes** | No | No |
| **Safe with Concurrency?** | **Yes** | Yes | No |

---

## Detailed Breakdown

### 1. `SCOPE_IDENTITY()` (Recommended Default)
* **What it returns:** The last identity value generated in the **same session** and the **same scope** (e.g., inside the same stored procedure, trigger, function, or batch).
* **Why use it:** It ignores inserts made by triggers on other tables. If you insert into `Orders` and a trigger inserts into `OrderAuditLog`, `SCOPE_IDENTITY()` still safely returns the `Orders` ID.

### 2. `@@IDENTITY`
* **What it returns:** The last identity value generated in the **same session** across **any scope**.
* **The Trap:** If your `INSERT` statement fires a trigger that inserts a row into another table with an identity column (like an audit table), `@@IDENTITY` returns the ID from the **audit table**, not your primary table.

### 3. `IDENT_CURRENT('TableName')`
* **What it returns:** The last identity value generated for a **specific table** across **any session** and **any scope**.
* **The Trap:** It is **not concurrency-safe** for retrieving the ID of a row you just inserted. If another user inserts a row into the same table a millisecond after you, `IDENT_CURRENT()` will return their ID instead of yours. It is mainly useful for checking the current seed state of a table during maintenance or debugging.

---

## Example Scenario (Trigger Side-Effect)

Assume `Orders` has an `AFTER INSERT` trigger that logs an entry into `AuditLog` (both have `IDENTITY(1,1)` columns):

```sql
-- User A inserts into Orders (Generates OrderID = 100)
-- Trigger automatically fires and inserts into AuditLog (Generates AuditID = 5000)
INSERT INTO Orders (CustomerName) VALUES ('Alice');

SELECT 
    SCOPE_IDENTITY()        AS ScopeId,      -- Returns 100 (Correct OrderID)
    @@IDENTITY              AS SessionId,    -- Returns 5000 (Wrong! From AuditLog trigger)
    IDENT_CURRENT('Orders') AS TableCurrent; -- Returns 100 (Unless User B inserted 101 concurrently)
```

---

## Modern Alternative: `OUTPUT` Clause

If you are inserting multiple rows or want to avoid identity function quirks altogether (or when working with `SEQUENCE` / `NEWSEQUENTIALID()`), use the `OUTPUT` clause:

```sql
INSERT INTO Orders (CustomerName)
OUTPUT INSERTED.OrderID
VALUES ('Alice');
```
