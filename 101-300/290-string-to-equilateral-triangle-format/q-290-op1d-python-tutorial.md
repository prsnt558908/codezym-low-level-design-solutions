# Convert String to Equilateral Triangle Format in Python

#### Problem Statement
[https://codezym.com/question/290-string-to-equilateral-triangle-format](https://codezym.com/question/290-string-to-equilateral-triangle-format)

Every row is the same recipe: some leading dots, then a group of characters joined by single dots. The two methods only differ in which characters go into a row and how many leading dots it gets. Once each row is built from those two numbers, the whole problem is a short loop that runs in time proportional to the output size.

---

## Why the Dot Counts Center the Rows

The last row is the widest. A row with `c` characters joined by dots is `2c - 1` long. Each row above it has one fewer character, so it is 2 shorter, and one leading dot on the left keeps it centered. That is why the leading dots grow by exactly one per row as we go up, and there are never trailing dots.

---

## Prefix Triangle

Row `i` (zero-based) holds `input[0..i]` and starts with `n - i - 1` dots.

For `"CODE"`:

| Row | Leading dots | Characters | Result |
|:---|:---|:---|:---|
| 0 | 3 | C | `...C` |
| 1 | 2 | C, O | `..C.O` |
| 2 | 1 | C, O, D | `.C.O.D` |
| 3 | 0 | C, O, D, E | `C.O.D.E` |

A simple version rebuilds the joined prefix from scratch on every row.

```python
for i in range(n):
    row = "." * (n - i - 1)
    for j in range(i + 1):
        row += ("." if j > 0 else "") + input[j]   # rebuilds the prefix every row
    rows.append(row)
```

That is fine for `n <= 100`. In Python the cleanest form is `".".join(input[:i + 1])`, which joins the characters of the prefix with dots in one call.

---

## Sequential Triangle

First find `rows`, the number with `rows * (rows + 1) / 2 == input.length()`. A small loop is enough because the length is at most 100.

Then keep a `start` index. Row `r` (one-based) takes the next `r` characters from `start`, gets `rows - r` leading dots, and `start` moves forward by `r`.

For `"ABCDEFGHIJ"`, `rows = 4`:

| Row | Leading dots | Characters | Result |
|:---|:---|:---|:---|
| 1 | 3 | A | `...A` |
| 2 | 2 | B, C | `..B.C` |
| 3 | 1 | D, E, F | `.D.E.F` |
| 4 | 0 | G, H, I, J | `G.H.I.J` |

---

## Python Code

```python
from typing import List


class TriangleFormatter:

    def __init__(self):
        pass

    def createPrefixTriangle(self, input: str) -> List[str]:
        n = len(input)
        rows = []
        for i in range(n):
            rows.append("." * (n - i - 1) + ".".join(input[:i + 1]))
        return rows

    def createSequentialTriangle(self, input: str) -> List[str]:
        rowCount = 0
        while rowCount * (rowCount + 1) // 2 < len(input):
            rowCount += 1
        rows = []
        start = 0
        for row in range(1, rowCount + 1):
            rows.append("." * (rowCount - row) + ".".join(input[start:start + row]))
            start += row
        return rows
```

### Complexity

- **Time:** `O(n²)` for the prefix triangle, because its output has about `n² / 2` characters, and `O(n)` for the sequential triangle, since it uses each character once.
- **Space:** the same as the output size.
