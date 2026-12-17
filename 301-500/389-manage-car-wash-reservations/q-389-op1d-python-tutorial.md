# Manage Non-Overlapping Car Wash Bay Reservations in Python

#### Problem Statement
[https://codezym.com/question/389-manage-car-wash-reservations](https://codezym.com/question/389-manage-car-wash-reservations)

Accepted reservations never overlap, so when they are kept sorted by start time, they are also sorted by end time. A new request can only clash with its two neighbours in that order: the reservation that starts just before it and the one that starts just after it. Checking those two is enough.

---

## Approach 1: Compare With Every Reservation

Keep a plain list of accepted reservations. Two half-open ranges `[s1, e1)` and `[s2, e2)` overlap when `s1 < e2` and `s2 < e1`. Check the new request against all of them.

```python
def reserve(self, washStart, washEnd):
    for start, end in self.reservations:
        if washStart < end and start < washEnd:
            return False
    self.reservations.append((washStart, washEnd))
    return True
```

### Is It Good Enough?

With at most `1,000` calls this is about half a million comparisons, which is fine. But each call is `O(n)`, and a sorted structure brings that down to `O(log n)` with very little extra code. That is the answer an interviewer will look for.

---

## Approach 2: Sorted Reservations, Check Two Neighbours

### Why Only Two Neighbours Matter

Picture the accepted reservations on a line, sorted by start. Because none overlap, each one ends before the next one starts.

- Any reservation starting **at or before** `washStart` ends no later than the closest such one. So if that closest one ends by `washStart`, all earlier ones do too.
- Any reservation starting **after** `washStart` starts no earlier than the closest such one. So if that closest one starts at or after `washEnd`, all later ones do too.

### The Two Checks

1. The reservation with the largest start that is at most `washStart` must have `end <= washStart`.
2. The reservation with the smallest start that is greater than `washStart` must have `start >= washEnd`.

If both hold, save the request and return `true`. A request that starts exactly when another ends passes check 1, because the ranges are half-open.

### Using a Sorted List

Python has no built-in sorted map, so the reservations live in a list of `(start, end)` tuples kept sorted. `bisect_left` finds where the new request would go. The entries on either side of that position are the two neighbours.

### Dry Run

| Request | Neighbour before | Neighbour after | Result |
|:---|:---|:---|:---|
| [75, 95) | none | none | true |
| [40, 75) | none | [75, 95) starts at 75 | true |
| [90, 110) | [75, 95) ends at 95 | none | false |
| [95, 130) | [75, 95) ends at 95 | none | true |

### Python Code

```python
import bisect


class WashBaySchedule:
    def __init__(self):
        # Accepted reservations as (start, end), sorted by start
        self.reservations = []

    def reserve(self, washStart: int, washEnd: int) -> bool:
        # Position where the new reservation would go
        pos = bisect.bisect_left(self.reservations, (washStart, washEnd))
        # The reservation just before must end by washStart
        if pos > 0 and self.reservations[pos - 1][1] > washStart:
            return False
        # The reservation just after must start at or after washEnd
        if pos < len(self.reservations) and self.reservations[pos][0] < washEnd:
            return False
        self.reservations.insert(pos, (washStart, washEnd))
        return True
```

### Complexity

- **Time:** `O(log n)` to find the neighbours, plus `O(n)` for the list insert. With at most `1,000` calls the insert is tiny.
- **Space:** `O(n)` for the accepted reservations.
