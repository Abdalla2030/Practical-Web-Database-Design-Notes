# Chapter 9 — Database Maintenance

**Book:** Practical Web Database Design

**Authors:** Chris Auld, Allan Kent, Rudy Limeback, Nigel Stanger, and Thearon Willis.

---

## Table of Contents

1. Introduction to Database Maintenance
2. Backup and Restore
3. Recovery Models
4. Complete and Differential Backups
5. Transaction Log Backups
6. Restoring a Database
7. Modifying Tables
8. Changing Existing Columns
9. Adding Columns
10. Dropping Columns
11. Adding Indexes
12. Execution Plans
13. Index Fragmentation
14. Reorganizing and Rebuilding Indexes
15. Building Scripts for Production
16. Generating Data Population Scripts
17. When to Perform Database Maintenance
18. Final Review Checklist

> The SQL examples in this chapter primarily use Microsoft SQL Server
> syntax. Other database systems may provide different commands and
> maintenance mechanisms.

---

## 1. Introduction to Database Maintenance

Database maintenance consists of the ongoing activities required to
keep a database reliable, recoverable, efficient, and compatible with
application requirements.

### Common Maintenance Tasks

| Task | Purpose |
|---|---|
| Backup | Protect data against loss |
| Restore | Recover a previous database state |
| Schema modification | Support changing requirements |
| Index creation | Improve query performance |
| Index maintenance | Improve storage organization when necessary |
| Archiving | Retain historical data while reducing active data |
| Deployment | Apply database changes across environments |

### Developer vs. DBA Responsibilities

In production environments, a Database Administrator (DBA) usually
manages database maintenance.

In development environments, developers may be responsible for
maintaining their own databases.

Developers should understand these tasks because:

- Database requirements frequently change.
- Experimental modifications may damage existing data.
- Database performance affects application performance.
- Development changes must eventually reach production.
- Smaller organizations may combine developer and DBA responsibilities.

---

## 2. Backup and Restore

A **backup** is a recoverable copy of database information.

A **restore** uses backup information to reconstruct a database.

Backups protect against:

- Hardware failures.
- Software failures.
- Accidental deletion.
- Incorrect data modifications.
- Accidental removal of database objects.
- Faulty application logic.
- Failed database migrations.

### Example: Accidental Deletion

The intended operation:

```sql
DELETE FROM Orders
WHERE OrderID = 100;
```

An accidental operation:

```sql
DELETE FROM Orders;
```

The second statement deletes every row in the table.

If the transaction is still open, a rollback may be sufficient.

Once the operation has been committed, restoring data from a suitable
backup may be necessary.

### Backup Strategy

Maintain multiple backup versions, especially before:

- Altering important tables.
- Dropping columns or database objects.
- Running large data transformations.
- Deploying significant application changes.

Store backup copies independently from the database's primary storage
so that a single storage failure cannot destroy both.

### Database Storage

Most relational database systems maintain structures for both data
storage and transaction logging.

| Structure | Purpose |
|---|---|
| Data files | Store table data, indexes, and database metadata |
| Transaction log | Records changes required for recovery and transaction management |

The transaction log can contain information about:

- INSERT operations.
- UPDATE operations.
- DELETE operations.
- Schema modifications.
- Transaction commits and rollbacks.

It does not function as a complete history of every SQL query executed.

The exact file structure and logging mechanism depend on the DBMS.

### Pages

A page is a fundamental unit of storage in database data files.

Pages can contain:

- Table rows.
- Index entries.
- Metadata.
- Other internal database information.

SQL Server uses data pages of 8 KiB (8,192 bytes).

The number of rows that fit inside a page depends on row size and
internal storage overhead.

---

## 3. Recovery Models

A recovery strategy should answer two important questions:

- How much data can the organization afford to lose?
- How long can the database remain unavailable?

SQL Server provides different recovery models. The chapter focuses
on Simple and Full recovery.

### 3.1 Simple Recovery Model

The database can be restored using available data backups, including
full and differential backups.

Transaction log backups are unavailable under this model.

Consider the following example.

| Time | Event |
|---|---|
| 8:00 AM | Full backup |
| 9:00 AM | New records inserted |
| 10:00 AM | Existing records updated |
| 11:00 AM | Accidental deletion |

If the only available backup was taken at 8:00 AM, restoring it
returns the database to that recovery point.

Subsequent changes are unavailable from that backup.

### 3.2 Full Recovery Model

The Full recovery model supports transaction log backups and
point-in-time recovery.

A typical strategy includes:

1. An initial full database backup.
2. Regular transaction log backups.
3. Additional full or differential backups as required.

Example:

| Time | Event |
|---|---|
| 8:00 AM | Full backup |
| 9:00 AM | Log backup |
| 10:00 AM | Log backup |
| 10:30 AM | Accidental deletion |
| 11:00 AM | Log backup |

With a complete log chain, the database can be restored to 10:29 AM,
before the deletion occurred.

### Comparison

| Feature | Simple Recovery | Full Recovery |
|---|---|---|
| Full backups | Supported | Supported |
| Differential backups | Supported | Supported |
| Transaction log backups | No | Yes |
| Point-in-time recovery | No | Yes, with sufficient log coverage |
| Administration | Simpler | More involved |
| Potential data loss | Since the latest usable data backup | Depends on available log coverage |

### Important Distinction

| Term | Meaning |
|---|---|
| Simple Recovery Model | Database recovery configuration |
| Full Recovery Model | Database recovery configuration |
| Full Backup | A complete database backup |
| Differential Backup | Changes since a differential base |
| Transaction Log Backup | A backup of transaction log records |

A Full Backup can be created under either recovery model.

Selecting the Full recovery model does not automatically schedule
transaction log backups.

---

## 4. Complete and Differential Backups

### 4.1 Full Backup

A full backup contains the database data and enough transaction log
information to restore the database to a consistent state.

It can serve as the starting point of a restore sequence.

### Syntax

```sql
BACKUP DATABASE database_name
TO DISK = 'path_and_filename';
```

### Example

