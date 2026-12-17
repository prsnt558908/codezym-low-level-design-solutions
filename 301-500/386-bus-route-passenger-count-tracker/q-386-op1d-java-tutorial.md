# Bus Route Passenger Count Tracker in Java

#### Problem Statement
[https://codezym.com/question/386-bus-route-passenger-count-tracker](https://codezym.com/question/386-bus-route-passenger-count-tracker)

This is the classic "point update, range sum" problem, and a **Fenwick tree** (also called a Binary Indexed Tree) solves it with both operations in `O(log n)`. A correction replaces a count, so we remember the current count at every stop and add only the difference to the tree. A range sum is two prefix sums subtracted.

---

## Approach 1: Plain Array

Keep the counts in an array. A correction is one assignment. A query adds up the range.

```java
int[] counts;

public void correctStopCount(int stopIndex, int correctedCount) {
    counts[stopIndex] = correctedCount;
}

public long countPassengers(int firstStop, int lastStop) {
    long total = 0;
    for (int i = firstStop; i <= lastStop; i++) {
        total += counts[i];
    }
    return total;
}
```

### What Is the Problem?

The correction is `O(1)`, but each query can walk `100,000` stops. With `100,000` queries that is `10^10` steps, and the problem asks for `O(log n)` per query anyway.

A prefix sum array makes queries `O(1)`, but then one correction forces rebuilding every prefix after it, which is `O(n)`. We need a structure that is fast at both.

---

## Approach 2: Fenwick Tree

### The Idea

A Fenwick tree stores partial sums in an array `tree` of size `n + 1`, indexed from `1`. Slot `i` holds the sum of a block of stops that ends at stop `i`. The block length is the lowest set bit of `i`, written `i & -i`.

- Slot `4` (binary `100`) covers stops `1..4`.
- Slot `6` (binary `110`) covers stops `5..6`.
- Slot `7` (binary `111`) covers stop `7` only.

### Prefix Sum

To sum stops `1..i`, add `tree[i]`, then drop the lowest set bit of `i` and repeat until `i` reaches `0`. For `i = 7` that reads slots `7, 6, 4`, which cover `7`, `5..6` and `1..4`. At most `log n` slots are read.

### Adding to One Stop

To add `delta` to stop `i`, update `tree[i]`, then add the lowest set bit to `i` and repeat while `i <= n`. These are exactly the slots whose blocks contain stop `i`, again at most `log n` of them.

### Replacing Instead of Adding

The tree only knows how to add. So the tracker also keeps `counts`, the current value at every stop. A correction adds `correctedCount - counts[stopIndex]` to the tree and then saves the new value. The same stop can be corrected many times this way.

### Range Query

`countPassengers(firstStop, lastStop)` is `prefixSum(lastStop) - prefixSum(firstStop - 1)`. Stops are zero-based in the problem, so the code shifts each index by one when it enters the tree. A range can hold `100,000` stops of up to a billion passengers, so sums are `long`.

### Dry Run

Start with `[11, 6, 18, 9, 4]`.

| Call | Work | Result |
|:---|:---|:---|
| countPassengers(1, 3) | prefix(3) - prefix(0) = 44 - 11 | 33 |
| correctStopCount(2, 13) | add 13 - 18 = -5 at stop 2 | counts become [11, 6, 13, 9, 4] |
| countPassengers(0, 2) | prefix(2) - prefix(-1) = 30 - 0 | 30 |

### Java Code

```java
import java.util.*;

public class RoutePassengerTracker {
    long[] tree;   // Fenwick tree, 1-based
    int[] counts;  // current count at every stop

    public RoutePassengerTracker(List<Integer> boardedPassengers) {
        int n = boardedPassengers.size();
        tree = new long[n + 1];
        counts = new int[n];
        for (int i = 0; i < n; i++) {
            counts[i] = boardedPassengers.get(i);
            add(i, counts[i]);
        }
    }

    public void correctStopCount(int stopIndex, int correctedCount) {
        // A correction replaces the count, so add only the difference
        add(stopIndex, (long) correctedCount - counts[stopIndex]);
        counts[stopIndex] = correctedCount;
    }

    public long countPassengers(int firstStop, int lastStop) {
        return prefixSum(lastStop) - prefixSum(firstStop - 1);
    }

    void add(int index, long delta) {
        for (int i = index + 1; i < tree.length; i += i & -i) {
            tree[i] += delta;
        }
    }

    // Sum of stops 0 .. index
    long prefixSum(int index) {
        long sum = 0;
        for (int i = index + 1; i > 0; i -= i & -i) {
            sum += tree[i];
        }
        return sum;
    }
}
```

### Complexity

- **Constructor:** `O(n log n)`, one add per stop.
- **correctStopCount:** `O(log n)`.
- **countPassengers:** `O(log n)`.
- **Space:** `O(n)`.
