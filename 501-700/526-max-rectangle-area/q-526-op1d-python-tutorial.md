# Max Rectangle Area Using Given Points in Python

#### Problem Statement
[https://codezym.com/question/526-max-rectangle-area](https://codezym.com/question/526-max-rectangle-area)

The two diagonals of a rectangle have the same middle point and the same length. The opposite is also true: any two segments with the same middle point and the same length are the diagonals of a rectangle. It does not matter how the rectangle is tilted.


So treat every pair of points as a possible diagonal, and group the pairs by middle point and length. Every two pairs in the same group form a rectangle, and we keep the biggest area.

---

## Approach 1: Pick a Corner and Its Two Neighbors

Choose a corner and two other points. If the two sides from the corner to these points form a right angle, the fourth corner is fixed. We only need to check that this point exists.


Here `corners` is the list of points as `(x, y)` pairs.

```python
known = set(corners)
best = 0
for x, y in corners:
    for j in range(n):
        for k in range(j + 1, n):
            ax, ay = corners[j][0] - x, corners[j][1] - y
            bx, by = corners[k][0] - x, corners[k][1] - y
            # The dot product is 0 exactly when the angle is a right angle
            if ax * bx + ay * by == 0 and (x + ax + bx, y + ay + by) in known:
                best = max(best, abs(ax * by - ay * bx))
return best
```

If one of the two points is the corner itself, the area is `0`, so it cannot change the result.

### What Is the Problem?

There are about 62 million ways to choose the corner and its two neighbors from `500` points. The work is `O(n^3)`, so twice as many points take eight times as long. And almost all of these triples have no right angle at all.

---

## Approach 2: Group the Pairs by Diagonal

### Why the Two Checks Are Enough

- **Same middle point:** the two segments cut each other in half, so their four ends form a parallelogram.
- **Same length:** a parallelogram with equally long diagonals is a rectangle.

### Keep Everything in Whole Numbers

The middle point of `(x1, y1)` and `(x2, y2)` is `((x1 + x2) / 2, (y1 + y2) / 2)`. Dividing by `2` can give fractions, so use the sums `x1 + x2` and `y1 + y2` instead. They are equal exactly when the middle points are equal.


In the same way, use the squared length instead of the length. The group key is a tuple of these three numbers.

### The Area

Take one end `A` of the first diagonal. The two ends `B` and `D` of the other diagonal are its neighboring corners, so the sides are `A-B` and `A-D`.


For the side vectors `(ax, ay)` and `(bx, by)`, the area is `|ax * by - ay * bx|`. This needs no square root, so the result is exact.

### One Pass Is Enough

Go through all pairs once. Compare each new pair with the pairs already in its group, then add it to the group.

### Dry Run

Example 1: `A = 0,0`, `B = 3,4`, `C = -5,10`, `D = -8,6`, `E = 0,6`, `F = -8,0`.


There are 15 pairs. Only these groups contain more than one pair:

| Sum of x | Sum of y | Squared length | Pairs | Area |
|:---|:---|:---|:---|:---|
| -5 | 10 | 125 | A-C, B-D | 50 |
| -8 | 6 | 100 | A-D, E-F | 48 |

For the first group, the sides from `A` are `(3, 4)` to `B` and `(-8, 6)` to `D`. The area is `|3 * 6 - 4 * (-8)| = 50`.


The answer is `50`.

### Python Code

```python
from collections import defaultdict


class MaxRectangleAreaUsingGivenPoints:

    def __init__(self):
        pass

    def maximumRectangleArea(self, points: list[str]) -> int:
        corners = [tuple(map(int, point.split(","))) for point in points]
        best = 0
        # Middle point and squared length -> all pairs of points that match
        groups = defaultdict(list)
        for i, (x1, y1) in enumerate(corners):
            for j in range(i + 1, len(corners)):
                x2, y2 = corners[j]
                squaredLength = (x1 - x2) ** 2 + (y1 - y2) ** 2
                # The sums stand for the middle point, without dividing by 2
                group = groups[(x1 + x2, y1 + y2, squaredLength)]
                for (x3, y3), (x4, y4) in group:
                    # (x1, y1) is a corner, and both ends of the other diagonal are next to it
                    area = abs((x3 - x1) * (y4 - y1) - (y3 - y1) * (x4 - x1))
                    best = max(best, area)
                group.append((corners[i], corners[j]))
        return best
```

### Complexity

Let `n` be the number of points and `r` the number of rectangles.

- **Time:** `O(n^2 + r)`. There are about `n^2 / 2` pairs, and every two pairs in the same group are one rectangle. Most groups hold a single pair.
- **Space:** `O(n^2)` for the groups.
