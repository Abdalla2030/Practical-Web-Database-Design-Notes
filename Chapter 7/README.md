# Chapter 7 — Database Security

## Book

**Practical Web Database Design**

**Authors:** Chris Auld, Allan Kent, Rudy Limeback, Nigel Stanger, and Thearon Willis

These notes cover the chapter’s security concepts, with necessary clarifications for its SQL Server 2000 examples. SQL examples below use SQL Server syntax unless stated otherwise.

## 1. Why Database Security Matters

Web applications store both public information and sensitive information. An online store might publish product descriptions while restricting access to customer addresses and order histories.

Security requirements depend on both the data and the operation.

- Product prices may be publicly readable, while updates require permission.
- Customer information requires restricted reading and modification.
- Database availability matters because an unavailable database can stop the application.

Developers contribute to security through application design, database permissions, input handling, and error handling. These decisions complement the work of database and network administrators.

## 2. Designing a Security Model

A security model answers three connected questions.

| Area | Question |
|---|---|
| Target audience | Who needs access? |
| Authentication | How is the connecting identity verified? |
| Authorization | Which data and operations can that identity access? |

Review security requirements alongside database structure and application workflows. A relationship such as an order belonging to a customer can affect both the data model and access rules.

### Identify Every Audience

Include customers, employees, developers, administrators, applications, and background services.

For an online store, a possible access model is:

| Audience | Task | Required access |
|---|---|---|
| Visitor | Browse available products | Read public product information |
| Customer | Review previous orders | Read their own orders |
| Customer | Place an order | Create an order through the application |
| Product administrator | Maintain the catalog | Add and update product information |
| Developer | Develop database features | Access determined by the development environment |
| DBA | Administer the database | Administrative access appropriate to their responsibilities |

These are example requirements. Actual permissions must follow the application’s business rules.

### Apply Least Privilege

Give each identity only the permissions needed for its tasks.

Permissions have two dimensions:

1. **Operation** — reading, inserting, updating, deleting, or changing structure.
2. **Scope** — the databases, objects, columns, or rows accessible through that operation.

Two users may both need read access while being allowed to read different records.

## 3. Choosing an Authentication Method

Authentication verifies an identity. Authorization determines what that identity can do after authentication.

### Windows Authentication and SQL Server Authentication

| Method | How authentication works |
|---|---|
| Windows Authentication | SQL Server relies on an authenticated Windows identity |
| SQL Server Authentication | SQL Server verifies a login and password managed by SQL Server |

Windows Authentication supports centralized account and group administration. SQL Server permissions still need to be assigned to the appropriate identities.

### Authentication Modes

SQL Server provides:

- **Windows Authentication mode**, which accepts Windows authentication.
- **Mixed mode**, which accepts Windows authentication and SQL Server authentication.

Choose the mode according to the deployment environment, supported identities, and company policies.

The book recommends mixed mode for web applications. A web application’s backend can also use Windows Authentication when its environment supports it.

### Application Accounts and Database Accounts

A customer signing into a website and the backend connecting to its database are separate authentication steps.

For example:

1. A customer signs into the application.
2. The backend verifies the customer’s identity.
3. The backend connects to the database using a service identity.
4. The application enforces which customer records can be accessed.

A database account for every website customer is not required by this design.

## 4. Identifying the Required Data Access

Review each workflow and identify its database operations.

| Workflow | Typical operations |
|---|---|
| Browse products | `SELECT` |
| Display reviews | `SELECT` |
| Create an order | `INSERT`, plus required reads |
| Change an address | `UPDATE`, plus required reads |
| Maintain products | Operations required by catalog administration |

The book assumes shopping-cart contents are stored in cookies. Under that assumption, saving the cart requires no database write. A database-backed cart introduces write operations earlier in the workflow.

### Separate Application Identities

Separate identities can restrict permissions by function.

For example:

