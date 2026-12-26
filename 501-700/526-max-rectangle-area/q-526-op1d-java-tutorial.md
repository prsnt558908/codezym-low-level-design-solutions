# Max Rectangle Area Using Given Points in Java

#### Problem Statement
[https://codezym.com/question/526-max-rectangle-area](https://codezym.com/question/526-max-rectangle-area)

The two diagonals of a rectangle have the same middle point and the same length. The opposite is also true: any two segments with the same middle point and the same length are the diagonals of a rectangle. It does not matter how the rectangle is tilted.


So treat every pair of points as a possible diagonal, and group the pairs by middle point and length. Every two pairs in the same group form a rectangle, and we keep the biggest area.

---

## Approach 1: Pick a Corner and Its Two Neighbors

Choose a corner `i` and two other points `j` and `k`. If the sides `i-j` and `i-k` form a right angle, the fourth corner is fixed. We only need to check that this point exists.


Here `x` and `y` are `long` arrays with the coordinates, and `points` is the input list.

```java
Set<String> known = new HashSet<>(points);
long best = 0;
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        for (int k = j + 1; k < n; k++) {
            if (j == i || k == i) {
                continue;
            }
            long ax = x[j] - x[i];
            long ay = y[j] - y[i];
            long bx = x[k] - x[i];
            long by = y[k] - y[i];
            // The dot product is 0 exactly when the angle is a right angle
            if (ax * bx + ay * by == 0
                    && known.contains((x[j] + bx) + "," + (y[j] + by))) {
                best = Math.max(best, Math.abs(ax * by - ay * bx));
            }
        }
    }
}
return best;
```

### What Is the Problem?

There are about 62 million ways to choose the corner and its two neighbors from `500` points. The work is `O(n^3)`, so twice as many points take eight times as long. And almost all of these triples have no right angle at all.

---

## Approach 2: Group the Pairs by Diagonal

### Why the Two Checks Are Enough

- **Same middle point:** the two segments cut each other in half, so their four ends form a parallelogram.
- **Same length:** a parallelogram with equally long diagonals is a rectangle.

### Keep Everything in Whole Numbers

The middle point of `(x1, y1)` and `(x2, y2)` is `((x1 + x2) / 2, (y1 + y2) / 2)`. Dividing by `2` can give fractions, so use the sums `x1 + x2` and `y1 + y2` instead. They are equal exactly when the middle points are equal.


In the same way, use the squared length instead of the length. The group key is a string made of these three numbers.


All values must be `long`. A squared length can be `80,000^2 + 80,000^2`, about `1.3 * 10^10`, which does not fit in an `int`.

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

### Java Code

```java
import java.util.*;

public class MaxRectangleAreaUsingGivenPoints {

    public MaxRectangleAreaUsingGivenPoints() {
    }

    public long maximumRectangleArea(List<String> points) {
        int n = points.size();
        long[] x = new long[n];
        long[] y = new long[n];
        for (int i = 0; i < n; i++) {
            String[] parts = points.get(i).split(",");
            x[i] = Long.parseLong(parts[0]);
            y[i] = Long.parseLong(parts[1]);
        }
        long best = 0;
        // Middle point and squared length -> all pairs of points that match
        Map<String, List<int[]>> groups = new HashMap<>();
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                long dx = x[i] - x[j];
                long dy = y[i] - y[j];
                long squaredLength = dx * dx + dy * dy;
                // The sums stand for the middle point, without dividing by 2
                String key = (x[i] + x[j]) + "," + (y[i] + y[j]) + "," + squaredLength;
                List<int[]> group = groups.computeIfAbsent(key, k -> new ArrayList<>());
                for (int[] other : group) {
                    // i is a corner, and both ends of the other diagonal are next to it
                    long ax = x[other[0]] - x[i];
                    long ay = y[other[0]] - y[i];
                    long bx = x[other[1]] - x[i];
                    long by = y[other[1]] - y[i];
                    best = Math.max(best, Math.abs(ax * by - ay * bx));
                }
                group.add(new int[] {i, j});
            }
        }
        return best;
    }
}
```

### Complexity

Let `n` be the number of points and `r` the number of rectangles.

- **Time:** `O(n^2 + r)`. There are about `n^2 / 2` pairs, and every two pairs in the same group are one rectangle. Most groups hold a single pair.
- **Space:** `O(n^2)` for the groups.
