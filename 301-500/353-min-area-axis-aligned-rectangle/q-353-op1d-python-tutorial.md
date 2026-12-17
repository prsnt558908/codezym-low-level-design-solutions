# Minimum Area of an Axis-Aligned Rectangle in Python

#### Problem Statement
[https://codezym.com/question/353-min-area-axis-aligned-rectangle](https://codezym.com/question/353-min-area-axis-aligned-rectangle)

An axis-aligned rectangle is fixed by two opposite corners. If `(x1, y1)` and `(x2, y2)` differ in both coordinates, the other two corners must be `(x1, y2)` and `(x2, y1)`. Put every point in a hash set, try every pair as a diagonal, and check the other two corners in `O(1)`. With at most 500 points that is about 125,000 pairs, so the whole search is `O(n²)`.

---

## Approach 1: Try Every Group of Four Points

Pick four points and check whether they form an axis-aligned rectangle.

```python
for a, b, c, d in itertools.combinations(coords, 4):
    if self.isAxisRectangle(a, b, c, d):
        best = min(best, self.area(a, b, c, d))
```

### What Is the Problem?

There are about `n⁴ / 24` groups of four. For `n = 500` that is roughly 2.6 billion checks. Most of the work is wasted, because two points already decide where the other two must be.

---

## Approach 2: Pairs as Diagonals

### Key Observation

Choose two points `(x1, y1)` and `(x2, y2)` with `x1 != x2` and `y1 != y2`. They can only be opposite corners of the rectangle whose other corners are `(x1, y2)` and `(x2, y1)`. So instead of searching for those corners, we just look them up.

### Steps

1. Parse every `"x,y"` and store it in a hash set. In Python a tuple `(x, y)` works directly as a set element.
2. For every pair `i < j`, skip it if the points share an x or a y, since then they cannot be opposite corners.
3. If both missing corners are in the set, the area is `|x1 - x2| · |y1 - y2|`. Keep the smallest.
4. If no rectangle was found, return `0`.

Each rectangle is seen twice, once through each diagonal, which does not change the minimum.

### Dry Run

Example 2: `(1,2)`, `(1,6)`, `(3,2)`, `(3,6)`, `(4,2)`, `(4,6)`.

| Diagonal | Other corners present | Area |
|:---|:---|:---|
| (1,2) and (3,6) | (1,6), (3,2) | 2 · 4 = 8 |
| (1,2) and (4,6) | (1,6), (4,2) | 3 · 4 = 12 |
| (3,2) and (4,6) | (3,6), (4,2) | 1 · 4 = 4 |

The smallest area is `4`.

### Python Code

```python
from typing import List


class MinimumRectangleArea:

    def __init__(self):
        pass

    def minimumRectangleArea(self, points: List[str]) -> int:
        coords = [tuple(map(int, point.split(","))) for point in points]
        present = set(coords)
        best = 0
        # Treat every pair as opposite corners of a rectangle
        for i in range(len(coords)):
            x1, y1 = coords[i]
            for j in range(i + 1, len(coords)):
                x2, y2 = coords[j]
                if x1 == x2 or y1 == y2:
                    continue
                if (x1, y2) in present and (x2, y1) in present:
                    area = abs(x1 - x2) * abs(y1 - y2)
                    if best == 0 or area < best:
                        best = area
        return best
```

### Complexity

- **Time:** `O(n²)` pairs, each with two `O(1)` lookups.
- **Space:** `O(n)` for the set.
