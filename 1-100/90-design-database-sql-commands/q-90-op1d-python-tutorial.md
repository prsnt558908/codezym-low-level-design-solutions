# Design Database with SQL Commands in Python

#### Problem Statement
[https://codezym.com/question/90-design-database-sql-commands](https://codezym.com/question/90-design-database-sql-commands)

This database never changes old data. A `put` saves a complete new version of the row, and a delete saves a small marker that says "this row is gone". New versions go into a dictionary called the memtable. When it gets too big, the whole dictionary is put away as an SSTable and never changed again, and an empty memtable takes over.


Reading then needs only one rule: the newest version wins. No design pattern is needed for this. A few dictionaries and lists, grouped in one small `Table` class, are enough.

---

## Do We Need a Design Pattern?

Two patterns sound tempting here.

- **Command pattern**, because the title talks about SQL commands. It turns every call into an object, which helps when calls must be queued, logged or undone. Here every call runs at once and returns its result, so a normal method does the same job.
- **Strategy pattern** for the six WHERE operators, with one class per operator. Each of them is a single string comparison, so a few `if` lines are easier to read than six classes.


Neither is optimal for this problem. The difficult part is where versions are stored and how the newest one is found, and that is a question of data structures.

---

## Rules That Are Easy to Miss

- **There is one limit for all tables.** The memtable is shared, so the entries of all tables count together.
- **The limit is checked after every single write.** One `deleteWhere` can delete many rows, and the memtable may be put away in the middle of it.
- **Comparisons use text order.** So `"10"` is smaller than `"7"`.
- **A `put` cannot set the primary key column.** `id=x` is invalid when `id` is the primary key. An assignment with two `=` signs is invalid too.
- **A deleted row comes back empty.** Columns without a new value do not get their old values back.

---

## Approach 1: Change Rows in Place

The simplest database is one dictionary per table, from primary key to row.

```python
# Primary key -> values in column order
rows = {}

rows[primaryKey] = newRow   # insert or update
rows.pop(primaryKey, None)  # delete
```

### What Is the Problem?

An SSTable stands for a file that is written once and never changed. A row inside it can be neither updated nor removed. So this approach stops working as soon as the first memtable is put away.


The old versions are also part of the task. `readFromBothTables` must show the version in the memtable next to the one in the SSTables.

---

## Approach 2: Only Add New Versions

### What a Table Stores

Every `Table` has its column names and two places for its rows:

- **`memtable`:** a dictionary from primary key to the newest version of the row.
- **`ssTables`:** a list with the older memtables, oldest first. A real SSTable is a sorted file on disk. We only simulate it, so a dictionary is enough.


A version is a list with the values of all columns. For a deleted row it is an empty list, and this is our tombstone. It can never be mixed up with a real row, because a real row always has at least its primary key.


Each table keeps its own part of the shared memtable. So rows of different tables never mix, and to check the limit we only add up the sizes.

### Writing

`put` and `deleteWhere` save every version with the same `write` method:

1. Store the new version in the memtable of the table.
2. Count the entries in the memtables of all tables. If there are more than `memtableMaxEntries`, every table moves its memtable to the end of `ssTables` and starts with an empty one.


A `put` may set only some of the columns. So it first looks up the newest version of the row and copies the values that are missing in the call. This way every version is complete, and one version is always enough to read a row.

### Reading One Row

Look into the memtable first, and then into the SSTables from the newest to the oldest. Stop at the first version of the row, even if it is a tombstone. Everything behind it is older and does not count any more.

### Reading All Rows

`select` and `deleteWhere` need all rows of a table. Here we go the other way round: copy the SSTables into one dictionary from the oldest to the newest, and the memtable at the end. A newer version simply replaces the older one.


What is left is the newest version of every row. Skip the tombstones, check the WHERE clause, and sort the rest by primary key.

### Why We Can Ignore the Timestamps

The version with the greatest timestamp should win, and for equal timestamps the later call. But timestamps never go down. So the version that was written last always wins, and that is exactly what both ways of reading find. The code never needs `currentTimestamp`.

### WHERE and ORDER BY

One regular expression splits a clause into column, operator and value. The value must not contain `=`, `<` or `>`, so clauses like `age>>18` and `tag==blue` do not match and are invalid.


For ORDER BY, the rows are already sorted by primary key. Sorting in Python is stable, which means that rows with equal values keep their order, even with `reverse=True`. So the tie rule needs no extra code.

### Dry Run

This is Example 2 with `memtableMaxEntries = 1`. All rows are in table `kv`.

| Call | Memtable after the call | SSTables, oldest first |
|:---|:---|:---|
| put `a` | `a` | none |
| put `b` | empty | `{a, b}` |
| put `c` | `c` | `{a, b}` |
| put `a` with a new score | empty | `{a, b}`, `{c, a}` |
| delete where `tag=blue` | empty | `{a, b}`, `{c, a}`, `{a deleted, b deleted}` |

Now `select` copies the three SSTables into one dictionary. The second one replaces `a` and adds `c`. The third one replaces `a` and `b` by tombstones. Only `c` is left.


Later, `b` is written again with only `v=bee`. The newest version of `b` is a tombstone, so `score` and `tag` stay empty.

### Python Code

```python
import re


class LSMDatabase:

    def __init__(self, memtableMaxEntries: int):
        self.memtableMaxEntries = memtableMaxEntries
        # Table name -> table
        self.tables = {}

    def createTable(self, tableName: str, primaryKeyColumn: str, columns: list[str]) -> bool:
        if not tableName or tableName in self.tables or primaryKeyColumn not in columns:
            return False
        # A set keeps every name only once
        if len(set(columns)) != len(columns):
            return False
        for column in columns:
            if not re.fullmatch(r"[a-z0-9-]+", column):
                return False
        self.tables[tableName] = Table(primaryKeyColumn, columns)
        return True

    def put(self, tableName: str, primaryKey: str, columnValues: list[str], currentTimestamp: int) -> bool:
        if tableName not in self.tables or not primaryKey:
            return False
        table = self.tables[tableName]
        # The primary key goes in first, so an assignment to its column counts as a repeated column
        newValues = {table.primaryKeyColumn: primaryKey}
        for assignment in columnValues:
            parts = assignment.split("=")
            if len(parts) != 2 or parts[0] not in table.columns or parts[0] in newValues:
                return False
            newValues[parts[0]] = parts[1]
        oldRow = table.findNewest(primaryKey)
        newRow = []
        for i, column in enumerate(table.columns):
            # Columns without a new value keep the old one, or stay empty if there is no visible row
            oldValue = oldRow[i] if oldRow else ""
            newRow.append(newValues.get(column, oldValue))
        self.write(table, primaryKey, newRow)
        return True

    def readFromBothTables(self, tableName: str, primaryKey: str) -> list[str]:
        if tableName not in self.tables:
            return ["", ""]
        table = self.tables[tableName]
        inMemtable = table.memtable.get(primaryKey, [])
        inSSTables = table.findInSSTables(primaryKey)
        # Joining an empty list gives "", which is what we need for a deleted or missing row
        return [",".join(inMemtable), ",".join(inSSTables)]

    def deleteWhere(self, tableName: str, whereClause: str, currentTimestamp: int) -> list[str]:
        if tableName not in self.tables:
            return []
        table = self.tables[tableName]
        keyIndex = table.columns.index(table.primaryKeyColumn)
        deletedKeys = []
        for row in self.findRows(table, whereClause):
            primaryKey = row[keyIndex]
            self.write(table, primaryKey, [])  # the empty list is the tombstone
            deletedKeys.append(primaryKey)
        return deletedKeys

    def select(self, tableName: str, whereClause: str, orderByColumn: str, ascending: bool, limit: int) -> list[str]:
        if tableName not in self.tables:
            return []
        table = self.tables[tableName]
        if orderByColumn and orderByColumn not in table.columns:
            return []
        rows = self.findRows(table, whereClause)
        if orderByColumn:
            index = table.columns.index(orderByColumn)
            # Rows with equal values keep their primary key order
            rows.sort(key=lambda row: row[index], reverse=not ascending)
        if limit > 0:
            rows = rows[:limit]
        result = []
        for row in rows:
            cells = [f"{column}={value}" for column, value in zip(table.columns, row)]
            result.append(",".join(cells))
        return result

    # Stores a new version of a row. An empty list is a tombstone.
    def write(self, table: "Table", primaryKey: str, version: list[str]) -> None:
        table.memtable[primaryKey] = version
        # The limit is for all tables together
        entries = sum(len(each.memtable) for each in self.tables.values())
        if entries > self.memtableMaxEntries:
            for each in self.tables.values():
                each.flush()

    # Visible rows that match the WHERE clause, sorted by primary key. No rows if the clause is invalid.
    def findRows(self, table: "Table", whereClause: str) -> list[list[str]]:
        # An empty clause becomes "primary key != empty", which is true for every row
        column, operator, value = table.primaryKeyColumn, "!=", ""
        if whereClause:
            parts = re.fullmatch(r"([a-z0-9-]+)(=|!=|<|<=|>|>=)([^=<> ]+)", whereClause)
            if not parts or parts.group(1) not in table.columns:
                return []
            column, operator, value = parts.groups()
        index = table.columns.index(column)
        newest = table.mergeAll()
        found = []
        for primaryKey in sorted(newest):
            row = newest[primaryKey]
            if row and self.matches(row[index], operator, value):
                found.append(row)
        return found

    def matches(self, actual: str, operator: str, value: str) -> bool:
        if operator == "=":
            return actual == value
        if operator == "!=":
            return actual != value
        if operator == "<":
            return actual < value
        if operator == "<=":
            return actual <= value
        if operator == ">":
            return actual > value
        return actual >= value  # the only one left is >=


class Table:

    def __init__(self, primaryKeyColumn: str, columns: list[str]):
        self.primaryKeyColumn = primaryKeyColumn
        self.columns = columns
        # Primary key -> newest version: values in column order, or an empty list for a deleted row
        self.memtable = {}
        # Older memtables, oldest first. They never change again.
        self.ssTables = []

    def flush(self) -> None:
        if self.memtable:
            self.ssTables.append(self.memtable)
            self.memtable = {}

    # Newest version in the SSTables. An empty list means that there is no visible row.
    def findInSSTables(self, primaryKey: str) -> list[str]:
        for ssTable in reversed(self.ssTables):
            if primaryKey in ssTable:
                return ssTable[primaryKey]
        return []

    # The memtable is always newer than every SSTable
    def findNewest(self, primaryKey: str) -> list[str]:
        if primaryKey in self.memtable:
            return self.memtable[primaryKey]
        return self.findInSSTables(primaryKey)

    # Newest version of every row. Older dictionaries go in first, so newer versions replace them.
    def mergeAll(self) -> dict:
        merged = {}
        for ssTable in self.ssTables:
            merged.update(ssTable)
        merged.update(self.memtable)
        return merged
```

### Complexity

For one table, let `s` be the number of SSTables, `v` the number of stored versions, `r` the number of different rows and `c` the number of columns.

- **`put`:** `O(s + c^2)`. The old version may be in the oldest SSTable, and every assignment searches the list of columns, which has at most 50 names.
- **`readFromBothTables`:** `O(s + c)`.
- **`select` and `deleteWhere`:** `O(v + r log r)` to copy the versions and sort the rows, plus `O(c)` for every returned row.
- **Space:** `O(v * c)`. Old versions are never removed. Real databases clean them up by merging SSTables from time to time, but this problem does not ask for it.