```sql
BACKUP DATABASE WebDB
TO DISK = 'E:\BACKUPS\WebDB_Backup.bak';
```

The backup path is interpreted by the database server.

The SQL Server service account must have appropriate access to the
destination directory.

### WITH INIT vs. NOINIT

```sql
BACKUP DATABASE WebDB
TO DISK = 'E:\BACKUPS\WebDB_Backup.bak'
WITH INIT;
```

| Option | Behavior |
|---|---|
| INIT | Overwrites existing backup sets when permitted |
| NOINIT | Appends a backup set while preserving previous sets |

`NOINIT` is the default behavior in SQL Server.

A single physical backup file can contain multiple backup sets.

Appending another full backup does not make it a differential backup.

### 4.2 Differential Backup

A differential backup contains data extents modified since its
differential base, normally the most recent conventional full backup.

```sql
BACKUP DATABASE WebDB
TO DISK = 'E:\BACKUPS\WebDB_Diff.bak'
WITH DIFFERENTIAL;
```

Example:

| Day | Backup | Contents |
|---|---|---|
| Sunday | Full | Complete database |
| Monday | Differential | Changes since Sunday |
| Tuesday | Differential | Changes since Sunday |
| Wednesday | Differential | Changes since Sunday |

To restore Wednesday's recovery point:

1. Restore Sunday's full backup.
2. Restore Wednesday's differential backup.

Monday's and Tuesday's differential backups are unnecessary because
Wednesday's differential already includes the relevant changes since
the base backup.

### 4.3 Creating Dated Backup Files

Using a fixed filename with `WITH INIT` can overwrite previous backups.

Including the date in the filename makes it easier to maintain
multiple backup versions.

```sql
DECLARE @BackupPath VARCHAR(260);

SET @BackupPath =
    'E:\BACKUPS\WebDB_'
    + CONVERT(CHAR(8), GETDATE(), 112)
    + '.bak';

BACKUP DATABASE WebDB
TO DISK = @BackupPath;
```

Example output:

```text
WebDB_20260928.bak
```

SQL Server conversion style `112` produces the format `YYYYMMDD`.

This format:

- Avoids ambiguous dates.
- Supports chronological filename sorting.
- Makes backup identification easier.

For multiple backups on the same day, include the time or another
unique identifier.

---

## 5. Transaction Log Backups

Transaction log backups provide additional recovery points between
database backups.

A regular log backup includes log records that have not been included
in a previous regular log backup.

### Syntax

```sql
BACKUP LOG database_name
TO DISK = 'path_and_filename';
```

### Example

```sql
BACKUP LOG WebDB
TO DISK = 'E:\BACKUPS\WebDB_Log_0900.trn';
```

### Generating Timestamped Log Backups

```sql
DECLARE @CurrentTime DATETIME = GETDATE();
DECLARE @BackupPath VARCHAR(260);

SET @BackupPath =
    'E:\BACKUPS\WebDB_Log_'
    + CONVERT(CHAR(8), @CurrentTime, 112)
    + '_'
    + REPLACE(
        CONVERT(CHAR(8), @CurrentTime, 108),
        ':',
        ''
    )
    + '.trn';

BACKUP LOG WebDB
TO DISK = @BackupPath;
```

Example output:

```text
WebDB_Log_20260928_093000.trn
```

### Relevant Functions

| Function | Purpose |
|---|---|
| GETDATE() | Returns the current server date and time |
| DAY() | Extracts the day |
| MONTH() | Extracts the month |
| YEAR() | Extracts the year |
| DATEPART() | Extracts a selected date or time component |
| CAST() | Converts a value to another data type |
| CONVERT() | Converts a value with optional formatting |
| STR() | Converts numeric data to character data |
| REPLACE() | Replaces specified characters in a string |

The `.bak` and `.trn` extensions are naming conventions.

The backup contents determine the backup type.

### Transaction Log Chain

Consider the following backup sequence.

```mermaid
flowchart TD
    A["Full Backup - 08:00"] --> B["Log Backup - 09:00"]
    B --> C["Log Backup - 10:00"]
    C --> D["Log Backup - 11:00"]
```

Each required log backup must be available to continue the recovery
sequence.

If the 10:00 backup is missing, recovery cannot continue from the 9:00
backup directly to the 11:00 backup using this chain.

### Differential vs. Transaction Log Backups

| Feature | Differential | Transaction Log |
|---|---|---|
| Coverage | Changes since the differential base | Successive log records |
| Cumulative since full backup | Yes, for the regular differential base | No |
| Restore requirement | Base full backup and selected differential | Suitable data backup and required log chain |
| Point-in-time recovery by itself | No | Requires data backup and log coverage |

---

## 6. Restoring a Database

A restore operation reconstructs a database using existing backups.

Always test the recovery strategy by restoring backups to an isolated
test environment.

A successful backup operation alone does not prove that the complete
recovery process will succeed.

### 6.1 RESTORE Syntax

```sql
RESTORE { DATABASE | LOG } database_name
FROM DISK = 'path_and_filename'
WITH { NORECOVERY | RECOVERY };
```

The braces and vertical bars represent alternative syntax choices.

| Keyword | Purpose |
|---|---|
| DATABASE | Restores a database backup |
| LOG | Applies a transaction log backup |
| FROM DISK | Specifies the backup source |
| NORECOVERY | Keeps the restore sequence open |
| RECOVERY | Completes the recovery process |

### 6.2 RECOVERY vs. NORECOVERY

| Feature | NORECOVERY | RECOVERY |
|---|---|---|
| Uncommitted transactions | Undo is deferred | Remaining incomplete transactions are rolled back |
| Additional restores | Allowed | Current restore sequence ends |
| Database availability | Unavailable for ordinary use | Available after successful recovery |
| Default option | No | Yes |

These are restore options and are independent of the database's
recovery model.

### Why Is NORECOVERY Necessary?

Consider a transaction that spans two log backups.

| Time | Operation |
|---|---|
| 08:58 | BEGIN TRANSACTION |
| 08:59 | Debit account A |
| 09:00 | First log backup |
| 09:02 | Credit account B |
| 09:05 | COMMIT |
| 10:00 | Second log backup |

