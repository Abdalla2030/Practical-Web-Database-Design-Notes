# Chapter 8 — Advanced Database Features

**Book** — *Practical Web Database Design*  
**Authors** — Chris Auld, Allan Kent, Rudy Limeback, Nigel Stanger, and Thearon Willis  

This chapter builds on the e-commerce schema from earlier chapters. A storefront needs queries that express business questions, reusable database logic, access paths that keep searches fast, and transactions that keep concurrent orders correct.

## 1. Subqueries

A **subquery** is a query inside another SQL statement. Its result can supply a single value, a set of values, or an existence test.

Find products priced above the average product price:

```sql
SELECT product_id, name, price
FROM Product
WHERE price > (SELECT AVG(price) FROM Product);
```

The inner query supplies one value for the comparison. If the average is 100, the outer query returns products priced above 100.

| Pattern | Use it when the question is |
|---|---|
| Scalar subquery | Is this price greater than a single calculated value? |
| `IN (subquery)` | Does this product ID belong to the set of IDs returned by the subquery? |
| `EXISTS (subquery)` | Is there at least one matching row? |

Find products that appear in at least one order:

```sql
SELECT p.product_id, p.name
FROM Product AS p
WHERE EXISTS (
    SELECT 1
    FROM OrderItems AS oi
    WHERE oi.product_id = p.product_id
);
```

This is a **correlated subquery** because it refers to `p.product_id` from the outer query. Read it as an existence check for each outer product. The optimizer can transform that logic into a different execution plan. A product appears once even if it occurs in several order items.

## 2. Views

An ordinary **view** stores a named query definition. Other queries can use it as a table-like source. It can expose selected columns, filter rows, or package joins and calculations that would otherwise be repeated.

```sql
CREATE VIEW InStockProducts AS
SELECT product_id, name, price
FROM Product
WHERE stock_quantity > 0;

SELECT name, price
FROM InStockProducts
ORDER BY name;
```

When stock drops to zero, the row disappears from the view as soon as the change is visible to the query. An ordinary view reads from its underlying sources. A materialized view stores query results and follows its own refresh rules. View permissions and update support depend on the database and the view definition.

## 3. Stored procedures and triggers

| Feature | What starts it? | E-commerce example |
|---|---|---|
| **Stored procedure** | An explicit call from the application or another database routine | A procedure receives an order ID and returns the information needed for fulfillment. |
| **Trigger** | A database event defined on the trigger, such as an update to a table | An update to a product price records the old and new prices in an audit table. |

Stored procedures can accept parameters and centralize operations shared across callers. Trigger timing, row-level versus statement-level execution, and procedure syntax vary by engine. For a price audit trigger, check whether the price actually changed and account for updates that affect multiple rows. An audit insert performed by a transactional trigger rolls back with the triggering change if the transaction fails.

## 4. Indexes and query plans

A database index gives the engine an additional way to find rows. A B-tree index keeps its keys in order, which can help with equality searches and ranges. Every additional index takes space and adds maintenance work when relevant rows are inserted, updated, or deleted.

### Separate indexes can order the same row differently

Suppose employee 10 is named Ahmed and is 25 years old.

| Index key | Example value | Position in that index | Row identified |
|---|---|---:|---|
| Name | Ahmed | 2 | Employee 10 |
| Age | 25 | 5 | Employee 10 |

The positions are illustrative. The database inserts one employee row and maintains an entry in each index. The name entry sits among names, and the age entry sits among ages. A compound index on `(name, age)` is one ordered structure. It orders by name first and uses age within each name.

### Clustered and nonclustered rowstore indexes

| SQL Server index type | What the leaf level contains | How many per table? |
|---|---|---|
| **Clustered** | The base-table rows, organized by the clustered key | One |
| **Nonclustered** | Index keys, row locators, and any included columns | Multiple, subject to engine limits |