- A catalog identity reads the product information needed for browsing.
- A checkout identity reads required information and creates orders.
- A product-maintenance identity updates catalog information.

If the catalog identity is compromised, its restricted permissions limit the available operations. Readable information can still be exposed.

HTTPS protects traffic between the browser and website. Database permissions are determined by the backend identity and its granted access.

## 5. Users, Groups, Roles, and Environments

### SQL Server Identity Terms

| Term | Meaning |
|---|---|
| Login | A server-level identity used to connect to SQL Server |
| Database user | An identity within a particular database, commonly mapped to a login |
| Windows group | A collection of Windows accounts managed through Windows or the domain |
| Database role | A database-level group of members to which permissions can be assigned |

A Windows group can be represented by a SQL Server login. Its members authenticate with their individual Windows identities and receive applicable group permissions.

### Why Groups and Roles Help

Suppose six developers need the same access.

Assigning permissions to a group or role lets administrators manage those permissions together. Adding or removing members becomes easier than maintaining equivalent grants for every person.

Removing someone from a Windows group removes access obtained through that group once the membership change takes effect for their authentication. Access granted directly or through another group must be considered separately.

### Access Depends on the Environment

| Environment or identity | Possible access |
|---|---|
| Development developer | Modify data and database structure |
| Test developer | Access required for testing |
| Production developer | Restricted access according to company policy |
| Runtime application | Only the operations required to run the application |
| Deployment identity | Permissions required to apply approved database changes |

Avoid giving a runtime application administrative permissions. Creating an order generally requires data access, while changing the structure of the orders table belongs to a different responsibility.

## 6. Passwords and Sensitive Data

### Strong Passwords

Password strength depends on length and resistance to guessing. Replacing letters in a familiar word with predictable symbols provides limited protection.

The book’s seven-character recommendation reflects older guidance. Current NIST guidance requires at least 15 characters when a password is the sole authentication factor and avoids mandatory character-composition rules.

Long, unpredictable passwords or passphrases support stronger authentication.

### Store Application Passwords with Password Hashing

Store a password hash produced by a dedicated password-hashing algorithm, such as Argon2id, together with a unique salt and the required algorithm settings.

At registration:

1. Generate a unique salt.
2. Calculate the password hash.
3. Store the hash, salt, and settings.

At login:

1. Retrieve the stored values.
2. Verify the submitted password using the password-hashing library.
3. Accept authentication when verification succeeds.

The salt makes identical passwords produce different stored hashes. A deliberately expensive password-hashing algorithm increases the cost of guessing passwords after a database theft.

Reversible encryption is appropriate for sensitive values that must later be recovered. Application login verification can operate using password hashes.

### Protect Data in Transit

Use HTTPS with TLS to protect browser-to-server traffic. Configure protection for database connections separately.

Transport encryption protects data while it travels. Password hashing protects stored password verifiers.

## 7. Securing Database Objects

A successful server login does not by itself define the user’s access to every database object.

Assign database access and then grant the required permissions, preferably through suitable roles.

### Table Permissions

| Permission | Operation |
|---|---|
| `SELECT` | Read rows |
| `INSERT` | Add rows |
| `UPDATE` | Modify rows |
| `DELETE` | Remove rows |

The SQL Server role `db_datareader` grants reading across all user tables and views. This may be too broad for an account that only displays products.

Membership grants read access. Other grants or role memberships may additionally allow writing.

### Column Permissions

Column-level permissions can restrict operations to particular columns, depending on the DBMS.

For example, Oracle supports column-specific `INSERT`, `UPDATE`, and `REFERENCES` privileges. A view can expose selected columns for reading.

### Referential Integrity Permissions

`REFERENCES` concerns permission to reference a table or column in a foreign key. Creating or removing constraints also depends on the permissions required to modify the affected table.

## 8. Stored Procedure Permissions

A stored procedure is a named database routine containing SQL statements and, where supported, procedural logic.

It can read or modify data according to its implementation.

