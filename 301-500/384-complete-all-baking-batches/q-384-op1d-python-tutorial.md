# Complete All Baking Batches in Python

#### Problem Statement
[https://codezym.com/question/384-complete-all-baking-batches](https://codezym.com/question/384-complete-all-baking-batches)

Think of each oven as a ladder of heats: `h`, then `h/2`, then `h/4`, and so on, used from the top down. Baking all batches means matching each batch to a different rung with enough heat. The best rungs to use are simply the highest ones across all ovens. So sort the batches from hardest to easiest, and give each one the hottest oven right now. A max heap of oven heats does this, and one failed match means the schedule fails.

---

## Approach 1: Try Every Assignment

Take the batches in some order and try every oven that is hot enough for the next batch, backtracking when stuck.

```python
# Can batches from index i onward be baked with these heats?
def tryAll(self, needs, i, heats):
    if i == len(needs):
        return True
    for j in range(len(heats)):
        if heats[j] >= needs[i]:
            before = heats[j]
            heats[j] = before // 2
            done = self.tryAll(needs, i + 1, heats)
            heats[j] = before
            if done:
                return True
    return False
```

### What Is the Problem?

With `k` ovens and `b` batches this explores up to `k^b` branches. Even a few dozen batches make it hopeless, and a schedule can hold `100,000`. We need to know which oven to use without trying them all.

---

## Approach 2: Hardest Batch on the Hottest Oven

### Ovens as Lists of Heats

An oven that starts at `h` offers the heats `h, ⌊h/2⌋, ⌊h/4⌋, ...`, always in that order. Using an oven three times means using its first three heats.

Now picture all these heats from all ovens in one big pool. If some plan bakes every batch, then inside each oven we could reorder its batches from hardest to easiest without breaking anything, because its earlier heats are higher. So the question becomes: can each batch get its own heat from the pool that is at least its need?

### Why the Greedy Match Works

Matching a sorted list of needs against a pool is easiest when both are sorted. The hardest batch takes the highest heat, the next hardest takes the next highest heat, and so on. If this fails at some batch, every plan fails, because fewer than that many heats in the pool are hot enough.

A max heap hands out the pool's heats in order. Pop the hottest oven, use it, and push back half its heat. The next heat of that oven is then waiting in the heap beside the other ovens' current heats, so the next pop is again the highest heat left in the pool.

### Steps for One Schedule

1. Parse the ovens into a max heap and the batches into a sorted array.
2. Go from the hardest batch to the easiest.
3. Pop the hottest oven. If it is below the need, return `0`.
4. Otherwise push back half its heat, rounded down.
5. If every batch is baked, return `1`.

Schedules are independent, so each one gets a fresh heap.

### Dry Run

Ovens `16, 10`, batches `15, 10, 8, 5, 5`.

| Batch | Hottest | Bakes? | Heap after |
|:---|:---|:---|:---|
| 15 | 16 | yes | 10, 8 |
| 10 | 10 | yes | 8, 5 |
| 8 | 8 | yes | 5, 4 |
| 5 | 5 | yes | 4, 2 |
| 5 | 4 | no | |

The result for this schedule is `0`, matching the example.

### Python Code

```python
import heapq
from typing import List


class CompleteAllBakingBatches:

    def __init__(self):
        pass

    def canBakeAllBatches(self, ovenSchedules: List[str], batchSchedules: List[str]) -> List[int]:
        results = []
        for ovens, batches in zip(ovenSchedules, batchSchedules):
            results.append(1 if self.canBakeAll(ovens, batches) else 0)
        return results

    def canBakeAll(self, ovens, batches):
        # heapq is a min heap, so heats are stored as negative numbers
        heats = [-int(heat) for heat in ovens.split(",")]
        heapq.heapify(heats)
        needs = sorted((int(need) for need in batches.split(",")), reverse=True)
        # Hardest batch first, always on the hottest oven
        for need in needs:
            hottest = -heapq.heappop(heats)
            if hottest < need:
                return False
            heapq.heappush(heats, -(hottest // 2))
        return True
```

### Complexity

For a schedule with `k` ovens and `b` batches:

- **Time:** `O(b log b + (k + b) log k)`, for the sort and the heap operations.
- **Space:** `O(k + b)`.
