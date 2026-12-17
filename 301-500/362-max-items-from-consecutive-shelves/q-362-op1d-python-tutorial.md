# Maximum Items from Consecutive Shelves in Python

#### Problem Statement
[https://codezym.com/question/362-max-items-from-consecutive-shelves](https://codezym.com/question/362-max-items-from-consecutive-shelves)

Shelf numbers go up to `10^9`, so we cannot walk shelf by shelf. The key fact is that some best window either starts at the start of a range or ends at the end of a range. So only `2n` windows matter. Sort the ranges and slide a window that starts at each range start, keeping a running sum of the ranges fully inside it plus a partial piece of the next one. Flipping the shelf numbers turns the "ends at a range end" case into the same sweep.

---

## Approach 1: Expand Every Shelf

Fill an array with the items on every shelf and slide a window of size `k` across it.

```python
shelf = [0] * (maxShelf + 1)
# fill shelf from every range, then slide
window = best = 0
for x in range(1, maxShelf + 1):
    window += shelf[x]
    if x > k:
        window -= shelf[x - k]
    best = max(best, window)
```

### What Is the Problem?

Shelves reach `10^9`, so the array alone would need gigabytes of memory, and the slide would take billions of steps.

---

## Approach 2: Windows Anchored at Range Edges

### Key Observation

Take any best window. If its left edge is not the start of a range and its right edge is not the end of a range, slide it by one shelf. Moving right swaps the leftmost shelf for the shelf after the right edge, and moving left does the opposite. Inside a single range or a single gap both shelves have the same value, so at least one direction never lowers the sum. Keep sliding in that direction until an edge lands on a range boundary. So some best window either starts at a range start or ends at a range end.

### Windows That Start at a Range Start

Sort the ranges by start. For range `i` the window is `[start_i, start_i + k - 1]`. Call its last shelf `last`.

- Pointer `next` moves forward over ranges whose end is at most `last`. Those ranges are fully inside, so their `length · items` is added to `fullSum`.
- The range at `next` may still begin inside the window. If `start_next <= last`, add the covered part `(last - start_next + 1) · items`.
- Before moving to range `i + 1`, subtract range `i` from `fullSum` if it was counted, since the next window starts after it.

Both `i` and `next` only move forward, so the sweep is linear after sorting.

### Windows That End at a Range End

Replace every range `[start, end]` with `[-end, -start]`. A window ending at `end` in the real line becomes a window starting at `-end` in the flipped line, so the same sweep handles it. The answer is the larger of the two sweeps.

### Shelves Below 1

A flipped window can reach shelf numbers below `1`, which do not exist. Those shelves hold nothing, and the real window `[1, k]` covers all the real shelves of such a window, so its sum is at least as large. That means the sweep never reports more than a real window can collect.

### Dry Run

`ranges = ["1,2,4", "5,7,3", "9,9,8"]`, `k = 4`.

Forward sweep:

| Start | Window | Full ranges | Partial | Total |
|:---|:---|:---|:---|:---|
| 1 | 1..4 | [1,2] gives 8 | none | 8 |
| 5 | 5..8 | [5,7] gives 9 | none | 9 |
| 9 | 9..12 | [9,9] gives 8 | none | 8 |

Flipped sweep, ranges `[-9,-9], [-7,-5], [-2,-1]`:

| Start | Window | Full ranges | Partial | Total |
|:---|:---|:---|:---|:---|
| -9 | -9..-6 | [-9,-9] gives 8 | -7..-6 gives 6 | 14 |
| -7 | -7..-4 | [-7,-5] gives 9 | none | 9 |
| -2 | -2..1 | [-2,-1] gives 8 | none | 8 |

The best is `14`, which is the real window `6..9`.

### Python Code

```python
from typing import List


class MaximumItems:

    def __init__(self):
        pass

    def maximumItems(self, ranges: List[str], k: int) -> int:
        forward = []
        mirrored = []
        for text in ranges:
            start, end, items = map(int, text.split(","))
            forward.append((start, end, items))
            # Flipping the shelf numbers turns windows that end at a range end into windows that start at one
            mirrored.append((-end, -start, items))
        return max(self.bestFromStarts(forward, k), self.bestFromStarts(mirrored, k))

    # Best window of k shelves that begins at the start of some range
    def bestFromStarts(self, segments, k):
        segments.sort()
        n = len(segments)
        best = 0
        fullSum = 0
        nxt = 0
        for i in range(n):
            last = segments[i][0] + k - 1
            if nxt < i:
                nxt = i
                fullSum = 0
            # Add every range that now lies completely inside the window
            while nxt < n and segments[nxt][1] <= last:
                start, end, items = segments[nxt]
                fullSum += (end - start + 1) * items
                nxt += 1
            total = fullSum
            # The next range may be cut by the window's right edge
            if nxt < n and segments[nxt][0] <= last:
                total += (last - segments[nxt][0] + 1) * segments[nxt][2]
            best = max(best, total)
            # Range i leaves the window before the next start is tried
            if nxt > i:
                start, end, items = segments[i]
                fullSum -= (end - start + 1) * items
        return best
```

### Complexity

- **Time:** `O(n log n)` for sorting. Each sweep is `O(n)`.
- **Space:** `O(n)` for the two copies of the ranges.

The largest total is about `10^9 · 10^9 = 10^18`, which fits in a 64-bit integer.