The first backup contains part of an incomplete transaction.

The second backup contains the remaining operations and the commit.

Using `NORECOVERY` allows SQL Server to wait for subsequent log records
before deciding which transactions must be undone.

### 6.3 Restoring a Full Backup Only

```sql
RESTORE DATABASE WebDB
FROM DISK = 'E:\BACKUPS\WebDB_Full.bak'
WITH RECOVERY;
```

The database becomes available at the recovery point provided by
the full backup.

### 6.4 Restoring Full and Differential Backups

```sql
RESTORE DATABASE WebDB
FROM DISK = 'E:\BACKUPS\WebDB_Full.bak'
WITH NORECOVERY;

RESTORE DATABASE WebDB
FROM DISK = 'E:\BACKUPS\WebDB_Diff.bak'
WITH RECOVERY;
```

The differential backup must correspond to the restored base.

### 6.5 Restoring Transaction Log Backups

Assume the following backups are available.

| File | Time |
|---|---|
| WebDB_Full.bak | 08:00 |
| WebDB_Log_09.trn | 09:00 |
| WebDB_Log_10.trn | 10:00 |
| WebDB_Log_11.trn | 11:00 |

#### Step 1: Restore the Full Backup

```sql
RESTORE DATABASE WebDB
FROM DISK = 'E:\BACKUPS\WebDB_Full.bak'
WITH NORECOVERY;
```

#### Step 2: Restore Intermediate Log Backups

```sql
RESTORE LOG WebDB
FROM DISK = 'E:\BACKUPS\WebDB_Log_09.trn'
WITH NORECOVERY;

RESTORE LOG WebDB
FROM DISK = 'E:\BACKUPS\WebDB_Log_10.trn'
WITH NORECOVERY;
```

#### Step 3: Restore the Final Log Backup

```sql
RESTORE LOG WebDB
FROM DISK = 'E:\BACKUPS\WebDB_Log_11.trn'
WITH RECOVERY;
```

```mermaid
flowchart TD
    A["Full Backup - NORECOVERY"] --> B["Log 09 - NORECOVERY"]
    B --> C["Log 10 - NORECOVERY"]
    C --> D["Log 11 - RECOVERY"]
    D --> E["Database Online"]
```

### 6.6 Point-in-Time Recovery

Suppose an incorrect deletion was committed at 10:30 AM.

After restoring the full backup and the required log backups through
10:00 AM, the final restore can stop at 10:29 AM.

```sql
RESTORE LOG WebDB
FROM DISK = 'E:\BACKUPS\WebDB_Log_11.trn'
WITH STOPAT = '2026-09-28T10:29:00',
     RECOVERY;
```

The 11:00 backup is necessary because it contains the records covering
the requested recovery time.

A database-wide point-in-time restore also excludes legitimate changes
made after the selected time.

### Important Restore Rules

- Choose a suitable full backup before the target recovery point.
- Restore required backups in the correct order.
- Never skip a required transaction log backup.
- Use `NORECOVERY` while additional restore operations are required.
- Use `RECOVERY` when the restore sequence is complete.
- Verify the restored database using representative application data.
- Account for destination file locations when restoring to another database.

---

## 7. Modifying Tables

Database designs frequently change during application development.

Common modifications include:

- Adding tables.
- Dropping tables.
- Adding or dropping columns.
- Changing column lengths.
- Changing data types.
- Changing nullability.
- Adding constraints and indexes.

### Why Use SQL Scripts Instead of a GUI?

SQL scripts provide:

- A permanent record of database changes.
- Version control.
- Repeatable deployments.
- Easier code review.
- Consistent changes across environments.

A typical deployment sequence is:

```mermaid
flowchart TD
    A["SQL Migration Script"] --> B["Development"]
    B --> C["Testing / QA"]
    C --> D["Production"]
```

Schema changes should be tested before production deployment because
they may introduce locking, expensive data transformations, or
application incompatibilities.

### Creating the Test Table

The following table is used throughout the chapter.

```sql
CREATE TABLE TestTable
(
    TableKey INTEGER NOT NULL,
    SerialNum VARCHAR(30) NOT NULL,
    Assigned CHAR(1) NOT NULL,
    Notes VARCHAR(1000) NULL,

    PRIMARY KEY (TableKey)
);
```

### Sample Data

```sql
INSERT INTO TestTable
    (TableKey, SerialNum, Assigned, Notes)
VALUES
    (1000, '12345', '0', NULL),
    (1001, '89654', '1', 'Assigned on 28/9/2002'),
    (1002, '741263985741', '1', 'Nothing new to report'),
    (1003, '9632100145', '0', NULL),
    (1004, '852369741202587', '0', 'Unassigned on 28/9/2002');
```

| TableKey | SerialNum | Assigned | Notes |
|---|---|---|---|
| 1000 | 12345 | 0 | NULL |
| 1001 | 89654 | 1 | Assigned on 28/9/2002 |
| 1002 | 741263985741 | 1 | Nothing new to report |
| 1003 | 9632100145 | 0 | NULL |
| 1004 | 852369741202587 | 0 | Unassigned on 28/9/2002 |

The current values of `Assigned` contain only `'0'` and `'1'`.

However, `CHAR(1)` alone does not enforce that restriction.

---

## 8. Changing Existing Columns

Before changing a column, examine:

1. Existing data.
2. Data type compatibility.
3. Primary and foreign keys.
4. Default and check constraints.
5. Dependent indexes.
6. Views, procedures, and application code.

Some dependencies must be removed and recreated before a particular
schema change can succeed.

### Basic Syntax

```sql
ALTER TABLE table_name
ALTER COLUMN column_name data_type NULL;
```

Or:

```sql
ALTER TABLE table_name
ALTER COLUMN column_name data_type NOT NULL;
```

### 8.1 Changing NOT NULL to NULL

```sql
ALTER TABLE TestTable
ALTER COLUMN Assigned CHAR(1) NULL;
```

This relaxes the existing restriction.

