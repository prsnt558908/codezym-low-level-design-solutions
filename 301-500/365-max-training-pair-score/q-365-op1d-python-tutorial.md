# Maximum Training Pair Score in Python

#### Problem Statement
[https://codezym.com/question/365-max-training-pair-score](https://codezym.com/question/365-max-training-pair-score)

Every pair scores its smaller ability. Sort the abilities and pair neighbours: positions `0` and `1`, then `2` and `3`, and so on. The score is the sum of the values at even positions. This works because the smallest student always scores as a learner, and pairing them with the next smallest wastes the least.

---

## Approach 1: Try Every Pairing

Pick the first unpaired student, try every partner for them, and recurse on the rest.

```python
def best(left):
    if not left:
        return 0
    result = 0
    for j in range(1, len(left)):
        rest = left[1:j] + left[j + 1:]
        result = max(result, min(left[0], left[j]) + best(rest))
    return result
```

### What Is the Problem?

There are `(n - 1) · (n - 3) · ... · 1` pairings. For `n = 100,000` that is far beyond any time limit.

---

## Approach 2: Sort and Pair Neighbours

### Key Observation

In any pair, the learner must be the student with the smaller ability, so a pair scores `min(a, b)`.

Look at the weakest student. Whoever they are paired with, the pair scores exactly their ability. Now suppose they are paired with someone other than the second weakest, while the second weakest is paired with some `x`. Swap partners so the two weakest are together and the first partner goes with `x`. The pair of the two weakest still scores the weakest ability. The other pair now scores `min(firstPartner, x)`, which is at least the second weakest ability, so it is never worse than before. So pairing the two weakest together is always safe.

Remove them and repeat. That is exactly pairing neighbours in sorted order.

### Result

After sorting, the learners sit at positions `0, 2, 4, ...`, and the answer is the sum of those values.

### Dry Run

`abilities = [11, 4, 7, 3, 9, 5]`.

Sorted: `[3, 4, 5, 7, 9, 11]`.

| Pair | Learner |
|:---|:---|
| (3, 4) | 3 |
| (5, 7) | 5 |
| (9, 11) | 9 |

The score is `3 + 5 + 9 = 17`.

### Python Code

```python
from typing import List


class MaximumTrainingPairScore:

    def __init__(self):
        pass

    def maximumTrainingPairScore(self, abilities: List[int]) -> int:
        ordered = sorted(abilities)
        # Neighbours in sorted order form the pairs, and the smaller one is the learner
        return sum(ordered[0::2])
```

### Complexity

- **Time:** `O(n log n)` for sorting.
- **Space:** `O(n)` for the sorted copy.

The total can reach `50,000 · 10^9`, so it is kept in a 64-bit integer.
