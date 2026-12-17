# Total Price Fluctuation in Python

#### Problem Statement
[https://codezym.com/question/348-total-price-fluctuation](https://codezym.com/question/348-total-price-fluctuation)

The sum of `max - min` over all periods splits into two separate sums: the sum of every period's maximum, minus the sum of every period's minimum. For each day we count **how many periods it is the maximum of**, using a monotonic stack to find how far that period can stretch left and right. Doing the same for minimums and subtracting gives the answer.

It runs in `O(n)` time, where `n` is the number of days.

---

## Approach 1: Check Every Period

For every start, grow the end and keep the running highest and lowest price. Add `highest - lowest` each time.

```python
total = 0
for start in range(n):
    highest = lowest = prices[start]
    for end in range(start, n):
        highest = max(highest, prices[end])
        lowest = min(lowest, prices[end])
        total += highest - lowest
return total
```

### Is This Good Enough?

This is `O(n²)`, about half a million steps for 1,000 days, and it does pass. It is a fine answer to give first. But the stack idea below is `O(n)`, works for much longer inputs, and is the technique interviewers usually look for here.

---

## Approach 2: Count Each Day's Contribution

### Key Observation

```
sum of (max - min) = (sum of all maximums) - (sum of all minimums)
```

Take the maximums first. Instead of asking "what is the maximum of each period", ask "in how many periods is day `i` the maximum". If that count is `c`, day `i` adds `c · prices[i]` to the sum of maximums.

### How Far Can a Period Stretch?

Day `i` is the maximum of a period when no price inside the period beats it. So the period can reach left until just after the previous bigger price, and right until just before the next bigger price.

- `left[i]` is the previous index with a price that beats `prices[i]`, or `-1`.
- `right[i]` is the next index with a price that beats `prices[i]`, or `n`.

The period can start anywhere in `left[i] + 1 .. i` and end anywhere in `i .. right[i] - 1`, so day `i` is the maximum of

```
(i - left[i]) · (right[i] - i)
```

periods.

### Handling Equal Prices

With equal prices, such as `[2, 5, 5]`, both `5`s are the maximum of `[5, 5]`. If we let both of them claim it, that period is counted twice.

So we break ties in one direction. On the left side a **tie** also stops the stretch, and on the right side only a **strictly** bigger price stops it. Then every period is claimed by the **leftmost** copy of its maximum, exactly once.

### Monotonic Stack

To find `left[i]` for every day, walk left to right with a stack of indices. Before pushing `i`, pop every index whose price does not beat `prices[i]`. Those indices can never be the answer for any later day either, because `i` is closer and at least as big. Whatever stays on top is `left[i]`. Each index is pushed and popped once, so this is `O(n)`. `right[i]` is the same walk from right to left.

For minimums we run the exact same code, with "beats" meaning "smaller" instead of "bigger".

### Dry Run

`prices = [4, 1, 3]`

**Maximums**

| i | price | left | right | periods | adds |
|:---|:---|:---|:---|:---|:---|
| 0 | 4 | -1 | 3 | 1 · 3 = 3 | 12 |
| 1 | 1 | 0 | 2 | 1 · 1 = 1 | 1 |
| 2 | 3 | 0 | 3 | 2 · 1 = 2 | 6 |

Sum of maximums `= 19`.

**Minimums**

| i | price | left | right | periods | adds |
|:---|:---|:---|:---|:---|:---|
| 0 | 4 | -1 | 1 | 1 · 1 = 1 | 4 |
| 1 | 1 | -1 | 3 | 2 · 2 = 4 | 4 |
| 2 | 3 | 1 | 3 | 1 · 1 = 1 | 3 |

Sum of minimums `= 11`. The answer is `19 - 11 = 8`.

### Will It Overflow?

There are about 500,000 periods and prices reach `10^9` in size, so each sum can reach about `5 · 10^14`. Python integers have no limit, so this is safe.

### Python Code

```python
from typing import List


class TotalPriceFluctuation:

    def __init__(self):
        pass

    def totalPriceFluctuation(self, prices: List[int]) -> int:
        return self.sumOfExtremes(prices, True) - self.sumOfExtremes(prices, False)

    # sum over all periods of the max (wantMax) or of the min
    def sumOfExtremes(self, prices: List[int], wantMax: bool) -> int:
        n = len(prices)
        left = [-1] * n   # periods can start at left[i] + 1 .. i
        right = [n] * n   # periods can end at i .. right[i] - 1
        stack = []

        # previous index whose price beats or ties prices[i]
        for i in range(n):
            while stack and not self.beats(prices[stack[-1]], prices[i], wantMax, True):
                stack.pop()
            left[i] = stack[-1] if stack else -1
            stack.append(i)
        stack = []
        # next index whose price strictly beats prices[i]
        for i in range(n - 1, -1, -1):
            while stack and not self.beats(prices[stack[-1]], prices[i], wantMax, False):
                stack.pop()
            right[i] = stack[-1] if stack else n
            stack.append(i)

        total = 0
        for i in range(n):
            total += (i - left[i]) * (right[i] - i) * prices[i]
        return total

    # does other beat value? ties count only when allowTie is true
    def beats(self, other: int, value: int, wantMax: bool, allowTie: bool) -> bool:
        if other == value:
            return allowTie
        return other > value if wantMax else other < value
```

### Complexity

- **Time:** `O(n)`. Four stack walks, each pushing and popping every index once.
- **Space:** `O(n)` for the stack and the `left` and `right` arrays.
