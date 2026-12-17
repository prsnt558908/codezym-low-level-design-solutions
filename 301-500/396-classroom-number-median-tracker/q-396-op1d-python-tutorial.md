# Classroom Number Median Tracker in Python

#### Problem Statement
[https://codezym.com/question/396-classroom-number-median-tracker](https://codezym.com/question/396-classroom-number-median-tracker)

The median only depends on the one or two values in the middle of the sorted order. So split the numbers into a smaller half and a larger half, keep the smaller half in a max heap and the larger half in a min heap, and the middle values are always sitting on the two heap tops.

---

## Approach 1: Keep a Sorted List

Insert each new number at its sorted position, then read the middle of the list.

```python
# self.sorted = []
def addNumber(self, value: int) -> None:
    bisect.insort(self.sorted, value)

def getMedian(self) -> float:
    n = len(self.sorted)
    if n % 2 == 1:
        return float(self.sorted[n // 2])
    return (self.sorted[n // 2 - 1] + self.sorted[n // 2]) / 2.0
```

### What Is the Problem?

Finding the position is a fast binary search, but inserting into the middle of an array list shifts every element after it. With `100,000` numbers that is about `n^2 / 2`, or `5 · 10^9`, element moves in the worst case. We want each new number to cost `O(log n)`.

---

## Approach 2: Two Heaps

### The Idea

Keep two heaps that always satisfy two rules.

- **Order rule:** every number in `lower` is less than or equal to every number in `upper`.
- **Size rule:** `lower` has the same size as `upper`, or exactly one more.

`lower` is a max heap, so its top is the largest of the small half. `upper` is a min heap, so its top is the smallest of the large half. Together they are the two middle values of the sorted order.

- If `lower` is bigger, the count is odd and the median is the top of `lower`.
- If the sizes match, the median is the average of both tops.

### Adding a Number

1. Push the value into `lower`.
2. Move the top of `lower` into `upper`. Now the largest of the small half has crossed over, so the order rule holds again whatever value we added.
3. If `upper` is now bigger than `lower`, move the top of `upper` back to `lower`. This fixes the size rule without breaking the order rule.

Every step is a heap push or pop, so adding costs `O(log n)` and reading the median costs `O(1)`.

### Dry Run

Numbers `8, 14, 10`

| Added | lower (max heap) | upper (min heap) | Median |
|:---|:---|:---|:---|
| 8 | 8 | empty | 8.0 |
| 14 | 8 | 14 | (8 + 14) / 2 = 11.0 |
| 10 | 10, 8 | 14 | 10.0 |

When `10` arrives it goes into `lower`, the top `10` moves to `upper`, then `upper` has two items and `lower` one, so `10` moves back. The median is the top of `lower`.

### Python Code

```python
import heapq


class ClassroomNumberTracker:
    def __init__(self):
        # heapq is a min heap, so the smaller half stores negatives to keep its biggest on top
        self.lower = []
        # Larger half, smallest on top
        self.upper = []

    def addNumber(self, value: int) -> None:
        # Pass the value through lower so every number in lower stays <= every number in upper
        heapq.heappush(self.lower, -value)
        heapq.heappush(self.upper, -heapq.heappop(self.lower))
        # Keep lower the same size as upper, or one bigger
        if len(self.upper) > len(self.lower):
            heapq.heappush(self.lower, -heapq.heappop(self.upper))

    def getMedian(self) -> float:
        if len(self.lower) > len(self.upper):
            return float(-self.lower[0])
        return (-self.lower[0] + self.upper[0]) / 2.0
```

### Complexity

Let `n` be the number of values added so far.

- **Time:** `O(log n)` for `addNumber`, `O(1)` for `getMedian`.
- **Space:** `O(n)` for the two heaps.

---

## Follow-Up Questions

### Every Number Is Between 0 and 100

Keep a count array of size `101` and a running total. To find the median, walk the counts from `0` upward until the running sum passes the middle position (or the two middle positions when the total is even). Adding is `O(1)` and the median is `O(101)`, which is constant.

### 99% of the Numbers Are Between 0 and 100

Use the same count array for values in range, plus two small sorted structures (or heaps) for values below `0` and above `100`. The median position is almost always inside the range, so the walk over the `101` counts finds it after skipping the count of small outliers. In the rare case where the middle lands among the outliers, read it from that outlier structure, which holds only about 1% of the values.
