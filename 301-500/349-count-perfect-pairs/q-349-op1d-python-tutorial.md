# Count Number of Perfect Pairs in Python

#### Problem Statement
[https://codezym.com/question/349-count-perfect-pairs](https://codezym.com/question/349-count-perfect-pairs)

The two conditions look scary, but they simplify to one rule. Let `x = |a|` and `y = |b|` with `x <= y`. The pair is perfect exactly when `y <= 2x`. So we take absolute values, sort them, and for each value count how many later values are at most twice it, using two pointers.

It runs in `O(n log n)` time because of the sort.

---

## Simplifying the Conditions

The signs only decide which of `|a - b|` and `|a + b|` is which. Together they are always the pair `y - x` and `x + y`:

- If `a` and `b` have the same sign, `|a - b| = y - x` and `|a + b| = x + y`.
- If they have opposite signs, it is the other way round.

So `min(|a - b|, |a + b|) = y - x` and `max(|a - b|, |a + b|) = x + y`. The conditions become:

1. `y - x <= x`, which is `y <= 2x`.
2. `x + y >= y`, which is `x >= 0`. That is always true.

So only one rule is left: **the bigger absolute value is at most twice the smaller one.**

Check it on example 2, `[0, 0, 3, -5, 10]`. The absolute values are `0, 0, 3, 5, 10`. The good pairs are `(0, 0)` because `0 <= 0`, `(3, 5)` because `5 <= 6`, and `(5, 10)` because `10 <= 10`. The pair `(3, 10)` fails because `10 > 6`. That gives 3.

---

## Approach 1: Check Every Pair

Test both conditions for every pair of indices.

```python
pairs = 0
for i in range(n):
    for j in range(i + 1, n):
        a, b = nums[i], nums[j]
        diff, total = abs(a - b), abs(a + b)
        if (min(diff, total) <= min(abs(a), abs(b))
                and max(diff, total) >= max(abs(a), abs(b))):
            pairs += 1
return pairs
```

### What Is the Problem?

With 100,000 values there are about 5 billion pairs. That is far too slow.

---

## Approach 2: Sort and Two Pointers

### Key Observation

The rule only uses absolute values, and the answer counts index pairs, so the order of the input does not matter. Sort the absolute values into `sizes`.

For a fixed `left`, the partners that work are the later values `sizes[j]` with `sizes[j] <= 2 · sizes[left]`. Since `sizes` is sorted, these form one block `left + 1 .. right - 1`, where `right` is the first index whose value is too big.

When `left` moves forward, `2 · sizes[left]` can only grow, so `right` never needs to move back. Both pointers move forward only, which makes the whole scan `O(n)`.

We also keep `right` at least `left + 1`, so we never pair a value with itself.

### Dry Run

`nums = [-4, -2, 1, 8]`, sorted absolute values `[1, 2, 4, 8]`

| left | value | limit 2x | right stops at | partners |
|:---|:---|:---|:---|:---|
| 0 | 1 | 2 | 2 (value 4) | 1 (the 2) |
| 1 | 2 | 4 | 3 (value 8) | 1 (the 4) |
| 2 | 4 | 8 | 4 (end) | 1 (the 8) |
| 3 | 8 | 16 | 4 (end) | 0 |

The answer is `3`: the pairs `(1, 2)`, `(2, 4)` and `(4, 8)`, which are `(-2, 1)`, `(-4, -2)` and `(-4, 8)` in the input.

### Will It Overflow?

Absolute values reach `10^9`, so `2 · sizes[left]` reaches `2 · 10^9`. The count of pairs reaches about `5 · 10^9`. Python integers have no limit, so this is safe.

### Python Code

```python
from typing import List


class PerfectPairs:

    def __init__(self):
        pass

    def perfectPairs(self, nums: List[int]) -> int:
        sizes = sorted(abs(x) for x in nums)
        n = len(sizes)

        # a pair works when the bigger size is at most twice the smaller
        pairs = 0
        right = 0
        for left in range(n):
            right = max(right, left + 1)
            while right < n and sizes[right] <= 2 * sizes[left]:
                right += 1
            # partners of left are indices left + 1 .. right - 1
            pairs += right - left - 1
        return pairs
```

### Complexity

- **Time:** `O(n log n)` for the sort, plus `O(n)` for the two pointer scan.
- **Space:** `O(n)` for the sorted absolute values.
