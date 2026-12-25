# Count Ways to Reach the Grid Destination in Java

#### Problem Statement
[https://codezym.com/question/524-count-grid-paths](https://codezym.com/question/524-count-grid-paths)

Every move goes exactly one column to the right. So we can fill the grid column by column: the number of ways to reach a cell is the sum of the ways to reach the cells it can be entered from. That solves Part A.


For Part B, cut every path at the cell `(a, b)`. The answer is the number of ways to get there, multiplied by the number of ways to finish from there. Both numbers come from the same method.

---

## Approach 1: Try Every Move

From each cell try all three moves, and count the paths that end at the destination.

```java
long count(int x, int y, int w, int h) {
    if (y < 0 || y >= h) {
        return 0; // left the grid
    }
    if (x == w - 1) {
        return y == 0 ? 1 : 0;
    }
    return count(x + 1, y, w, h) + count(x + 1, y + 1, w, h) + count(x + 1, y - 1, w, h);
}
```

The answer to Part A is `count(0, 0, w, h)`.

### What Is the Problem?

For `w = 40` there are `39` moves with up to three choices each. That is up to `3^39`, about `4 * 10^18` paths, far too many to walk one by one.


But there are only `40 * 40` different cells. The method solves the same cell again and again.

---

## Approach 2: Column by Column

### Part A

Let `ways[y]` be the number of ways to stand in row `y` of the current column. In column `0` only row `0` is possible, so `ways[0] = 1` and everything else is `0`.


A cell in the next column can be entered from the same row, from one row above, or from one row below:

`next[y] = ways[y - 1] + ways[y] + ways[y + 1]`


Rows outside the grid are left out. After `w - 1` moves we are in the last column, and `ways[0]` is the answer.


Only the previous column is needed, so two arrays are enough. The numbers must be `long`, because the answer for a `40 x 40` grid is about `2.3 * 10^16`.

### Part B: Cut the Path at (a, b)

A path visits exactly one cell in each column. A path through `(a, b)` is a way from the start to `(a, b)`, followed by a way from `(a, b)` to the destination. Any first part can be combined with any second part, so we multiply.


The first part is the count from Part A: `a` moves, ending in row `b`.


The second part has `w - 1 - a` moves and ends in row `0`. Read it backwards: it starts in row `0` and ends in row `b`, and every step still changes the row by at most one. So it is again the same count, now with `w - 1 - a` moves.


That is why one helper is enough: `waysToRow(moves, row, h)` counts the ways to go from row `0` to `row` in exactly `moves` moves.

### Dry Run

`w = 5`, `h = 3`. Each column is built from the one before it.

| | Column 0 | Column 1 | Column 2 | Column 3 | Column 4 |
|:---|:---|:---|:---|:---|:---|
| **Row 0** | 1 | 1 | 2 | 4 | **9** |
| **Row 1** | 0 | 1 | 2 | 5 | 12 |
| **Row 2** | 0 | 0 | 1 | 3 | 8 |

- `countPaths(5, 3)` is `9`.
- `countPathsThrough(5, 3, 2, 1)`: there are `2` ways to reach row `1` in 2 moves. The second part also has `4 - 2 = 2` moves, so it has `2` ways too. The answer is `2 * 2 = 4`.
- `countPathsThrough(5, 3, 3, 2)`: there are `3` ways to reach row `2` in 3 moves, but only 1 move is left. Row `2` cannot be reached in 1 move, so the answer is `3 * 0 = 0`.

### Java Code

```java
public class GridPaths {

    public GridPaths() {
    }

    public long countPaths(int w, int h) {
        return waysToRow(w - 1, 0, h);
    }

    public long countPathsThrough(int w, int h, int a, int b) {
        // Ways from the start to (a, b), times ways from (a, b) to the destination.
        // The second part is counted backwards, from row 0 to row b.
        return waysToRow(a, b, h) * waysToRow(w - 1 - a, b, h);
    }

    // Number of ways to go from row 0 to the given row in exactly this many moves
    long waysToRow(int moves, int row, int h) {
        long[] ways = new long[h];
        ways[0] = 1;
        for (int move = 0; move < moves; move++) {
            long[] next = new long[h];
            for (int y = 0; y < h; y++) {
                next[y] = ways[y];
                if (y > 0) {
                    next[y] += ways[y - 1];
                }
                if (y < h - 1) {
                    next[y] += ways[y + 1];
                }
            }
            ways = next;
        }
        return ways[row];
    }
}
```

### Complexity

- **Time:** `O(w * h)` for both methods. Each column has `h` cells, and each cell adds up at most three numbers.
- **Space:** `O(h)` for two columns.
