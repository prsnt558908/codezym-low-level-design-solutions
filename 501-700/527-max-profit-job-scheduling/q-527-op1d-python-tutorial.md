# Maximum Profit with No Overlapping Intervals in Python

#### Problem Statement
[https://codezym.com/question/527-max-profit-job-scheduling](https://codezym.com/question/527-max-profit-job-scheduling)

For every job there are only two choices: skip it, or take it and jump to the first job that starts after it ends. If the jobs are sorted by start time, the best profit from some job onwards depends only on the jobs behind it. So we can fill in the answers from the last job to the first.


A binary search finds the job to jump to, which gives `O(n log n)`. When the start times are already sorted, the same code runs without the sorting step.

---

## Approach 1: Brute Force With Take or Skip

Sort the jobs by start time. Let `best(i)` be the most profit we can earn with the jobs `i, i + 1, ..., n - 1`.

- **Skip job `i`:** we earn `best(i + 1)`.
- **Take job `i`:** we earn its profit, and continue with the first job that starts at or after its end.


Here `start`, `end` and `profit` are lists in the sorted order.

```python
def best(i):
    if i == n:
        return 0
    skip = best(i + 1)
    # First job that can start after job i ends
    following = i + 1
    while following < n and start[following] < end[i]:
        following += 1
    take = profit[i] + best(following)
    return max(skip, take)
```

### Time Complexity

When few jobs overlap, every job doubles the number of calls. That is up to `2^n` calls, and each one may scan the list, so the time is `O(n * 2^n)`. Already `50` jobs would need about `10^15` calls.

### What Is the Problem?

The method is called for the same `i` again and again, although `best(i)` never changes. There are only `n` different values to compute.

---

## Approach 2: Fill the Answers From the Back

### Compute Each Value Once

Store the values in a list. `best[n]` is `0`, because no jobs are left. Then go from the last job to the first:

`best[i] = max(best[i + 1], profit[i] + best[following])`


Both values on the right side belong to later jobs, so they are already known. The answer is `best[0]`.

### Find the Next Job With Binary Search

The start times are sorted, so we do not have to scan for the next job. Binary search the first job whose start time is `>=` the end time of job `i`. It is `>=` and not `>`, because a job may start exactly when another one ends. In Python, `bisect_left` does exactly this.


If no such job exists, the search ends at `n`, and `best[n]` is `0`.

### Follow-up: Start Times Already Sorted

Only the start times must be sorted for this to work. End times and profits simply stay with their jobs. So `maxProfitSorted` runs these steps directly, and `maxProfit` sorts the jobs first and then calls it.

### Dry Run

Example 1: `startTime = [6, 2, 4, 2]`, `endTime = [9, 9, 6, 4]`, `profit = [30, 70, 25, 20]`.


Sorted by start time, and filled from the last job to the first:

| i | Job | Profit | Next job | Skip | Take | best[i] |
|:---|:---|:---|:---|:---|:---|:---|
| 3 | [6, 9) | 30 | none | 0 | 30 + 0 = 30 | 30 |
| 2 | [4, 6) | 25 | 3 | 30 | 25 + 30 = 55 | 55 |
| 1 | [2, 4) | 20 | 2 | 55 | 20 + 55 = 75 | 75 |
| 0 | [2, 9) | 70 | none | 75 | 70 + 0 = 70 | 75 |

The answer is `75`.

### Python Code

```python
from bisect import bisect_left
from typing import List


class MaximumProfitWithNoOverlappingIntervals:

    def __init__(self):
        pass

    def maxProfit(self, startTime: List[int], endTime: List[int], profit: List[int]) -> int:
        # Sort job numbers by start time, then bring all three lists into that order
        order = sorted(range(len(startTime)), key=lambda job: startTime[job])
        return self.maxProfitSorted([startTime[job] for job in order],
                                    [endTime[job] for job in order],
                                    [profit[job] for job in order])

    def maxProfitSorted(self, startTime: List[int], endTime: List[int], profit: List[int]) -> int:
        n = len(startTime)
        # best[i]: most profit from the jobs i, i + 1, ..., n - 1
        best = [0] * (n + 1)
        for i in range(n - 1, -1, -1):
            # First job that starts when job i ends or later, n if there is none
            following = bisect_left(startTime, endTime[i])
            best[i] = max(best[i + 1], profit[i] + best[following])
        return best[0]
```

### Complexity

- **`maxProfit`:** `O(n log n)`. Sorting takes `O(n log n)`, and each job does one binary search.
- **`maxProfitSorted`:** `O(n log n)` for the binary searches. There is no sorting.
- **Space:** `O(n)` for the sorted lists and the `best` list.