Existing values remain unchanged, and future operations may store NULL.

### 8.2 Changing NULL to NOT NULL

```sql
ALTER TABLE TestTable
ALTER COLUMN Assigned CHAR(1) NOT NULL;
```

The operation fails if existing rows contain NULL values.

#### Step 1: Find Invalid Rows

```sql
SELECT *
FROM TestTable
WHERE Assigned IS NULL;
```

#### Step 2: Correct Existing Values

Assuming the business rules define zero as the correct replacement:

```sql
UPDATE TestTable
SET Assigned = '0'
WHERE Assigned IS NULL;
```

#### Step 3: Apply the Constraint

```sql
ALTER TABLE TestTable
ALTER COLUMN Assigned CHAR(1) NOT NULL;
```

### NULL vs. Empty Strings

| Value | Meaning |
|---|---|
| NULL | Missing or unknown value |
| `''` | Empty string |
| `' '` | String containing a space |

In SQL Server, a NOT NULL constraint alone does not prevent empty
strings or whitespace.

### 8.3 Increasing Column Length

```sql
ALTER TABLE TestTable
ALTER COLUMN Notes VARCHAR(2000) NULL;
```

| Property | Before | After |
|---|---|---|
| Data type | VARCHAR | VARCHAR |
| Maximum length in bytes | 1000 | 2000 |
| Nullable | Yes | Yes |
| Existing values | Preserved | Preserved |

Increasing a VARCHAR limit does not automatically pad existing values
to the new maximum length.

### 8.4 Decreasing Column Length

Reducing a column's size requires checking existing values.

```sql
SELECT TableKey,
       SerialNum,
       DATALENGTH(SerialNum) AS BytesUsed
FROM TestTable
WHERE DATALENGTH(SerialNum) > 10;
```

Example result:

| TableKey | SerialNum | BytesUsed |
|---|---|---:|
| 1002 | 741263985741 | 12 |
| 1004 | 852369741202587 | 15 |

The following operation would fail for these values.

```sql
ALTER TABLE TestTable
ALTER COLUMN SerialNum VARCHAR(10) NOT NULL;
```

Resolve incompatible values before reducing the size.

Always specify the intended nullability explicitly when altering
a column.

### 8.5 Changing Similar Data Types

A column can be converted to another compatible data type.

For example, increasing the storage capacity of a text column:

```sql
ALTER TABLE TestTable
ALTER COLUMN Notes VARCHAR(MAX) NULL;
```

The original book uses `TEXT`, which is deprecated in SQL Server.

Modern alternatives include `VARCHAR(MAX)` and `NVARCHAR(MAX)`.

### 8.6 Changing Different Data Types

Suppose `Assigned` represents a two-state flag.

Before conversion:

```sql
Assigned CHAR(1) NOT NULL
```

Validate the existing values:

```sql
SELECT *
FROM TestTable
WHERE Assigned NOT IN ('0', '1')
   OR Assigned IS NULL;
```

If the values are valid:

```sql
ALTER TABLE TestTable
ALTER COLUMN Assigned BIT NOT NULL;
```

| Before: CHAR(1) | After: BIT |
|---|---|
| `'0'` | 0 |
| `'1'` | 1 |

SQL Server converts nonzero numeric values to `1` when converting
to BIT.

Successful conversion does not necessarily guarantee that the original
business meaning was preserved.

### 8.7 Alternative Column Conversion Strategy

When direct conversion is unsuitable, create a replacement column.

#### Step 1: Add a New Column

```sql
ALTER TABLE TestTable
ADD AssignedNew BIT NULL;
```

#### Step 2: Copy and Convert Existing Data

```sql
UPDATE TestTable
SET AssignedNew = CAST(Assigned AS BIT);
```

#### Step 3: Validate the Conversion

```sql
SELECT Assigned, AssignedNew
FROM TestTable;
```

Apply the intended constraint after validation.

```sql
ALTER TABLE TestTable
ALTER COLUMN AssignedNew BIT NOT NULL;
```

#### Step 4: Remove the Original Column

```sql
ALTER TABLE TestTable
DROP COLUMN Assigned;
```

#### Step 5: Rename the Replacement Column

```sql
EXEC sp_rename
    'TestTable.AssignedNew',
    'Assigned',
    'COLUMN';
```

This is an alternative to direct conversion. Do not execute both
approaches as one migration.

Review dependencies and coordinate concurrent application writes
before removing the original column.

### Comparison

| Feature | Direct ALTER COLUMN | Add, Copy, and Drop |
|---|---|---|
| SQL statements | Fewer | More |
| Conversion | Managed by DBMS | Explicitly controlled |
| Custom transformations | Limited | Flexible |
| Comparing old and new values | Requires prior preparation | Both columns can coexist |
| Dependency management | Required | Required |

---

## 9. Adding Columns

Use `ALTER TABLE ... ADD` to introduce new columns.

```sql
ALTER TABLE TestTable
ADD Model VARCHAR(30) NULL,
    Price SMALLMONEY NOT NULL
        CONSTRAINT DF_TestTable_Price
        DEFAULT 0.00 WITH VALUES;
```

### Before

| TableKey | SerialNum |
|---|---|
| 1000 | 12345 |
| 1001 | 89654 |

### After

| TableKey | SerialNum | Model | Price |
|---|---|---|---:|
| 1000 | 12345 | NULL | 0.0000 |
| 1001 | 89654 | NULL | 0.0000 |

`Model` accepts NULL.

`Price` requires a value, and the default supplies zero for existing
rows.

### 9.1 DEFAULT vs. WITH VALUES

A DEFAULT constraint supplies a value when an INSERT omits the column
or explicitly requests the default.

`WITH VALUES` also applies the default to existing rows when adding
a nullable column.

```sql
ALTER TABLE TestTable
ADD Status VARCHAR(20) NULL
DEFAULT 'Active';
```

Existing rows receive NULL.

New rows that omit `Status` receive `'Active'`.

Alternatively:

```sql
ALTER TABLE TestTable
ADD Status VARCHAR(20) NULL
DEFAULT 'Active' WITH VALUES;
```

