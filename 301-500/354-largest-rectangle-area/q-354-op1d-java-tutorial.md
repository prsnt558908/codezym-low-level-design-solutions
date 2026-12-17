# Largest Rectangle Area Using Consecutive Histogram Bars in Java

#### Problem Statement
[https://codezym.com/question/354-largest-rectangle-area](https://codezym.com/question/354-largest-rectangle-area)

The best rectangle always uses the full height of some bar `i` and stretches left and right until the first shorter bar on each side. A stack of bar indices with rising heights finds both of those boundaries for every bar in one left to right pass. When a shorter bar arrives, it is the right boundary for every taller bar it pops, and the bar left under each popped bar is its left boundary. Each bar is pushed and popped once, so this runs in `O(n)`.

---

## Approach 1: Try Every Range of Bars

For every start `i`, extend to every end `j` while keeping the running minimum height, and compute `minHeight · (j - i + 1)`.

```java
for (int i = 0; i < n; i++) {
    int minHeight = Integer.MAX_VALUE;
    for (int j = i; j < n; j++) {
        minHeight = Math.min(minHeight, heights.get(j));
        best = Math.max(best, minHeight * (j - i + 1));
    }
}
```

### What Is the Problem?

There are about `n² / 2` ranges. For `n = 100,000` that is 5 billion steps, far too slow.

---

## Approach 2: Monotonic Stack

### Key Observation

In the best rectangle, some bar is the shortest one it covers, and the rectangle has that bar's full height. Pushing the rectangle wider stops only at a bar shorter than it. So for each bar `i`:

```
area(i) = heights[i] · (rightShorter - leftShorter - 1)
```

where `leftShorter` and `rightShorter` are the nearest indices with a smaller height (or `-1` and `n` when there is none). The answer is the biggest `area(i)`.

### Finding Both Boundaries at Once

Keep a stack of indices whose heights rise from bottom to top. When bar `i` arrives with height `current`:

- While the top bar is at least as tall as `current`, pop it. Bar `i` is its right boundary.
- After the pop, the new top is the nearest shorter bar on its left, because anything taller in between was popped earlier. If the stack is empty, the left boundary is `-1`.
- Compute the area for the popped bar and keep the best.
- Push `i`.

A fake bar of height `0` at index `n` pops everything left at the end.

### Equal Heights

We also pop on equal heights. The popped bar then gets a slightly short width, but the last bar of the equal run stays and covers the full stretch later, so the maximum is still found.

### Dry Run

`heights = [3, 1, 3, 2, 2]`.

| i | Height | Popped (height, width) | Stack after (heights) |
|:---|:---|:---|:---|
| 0 | 3 | none | [3] |
| 1 | 1 | (3, 1) area 3 | [1] |
| 2 | 3 | none | [1, 3] |
| 3 | 2 | (3, 1) area 3 | [1, 2] |
| 4 | 2 | (2, 2) area 4 | [1, 2] |
| 5 | 0 | (2, 3) area 6, then (1, 5) area 5 | [0] |

The best area is `6`, from the last three bars at height 2.

### Java Code

```java
import java.util.*;

public class LargestRectangleHistogram {

    public LargestRectangleHistogram() {
    }

    public int largestRectangleArea(List<Integer> heights) {
        int n = heights.size();
        // Bar indices with heights that rise from bottom to top
        Deque<Integer> rising = new ArrayDeque<>();
        int best = 0;
        for (int i = 0; i <= n; i++) {
            // A height of 0 past the end flushes every bar still on the stack
            int current = i == n ? 0 : heights.get(i);
            while (!rising.isEmpty() && heights.get(rising.peek()) >= current) {
                int height = heights.get(rising.pop());
                // The bar below on the stack is the nearest shorter bar on the left
                int left = rising.isEmpty() ? -1 : rising.peek();
                best = Math.max(best, height * (i - left - 1));
            }
            rising.push(i);
        }
        return best;
    }
}
```

### Complexity

- **Time:** `O(n)`. Every index is pushed and popped once.
- **Space:** `O(n)` for the stack.

The largest possible area is `100,000 · 10,000 = 10^9`, which fits in a 32-bit integer.
