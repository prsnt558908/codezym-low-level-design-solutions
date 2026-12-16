# Reach the Last Index with Minimum Jumps in Python

#### Problem Statement
[https://codezym.com/question/313-reach-last-index-with-min-jumps](https://codezym.com/question/313-reach-last-index-with-min-jumps)

The core idea is to think about **how far we can reach**, instead of trying every possible path.

For `canJump`, we walk from left to right and remember just one number: the farthest index we can reach so far. If we ever stand on an index that is beyond this farthest point, we are stuck.

For `jump`, we use the same idea, but we group the indexes into rounds. Round 1 has every index we can reach with 1 jump, round 2 has every new index we can reach with 2 jumps, and so on. The round that covers the last index is the answer.

We will start with a simple solution that tries every jump, see why it is slow, and then improve it to a greedy solution that looks at each index only once.

---

## Approach 1: Try Every Jump

### canJump

Keep a `reachable` list. Index `0` is reachable. For every reachable index `i`, mark every index from `i + 1` to `i + nums[i]` as reachable.

```python
reachable = [False] * n
reachable[0] = True

for i in range(n):
    if not reachable[i]:
        continue
    max_reach = min(n - 1, i + nums[i])
    for nxt in range(i + 1, max_reach + 1):
        reachable[nxt] = True

return reachable[n - 1]
```

### jump

Keep a `min_jumps` list, where `min_jumps[i]` is the smallest number of jumps needed to land on index `i`. From every index, try every jump and update the indexes where it lands.

```python
min_jumps = [float("inf")] * n
min_jumps[0] = 0

for i in range(n):
    max_reach = min(n - 1, i + nums[i])
    for nxt in range(i + 1, max_reach + 1):
        min_jumps[nxt] = min(min_jumps[nxt], min_jumps[i] + 1)

return min_jumps[n - 1]
```

### What Is the Problem?

From every index we may loop over almost every index after it.

- **Time:** `O(n²)`. For `n = 10,000` that is up to 50 million updates.
- **Space:** `O(n)` for the extra list.

Most of this work is repeated. The same indexes get marked or updated again and again, even when we already know everything we need about them.

---

## Approach 2: Greedy, Track the Farthest Reach

### Key Observation

The reachable indexes always form **one continuous block** that starts at index `0`.

Why? If we can land on index `j`, we jumped there from some index `i` before it. A shorter jump from the same `i` lands on any index between `i + 1` and `j`. So every index before `j` is reachable too.

This means we never need a list of reachable indexes. One number is enough: the **farthest index reachable so far**.

### canJump

Walk through the list from left to right.

- If the current index `i` is greater than `farthest`, we can never stand on it. Return `False`.
- Otherwise, update `farthest = max(farthest, i + nums[i])`.
- As soon as `farthest` covers the last index, return `True`.

### jump: Think in Rounds

Start at index `0`. Every index we can land on with one jump forms round 1. Every new index we can land on from round 1 with one more jump forms round 2. And so on.

Because reachable indexes form a continuous block, each round is also a continuous range of indexes. So two numbers are enough:

- `current_end`: the last index of the current round.
- `farthest`: the farthest index the next round can reach, using any index seen so far.

We scan the list. When `i` reaches `current_end`, the current round is fully explored. To go further we must take one more jump, so `jumps` goes up by one and the next round ends at `farthest`.

The loop stops before the last index, because once we stand on it we do not need to jump again. We can also stop early as soon as `current_end` covers the last index.

### Dry Run

`nums = [1, 3, 2, 1, 1]`, last index is `4`.

| i | nums[i] | farthest | i == current_end? | jumps | current_end |
|:---:|:---:|:---:|:---:|:---:|:---:|
| start | - | 0 | - | 0 | 0 |
| 0 | 1 | 1 | yes | 1 | 1 |
| 1 | 3 | 4 | yes | 2 | 4 (covers the last index, stop) |

Answer: `2`. Jump from index `0` to index `1`, then from index `1` to index `4`.

For `canJump` with `nums = [2, 0, 0, 1]`, `farthest` becomes `2` at index `0` and stays `2`. At index `3` we have `3 > 2`, so the answer is `False`.

### Python Code

```python
from typing import List


class JumpGame:

    def __init__(self):
        pass

    def canJump(self, nums: List[int]) -> bool:
        """
        Returns True if the last index can be reached from index 0.
        We only track the farthest index that we can reach so far.
        """
        last_index = len(nums) - 1
        farthest = 0

        for i in range(last_index + 1):
            # We can never stand on an index that is beyond our farthest reach
            if i > farthest:
                return False
            farthest = max(farthest, i + nums[i])
            if farthest >= last_index:
                return True
        return True

    def jump(self, nums: List[int]) -> int:
        """
        Returns the minimum number of jumps needed to reach the last index.
        Indexes are explored round by round: round k holds every index
        that we can reach with exactly k jumps.
        """
        last_index = len(nums) - 1
        jumps = 0
        current_end = 0  # last index of the current round
        farthest = 0     # farthest index the next round can reach

        for i in range(last_index):
            farthest = max(farthest, i + nums[i])

            # Every index of the current round is explored,
            # so we must take one more jump to go further
            if i == current_end:
                jumps += 1
                current_end = farthest
                if current_end >= last_index:
                    break
        return jumps
```

### Complexity

- **Time:** `O(n)` for both methods. Each index is visited at most once.
- **Space:** `O(1)`. We only keep a few integer variables.