Both existing rows and future inserts that omit the column receive
the default value.

### SQL Server Behavior

Assume the table already contains rows and the new column is an
ordinary stored column.

| Column Definition | Existing Rows | New Insert Omitting Column |
|---|---|---|
| NULL | NULL | NULL |
| NULL DEFAULT 0 | NULL | 0 |
| NULL DEFAULT 0 WITH VALUES | 0 | 0 |
| NOT NULL DEFAULT 0 | 0 | 0 |
| NOT NULL DEFAULT 0 WITH VALUES | 0 | 0 |
| NOT NULL without a default | Addition fails | N/A |

An empty table can accept a new NOT NULL column without a default.

### 9.2 Dynamic Default Values

```sql
ALTER TABLE TestTable
ADD DateAquired DATETIME NULL
    CONSTRAINT DF_TestTable_DateAquired
    DEFAULT GETDATE();
```

Existing rows retain NULL because the new column is nullable and
`WITH VALUES` was omitted.

Future inserts that omit the column receive the current server
date and time.

```sql
INSERT INTO TestTable
    (TableKey, SerialNum, Assigned)
VALUES
    (1005, '88123', 0);
```

Explicitly supplying NULL produces a different result.

```sql
INSERT INTO TestTable
    (TableKey, SerialNum, Assigned, DateAquired)
VALUES
    (1006, '789456', 0, NULL);
```

The second insert stores NULL because the column permits it.

---

## 10. Dropping Columns

Dropping a column removes its definition and stored values.

Adding another column with the same name does not recover the
previous data.

Take a suitable backup before destructive schema changes.

### 10.1 Dropping a Column Without Dependencies

```sql
ALTER TABLE TestTable
DROP COLUMN Model;
```

### 10.2 Identifying Dependencies

SQL Server provides the `sp_help` system stored procedure.

```sql
EXEC sp_help 'TestTable';
```

It returns information such as:

- Column names and data types.
- Column lengths.
- Precision and scale.
- Nullability.
- Identity properties.
- Primary and foreign keys.
- Indexes.
- Constraints.

### 10.3 Dropping a Column with a Default Constraint

The `DateAquired` column has a default constraint.

First, remove the constraint.

```sql
ALTER TABLE TestTable
DROP CONSTRAINT DF_TestTable_DateAquired;
```

The column and its existing values still exist at this point.

Then remove the column.

```sql
ALTER TABLE TestTable
DROP COLUMN DateAquired;
```

Both operations can also be combined in SQL Server.

```sql
ALTER TABLE TestTable
DROP CONSTRAINT DF_TestTable_DateAquired,
     COLUMN DateAquired;
```

### Why Name Constraints Explicitly?

If a constraint name is omitted, SQL Server may generate a different
name in each database.

Example:

```text
DF__TestTable__DateA__7C8480AE
```

Explicit names make deployment scripts easier to maintain.

```sql
CONSTRAINT DF_TestTable_DateAquired
DEFAULT GETDATE()
```

An ordinary index is a separate database object and may also need
to be removed before dropping a dependent column.

### ALTER TABLE Reference

| Operation | SQL Keyword |
|---|---|
| Add a column | ADD |
| Modify an existing column | ALTER COLUMN |
| Remove a column | DROP COLUMN |
| Add a constraint | ADD CONSTRAINT |
| Remove a constraint | DROP CONSTRAINT |
| Specify a default | DEFAULT |
| Populate existing nullable rows with a default | WITH VALUES |

---

## 11. Adding Indexes

An index is a physical access structure that helps the DBMS locate
data efficiently.

Indexes belong to physical database implementation rather than the
theoretical relational model.

### 11.1 Choosing Columns to Index

Examine frequently executed queries, particularly columns involved in:

- WHERE conditions.
- JOIN conditions.
- ORDER BY operations.
- GROUP BY operations.

Example:

```sql
SELECT TableKey, SerialNum
FROM TestTable
WHERE SerialNum = '12345';
```

If this query executes frequently, an index on `SerialNum` may
improve performance.

### 11.2 Clustered vs. Nonclustered Indexes

For SQL Server rowstore tables:

| Feature | Clustered Index | Nonclustered Index |
|---|---|---|
| Leaf level | Table data rows | Index entries and row locators |
| Number per table | One | Multiple |
| Organization | Clustered key order | Independent index key order |
| Additional lookup | Data already present at leaf | May require a lookup |

A primary key is a logical constraint.

SQL Server creates a unique index to enforce it, often clustered
by default when no clustered index already exists.

### 11.3 Creating an Index

```sql
CREATE NONCLUSTERED INDEX IX_SerialNum
ON TestTable (SerialNum);
```

### 11.4 Creating a Unique Index

If business requirements guarantee unique serial numbers:

```sql
CREATE UNIQUE NONCLUSTERED INDEX IX_SerialNum
ON TestTable (SerialNum);
```

Use one of the preceding definitions according to the business rules.

A unique index:

- Rejects duplicate index keys.
- Cannot be created when incompatible duplicate values already exist.
- Can support efficient searches.

Check existing duplicates before creating it.

```sql
SELECT SerialNum, COUNT(*) AS Copies
FROM TestTable
GROUP BY SerialNum
HAVING COUNT(*) > 1;
```

### 11.5 Composite Indexes

An index can contain multiple key columns.

```sql
CREATE NONCLUSTERED INDEX IX_Assigned_Price
ON TestTable (Assigned, Price);
```

The index is ordered by `Assigned` first and then by `Price` within
each assigned value.

Column order affects which conditions can efficiently use the index.

### 11.6 Covering Indexes

Consider the following query:

```sql
SELECT TableKey, SerialNum
FROM TestTable
WHERE SerialNum = '12345';
```

Assume:

- `TableKey` is the clustered index key.
- `SerialNum` has a nonclustered index.

The nonclustered index contains the serial number and the clustered
key as its row locator.

Both requested columns are available within the index.

The index therefore covers this query, potentially avoiding an
additional lookup.

---

## 12. Execution Plans