A row locator points to a row in a heap or identifies it by its clustered key in a clustered table. A **unique** index enforces uniqueness of its key values. A **nonunique** index can hold several entries for the same key, such as several customers sharing a phone number. Uniqueness and clustering describe separate characteristics.

A clustered insert targets the appropriate part of the index. A full page can split. The leaf pages follow a logical key order and may occupy separate disk locations. Use `ORDER BY` when the order of the result matters. [SQL Server index architecture and design guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide)

### Range retrieval on time-series data

The book stores readings every 15 minutes across six months. This SQL Server example retrieves readings from 90 days ago up to 60 days ago, excluding the upper endpoint so adjacent time windows can share a boundary.

```sql
DECLARE @now datetime2 = SYSDATETIME();

SELECT DateStamp, DataValue
FROM DataTable131
WHERE DateStamp >= DATEADD(day, -90, @now)
  AND DateStamp <  DATEADD(day, -60, @now)
ORDER BY DateStamp;
```

- A nonclustered index on `DateStamp` can find the first matching date and scan the date range. If the index only supplies the date and row locator, retrieving `DataValue` can require a lookup for each row.
- A clustered index on `DateStamp` can read the date and value from the leaf rows as it scans the range.
- A nonclustered index on `DateStamp` with `DataValue` included can also cover this query. A **covering index** supplies the columns the query needs from the index itself.

### How the optimizer chooses

The query optimizer estimates the cost of candidate plans using information such as available indexes, data distribution, and expected row counts. A selective filter can favor a seek. When most rows match, a scan can be cheaper than many lookups. A plan can also contain operations such as joins, sorts, and aggregates.

