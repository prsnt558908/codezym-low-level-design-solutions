# Find All Pairs With Minimum Absolute Difference in Python

#### Problem Statement
[https://codezym.com/question/343-pairs-with-min-absolute-difference](https://codezym.com/question/343-pairs-with-min-absolute-difference)

Sort the values. The two closest values are always **next to each other** in sorted order, so the smallest difference is the smallest gap between neighbours. Make one pass to find that gap, and a second pass to collect every neighbouring pair with exactly that gap. Because the array is sorted, the pairs come out already in the right order.

It runs in `O(n log n)` time because of the sort.

---

## Approach 1: Compare Every Pair

Look at all pairs, find the smallest difference, then collect the pairs that have it and sort them.

```python
from itertools import combinations

minGap = min(abs(a - b) for a, b in combinations(arr, 2))
result = [[min(a, b), max(a, b)]
          for a, b in combinations(arr, 2) if abs(a - b) == minGap]
result.sort()
return result
```

### What Is the Problem?

With 100,000 values there are about 5 billion pairs. That is far too slow.

---

## Approach 2: Sort and Compare Neighbours

### Key Observation

After sorting, take any two values that are **not** next to each other, say `values[i]` and `values[j]` with `j > i + 1`. The value `values[i + 1]` sits between them, so the gap `values[i + 1] - values[i]` is smaller than `values[j] - values[i]`. The values are distinct, so it is strictly smaller.

So a pair that is not neighbouring can never have the smallest difference. We only need to check the `n - 1` neighbouring pairs.

### Two Passes

1. Walk the sorted array once and find `minGap`, the smallest `values[i] - values[i - 1]`.
2. Walk it again and add `[values[i - 1], values[i]]` every time the gap equals `minGap`.

Each pair is written smaller value first, because the array is sorted. The pairs are also produced from left to right, so they are already ordered by their first value.

### Dry Run

`arr = [-8, 14, -3, 19, 7, 2]`, sorted: `[-8, -3, 2, 7, 14, 19]`

| Pair | Gap |
|:---|:---|
| -8, -3 | 5 |
| -3, 2 | 5 |
| 2, 7 | 5 |
| 7, 14 | 7 |
| 14, 19 | 5 |

`minGap = 5`, so the answer is `[[-8, -3], [-3, 2], [2, 7], [14, 19]]`.

### Will It Overflow?

No. Python integers have no limit, so any gap is exact.

### Python Code

```python
from typing import List


class MinimumAbsDifference:

    def __init__(self):
        pass

    def minimumAbsDifference(self, arr: List[int]) -> List[List[int]]:
        values = sorted(arr)

        # pass 1: smallest gap between neighbours
        minGap = min(values[i] - values[i - 1] for i in range(1, len(values)))

        # pass 2: every neighbouring pair with that gap
        result = []
        for i in range(1, len(values)):
            if values[i] - values[i - 1] == minGap:
                result.append([values[i - 1], values[i]])
        return result
```

### Complexity

- **Time:** `O(n log n)` for the sort, plus two `O(n)` passes.
- **Space:** `O(n)` for the sorted copy and the result.
