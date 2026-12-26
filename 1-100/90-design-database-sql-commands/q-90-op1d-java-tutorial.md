# Design Database with SQL Commands in Java

#### Problem Statement
[https://codezym.com/question/90-design-database-sql-commands](https://codezym.com/question/90-design-database-sql-commands)

This database never changes old data. A `put` saves a complete new version of the row, and a delete saves a small marker that says "this row is gone". New versions go into a map called the memtable. When it gets too big, the whole map is put away as an SSTable and never changed again, and an empty memtable takes over.


Reading then needs only one rule: the newest version wins. No design pattern is needed for this. A few maps and lists, grouped in one small `Table` class, are enough.

---

## Do We Need a Design Pattern?

Two patterns sound tempting here.

- **Command pattern**, because the title talks about SQL commands. It turns every call into an object, which helps when calls must be queued, logged or undone. Here every call runs at once and returns its result, so a normal method does the same job.
- **Strategy pattern** for the six WHERE operators, with one class per operator. All six only look at the result of one string comparison, so a short `switch` is easier to read than six classes.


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

The simplest database is one map per table, from primary key to row.

```java
// Primary key -> values in column order
Map<String, List<String>> rows = new HashMap<>();

rows.put(primaryKey, newRow); // insert or update
rows.remove(primaryKey);      // delete
```

### What Is the Problem?

An SSTable stands for a file that is written once and never changed. A row inside it can be neither updated nor removed. So this approach stops working as soon as the first memtable is put away.


The old versions are also part of the task. `readFromBothTables` must show the version in the memtable next to the one in the SSTables.

---

## Approach 2: Only Add New Versions

### What a Table Stores

Every `Table` has its column names and two places for its rows:

- **`memtable`:** a map from primary key to the newest version of the row.
- **`ssTables`:** a list with the older memtables, oldest first. A real SSTable is a sorted file on disk. We only simulate it, so a map is enough.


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

`select` and `deleteWhere` need all rows of a table. Here we go the other way round: copy the SSTables into one map from the oldest to the newest, and the memtable at the end. A newer version simply replaces the older one.


What is left is the newest version of every row. Skip the tombstones, check the WHERE clause, and sort the rest by primary key.

### Why We Can Ignore the Timestamps

The version with the greatest timestamp should win, and for equal timestamps the later call. But timestamps never go down. So the version that was written last always wins, and that is exactly what both ways of reading find. The code never needs `currentTimestamp`.

### WHERE and ORDER BY

One regular expression splits a clause into column, operator and value. The value must not contain `=`, `<` or `>`, so clauses like `age>>18` and `tag==blue` do not match and are invalid.


For ORDER BY, the rows are already sorted by primary key. Sorting a list in Java is stable, which means that rows with equal values keep their order. So the tie rule needs no extra code.

### Dry Run

This is Example 2 with `memtableMaxEntries = 1`. All rows are in table `kv`.

| Call | Memtable after the call | SSTables, oldest first |
|:---|:---|:---|
| put `a` | `a` | none |
| put `b` | empty | `{a, b}` |
| put `c` | `c` | `{a, b}` |
| put `a` with a new score | empty | `{a, b}`, `{c, a}` |
| delete where `tag=blue` | empty | `{a, b}`, `{c, a}`, `{a deleted, b deleted}` |

Now `select` copies the three SSTables into one map. The second one replaces `a` and adds `c`. The third one replaces `a` and `b` by tombstones. Only `c` is left.


Later, `b` is written again with only `v=bee`. The newest version of `b` is a tombstone, so `score` and `tag` stay empty.

### Java Code

```java
import java.util.*;
import java.util.regex.*;

public class LSMDatabase {
    int memtableMaxEntries;
    // Table name -> table
    Map<String, Table> tables = new HashMap<>();

    public LSMDatabase(int memtableMaxEntries) {
        this.memtableMaxEntries = memtableMaxEntries;
    }

    public boolean createTable(String tableName, String primaryKeyColumn, List<String> columns) {
        if (tableName.isEmpty() || tables.containsKey(tableName) || !columns.contains(primaryKeyColumn)) {
            return false;
        }
        Set<String> names = new HashSet<>();
        for (String column : columns) {
            // add() returns false when the name was used before
            if (!column.matches("[a-z0-9-]+") || !names.add(column)) {
                return false;
            }
        }
        tables.put(tableName, new Table(primaryKeyColumn, columns));
        return true;
    }

    public boolean put(String tableName, String primaryKey, List<String> columnValues, long currentTimestamp) {
        Table table = tables.get(tableName);
        if (table == null || primaryKey.isEmpty()) {
            return false;
        }
        Map<String, String> newValues = new HashMap<>();
        // The primary key goes in first, so an assignment to its column counts as a repeated column
        newValues.put(table.primaryKeyColumn, primaryKey);
        for (String assignment : columnValues) {
            // -1 keeps an empty value, so "age=" still has two parts
            String[] parts = assignment.split("=", -1);
            if (parts.length != 2 || !table.columns.contains(parts[0]) || newValues.containsKey(parts[0])) {
                return false;
            }
            newValues.put(parts[0], parts[1]);
        }
        List<String> oldRow = table.findNewest(primaryKey);
        List<String> newRow = new ArrayList<>();
        for (int i = 0; i < table.columns.size(); i++) {
            // Columns without a new value keep the old one, or stay empty if there is no visible row
            String oldValue = oldRow.isEmpty() ? "" : oldRow.get(i);
            newRow.add(newValues.getOrDefault(table.columns.get(i), oldValue));
        }
        write(table, primaryKey, newRow);
        return true;
    }

    public List<String> readFromBothTables(String tableName, String primaryKey) {
        Table table = tables.get(tableName);
        if (table == null) {
            return Arrays.asList("", "");
        }
        List<String> inMemtable = table.memtable.getOrDefault(primaryKey, new ArrayList<>());
        List<String> inSSTables = table.findInSSTables(primaryKey);
        // Joining an empty list gives "", which is what we need for a deleted or missing row
        return Arrays.asList(String.join(",", inMemtable), String.join(",", inSSTables));
    }

    public List<String> deleteWhere(String tableName, String whereClause, long currentTimestamp) {
        List<String> deletedKeys = new ArrayList<>();
        Table table = tables.get(tableName);
        if (table == null) {
            return deletedKeys;
        }
        int keyIndex = table.columns.indexOf(table.primaryKeyColumn);
        for (List<String> row : findRows(table, whereClause)) {
            String primaryKey = row.get(keyIndex);
            write(table, primaryKey, new ArrayList<>()); // the empty list is the tombstone
            deletedKeys.add(primaryKey);
        }
        return deletedKeys;
    }

    public List<String> select(String tableName, String whereClause, String orderByColumn, boolean ascending, int limit) {
        List<String> result = new ArrayList<>();
        Table table = tables.get(tableName);
        if (table == null || (!orderByColumn.isEmpty() && !table.columns.contains(orderByColumn))) {
            return result;
        }
        List<List<String>> rows = findRows(table, whereClause);
        if (!orderByColumn.isEmpty()) {
            int index = table.columns.indexOf(orderByColumn);
            // Rows with equal values keep their primary key order
            rows.sort((a, b) -> ascending
                    ? a.get(index).compareTo(b.get(index)) : b.get(index).compareTo(a.get(index)));
        }
        if (limit > 0 && limit < rows.size()) {
            rows = rows.subList(0, limit);
        }
        for (List<String> row : rows) {
            List<String> cells = new ArrayList<>();
            for (int i = 0; i < row.size(); i++) {
                cells.add(table.columns.get(i) + "=" + row.get(i));
            }
            result.add(String.join(",", cells));
        }
        return result;
    }

    // Stores a new version of a row. An empty list is a tombstone.
    void write(Table table, String primaryKey, List<String> version) {
        table.memtable.put(primaryKey, version);
        // The limit is for all tables together
        int entries = 0;
        for (Table each : tables.values()) {
            entries += each.memtable.size();
        }
        if (entries > memtableMaxEntries) {
            for (Table each : tables.values()) {
                each.flush();
            }
        }
    }

    // Visible rows that match the WHERE clause, sorted by primary key. No rows if the clause is invalid.
    List<List<String>> findRows(Table table, String whereClause) {
        List<List<String>> found = new ArrayList<>();
        // An empty clause becomes "primary key != empty", which is true for every row
        String column = table.primaryKeyColumn;
        String operator = "!=";
        String value = "";
        if (!whereClause.isEmpty()) {
            Matcher parts = Pattern.compile("([a-z0-9-]+)(=|!=|<|<=|>|>=)([^=<> ]+)").matcher(whereClause);
            if (!parts.matches() || !table.columns.contains(parts.group(1))) {
                return found;
            }
            column = parts.group(1);
            operator = parts.group(2);
            value = parts.group(3);
        }
        int index = table.columns.indexOf(column);
        Map<String, List<String>> newest = table.mergeAll();
        List<String> primaryKeys = new ArrayList<>(newest.keySet());
        Collections.sort(primaryKeys);
        for (String primaryKey : primaryKeys) {
            List<String> row = newest.get(primaryKey);
            if (!row.isEmpty() && matches(row.get(index), operator, value)) {
                found.add(row);
            }
        }
        return found;
    }

    boolean matches(String actual, String operator, String value) {
        int order = actual.compareTo(value);
        switch (operator) {
            case "=":
                return order == 0;
            case "!=":
                return order != 0;
            case "<":
                return order < 0;
            case "<=":
                return order <= 0;
            case ">":
                return order > 0;
            default:
                return order >= 0; // the only one left is >=
        }
    }
}

class Table {
    String primaryKeyColumn;
    List<String> columns;
    // Primary key -> newest version: values in column order, or an empty list for a deleted row
    Map<String, List<String>> memtable = new HashMap<>();
    // Older memtables, oldest first. They never change again.
    List<Map<String, List<String>>> ssTables = new ArrayList<>();

    Table(String primaryKeyColumn, List<String> columns) {
        this.primaryKeyColumn = primaryKeyColumn;
        this.columns = columns;
    }

    void flush() {
        if (!memtable.isEmpty()) {
            ssTables.add(memtable);
            memtable = new HashMap<>();
        }
    }

    // Newest version in the SSTables. An empty list means that there is no visible row.
    List<String> findInSSTables(String primaryKey) {
        for (int i = ssTables.size() - 1; i >= 0; i--) {
            if (ssTables.get(i).containsKey(primaryKey)) {
                return ssTables.get(i).get(primaryKey);
            }
        }
        return new ArrayList<>();
    }

    // The memtable is always newer than every SSTable
    List<String> findNewest(String primaryKey) {
        return memtable.containsKey(primaryKey) ? memtable.get(primaryKey) : findInSSTables(primaryKey);
    }

    // Newest version of every row. Older maps go in first, so newer versions replace them.
    Map<String, List<String>> mergeAll() {
        Map<String, List<String>> merged = new HashMap<>();
        for (Map<String, List<String>> ssTable : ssTables) {
            merged.putAll(ssTable);
        }
        merged.putAll(memtable);
        return merged;
    }
}
```

### Complexity

For one table, let `s` be the number of SSTables, `v` the number of stored versions, `r` the number of different rows and `c` the number of columns.

- **`put`:** `O(s + c^2)`. The old version may be in the oldest SSTable, and every assignment searches the list of columns, which has at most 50 names.
- **`readFromBothTables`:** `O(s + c)`.
- **`select` and `deleteWhere`:** `O(v + r log r)` to copy the versions and sort the rows, plus `O(c)` for every returned row.
- **Space:** `O(v * c)`. Old versions are never removed. Real databases clean them up by merging SSTables from time to time, but this problem does not ask for it.
