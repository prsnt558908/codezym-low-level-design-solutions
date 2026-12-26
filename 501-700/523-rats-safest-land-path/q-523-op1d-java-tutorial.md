# Rat's Safest Land Path in Java

#### Problem Statement
[https://codezym.com/question/523-rats-safest-land-path](https://codezym.com/question/523-rats-safest-land-path)

First give every cell a number: its distance to the nearest cat. The question then becomes: which land path keeps its smallest number as large as possible?


To find it, always continue from the reachable cell with the safest path so far. A priority queue gives us that cell. When the target comes out of the queue, its safety is the best possible.

---

## Step 1: Distance to the Nearest Cat

With one cat, the distance is just the formula `|r - cx| + |c - cy|`.


With many cats, using the formula for every cell and every cat is too slow. There can be `250,000` cells and `250,000` cats, which makes `6 * 10^10` distances.


Instead, run one breadth first search that starts from all cats at the same time. Put every cat in the queue with distance `0`, then spread to neighboring cells one step at a time. The first wave that reaches a cell comes from its nearest cat.


This search also walks over water, because the problem measures distances across water too. Without any walls, the number of steps between two cells is exactly their Manhattan distance.


One cat is simply a list with a single cat, so both methods can share the same code.

---

## Step 2, Approach 1: Try Every Safety Value

Pick a safety value `s` and only allow land cells whose distance is at least `s`. If the target can still be reached, a path with safety `s` exists. Try the values from the largest to the smallest.


Here `canReach` is a normal breadth first search over the allowed cells.

```java
for (int safety = 2 * n; safety >= 0; safety--) {
    if (canReach(safety)) {
        return safety;
    }
}
return -1;
```

### What Is the Problem?

There can be about `1,000` values, and each search may visit `250,000` cells. Each search also starts from zero, although it visits almost the same cells as the one before.

---

## Step 2, Approach 2: Safest Cell First

### The Safety of a Path Never Goes Up

The safety of a path is the smallest distance on it. When we add one more cell, the new safety is `min(safety so far, distance of the new cell)`. It stays the same or gets smaller.

### Always Continue From the Safest Cell

Keep the reached cells in a priority queue, ordered by the safety of the path that leads to them, largest first. Take out the safest cell, and add its land neighbors that were not reached before.


Say the target comes out with safety `s`. Every cell still waiting in the queue has a safety of at most `s`, and continuing from there can only make it smaller. So no other path can beat `s`.


For the same reason each cell needs to be added only once. The first cell that reaches it is the safest of all cells that could.

### Dry Run

Example 1: `grid = ["0,1,0", "1,1,1", "1,1,1"]`, from `(1, 0)` to `(1, 2)`, with a cat at `(0, 1)`.


Distances to the cat:

| | Column 0 | Column 1 | Column 2 |
|:---|:---|:---|:---|
| **Row 0** | 1 (water) | 0 | 1 (water) |
| **Row 1** | 2 | 1 | 2 |
| **Row 2** | 3 | 2 | 3 |

| Taken out | Safety | Added to the queue |
|:---|:---|:---|
| (1,0) | 2 | (2,0) with 2, (1,1) with 1 |
| (2,0) | 2 | (2,1) with 2 |
| (2,1) | 2 | (2,2) with 2 |
| (2,2) | 2 | (1,2) with 2 |
| (1,2) | 2 | target reached |

The answer is `2`. The dangerous cell `(1,1)` is still waiting in the queue with safety `1`.

### Java Code

```java
import java.util.*;

public class RatsSafestLandPath {
    int[][] moves = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

    public RatsSafestLandPath() {
    }

    public int maxSafety(List<String> grid, int sx, int sy, int tx, int ty, int cx, int cy) {
        // One cat is just a list with a single cat
        return maxSafetyWithCats(grid, sx, sy, tx, ty, Arrays.asList(cx + "," + cy));
    }

    public int maxSafetyWithCats(List<String> grid, int sx, int sy, int tx, int ty, List<String> cats) {
        if (!isLand(grid, sx, sy) || !isLand(grid, tx, ty)) {
            return -1;
        }
        int n = grid.size();
        int[][] distance = distanceToNearestCat(n, cats);
        boolean[][] reached = new boolean[n][n];
        // Each entry is {safety of the path so far, row, column}, safest entry first
        PriorityQueue<int[]> queue = new PriorityQueue<>((a, b) -> Integer.compare(b[0], a[0]));
        queue.add(new int[] {distance[sx][sy], sx, sy});
        reached[sx][sy] = true;
        while (!queue.isEmpty()) {
            int[] cell = queue.poll();
            if (cell[1] == tx && cell[2] == ty) {
                return cell[0];
            }
            for (int[] move : moves) {
                int row = cell[1] + move[0];
                int col = cell[2] + move[1];
                if (isInside(n, row, col) && !reached[row][col] && isLand(grid, row, col)) {
                    reached[row][col] = true;
                    int safety = Math.min(cell[0], distance[row][col]);
                    queue.add(new int[] {safety, row, col});
                }
            }
        }
        return -1;
    }

    // Breadth first search that starts from all cats at once and also crosses water
    int[][] distanceToNearestCat(int n, List<String> cats) {
        int[][] distance = new int[n][n];
        for (int[] row : distance) {
            Arrays.fill(row, -1); // -1 means not reached yet
        }
        Queue<int[]> queue = new ArrayDeque<>();
        for (String cat : cats) {
            String[] parts = cat.split(",");
            int row = Integer.parseInt(parts[0]);
            int col = Integer.parseInt(parts[1]);
            distance[row][col] = 0;
            queue.add(new int[] {row, col});
        }
        while (!queue.isEmpty()) {
            int[] cell = queue.poll();
            for (int[] move : moves) {
                int row = cell[0] + move[0];
                int col = cell[1] + move[1];
                if (isInside(n, row, col) && distance[row][col] == -1) {
                    distance[row][col] = distance[cell[0]][cell[1]] + 1;
                    queue.add(new int[] {row, col});
                }
            }
        }
        return distance;
    }

    boolean isInside(int n, int row, int col) {
        return row >= 0 && row < n && col >= 0 && col < n;
    }

    // Every cell is one character followed by a comma, so column col is at index 2 * col
    boolean isLand(List<String> grid, int row, int col) {
        return grid.get(row).charAt(2 * col) == '1';
    }
}
```

### Complexity

- **Time:** `O(n^2 log n)`. The distances take `O(n^2)`. Each cell enters the priority queue at most once, and one queue operation takes `O(log n)`.
- **Space:** `O(n^2)` for the distances and the queues.
