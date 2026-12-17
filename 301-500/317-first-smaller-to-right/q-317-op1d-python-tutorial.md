# Index of First Smaller Number to the Right in Python

#### Problem Statement
[https://codezym.com/question/317-first-smaller-to-right](https://codezym.com/question/317-first-smaller-to-right)

For each number we want the first number after it that is strictly smaller.

The simple way is to look to the right of every number one by one. That can take `O(n²)` time.

The better way is to walk from left to right and keep a **stack of indexes that are still waiting** for their smaller number. When a new number arrives, it is the answer for every waiting number that is bigger than it. Each index is pushed once and popped at most once, so the whole thing runs in `O(n)`.

---

## Approach 1: Look to the Right of Every Number

For every index `i`, scan `j = i + 1, i + 2, ...` and stop at the first `j` where the number is smaller.

```python
for i in range(n):
    for j in range(i + 1, n):
        if nums[j] < nums[i]:
            result[i] = j
            break
```

### What Is the Problem?

For a list that keeps going up, like `[1, 2, 3, ..., 100000]`, no number has a smaller number after it. Every inner loop runs to the end of the list.

That is about `n² / 2` steps, which is 5 billion steps for `n = 100,000`. Far too slow.

---

## Approach 2: Stack of Waiting Indexes

### Key Observation

Turn the question around. Instead of asking "who is the first smaller number after me?", let each new number answer the question for the numbers before it.

Walk from left to right. Keep a stack of indexes whose answer is not known yet.

When we reach index `i` with value `current`:

- Every waiting index with a value **bigger** than `current` has just found its answer: it is `i`. Pop it and save `i` as its answer.
- Then push `i`, because `i` itself is now waiting.

Since we visit indexes from left to right, the first smaller number that pops an index is also the nearest one. So the saved answer is always the smallest qualifying index.

### Why Only the Top of the Stack Matters

The values in the stack never decrease from bottom to top. Any bigger value sitting above a smaller one would have been popped already, when the smaller one arrived.

So if the top is not bigger than `current`, nothing below it is bigger either, and we can stop popping.

Equal values are not popped, because an equal number is not strictly smaller. This is why the loop uses `>` and not `>=`.

Indexes that are still in the stack at the end never found a smaller number, so their answer stays `-1`.

### Dry Run

`nums = [8, 6, 7, 3, 5, 4]`

| i | value | popped (answer = i) | stack after (indexes) |
|:---:|:---:|:---|:---|
| 0 | 8 | none | [0] |
| 1 | 6 | 0 | [1] |
| 2 | 7 | none | [1, 2] |
| 3 | 3 | 2, 1 | [3] |
| 4 | 5 | none | [3, 4] |
| 5 | 4 | 4 | [3, 5] |

Indexes `3` and `5` are left in the stack, so they get `-1`.

Answer: `[1, 3, 3, -1, 5, -1]`.

### Python Code

```python
from typing import List


class FirstSmallerToRight:

    def __init__(self):
        pass

    def firstSmallerToRight(self, nums: List[int]) -> List[int]:
        """
        For every index, returns the index of the first strictly smaller
        number to its right, or -1 if there is none.
        """
        n = len(nums)

        # Every answer starts as -1 (no smaller number found yet)
        result = [-1] * n

        # Indexes that are still waiting for a smaller number.
        # Their values never decrease from bottom to top.
        waiting = []

        for i in range(n):
            current = nums[i]

            # current is the first smaller number for every waiting index
            # whose value is bigger than current
            while waiting and nums[waiting[-1]] > current:
                result[waiting.pop()] = i
            waiting.append(i)
        return result
```

A plain Python list works as the stack. `append` pushes on top, `pop()` removes from the top and `waiting[-1]` reads the top.

### Complexity

- **Time:** `O(n)`. Each index is pushed once and popped at most once, so the inner `while` loop runs at most `n` times in total.
- **Space:** `O(n)` for the stack and the result list.
