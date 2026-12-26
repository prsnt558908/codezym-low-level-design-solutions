# Find Points Within a Given Radius in Python

#### Problem Statement
[https://codezym.com/question/517-points-within-radius](https://codezym.com/question/517-points-within-radius)

The radius never changes, so we can prepare for it. Cut the plane into square cells whose side is equal to the radius, and store every point in the list of its cell.


A point inside the circle is at most one radius away from the center in `x` and in `y`. So it can only be in the center's own cell or in one of the 8 cells around it. A query looks at these nine cells and never touches the rest of the points.

---

## Approach 1: Check Every Point for Every Query

```python
result = []
for point in points:
    px, py = map(int, point.split(","))
    if (px - x) ** 2 + (py - y) ** 2 <= radius ** 2:
        result.append(point)
return result
```

We compare squared distances, so there is no square root and no rounding.

### What Is the Problem?

With `2,000,000` points and `100,000` queries this is `2 * 10^11` checks. Almost all of them are for points that are nowhere near the circle.

---

## Approach 2: Put the Points Into a Grid

### One List per Cell

Let `side` be the side of a cell, which is equal to the radius. The point `(px, py)` belongs to the cell in column `px // side` and row `py // side`.


A dictionary from cell to the indexes of its points is all we need. Most cells of the plane are empty, and a dictionary stores only the cells that have points.

### Only Nine Cells Matter

If a point is inside the circle, its `x` differs from the center's `x` by at most `radius`. That is one cell side, so its column is the center's column or one of the two next to it. The same is true for rows.


So a query looks at `3 x 3` cells, checks the exact distance for the points stored there, and ignores everything else.

### Small Details

- **Negative coordinates:** `//` always rounds down in Python, so `-1 // 5` is `-1`. This keeps all cells the same size on both sides of zero.
- **Radius 0:** a cell cannot have side `0`, so use side `1`.
- **Input order:** points from different cells arrive mixed up. Collect their indexes and sort them before building the answer. Storing indexes also keeps duplicate points apart.

### How Much Work Is Left?

The nine cells cover an area of `9 * r^2`, and the circle covers about `3.14 * r^2`. So when points are spread out evenly, we check about three points for each point we return.


The grid is less helpful when a big crowd of points sits in these nine cells but just outside the circle, because all of them are still checked. A k-d tree copes better with such uneven data, but it takes a lot more code.

### Dry Run

Example 1: `points = ["7,6", "5,5", "2,1", "-1,1"]`, `radius = 5`.

| Index | Point | Column | Row |
|:---|:---|:---|:---|
| 0 | 7,6 | 1 | 1 |
| 1 | 5,5 | 1 | 1 |
| 2 | 2,1 | 0 | 0 |
| 3 | -1,1 | -1 | 0 |

`f(2, 1)` has its center in column `0`, row `0`. All four points are in the nine cells around it. Their squared distances are `50, 25, 0, 9`, and `radius^2` is `25`, so the answer is `["5,5", "2,1", "-1,1"]`.


`f(10, 5)` has its center in column `2`, row `1`. It looks at columns `1` to `3` and rows `0` to `2`, where only `7,6` and `5,5` are stored. Their squared distances are `10` and `25`, so both are returned. The other two points are never looked at.

### Python Code

```python
from collections import defaultdict
from typing import List


class CircleQueries:

    def __init__(self, points: List[str], radius: int):
        self.points = points
        self.radius = radius
        # A cell must have a positive size, even when the radius is 0
        self.side = max(1, radius)
        self.coordinates = []
        # (column, row) of a cell -> indexes of the points inside that cell
        self.cells = defaultdict(list)
        for i, point in enumerate(points):
            px, py = map(int, point.split(","))
            self.coordinates.append((px, py))
            self.cells[(px // self.side, py // self.side)].append(i)

    def f(self, x: int, y: int) -> List[str]:
        centerColumn = x // self.side
        centerRow = y // self.side
        limit = self.radius * self.radius
        found = []
        # Every point of the circle is in one of these nine cells
        for column in range(centerColumn - 1, centerColumn + 2):
            for row in range(centerRow - 1, centerRow + 2):
                # get() does not create new empty cells
                for i in self.cells.get((column, row), []):
                    px, py = self.coordinates[i]
                    if (px - x) ** 2 + (py - y) ** 2 <= limit:
                        found.append(i)
        # Back to input order
        found.sort()
        return [self.points[i] for i in found]
```

### Complexity

Let `n` be the number of points, `c` the number of points in the nine cells of a query, and `k` the number of points it returns.

- **Constructor:** `O(n)`. Each point is parsed once and added to one list.
- **`f`:** `O(c + k log k)`. It checks the points in nine cells and sorts the ones it found.
- **Space:** `O(n)` for the coordinates and the grid.