An execution plan describes how the DBMS intends to execute a query.

The optimizer considers available indexes, statistics, estimated row
counts, and processing costs.

### Before Indexing

```sql
SELECT TableKey, SerialNum
FROM TestTable
WHERE SerialNum = '12345';
```

If the table has only a clustered index on `TableKey`, SQL Server
may perform a Clustered Index Scan.

The existing key order does not directly support a search by
`SerialNum`.

### After Indexing

After creating an appropriate index on `SerialNum`, SQL Server may
choose an Index Seek.

### Scan vs. Seek

| Feature | Index Scan | Index Seek |
|---|---|---|
| Access method | Examines index pages | Navigates to a key or range |
| Typical use | Large result sets or small tables | Selective searches |
| Pages examined | Potentially many | Potentially fewer |

A seek is not always faster.

For a small table or a query returning most rows, a scan may be
more efficient.

### Execution Plan Example from the Book

| Metric | Before Index | After Index |
|---|---:|---:|
| Operator | Clustered Index Scan | Index Seek |
| Estimated I/O Cost | 0.037500 | 0.006320 |
| Estimated CPU Cost | 0.000084 | 0.000080 |
| Estimated Cost | 0.037662 | 0.006408 |

The remaining estimated cost is approximately:

```text
0.006408 / 0.037662 × 100 = 17%
```

The estimated cost decreased by approximately 83%.

This represents an optimizer cost estimate. Actual elapsed time and
logical reads must be measured separately.

### Index Maintenance Costs

Indexes require additional work whenever relevant data changes.

| Operation | Index Maintenance |
|---|---|
| INSERT | Add index entries |
| UPDATE | Modify affected index entries |
| DELETE | Remove index entries |
| SELECT | May benefit from faster access |
| Storage | Requires additional space |

Avoid indexing every column automatically.

Choose indexes according to the actual read and write workload.

---

## 13. Index Fragmentation

As data changes, index pages may split, become less dense, or lose
physical continuity.

The logical order of index keys remains correct.

### 13.1 Index Key Ordering

Consider the following serial numbers in insertion order.

```text
12345
89654
741263985741
9632100145
852369741202587
```

An index on this VARCHAR column organizes the keys according to
text comparison rules.

```text
12345
741263985741
852369741202587
89654
9632100145
```

A new serial number of `88123` belongs before `89654` in this index.

The DBMS must place the new entry in its correct logical position.

### 13.2 Page Splits

A page split can occur when a new index entry belongs in a page
without sufficient free space.

Assume each page can contain three keys.

#### Before Insertion

| Page 1 | Page 2 | Page 3 |
|---|---|---|
| 10 | 40 | 70 |
| 20 | 50 | 80 |
| 30 | 60 | 90 |

Insert the value `45`.

The appropriate page is already full.

The database may:

1. Allocate another page.
2. Move some existing entries.
3. Insert the new entry.
4. Update page links and index structures.

#### After a Possible Page Split

| Page 1 | Page 2 | Page 4 | Page 3 |
|---|---|---|---|
| 10 | 40 | 50 | 70 |
| 20 | 45 | 60 | 80 |
| 30 | | | 90 |

```mermaid
flowchart LR
    A["Page 1"] --> B["Page 2"]
    B --> C["Page 4"]
    C --> D["Page 3"]
```

The logical sequence now differs from the physical page-number order.

### 13.3 Logical Fragmentation

Logical fragmentation occurs when the physical ordering of index
leaf pages differs from their logical key ordering.

This can increase the cost of large sequential scans, particularly
when storage performs sequential reads more efficiently than random
reads.

### 13.4 Low Page Density

Page density describes how much of a page's usable space contains
data.

Assume a page can hold 100 equal-sized rows.

| Average Page Density | Pages Required for 1,000 Rows |
|---|---:|
| 100% | 10 |
| 50% | 20 |
| 25% | 40 |

Lower page density may increase:

- Disk reads.
- Memory usage.
- Storage requirements.
- Query processing costs.

Fragmentation and low page density are related but distinct problems.

---

## 14. Reorganizing and Rebuilding Indexes

Index maintenance can improve storage organization and query
performance when measurements identify a relevant problem.

### 14.1 Dropping and Recreating an Index

For an independent index:

```sql
DROP INDEX IX_SerialNum
ON TestTable;
```

Recreate it using its intended definition.

```sql
CREATE UNIQUE NONCLUSTERED INDEX IX_SerialNum
ON TestTable (SerialNum);
```

The DBMS builds a new index from the existing table data.

This operation can require significant processing time and storage.

### Primary Key Considerations

An index enforcing a PRIMARY KEY or UNIQUE constraint cannot normally
be removed directly using `DROP INDEX` in SQL Server.

Removing the corresponding constraint would also remove its
enforcement.

Routine index maintenance does not require dropping the primary key.

Creating an independent unique index does not restore the original
primary key definition.

### 14.2 DROP_EXISTING

SQL Server supports replacing an existing index through
`CREATE INDEX`.

```sql
CREATE UNIQUE NONCLUSTERED INDEX IX_SerialNum
ON TestTable (SerialNum)
WITH (DROP_EXISTING = ON);
```

The specified index must already exist.

This option can simplify index replacement and avoid some of the
extra work associated with separate drop and create operations.

### 14.3 REORGANIZE

```sql
ALTER INDEX IX_SerialNum
ON TestTable
REORGANIZE;
```

For SQL Server rowstore indexes, this operation:

- Reorganizes leaf-level pages.
- Can improve page density.
- Runs online.
- Generally requires fewer resources than a complete rebuild.

### 14.4 REBUILD

```sql
ALTER INDEX IX_SerialNum
ON TestTable
REBUILD;
```

This operation creates a new index structure.

It can improve index organization and page density but may require
more processing resources, transaction log space, and temporary
storage.

Online rebuild availability depends on the SQL Server environment
and the specific index operation.

### Comparison

