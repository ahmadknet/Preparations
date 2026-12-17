# Clustered vs. Non-Clustered Index

A **Clustered Index** sorts and stores the actual data rows in the table based on its key values, whereas a **Non-Clustered Index** creates a separate structure that holds the indexed columns and a pointer back to the actual data row.

* **Clustered Index Analogy:** Like a **dictionary**, where the words themselves are physically ordered alphabetically.
* **Non-Clustered Index Analogy:** Like the **index at the back of a textbook**, which lists topics alphabetically alongside page numbers pointing you to where the actual content lives.

---

## Key Differences

| Feature | Clustered Index | Non-Clustered Index |
| :--- | :--- | :--- |
| **Data Storage** | Stores the actual data rows at the leaf level of the B-tree. | Stores index key values and a row locator (pointer) at the leaf level. |
| **Limit per Table** | **Only 1** per table (data rows can only be physically sorted in one order). | **Multiple** per table (e.g., up to 999 in SQL Server). |
| **Lookup Speed** | Faster for retrieving entire rows or range scans, as no extra lookup is needed. | Slightly slower if non-indexed columns are needed, requiring a **Key Lookup** (or RID Lookup). |
| **Storage Space** | Requires minimal extra disk space since it *is* the table structure. | Requires additional disk space to store the separate B-tree structure. |
| **Impact on Writes** | `INSERT`/`UPDATE` operations can cause page splits if rows are inserted out of order. | Every write to the table must also update all associated non-clustered indexes. |

---

## How They Work Under the Hood

### 1. Clustered Index
* **Leaf Level = Data:** The bottom (leaf) nodes of the index tree contain the actual table records.
* **Primary Key Default:** In most relational databases (like SQL Server), creating a `PRIMARY KEY` automatically creates a clustered index unless specified otherwise.
* **Best Used For:** Columns frequently queried for ranges (`BETWEEN`, `>`, `<`), sorting (`ORDER BY`), or unique identifiers that increase sequentially (like an `IDENTITY` column).

### 2. Non-Clustered Index
* **Leaf Level = Pointers:** The leaf nodes do not contain the full data row. Instead, they contain a pointer:
  * If the table has a clustered index, the pointer is the **Clustered Index Key**.
  * If the table has no clustered index (a **Heap**), the pointer is a physical **Row Identifier (RID)** pointing to the exact file, page, and slot.
* **Covering Indexes (`INCLUDE`):** You can avoid expensive lookups back to the main table by adding extra non-key columns to the leaf level of a non-clustered index, allowing the query to be satisfied entirely from the index itself.
* **Best Used For:** Columns frequently used in `WHERE` clauses, `JOIN` conditions, or foreign keys that aren't the primary sort order of the table.
