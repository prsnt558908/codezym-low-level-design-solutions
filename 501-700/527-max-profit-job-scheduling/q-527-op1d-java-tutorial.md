# Maximum Profit with No Overlapping Intervals in Java

#### Problem Statement
[https://codezym.com/question/527-max-profit-job-scheduling](https://codezym.com/question/527-max-profit-job-scheduling)

For every job there are only two choices: skip it, or take it and jump to the first job that starts after it ends. If the jobs are sorted by start time, the best profit from some job onwards depends only on the jobs behind it. So we can fill in the answers from the last job to the first.


A binary search finds the job to jump to, which gives `O(n log n)`. When the start times are already sorted, the same code runs without the sorting step.

---

## Approach 1: Brute Force With Take or Skip

Sort the jobs by start time. Let `best(i)` be the most profit we can earn with the jobs `i, i + 1, ..., n - 1`.

- **Skip job `i`:** we earn `best(i + 1)`.
- **Take job `i`:** we earn its profit, and continue with the first job that starts at or after its end.


Here `start`, `end` and `profit` are arrays in the sorted order.

```java
int best(int i) {
    if (i == n) {
        return 0;
    }
    int skip = best(i + 1);
    // First job that can start after job i ends
    int next = i + 1;
    while (next < n && start[next] < end[i]) {
        next++;
    }
    int take = profit[i] + best(next);
    return Math.max(skip, take);
}
```

### Time Complexity

When few jobs overlap, every job doubles the number of calls. That is up to `2^n` calls, and each one may scan the list, so the time is `O(n * 2^n)`. Already `50` jobs would need about `10^15` calls.

### What Is the Problem?

The method is called for the same `i` again and again, although `best(i)` never changes. There are only `n` different values to compute.

---

## Approach 2: Fill the Answers From the Back

### Compute Each Value Once

Store the values in an array. `best[n]` is `0`, because no jobs are left. Then go from the last job to the first:

`best[i] = max(best[i + 1], profit[i] + best[next])`


Both values on the right side belong to later jobs, so they are already known. The answer is `best[0]`.

### Find the Next Job With Binary Search

The start times are sorted, so we do not have to scan for `next`. Binary search the first job whose start time is `>=` the end time of job `i`. It is `>=` and not `>`, because a job may start exactly when another one ends.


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

### Java Code

```java
import java.util.*;

public class MaximumProfitWithNoOverlappingIntervals {

    public MaximumProfitWithNoOverlappingIntervals() {
    }

    public int maxProfit(List<Integer> startTime, List<Integer> endTime, List<Integer> profit) {
        // Sort job numbers by start time, then bring all three lists into that order
        List<Integer> order = new ArrayList<>();
        for (int i = 0; i < startTime.size(); i++) {
            order.add(i);
        }
        order.sort((a, b) -> Integer.compare(startTime.get(a), startTime.get(b)));
        List<Integer> sortedStart = new ArrayList<>();
        List<Integer> sortedEnd = new ArrayList<>();
        List<Integer> sortedProfit = new ArrayList<>();
        for (int job : order) {
            sortedStart.add(startTime.get(job));
            sortedEnd.add(endTime.get(job));
            sortedProfit.add(profit.get(job));
        }
        return maxProfitSorted(sortedStart, sortedEnd, sortedProfit);
    }

    public int maxProfitSorted(List<Integer> startTime, List<Integer> endTime, List<Integer> profit) {
        int n = startTime.size();
        // best[i]: most profit from the jobs i, i + 1, ..., n - 1
        int[] best = new int[n + 1];
        for (int i = n - 1; i >= 0; i--) {
            int next = firstJobFrom(startTime, endTime.get(i));
            best[i] = Math.max(best[i + 1], profit.get(i) + best[next]);
        }
        return best[0];
    }

    // Binary search: first job that starts at the given time or later, n if there is none
    int firstJobFrom(List<Integer> startTime, int time) {
        int low = 0;
        int high = startTime.size();
        while (low < high) {
            int mid = (low + high) / 2;
            if (startTime.get(mid) < time) {
                low = mid + 1;
            } else {
                high = mid;
            }
        }
        return low;
    }
}
```

### Complexity

- **`maxProfit`:** `O(n log n)`. Sorting takes `O(n log n)`, and each job does one binary search.
- **`maxProfitSorted`:** `O(n log n)` for the binary searches. There is no sorting.
- **Space:** `O(n)` for the sorted lists and the `best` array.
