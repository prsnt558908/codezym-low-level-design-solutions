# Sum of Maximum of Every Window in Python

#### Problem Statement
[https://codezym.com/question/304-sum-of-maximum-of-every-window](https://codezym.com/question/304-sum-of-maximum-of-every-window)

Slide the window with a monotonic deque of indices whose values decrease from front to back. The front is always the maximum of the current window. A new value removes every smaller or equal value behind it, because those can never be a maximum again, and the front is dropped once it slides out. Each index enters and leaves the deque once, so the whole sum takes `O(n)`. The sum can reach about `10^14`, so it is kept in a Python `int`, which never overflows.

---

## Approach 1: Scan Every Window

For each of the `n - k + 1` windows, scan its `k` values for the maximum.

```python
total = 0
for start in range(len(nums) - k + 1):
    total += max(nums[start:start + k])
```

### What Is the Problem?

This is `O(n · k)`. With `n = 100,000` and `k = 50,000` that is billions of steps. Neighbouring windows share `k - 1` values, so we keep re-scanning the same numbers.

---

## Approach 2: Monotonic Deque

### Key Observation

If index `j` comes after index `i` and `nums[j] >= nums[i]`, then `i` can never be the maximum of any window from now on. Every future window that still contains `i` also contains `j`, and `j` is at least as big and leaves later.

So the deque only keeps indices that could still become a maximum. Their values strictly decrease from front to back.

### Each Step

For index `i` with value `value`:

1. Pop from the back while the back value is `<= value`.
2. Push `i` at the back.
3. If the front index is `<= i - k`, it has left the window, so pop it from the front.
4. Once `i >= k - 1`, the front is the maximum of the window ending at `i`. Add it to the sum.

### Dry Run

`nums = [4, 2, 12, 3, 8, 7]`, `k = 3`.

| i | Value | Deque values after | Window max added |
|:---|:---|:---|:---|
| 0 | 4 | [4] | none |
| 1 | 2 | [4, 2] | none |
| 2 | 12 | [12] | 12 |
| 3 | 3 | [12, 3] | 12 |
| 4 | 8 | [12, 8] | 12 |
| 5 | 7 | [8, 7] | 8 |

At `i = 5` the index of `12` is `2`, which equals `5 - 3`, so it drops off. The sum is `12 + 12 + 12 + 8 = 44`.

### Python Code

```python
from collections import deque
from typing import List


class SumOfWindowMaximums:

    def __init__(self):
        pass

    def sumOfWindowMaximums(self, nums: List[int], k: int) -> int:
        # Indices of the current window whose values decrease from front to back
        candidates = deque()
        total = 0
        for i, value in enumerate(nums):
            # A smaller value behind a newer, bigger one can never be a maximum again
            while candidates and nums[candidates[-1]] <= value:
                candidates.pop()
            candidates.append(i)
            # Drop the front once it slides out of the window
            if candidates[0] <= i - k:
                candidates.popleft()
            if i >= k - 1:
                total += nums[candidates[0]]
        return total
```

### Complexity

- **Time:** `O(n)`. Each index is pushed once and popped at most once.
- **Space:** `O(k)` for the deque.
