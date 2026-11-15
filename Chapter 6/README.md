# Chapter 6 — Implementing the Database

**Book:** Practical Web Database Design  
**Authors:** Chris Auld, Allan Kent, Rudy Limeback, Nigel Stanger, and Thearon Willis

Chapter 5 established the entities, attributes, relationships, and cardinalities for an e-commerce store. Chapter 6 turns that conceptual ER model into a physical schema with table and column definitions, keys, constraints, and indexes. It closes with queries for product search and adding a product to an order.

## 1. Choose the target database system

The conceptual model can be designed independently of the database engine. Choose the target engine before finalizing the DDL because column types, automatic key generation, and syntax vary across SQL dialects. The book favors standard SQL types to reduce migration effort.

Hosting, the operating system, the application platform, and the database engine also affect deployment. Creating tables is one task alongside allocating storage, configuring database connectivity, deploying the application, and setting permissions.

## 2. Agree on naming conventions

Use names the team can recognize and apply the convention consistently. The book chooses singular table names and skips prefixes such as `tbl`. It uses `Orders` because `ORDER` is a SQL keyword. Descriptive column names such as `OrdShipDate` communicate more than a generic name such as `Date`.

| Table | Column prefix |
|---|---|
| Product | Prod |
| Category | Cat |
| ProductCategory | ProdCat |
| Customer | Cust |
| Orders | Ord |
| OrderItem | OrdItem |

In this convention, `CustID` and `ProdID` identify their tables within a query. A schema that uses `ID` in both tables can qualify the columns as `Customer.ID` and `Product.ID`. In a join, an unqualified `ID` is ambiguous when multiple sources expose it.

## 3. Resolve many-to-many relationships

An **associative table** implements a many-to-many relationship by storing one link per row. Each side has a one-to-many relationship with the associative table.

| Conceptual relationship | Physical implementation |
|---|---|
| Products and categories | `ProductCategory` stores one product–category pair per row. |
| Products and orders | `OrderItem` stores one order–product pair per row, along with quantity and amounts. |
| Customers and orders | `Orders.OrdCustID` references `Customer.CustID`. A customer can have zero or more orders. Each order requires one customer. |
| Categories and subcategories | `Category.CatParentID` references `Category.CatID`. A root category has no parent. |

For example, pairs `(P1, 2)`, `(P1, 3)`, and `(P2, 3)` put product P1 in two categories and two products in category 3. A composite primary key prevents a duplicate pair.

## 4. Choose data types and nullability

| Type | Meaning and use |
|---|---|
| `CHAR(n)` | Fixed-width character string, padded as needed. The example uses `CHAR(10)` for product codes. |
| `VARCHAR(n)` | Variable-length string with a declared maximum. Suitable for names and descriptions. |
| `CLOB` | Standard large-text type with database-specific support. The store does not require it. |
| `SMALLINT` | Commonly a signed 16-bit integer, from −32,768 to 32,767. Used for quantities and whole-pound weights in this design. |
| `INTEGER` | Commonly a signed 32-bit integer, from −2,147,483,648 to 2,147,483,647. Used for several identifiers. |
| `NUMERIC(p,s)` | Exact decimal. Precision is the total digit count and scale is the number of fractional digits. `NUMERIC(7,2)` allows up to `99999.99`. |
| `FLOAT`, `REAL` | Approximate numeric types used for measurements and similar calculations. The store uses exact decimals for money. |
| `DATE`, `TIME` | Temporal types for dates and times. Use database date functions for calculations and format values for display in the application. |

Choose units and ranges together. A store that sells by fractional meters needs a decimal quantity. Fractional kilograms also need a type that represents fractions. MySQL's signed `TINYINT` saves space for values from −128 to 127 but is a dialect-specific choice. Length limits for strings depend on the engine. MySQL 8.4 allows declarations beyond the book's historical 255-character limit, subject to row size and character encoding. For new SQL Server work, Microsoft recommends types such as `DATE`, `TIME`, and `DATETIME2` according to what the column stores.

The book assumes one currency and formats prices in the application. With multiple currencies, the amount needs an associated currency code and conversion logic if the system converts prices.

**Nullability** expresses whether a value is required. A zero stock quantity means the product is out of stock. A null shipping date means there is no shipping date recorded. A dummy date such as `2999-12-31` would enter date calculations as a real date unless explicitly filtered.

```sql
SELECT OrdID
FROM Orders
WHERE OrdShipDate IS NULL;
```

Use `IS NULL` to test for missing values. For shipping durations of 2, 4, and NULL, `AVG(ShippingDays)` returns 3, `COUNT(ShippingDays)` returns 2, and `COUNT(*)` returns 3.

## 5. Define keys and constraints

