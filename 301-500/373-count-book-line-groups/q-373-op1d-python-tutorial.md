# Count Book Line Groups by One Letter Swap in Python

#### Problem Statement
[https://codezym.com/question/373-count-book-line-groups](https://codezym.com/question/373-count-book-line-groups)

Treat every line as a node and connect two lines when they are equal or one swap apart. The answer is the number of connected groups. Since all lines are anagrams of each other, two lines are one swap apart exactly when they differ in two positions. Compare every pair of lines, stop a comparison as soon as a third difference shows up, and merge connected lines with a union find.

---

## Approach 1: Generate Every Swap

For each line, produce every string reachable by one swap and look it up in a set of the given lines.

```python
lines = set(pageLines)
for line in pageLines:
    c = list(line)
    for i in range(len(c)):
        for j in range(i + 1, len(c)):
            c[i], c[j] = c[j], c[i]
            if "".join(c) in lines:
                pass  # union line with the new string
            c[i], c[j] = c[j], c[i]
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

### Python Code

```python
from typing import List


class BookLineGroups:

    def __init__(self):
        pass

    def countLineGroups(self, pageLines: List[str]) -> int:
        n = len(pageLines)
        parent = list(range(n))
        groups = n
        for i in range(n):
            for j in range(i + 1, n):
                if self.oneSwapApart(pageLines[i], pageLines[j]):
                    a = self.find(parent, i)
                    b = self.find(parent, j)
                    if a != b:
                        parent[a] = b
                        groups -= 1
        return groups

    # Equal lines, or lines that differ in exactly two positions holding swapped letters
    def oneSwapApart(self, a, b):
        diff = []
        for i in range(len(a)):
            if a[i] != b[i]:
                diff.append(i)
                if len(diff) > 2:
                    return False
        if not diff:
            return True
        return len(diff) == 2 and a[diff[0]] == b[diff[1]] and a[diff[1]] == b[diff[0]]

    def find(self, parent, x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x
```

### Complexity

- **Time:** `O(n² · m)` comparisons, which is at most `2 · 10^7` here, plus near constant time per union.
- **Space:** `O(n)` for the union find array.