An execution plan shows the access method chosen for each source. Compare estimated and actual row counts when investigating a slow query. Check whether a seek is followed by many lookups, or whether a scan is reasonable for the number of rows requested. [SQL Server query processing architecture guide](https://learn.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide)

## 5. Concurrency and locking

**Concurrency** lets multiple sessions work with the same database at the same time. A **lock** restricts conflicting operations while a session uses a resource.

- **Lock granularity** describes what is locked. Examples include a row or key, a page, a table, or a larger database resource. The available levels depend on the engine.
- **Lock type** describes which operations can share a resource. With lock-based reads, compatible **shared** locks allow multiple readers. An **exclusive** lock conflicts with other writes to the same resource. Whether an ordinary reader waits can depend on the engine, isolation level, and row-versioning configuration.

The database normally acquires and releases locks as part of executing statements. Lock granularity affects how much unrelated work can proceed while the lock is held. [SQL Server transaction locking and row versioning guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide)

## 6. Transactions and ACID

A **transaction** groups database commands into one logical unit of work. An order and its items belong in the same transaction. Saving an order header by itself can leave an incomplete order if the application fails before saving the items.

| Operation | Effect |
|---|---|
| `BEGIN TRANSACTION` | Starts the unit of work in dialects that use this syntax. |
| `COMMIT` | Makes the transaction's changes permanent on success. |
| `ROLLBACK` | Undoes the transaction's changes. |

An application should commit only after all required steps succeed, and roll back an open transaction if the operation fails. The transaction boundary matters when a database driver uses autocommit, because separate statements can otherwise commit individually.

| ACID property | What it guarantees | Checkout example |
|---|---|---|
| **Atomicity** | The transaction's changes succeed or fail as a unit. | If inserting an order item fails, roll back the order header and any other changes. |
| **Consistency** | A successful transaction leaves the database in a state that obeys its integrity rules. Application logic must also enforce business rules it owns. | Every item references a valid order, and the checkout logic requires at least one item. |
| **Isolation** | The isolation level defines what concurrent transactions may observe and which outcomes are permitted. | At Read Committed, another shopper cannot see an order that has yet to commit. |
| **Durability** | Once a commit succeeds, the transaction's changes survive a crash under the database's durable commit settings. | The confirmed order remains after the database restarts. |

Atomicity asks **which changes are saved together**. Consistency asks **which rules the saved result must satisfy**.

## 7. Isolation levels

| SQL isolation level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| **Read Uncommitted** | Possible | Possible | Possible |
| **Read Committed** | Prevented | Possible | Possible |
| **Repeatable Read** | Prevented | Prevented | Possible under the SQL standard |
| **Serializable** | Prevented | Prevented | Prevented |

- **Dirty read** — A shopper sees a new product before the administrator commits it. The administrator rolls back and the product disappears.
- **Non-repeatable read** — A transaction reads an account balance of 1,000. Another transaction debits 300 and commits. Repeating the read inside the first transaction returns 700.
- **Phantom read** — A transaction counts five products priced under 100. Another transaction adds a qualifying product and commits. Repeating the predicate returns six.
- **Serializable** — If two booking transactions both count nine reservations for a workshop with a ten-person limit and then each try to insert one, both cannot commit based on that same count. An outcome with eleven reservations cannot be explained by either serial order. The engine can make work wait or abort a transaction that the application can retry.

Higher isolation can add waiting or retries under contention. Choose the lowest level that preserves the operation's business rules. Read Committed can be adequate when a decision is enforced by one guarded write. For example, an update that decrements stock only when `stock_quantity >= requested_quantity` puts the stock check and decrement in the same statement. The application checks the affected-row count before it commits the order.

Guarantees and mechanisms vary. PostgreSQL treats Read Uncommitted as Read Committed and also prevents phantom reads at Repeatable Read. SQL Server can use key-range locks at Serializable to protect a qualifying indexed range. Serializable can allow transactions to overlap in time while guaranteeing an outcome equivalent to a serial order. [PostgreSQL transaction isolation](https://www.postgresql.org/docs/15/transaction-iso.html) · [SQL Server transaction locking and row versioning guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide)

The book shows this SQL Server syntax for choosing an isolation level on a connection:

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

It also shows that middleware can expose the same choice through a connection property, as ADO does.

## 8. Deadlocks

A **deadlock** is a circular wait for resources. For example, suppose two transactions take write locks on overlapping product and category data.

| Transaction | Holds | Requests |
|---|---|---|
| A | A lock in `Products` | The lock held by B in `Categories` |
| B | A lock in `Categories` | The lock held by A in `Products` |

The database can resolve the cycle by choosing a victim, rolling back that transaction, and releasing its locks. The other transaction can proceed. The application receives a database error and can retry the **entire** aborted transaction from the start.

- Access shared resources in a consistent order wherever possible. If both transactions acquire the product lock first in this example, the second waits before holding the category lock.
- Keep transactions short so they hold locks for less time.
- Use the lowest isolation level that satisfies correctness. Write locks can still form a deadlock at Read Committed.

## 9. Put the pieces together

In the e-commerce store, a view can expose in-stock products for browsing and an index can make a common search cheaper. At checkout, the application still has to check stock when it records the sale, because availability may have changed since browsing. A transaction saves the order, the items, and the stock changes together. A consistent lock order reduces deadlocks when different checkouts touch the same products.

### Review questions

1. **Why can Ahmed be second in one index and fifth in another?** Each index maintains its own key order and both entries identify the same underlying row.
2. **Why might the optimizer scan a table even though an index exists?** If a large share of the rows matches, the cost of following many row locators can exceed the cost of a scan.
3. **When an order item insert fails, what property lets you undo the order header?** Atomicity.
4. **A repeated search returns one extra row. What anomaly is this?** A phantom read.
5. **How do you distinguish an ordinary lock wait from a deadlock?** An ordinary wait can end when the holder finishes. A deadlock forms a cycle in which each participant needs another to release a resource before it can finish.

## Reference

[Chris Auld, *Advanced Database Features*, pp. 196–223](https://link.springer.com/chapter/10.1007/978-1-4302-5377-8_9)
