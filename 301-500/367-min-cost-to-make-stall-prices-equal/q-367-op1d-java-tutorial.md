# Minimum Cost to Make Stall Prices Equal in Java

#### Problem Statement
[https://codezym.com/question/367-min-cost-to-make-stall-prices-equal](https://codezym.com/question/367-min-cost-to-make-stall-prices-equal)

Pick a run of equal prices that will stay untouched. Copy its first stall to the left and its last stall to the right. Every other stall is paid for once at that run's price, so the cost is `price · (n - runLength)`. No plan can do better than the best such run, so the answer is the minimum of that formula over all maximal runs.

---

## Approach 1: Search Over All Price States

Treat every price list as a state and every operation as an edge with its cost. Run a shortest path search from the start until all prices are equal.

```java
// Dijkstra over price lists
pq.add(new State(0, prices));
while (!pq.isEmpty()) {
    State s = pq.poll();
    if (allEqual(s.prices)) {
        return s.cost;
    }
    for (int i = 0; i < n; i++) {
        // push the list after a left update and after a right update at i
    }
}
```

### What Is the Problem?

The number of different price lists explodes with the number of stalls. It only works for tiny inputs, while `n` can be `1,000`.

---

## Approach 2: Keep One Run Untouched

### Which Price Wins

An operation only copies a price that already exists, so the price `v` that every stall ends with is one of the starting prices.

### A Lower Bound

Look at the stalls that are never updated by any operation. A left update covers a prefix and a right update covers a suffix, so the untouched stalls form one contiguous block. They keep their starting price, which must be `v`. So they lie inside one run of equal prices `v`, and at most `runLength` stalls are untouched.

Every other stall is updated at least once. Its last update sets it to `v`, and that single stall already costs `v` within that operation. So any plan costs at least `v · (n - runLength)` for some run of price `v`.

### Reaching the Bound

For a run from `start` to `end` with price `v`:

- if `start > 0`, copy stall `start` to the left for `start · v`.
- if `end < n - 1`, copy stall `end` to the right for `(n - 1 - end) · v`.

That costs exactly `v · (n - runLength)`. So the answer is the minimum of this value over all maximal runs.

### Dry Run

`stallPrices = [11, 4, 4, 4, 6]`, `n = 5`.

| Run | Price | Length | Cost |
|:---|:---|:---|:---|
| [0, 0] | 11 | 1 | 11 · 4 = 44 |
| [1, 3] | 4 | 3 | 4 · 2 = 8 |
| [4, 4] | 6 | 1 | 6 · 4 = 24 |

The answer is `8`.

### Java Code

```java
import java.util.*;

public class MinimumUniformPriceCost {

    public MinimumUniformPriceCost() {
    }

    public int minimumUniformPriceCost(List<Integer> stallPrices) {
        int n = stallPrices.size();
        long best = Long.MAX_VALUE;
        int start = 0;
        while (start < n) {
            // Find the run of equal prices that begins at start
            int end = start;
            while (end + 1 < n && stallPrices.get(end + 1).equals(stallPrices.get(start))) {
                end++;
            }
            int runLength = end - start + 1;
            // Every stall outside the run is overwritten once at this run's price
            long cost = (long) (n - runLength) * stallPrices.get(start);
            best = Math.min(best, cost);
            start = end + 1;
        }
        return (int) best;
    }
}
```

### Complexity

- **Time:** `O(n)`. Each stall is visited once while finding runs.
- **Space:** `O(1)` extra space.