The application commonly needs `EXECUTE` permission on the relevant procedure.

| Procedure | Appropriate caller |
|---|---|
| `GetProductDetails` | Catalog identity |
| `CreateOrder` | Checkout identity |
| `UpdateProductPrice` | Product-maintenance identity |

Review the procedure’s behavior before granting execution. An identity can modify data through an executable procedure even when it has no direct update permission on the underlying table.

### Controlled Access Through Procedures

SQL Server ownership chaining can allow a caller to execute a procedure without direct permissions on its underlying tables when the ownership and statement conditions are satisfied.

This provides a way to expose specific operations while restricting direct table access. Dynamic SQL can require additional permission handling.

## 9. View Permissions and Restricted Data Access

A view defines a saved query that can be queried like a table. It can expose selected columns, selected rows, or a result assembled from several tables.

For example, assume `Product` contains an `is_active` column and additional internal fields:

```sql
CREATE VIEW dbo.PublicProducts AS
SELECT product_id, name, price
FROM dbo.Product
WHERE is_active = 1;
```

This view exposes three columns and includes only active products.

Granting access through the view can keep internal columns and excluded rows outside the identity’s available query interface, provided its other permissions are also restricted.

### Views Simplify Queries

A view can hide repeated joins behind a consistent interface. Applications can query the view without repeating the underlying table relationships.

### Updatable Views

Two separate conditions determine whether a modification succeeds:

1. The caller has the required permission.
2. The view supports the requested modification.

A successful modification through a view changes underlying table data.

In SQL Server, direct modifications through a view must affect columns from one base table per statement, subject to other restrictions. A view containing joins does not automatically allow one update to change several base tables.

## 10. Granting and Revoking Permissions

Manage permissions alongside object creation and deployment.

The following examples assume `CatalogRole` and `CheckoutRole` already exist:

```sql
GRANT SELECT ON dbo.PublicProducts TO CatalogRole;

GRANT EXECUTE ON dbo.GetProductDetails TO CatalogRole;

GRANT EXECUTE ON dbo.CreateOrder TO CheckoutRole;
```

Remove a grant with `REVOKE`:

```sql
REVOKE EXECUTE ON dbo.CreateOrder FROM CheckoutRole;
```

`REVOKE` removes the specified permission assignment. A user may retain access through another role or grant.

Review effective access across all relevant memberships and permissions.

## 11. Inline SQL and SQL Injection

Inline SQL is SQL written within application code.

SQL injection occurs when untrusted input becomes part of executable SQL syntax. It can change an existing condition or introduce additional commands when the execution method allows them.

### Unsafe String Concatenation

```java
String sql =
    "SELECT * FROM Users WHERE LoginName = '" + loginName + "'";
```

If the input closes the quoted value, the database may interpret the following text as SQL instructions.

The attacker changes the submitted input. Access to application source code is unnecessary.

### Use Parameter Binding

```java
String sql = "SELECT * FROM Users WHERE LoginName = ?";

try (PreparedStatement statement =
         connection.prepareStatement(sql)) {
    statement.setString(1, loginName);
    statement.executeQuery();
}
```

The SQL structure and input value are supplied separately. A value such as `O'Malley` remains a string value, including its apostrophe.

Parameter binding is the primary defense for values supplied to queries.

### Read-Only Access Limits Damage

A suitably restricted read identity cannot perform unauthorized writes or schema changes. Injection may still expose information that identity can read.

Combine parameter binding with least-privilege permissions.

## 12. Stored Procedures and SQL Injection

A stored procedure can be involved in injection at two points.

### Unsafe Construction of the Call

Building an `EXEC` command by concatenating user input exposes the call to injection.

Use the database API’s parameter mechanism. In Java 8:

```java
try (CallableStatement statement =
         connection.prepareCall("{call dbo.usp_parmsel_login(?)}")) {
    statement.setString(1, loginName);
    statement.execute();
}
```