| Feature | REORGANIZE | REBUILD | DROP_EXISTING |
|---|---|---|---|
| Full reconstruction | No | Yes | Yes |
| Leaf-page organization | Yes | Yes | Yes |
| Resource requirements | Generally lower | Generally higher | Depends on operation |
| Main purpose | Incremental maintenance | Reconstruct an index | Replace or redefine an index |

Rebuilding an unchanged clustered index does not automatically require
manually rebuilding every nonclustered index.

### 14.5 Indexes and Bulk Inserts

When importing a large amount of data, maintaining several indexes
during insertion can be expensive.

For example, inserting five million rows into a table with four
applicable nonclustered indexes may require twenty million additional
index entries.

For some workloads, a faster approach is:

1. Remove or postpone unnecessary secondary indexes.
2. Load the data.
3. Build the indexes after loading.
4. Validate the result.

Evaluate the complete operation, including index creation time,
existing data, availability, and uniqueness requirements.

### 14.6 When Should Indexes Be Maintained?

Consider:

- Index size.
- Page density.
- Fragmentation.
- Query access patterns.
- Actual I/O and execution time.
- Maintenance resource costs.

```mermaid
flowchart TD
    A["Data modifications"] --> B["Possible page splits or empty space"]
    B --> C["Measure index condition"]
    C --> D["Evaluate query performance"]
    D --> E{"Maintenance justified?"}
    E -->|Yes| F["Reorganize or rebuild"]
    E -->|No| G["Continue monitoring"]
    F --> H["Measure performance again"]
```

Avoid rebuilding indexes solely because a fixed maintenance interval
has elapsed.

---

## 15. Building Scripts for Production

Database deployment policies vary between organizations.

A common approach is to prepare reviewed SQL scripts that a DBA,
deployment process, or customer can execute in the target environment.

### Database Object Scripts

Deployment scripts may contain definitions for:

- Tables.
- Primary keys.
- Foreign keys.
- Default and check constraints.
- Indexes.
- Views.
- Stored procedures.
- Other required database objects.

Scripts may be organized as individual files per object or as a
single ordered deployment script.

### Fresh Installation vs. Existing Database

| Fresh Installation | Existing Database |
|---|---|
| Create database objects | Modify existing objects |
| Create tables from scratch | Preserve existing business data |
| Load required reference data | Apply required data changes |
| Initialize application requirements | Maintain application compatibility |

A complete database creation script is appropriate for a new
installation.

An existing production database normally requires migration scripts
that apply only the necessary changes.

### Example Deployment Structure

```text
Database/
├── 01_CreateTables.sql
├── 02_CreateConstraints.sql
├── 03_CreateIndexes.sql
├── 04_CreateViews.sql
├── 05_CreateProcedures.sql
└── 06_InsertReferenceData.sql
```

The actual execution order must respect object dependencies.

---

## 16. Generating Data Population Scripts

Creating the database structure may be insufficient for an application
to function correctly.

Some tables must contain predefined data before the application starts.

This is commonly called **Reference Data** or **Seed Data**.

### Example

A payroll application may require predefined payroll types.

| Code | Description |
|---|---|
| W | Weekly |
| M | Monthly |

The application expects these values to exist.

A deployment therefore needs both:

1. A script that creates the table.
2. A script that populates the required rows.

### 16.1 Manually Creating INSERT Statements

```sql
INSERT INTO PayrollType (Code, Description)
VALUES ('W', 'Weekly');

INSERT INTO PayrollType (Code, Description)
VALUES ('M', 'Monthly');
```

Writing these statements manually becomes inconvenient when tables
contain many columns or rows.

### 16.2 Generating INSERT Statements Using SELECT

A SELECT statement can construct SQL statements as text by combining:

- String constants.
- Column values.
- Concatenation operators.
- Data type conversions.
- String manipulation functions.

Example:

```sql
SELECT
    'INSERT INTO PayrollType (Code, Description) VALUES ('
    + QUOTENAME(Code, '''')
    + ', '
    + QUOTENAME(Description, '''')
    + ');'
FROM PayrollType;
```

For these short, non-null example values, the generated output is:

```sql
INSERT INTO PayrollType (Code, Description)
VALUES ('W', 'Weekly');

INSERT INTO PayrollType (Code, Description)
VALUES ('M', 'Monthly');
```

The SELECT generates SQL text.

The target database changes only when the generated statements are
executed against it.

### 16.3 Generating a Script from TestTable

The following example adapts the chapter's original script to preserve
long notes, embedded apostrophes, and SMALLMONEY precision.

```sql
SET NOCOUNT ON;

SELECT
    CAST(N'INSERT INTO dbo.TestTable ' AS NVARCHAR(MAX))
    + N'(TableKey, SerialNum, Assigned, Notes, Price)'
    + CHAR(13) + CHAR(10) + CHAR(9)
    + N'VALUES ('
    + CAST(TableKey AS VARCHAR(11))
    + N', '
    + QUOTENAME(SerialNum, '''')
    + N', '
    + CAST(Assigned AS CHAR(1))
    + N', '
    + COALESCE(
        N'N'''
        + REPLACE(
            CAST(Notes AS NVARCHAR(MAX)),
            N'''',
            N''''''
        )
        + N'''',
        N'NULL'
    )
    + N', '
    + CAST(
        CAST(Price AS DECIMAL(10,4))
        AS VARCHAR(12)
    )
    + N');' AS SqlText
FROM dbo.TestTable
ORDER BY TableKey;
```

### Example Generated Output

```sql
INSERT INTO dbo.TestTable
    (TableKey, SerialNum, Assigned, Notes, Price)
VALUES
    (1000, '12345', 0, NULL, 0.0000);

INSERT INTO dbo.TestTable
    (TableKey, SerialNum, Assigned, Notes, Price)
VALUES
    (1001, '89654', 1, N'Assigned on 28/9/2002', 0.0000);

INSERT INTO dbo.TestTable
    (TableKey, SerialNum, Assigned, Notes, Price)
VALUES
    (1002, '741263985741', 1, N'Nothing new to report', 0.0000);
```

### 16.4 Understanding the Generator

#### SET NOCOUNT ON

```sql
SET NOCOUNT ON;
```

