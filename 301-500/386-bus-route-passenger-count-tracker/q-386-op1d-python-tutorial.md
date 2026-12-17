# Bus Route Passenger Count Tracker in Python

#### Problem Statement
[https://codezym.com/question/386-bus-route-passenger-count-tracker](https://codezym.com/question/386-bus-route-passenger-count-tracker)

This is the classic "point update, range sum" problem, and a **Fenwick tree** (also called a Binary Indexed Tree) solves it with both operations in `O(log n)`. A correction replaces a count, so we remember the current count at every stop and add only the difference to the tree. A range sum is two prefix sums subtracted.

---

## Approach 1: Plain Array

Keep the counts in an array. A correction is one assignment. A query adds up the range.

```python
def correctStopCount(self, stopIndex, correctedCount):
    self.counts[stopIndex] = correctedCount

def countPassengers(self, firstStop, lastStop):
    return sum(self.counts[firstStop:lastStop + 1])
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

`countPassengers(firstStop, lastStop)` is `prefixSum(lastStop) - prefixSum(firstStop - 1)`. Stops are zero-based in the problem, so the code shifts each index by one when it enters the tree. Large totals need no extra care in Python.

### Dry Run

Start with `[11, 6, 18, 9, 4]`.

| Call | Work | Result |
|:---|:---|:---|
| countPassengers(1, 3) | prefix(3) - prefix(0) = 44 - 11 | 33 |
| correctStopCount(2, 13) | add 13 - 18 = -5 at stop 2 | counts become [11, 6, 13, 9, 4] |
| countPassengers(0, 2) | prefix(2) - prefix(-1) = 30 - 0 | 30 |

### Python Code

```python
from typing import List


class RoutePassengerTracker:
    def __init__(self, boardedPassengers: List[int]):
        n = len(boardedPassengers)
        self.tree = [0] * (n + 1)  # Fenwick tree, 1-based
        self.counts = list(boardedPassengers)  # current count at every stop
        for i in range(n):
            self.add(i, self.counts[i])

    def correctStopCount(self, stopIndex: int, correctedCount: int) -> None:
        # A correction replaces the count, so add only the difference
        self.add(stopIndex, correctedCount - self.counts[stopIndex])
        self.counts[stopIndex] = correctedCount

    def countPassengers(self, firstStop: int, lastStop: int) -> int:
        return self.prefixSum(lastStop) - self.prefixSum(firstStop - 1)

    def add(self, index, delta):
        i = index + 1
        while i < len(self.tree):
            self.tree[i] += delta
            i += i & -i

    # Sum of stops 0 .. index
    def prefixSum(self, index):
        total = 0
        i = index + 1
        while i > 0:
            total += self.tree[i]
            i -= i & -i
        return total
```

### Complexity

- **Constructor:** `O(n log n)`, one add per stop.
- **correctStopCount:** `O(log n)`.
- **countPassengers:** `O(log n)`.
- **Space:** `O(n)`.