- A **Primary Key** uniquely identifies a row. Every constituent column is required and the combination is unique.
- A **Natural Key** uses existing business attributes. The book uses the product code as `ProdID`, which requires uniqueness across the store. If two suppliers use the same code for different products, the store must distinguish them.
- A **Surrogate Key** adds a technical identifier, such as `CustID`, `CatID`, or `OrdID`. The SQL constraint is still `PRIMARY KEY`. Automatic generation uses engine-specific facilities such as identity columns or sequences. For example, SQL Server's `IDENTITY(815, 27)` starts at 815 with an increment of 27. Gaps are possible, and the key constraint enforces uniqueness.
- A **Foreign Key** enforces referential integrity. In a one-to-many relationship, the foreign key is on the many side. It typically references the parent primary key and can also reference an eligible unique key. It can point to the same table. A nullable single-column foreign key can represent an optional relationship.
- A required order customer needs both `NOT NULL` and a foreign key. Insert the customer before their first order, even if the application saves both in one transaction. A foreign key with the usual restrictive delete behavior prevents deleting a customer while orders refer to them. A cascade changes what happens to those orders.
- Database constraints protect data written through the application or directly through SQL. The book treats application-only validation as a fallback for systems without foreign-key support.

Surrogate IDs carry no business meaning. A hidden form field can be inspected and changed. For an address update, the server must identify the signed-in user and authorize the target customer record.

## 6. Physical table layouts

For each entity, select its primary key, assign column names, data types and nullability, then add the foreign keys.

### Product

| Columns | Type | Nullability and role |
|---|---|---|
| ProdID | CHAR(10) | Required natural PK |
| ProdName | VARCHAR(100) | Required |
| ProdDescr, ProdLongDescr | VARCHAR(500), VARCHAR(2000) | Optional short and long descriptions |
| ProdSize, ProdColour | VARCHAR(10) | Optional text such as XXL and Taupe |
| ProdWeight | SMALLINT | Optional whole-pound weight |
| ProdPrice, ProdDiscount, ProdShipCost | NUMERIC(7,2) | Required monetary amounts |
| ProdOnHand | SMALLINT | Required stock quantity |
| ProdComments | VARCHAR(1000) | Optional testimonials |
| ProdImage | VARCHAR(100) | Optional URL or path to an image |

The product table has no foreign keys in this schema. The linking tables reference it. The book stores image locations in the table and keeps the image files outside it.

### Category

| Column | Type | Nullability and role |
|---|---|---|
| CatID | INTEGER | Required surrogate PK |
| CatName | VARCHAR(100) | Required |
| CatDesc | VARCHAR(1000) | Optional |
| CatParentID | INTEGER | Optional FK to Category.CatID |

For IDs 1, 2, and 3 representing Electronics, Computers, and Laptops, the parent values could be NULL, 1, and 2 respectively. A non-null parent ID must reference an existing category. The book's layout and its description of `CatDesc` as optional establish that it accepts NULL despite a conflicting phrase in the prose.

### ProductCategory

| Column | Type | Nullability and role |
|---|---|---|
| ProdCatProdID | CHAR(10) | Required, part of PK and FK to Product.ProdID |
| ProdCatCatID | INTEGER | Required, part of PK and FK to Category.CatID |
| ProdCatDefault | CHAR(1) | Required, conventionally Y or N |

The composite PK covers both foreign keys. The book chose Y and N for portability. A `CHECK` can enforce those values. Limiting a product to one default category requires an additional rule because each product–category pair has its own flag.

### Customer

| Columns | Type in the book | Nullability and role |
|---|---|---|
| CustID | INTEGER | Required surrogate PK |
| CustUsername, CustPassword | VARCHAR(20) | Required in the book's schema |
| CustEmail | VARCHAR(100) | Required |
| CustFName, CustLName | VARCHAR(50) | Optional |
| CustAddress1, CustAddress2, CustCity, CustProv | VARCHAR(100) | Optional |
| CustCountry | VARCHAR(50) | Optional |
| CustPostal | VARCHAR(10) | Optional |

The model accommodates single-name customers and permits newsletter registration before a shipping address is needed. Address fields are text in the example, which also preserves leading zeros in postal codes. For a real application, store a password hash using a dedicated password hashing algorithm such as Argon2id and size the column for the encoded hash. The book's password column length is historical.

### Orders

| Columns | Type | Nullability and role |
|---|---|---|
| OrdID | INTEGER | Required surrogate PK |
| OrdTotal, OrdDiscount, OrdTax, OrdShipping | NUMERIC(7,2) | Required amounts for the whole order |
| OrdDate | DATE | Required. Typically assigned at insertion. |
| OrdShipDate | DATE | Optional while shipment has not occurred |
| OrdCustID | INTEGER | Required FK to Customer.CustID |

### OrderItem

| Columns | Type | Nullability and role |
|---|---|---|
| OrdItemOrdID | INTEGER | Required, part of PK and FK to Orders.OrdID |
| OrdItemProdID | CHAR(10) | Required, part of PK and FK to Product.ProdID |
| OrdItemQty | SMALLINT | Required quantity |
| OrdItemPrice, OrdItemDiscount, OrdItemTax, OrdItemShipping | NUMERIC(7,2) | Required amounts applied to the item |

