# Reconstruct Corrupted Master Page in Java

#### Problem Statement
[https://codezym.com/question/344-reconstruct-corrupted-master-page](https://codezym.com/question/344-reconstruct-corrupted-master-page)

A file chain starts at a used page that **no other used page points to**. So make one pass over the pages. Mark every used page, and mark the page that each used page points to as referenced. Then return every page that is used but not referenced, in increasing order.

It runs in `O(n)` time, where `n` is the number of pages.

---

## Seeing the Pages as Linked Lists

Every used page points to the next page of its file, or to `EOF`. So each file is a **linked list** of pages, and the pages together form several separate lists. The master page used to hold the head of every list.

The head of a list is the one node that nothing points to. Every other node in the list has exactly one predecessor. The problem promises that every used page is pointed to by at most one used page and that there are no cycles, so these really are clean lists.

Empty pages are garbage. Their `EOF` is meaningless and they are never part of a file, so we skip them completely.

---

## Approach 1: Search for a Predecessor

For every used page, scan all the other used pages to see if any of them points to it. If none does, it is a head.

```java
List<Integer> starts = new ArrayList<>();
for (int page = 1; page < n; page++) {
    if (!pages.get(page).startsWith("USED")) {
        continue;
    }
    boolean hasPredecessor = false;
    for (int other = 1; other < n; other++) {
        if (pages.get(other).equals("USED," + page)) {
            hasPredecessor = true;
            break;
        }
    }
    if (!hasPredecessor) {
        starts.add(page);
    }
}
return starts;
```

### What Is the Problem?

This is `O(n²)`. With 100,000 pages that is about 10 billion string checks.

---

## Approach 2: One Pass With Two Flags

### Key Observation

We do not need to know **who** points to a page. We only need to know **whether** anyone does. A boolean array answers that in one pass.

### Steps

1. Make two boolean arrays, `used` and `referenced`, of size `n`.
2. For every page from `1` to `n - 1`:
   - If it starts with `EMPTY`, skip it.
   - Otherwise set `used[page] = true`. Read the part after the comma. If it is a number, set `referenced[number] = true`.
3. Walk the pages from `1` to `n - 1` and collect every page with `used` true and `referenced` false.

Walking the pages in index order gives the answer already sorted, so no sort is needed.

Page `0` is the corrupted master page. We never read it, and no page can point to it because every `nextPage` is at least `1`.

### Dry Run

`pages = ["CORRUPTED", "USED,4", "USED,5", "EMPTY,EOF", "USED,6", "USED,EOF", "USED,EOF"]`

| Page | Metadata | used | Marks as referenced |
|:---|:---|:---|:---|
| 1 | USED,4 | yes | 4 |
| 2 | USED,5 | yes | 5 |
| 3 | EMPTY,EOF | no | none |
| 4 | USED,6 | yes | 6 |
| 5 | USED,EOF | yes | none |
| 6 | USED,EOF | yes | none |

Used pages are `1, 2, 4, 5, 6`. Referenced pages are `4, 5, 6`. The heads are `[1, 2]`.

### Java Code

```java
import java.util.*;

public class MasterPageReconstructor {

    public MasterPageReconstructor() {
    }

    public List<Integer> reconstructMasterPage(List<String> pages) {
        int n = pages.size();
        boolean[] used = new boolean[n];
        boolean[] referenced = new boolean[n];

        for (int page = 1; page < n; page++) {
            String meta = pages.get(page);
            if (!meta.startsWith("USED")) {
                continue; // an empty page holds garbage, so ignore its pointer
            }
            used[page] = true;
            String next = meta.substring(meta.indexOf(',') + 1);
            if (!next.equals("EOF")) {
                referenced[Integer.parseInt(next)] = true;
            }
        }

        // a chain starts at every used page that no used page points to
        List<Integer> starts = new ArrayList<>();
        for (int page = 1; page < n; page++) {
            if (used[page] && !referenced[page]) {
                starts.add(page);
            }
        }
        return starts;
    }
}
```

### Complexity

- **Time:** `O(n)` pages, and each metadata string is short.
- **Space:** `O(n)` for the two boolean arrays.
