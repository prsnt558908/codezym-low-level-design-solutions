# Count Book Line Groups by One Letter Swap in Java

#### Problem Statement
[https://codezym.com/question/373-count-book-line-groups](https://codezym.com/question/373-count-book-line-groups)

Treat every line as a node and connect two lines when they are equal or one swap apart. The answer is the number of connected groups. Since all lines are anagrams of each other, two lines are one swap apart exactly when they differ in two positions. Compare every pair of lines, stop a comparison as soon as a third difference shows up, and merge connected lines with a union find.

---

## Approach 1: Generate Every Swap

For each line, produce every string reachable by one swap and look it up in a set of the given lines.

```java
Set<String> lines = new HashSet<>(pageLines);
for (String line : pageLines) {
    char[] c = line.toCharArray();
    for (int i = 0; i < c.length; i++) {
        for (int j = i + 1; j < c.length; j++) {
            swap(c, i, j);
            if (lines.contains(new String(c))) {
                // union line with the new string
            }
            swap(c, i, j);
        }
    }
}
```

### What Is the Problem?

A line of length `m` has `m² / 2` swaps, and each new string costs `m` to build. With `m = 1,000` that is `500` million characters for a single line. It is only good when lines are short.

---

## Approach 2: Compare Pairs and Use Union Find

### When Are Two Lines Connected?

Walk both lines together and record the positions where they differ.

- No difference: the lines are identical, so they are connected.
- Exactly two differences at `i` and `j`: one swap fixes them when `a[i] == b[j]` and `a[j] == b[i]`. Since the lines use the same letters, this always holds, but checking it costs nothing.
- One difference, or three or more: no single swap can make them equal. We stop at the third difference, which keeps most comparisons short.

### Counting Groups

Start with every line as its own group. For each connected pair, find the leaders of both lines and, if they differ, join them and lower the count by one. Path halving keeps `find` close to constant time.

### Why Pairs Are Fast Enough

The constraint `n · m <= 20,000` bounds the work. Comparing all pairs costs `n² · m / 2 = n · (n · m) / 2 <= 2,000 · 20,000 / 2 = 2 · 10^7` character checks in the worst case.

### Dry Run

`pageLines = ["stop", "spot", "post", "pots", "tops"]`.

| Pair | Differences | Connected? |
|:---|:---|:---|
| stop, spot | positions 1, 2 | yes |
| stop, post | 3 or more | no |
| post, pots | positions 2, 3 | yes |
| post, tops | 3 or more | no |
| pots, tops | positions 0, 2 | yes |

The other pairs differ in three or more places. That leaves `{stop, spot}` and `{post, pots, tops}`, so the answer is `2`.

### Java Code

```java
import java.util.*;

public class BookLineGroups {

    public BookLineGroups() {
    }

    public int countLineGroups(List<String> pageLines) {
        int n = pageLines.size();
        int[] parent = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
        int groups = n;
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (oneSwapApart(pageLines.get(i), pageLines.get(j))) {
                    int a = find(parent, i);
                    int b = find(parent, j);
                    if (a != b) {
                        parent[a] = b;
                        groups--;
                    }
                }
            }
        }
        return groups;
    }

    // Equal lines, or lines that differ in exactly two positions holding swapped letters
    boolean oneSwapApart(String a, String b) {
        int first = -1;
        int second = -1;
        for (int i = 0; i < a.length(); i++) {
            if (a.charAt(i) != b.charAt(i)) {
                if (first == -1) {
                    first = i;
                } else if (second == -1) {
                    second = i;
                } else {
                    return false;
                }
            }
        }
        if (first == -1) {
            return true;
        }
        return second != -1 && a.charAt(first) == b.charAt(second) && a.charAt(second) == b.charAt(first);
    }

    int find(int[] parent, int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }
}
```

### Complexity

- **Time:** `O(n² · m)` comparisons, which is at most `2 · 10^7` here, plus near constant time per union.
- **Space:** `O(n)` for the union find array.