The composite key allows one row per product per order. Two units of the same product use one row with quantity 2. If a T-shirt is listed at 249.99 but sold for 199.99, the order line can retain 199.99 after the catalog price changes.

## 7. Indexes and query direction

Indexes can speed up lookups. Primary keys are commonly backed by unique indexes. Other indexes depend on frequent filters and joins. For customers in Eureka, a possible access path is:

| Step | Lookup | Supporting index |
|---|---|---|
| Customer | City equals Eureka | `Customer(CustCity)` |
| Orders | Orders for each matching customer | `Orders(OrdCustID)` |
| OrderItem | Items for each order | Primary key on `(OrdItemOrdID, OrdItemProdID)` |
| Product | Product for each line | Primary key on `ProdID` |

To find who bought a particular product, the lookup runs from product code to order items, orders, and customers. The composite PK is ordered by order ID first, so an index beginning with `OrdItemProdID` supports this reverse lookup more directly. Use `DISTINCT` when returning each customer once.

Before adding an index on a foreign key, check if an existing index already leads with that column and whether the workload needs the lookup. The optimizer can choose a scan if that costs less. Extra indexes consume space and add write work. Numeric keys can be cheaper to index than long text keys. Actual costs depend on key size and comparison rules.

## 8. Sample DDL

DDL is the subset of SQL that defines schema objects. The following sample uses explicit referenced column names and matches the earlier `CHAR(10)` definition of `Product.ProdID`. Create `Orders` and `Product` first.

```sql
CREATE TABLE OrderItem (
    OrdItemOrdID    INTEGER      NOT NULL,
    OrdItemProdID   CHAR(10)     NOT NULL,
    OrdItemQty      SMALLINT     NOT NULL,
    OrdItemPrice    NUMERIC(7,2) NOT NULL,
    OrdItemDiscount NUMERIC(7,2) NOT NULL,
    OrdItemTax      NUMERIC(7,2) NOT NULL,
    OrdItemShipping NUMERIC(7,2) NOT NULL,
    PRIMARY KEY (OrdItemOrdID, OrdItemProdID),
    FOREIGN KEY (OrdItemOrdID) REFERENCES Orders (OrdID),
    FOREIGN KEY (OrdItemProdID) REFERENCES Product (ProdID)
);

CREATE INDEX OrdItemProdIndex ON OrderItem (OrdItemProdID);
```

Declare composite primary keys at table level. A single-column key can appear inline, as in `ProdID CHAR(10) PRIMARY KEY`. The key already requires a non-null value. Some dialects let `REFERENCES Orders` infer the referenced primary key. Explicit target columns make the relationship clear.

## 9. Sample SQL

### Search for products

```sql
SELECT ProdID, ProdName, ProdDescr, ProdPrice, ProdImage
FROM Product
WHERE ProdName      LIKE ?
   OR ProdDescr     LIKE ?
   OR ProdLongDescr LIKE ?;
```

Bind `%T-shirt%` to each parameter. The percent wildcards let the term appear anywhere in the searched value. The long description participates in filtering even though the result does not return it. Selecting only the columns the page displays reduces unnecessary data transfer and documents the output. `SELECT *` returns every column. Bind user input through a prepared statement.

### Add a product to an existing order

```sql
INSERT INTO OrderItem (
    OrdItemOrdID, OrdItemProdID, OrdItemQty, OrdItemPrice,
    OrdItemDiscount, OrdItemTax, OrdItemShipping
)
SELECT ?, ProdID, ?, ProdPrice, ProdDiscount, ?, ProdShipCost
FROM Product
WHERE ProdID = ?;
```

Bind the authorized order ID, selected quantity, calculated tax, and selected product ID in that order. For example, `100`, `2`, `0.00`, and `TSHIRT0010` insert one item for order 100 if that product exists. The statement copies price, discount, and shipping from the product row. A missing product yields zero inserted rows. If the pair already exists, another insert violates the composite key. A cart that increases the quantity must update the existing line.

## References for implementation updates

- [Microsoft SQL Server date and time types](https://learn.microsoft.com/en-us/sql/t-sql/data-types/datetime-transact-sql)
- [Microsoft SQL Server IDENTITY](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql-identity-property)
- [MySQL 8.4 CHAR and VARCHAR](https://dev.mysql.com/doc/refman/8.4/en/char.html)
- [OWASP Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

## Review checklist

- [ ] Explain how the target engine affects the final DDL.
- [ ] Apply consistent names and recognize when a column needs qualification.
- [ ] Resolve a many-to-many relationship using an associative table.
- [ ] Choose suitable data types, units, precision, and nullability.
- [ ] Distinguish natural, surrogate, composite, and foreign keys.
- [ ] Explain mandatory and optional relationships, including a self-referencing foreign key.
- [ ] Trace every foreign key across the six tables.
- [ ] Explain why a composite index helps searches on its leading column and when another index helps.
- [ ] Read a table definition and trace the product search and add-to-cart queries.