Changing an ADO command type or adding parentheses to a concatenated string does not establish parameter binding. A syntax error from one test input demonstrates that the particular command failed.

### Unsafe SQL Inside the Procedure

A procedure can receive a bound parameter and then concatenate it into dynamic SQL internally.

Bind input values again when executing that dynamic SQL. Check the implementation inside the procedure as well as the application’s call.

### Performance

Stored procedures can reduce repeated SQL text sent over the network and provide a stable database interface.

Execution speed depends on query design and execution plans. Parameterized inline SQL can also reuse execution plans.

## 13. Server-Side Data Validation

Validate input in the backend before using it.

| Check | Example |
|---|---|
| Type | An identifier must be numeric |
| Length | A login name must fit the permitted length |
| Range | A quantity must fall within permitted limits |
| Format | A value must follow the application’s expected format |
| Business rule | A referenced record must be valid for the operation |

Client-side validation improves usability. Server-side validation enforces rules for requests reaching the backend.

Parameter binding preserves the separation between values and SQL instructions. Validation checks whether those values are acceptable to the application.

Manual escaping and keyword blacklists are fragile injection defenses. For example, blocking `DROP TABLE` leaves other ways to alter a query.

## 14. Error Handling

Raw database errors may reveal database names, table names, columns, constraints, and SQL details.

Handle errors according to the operation:

1. Recognize expected failures.
2. Translate them into meaningful user messages.
3. Record technical details in internal logs.
4. Return a general message for unexpected failures.

### SQL Server Examples

| Code | Meaning | Possible user message |
|---|---|---|
| `2627` | Primary key or unique constraint violation | An employee with this ID already exists |
| `547` | Foreign key or check constraint conflict | The selected payroll record is unavailable |
| Unexpected error | Failure requiring investigation | Unable to save the employee. Please contact support |

The message must match the specific operation and constraint.

If `Employees.PayrollID` references `Payroll.PayrollID`, the referenced payroll row must exist when the employee row is inserted. Creating another payroll row is unnecessary when a suitable row already exists and the business rules permit its use.

## 15. Network Security and Windows Groups

Database security includes controlling:

- Which systems can connect to the database service.
- Who can access the server’s operating system.
- Who can administer SQL Server.
- Which databases and objects each identity can use.

Windows groups simplify centralized account management. A `Developers` group can receive development access while production permissions remain separately controlled.

SQL Server access follows the group mappings and permissions configured in SQL Server. Windows administrative membership alone does not establish database administrative privileges.

Authentication and connection encryption require separate attention. Configure encrypted connections even when using Windows Authentication.

## 16. Administrator Accounts

Administrative identities can make extensive changes across the server. Limit their use to the responsibilities requiring that access.

- Give administrators individual accounts with appropriate privileges.
- Keep runtime applications on restricted service identities.
- Protect any enabled built-in administrative account with a strong password.
- Disable unused administrative logins where supported.
- Restrict access to emergency credentials and record their use.
- Maintain an authorized recovery arrangement if the primary administrator is unavailable.

In SQL Server, selecting Windows Authentication during installation creates `sa` in a disabled state.

The required number of administrators depends on organizational responsibilities and recovery needs.

## Final Review Checklist

- [ ] Identify every audience, application identity, and administrative responsibility.
- [ ] Distinguish authentication from authorization.
- [ ] Separate website-user authentication from backend database authentication.
- [ ] Derive permissions from actual workflows and data scope.
- [ ] Apply least privilege across development, test, and production.
- [ ] Use groups and roles to manage shared permissions.
- [ ] Protect stored passwords with dedicated password hashing.
- [ ] Configure encrypted network connections.
- [ ] Restrict access to tables, views, and stored procedures.
- [ ] Bind input values in application queries and dynamic SQL.
- [ ] Validate input on the server.
- [ ] Translate database errors and keep diagnostic details in internal logs.
- [ ] Protect administrative and emergency access.
