# Minimum Area of an Axis-Aligned Rectangle in Java

#### Problem Statement
[https://codezym.com/question/353-min-area-axis-aligned-rectangle](https://codezym.com/question/353-min-area-axis-aligned-rectangle)

An axis-aligned rectangle is fixed by two opposite corners. If `(x1, y1)` and `(x2, y2)` differ in both coordinates, the other two corners must be `(x1, y2)` and `(x2, y1)`. Put every point in a hash set, try every pair as a diagonal, and check the other two corners in `O(1)`. With at most 500 points that is about 125,000 pairs, so the whole search is `O(n²)`.

---

## Approach 1: Try Every Group of Four Points

Pick four points and check whether they form an axis-aligned rectangle.

```java
for (int a = 0; a < n; a++)
    for (int b = a + 1; b < n; b++)
        for (int c = b + 1; c < n; c++)
            for (int d = c + 1; d < n; d++)
                if (isAxisRectangle(a, b, c, d)) {
                    best = Math.min(best, area(a, b, c, d));
                }
```

### What Is the Problem?

There are about `n⁴ / 24` groups of four. For `n = 500` that is roughly 2.6 billion checks. Most of the work is wasted, because two points already decide where the other two must be.

---

## Approach 2: Pairs as Diagonals

### Key Observation

Choose two points `(x1, y1)` and `(x2, y2)` with `x1 != x2` and `y1 != y2`. They can only be opposite corners of the rectangle whose other corners are `(x1, y2)` and `(x2, y1)`. So instead of searching for those corners, we just look them up.

### Steps

1. Parse every `"x,y"` and store it in a hash set. Java has no built-in pair type, so each point becomes one `long` key, `x · 100,000 + y`. Coordinates are at most 40,000, so different points never share a key.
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

### Java Code

```java
import java.util.*;

public class MinimumRectangleArea {

    public MinimumRectangleArea() {
    }

    public int minimumRectangleArea(List<String> points) {
        int n = points.size();
        int[] xs = new int[n], ys = new int[n];
        Set<Long> present = new HashSet<>();
        for (int i = 0; i < n; i++) {
            String[] parts = points.get(i).split(",");
            xs[i] = Integer.parseInt(parts[0].trim());
            ys[i] = Integer.parseInt(parts[1].trim());
            present.add(key(xs[i], ys[i]));
        }
        long best = Long.MAX_VALUE;
        // Treat every pair as opposite corners of a rectangle
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (xs[i] == xs[j] || ys[i] == ys[j]) {
                    continue;
                }
                if (present.contains(key(xs[i], ys[j])) && present.contains(key(xs[j], ys[i]))) {
                    long area = (long) Math.abs(xs[i] - xs[j]) * Math.abs(ys[i] - ys[j]);
                    best = Math.min(best, area);
                }
            }
        }
        return best == Long.MAX_VALUE ? 0 : (int) best;
    }

    long key(int x, int y) {
        return (long) x * 100_000 + y;
    }
}
```

### Complexity

- **Time:** `O(n²)` pairs, each with two `O(1)` lookups.
- **Space:** `O(n)` for the set.