Suppresses the rows-affected messages returned by SQL Server.

This makes copying generated SQL output more convenient.

#### String Concatenation

```sql
SELECT 'Hello' + ' ' + 'World';
```

Output:

```text
Hello World
```

SQL Server uses `+` for both arithmetic addition and string
concatenation.

Numeric values should be explicitly converted when constructing
SQL text.

#### CHAR()

```sql
CHAR(13) + CHAR(10) + CHAR(9)
```

| Expression | Meaning |
|---|---|
| CHAR(13) | Carriage return |
| CHAR(10) | Line feed |
| CHAR(9) | Horizontal tab |

These characters improve the formatting of generated statements.

#### CAST()

```sql
CAST(TableKey AS VARCHAR(11))
```

Converts numeric information into text so that it can be concatenated.

The destination length must accommodate all possible digits,
decimal points, and signs.

A signed SQL Server INT may require eleven characters.

#### QUOTENAME()

```sql
SELECT QUOTENAME('12345', '''');
```

Output:

```sql
'12345'
```

The function surrounds the supplied value with the selected delimiter.

It can also escape occurrences of that delimiter.

SQL Server's `QUOTENAME` accepts input of up to 128 characters.
Longer input returns NULL.

Use suitable string escaping for longer values.

#### REPLACE()

A string containing an apostrophe must be escaped correctly.

Original value:

```text
O'Brien
```

Correct generated SQL literal:

```sql
'O''Brien'
```

Example:

```sql
REPLACE(
    CAST(Notes AS NVARCHAR(MAX)),
    N'''',
    N''''''
)
```

This doubles embedded single quotes.

#### COALESCE()

Returns the first non-null expression.

```sql
SELECT COALESCE(NULL, NULL, 'Available');
```

Output:

```text
Available
```

When generating INSERT statements, it allows missing source values
to become the unquoted SQL keyword `NULL`.

### 16.5 Correct Literal Formatting

| Original Value | Generated SQL |
|---|---|
| Numeric 1000 | `1000` |
| Text 00123 | `'00123'` |
| BIT value 1 | `1` |
| Missing value | `NULL` |
| Literal text NULL | `'NULL'` |
| O'Brien | `'O''Brien'` |
| Monetary value 12.3456 | `12.3456` |

### Important Script Generation Rules

- Preserve the original data types and meanings.
- Quote character values correctly.
- Escape embedded single quotes.
- Preserve NULL values without surrounding quotes.
- Avoid truncating long strings during conversion or export.
- Preserve numeric precision.
- Include only approved reference data.
- Check existing target rows before rerunning insertion scripts.
- Test generated scripts before deployment.

---

## 17. When to Perform Database Maintenance

Maintenance timing affects application availability and user experience.

Expensive operations may increase resource consumption, introduce
blocking, or temporarily reduce database performance.

### Step 1: Analyze Usage

Identify periods with the lowest application and database workload.

Consider both user traffic and scheduled background jobs.

### Step 2: Prepare for Downtime

If the operation requires application downtime:

- Inform users in advance.
- Display a maintenance message.
- Provide an estimated return time.
- Prepare a recovery plan.

### Step 3: Perform Maintenance

Execute the reviewed maintenance scripts.

Examples include:

- Modifying table structures.
- Rebuilding indexes.
- Applying data migrations.
- Updating database objects.

### Step 4: Validate the Result

Before reopening the application:

- Verify important data.
- Check constraints and relationships.
- Test critical application workflows.
- Confirm compatibility with the deployed application version.

### Step 5: Return to Normal Operation

Restore application access and monitor for:

- Database errors.
- Application failures.
- Performance regressions.
- Unexpected user behavior.

Provide a way for users to report problems.

### Maintenance Availability

Some operations can run while the database remains online.

For example, SQL Server normally permits ordinary data modifications
during database backups.

Choose maintenance windows according to the operation's actual impact.

Transaction log backup frequency should continue to satisfy recovery
requirements throughout the day.

---

## 18. Final Review Checklist

### Backup and Recovery

- [ ] Explain the difference between backup and restore.
- [ ] Understand data files, pages, and transaction logs.
- [ ] Compare Simple and Full recovery models.
- [ ] Compare full, differential, and transaction log backups.
- [ ] Explain INIT and NOINIT.
- [ ] Understand the transaction log chain.
- [ ] Explain RECOVERY and NORECOVERY.
- [ ] Restore backups in the correct order.
- [ ] Understand point-in-time recovery.
- [ ] Test the recovery strategy.

### Schema Maintenance

- [ ] Change column nullability.
- [ ] Validate existing data before changing a column.
- [ ] Increase or decrease column length safely.
- [ ] Convert compatible data types.
- [ ] Understand staged column conversion.
- [ ] Explain DEFAULT and WITH VALUES.
- [ ] Identify dependencies before dropping columns.
- [ ] Use explicit constraint names.

### Index Maintenance

- [ ] Compare clustered and nonclustered indexes.
- [ ] Explain unique and composite indexes.
- [ ] Understand covering indexes.
- [ ] Compare Index Scan and Index Seek.
- [ ] Interpret estimated execution plan costs.
- [ ] Explain page splits and fragmentation.
- [ ] Understand page density.
- [ ] Compare REORGANIZE, REBUILD, and DROP_EXISTING.
- [ ] Evaluate index benefits against maintenance costs.

### Production Deployment

- [ ] Prepare repeatable schema scripts.
- [ ] Distinguish fresh installations from migrations.
- [ ] Generate reference data scripts.
- [ ] Handle quoting, NULL values, and numeric precision.
- [ ] Select an appropriate maintenance window.
- [ ] Validate application functionality after deployment.

---

## Key Takeaway

Database maintenance is an ongoing responsibility throughout the
application lifecycle.

A reliable database requires tested recovery procedures, carefully
planned schema changes, appropriate indexes, and repeatable deployment
scripts.

Every maintenance decision should consider data integrity, application
availability, performance, and the ability to recover when something
goes wrong.

---

**End of Chapter 9 — Database Maintenance**

**End of Practical Web Database Design**
