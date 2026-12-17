# Schedule Jobs with Minimum Difficulty in Java

#### Problem Statement
[https://codezym.com/question/350-min-difficulty-job-schedule](https://codezym.com/question/350-min-difficulty-job-schedule)

Use dynamic programming over days. Let `best[i]` be the least total difficulty for finishing the first `i` jobs in the days planned so far. To plan one more day ending after job `i - 1`, try every start `j` for that day. Its cost is `best[j]` plus the hardest job in `j .. i - 1`, and walking `j` backwards lets us keep that maximum as we go.

It runs in `O(d · n²)` time, where `n` is the number of jobs and `d` the number of days.

---

## Approach 1: Try Every Way to Split

A schedule is just a choice of `d - 1` cut points between jobs. Try every choice and add up the daily maximums.

```java
// cuts = sorted positions 1 .. n-1 where a new day starts
int best = Integer.MAX_VALUE;
for (int[] cuts : chooseCuts(n - 1, days - 1)) {
    int total = 0, start = 0;
    for (int k = 0; k <= cuts.length; k++) {
        int end = k < cuts.length ? cuts[k] : n;
        int hardest = 0;
        for (int i = start; i < end; i++) {
            hardest = Math.max(hardest, jobDifficulty.get(i));
        }
        total += hardest;
        start = end;
    }
    best = Math.min(best, total);
}
return best;
```

### What Is the Problem?

There are `C(n - 1, d - 1)` ways to cut. With 300 jobs and 10 days that is about `10^18`.

---

## Approach 2: Dynamic Programming Over Days

### Key Observation

Look at the **last** day of a schedule. It covers some jobs `j .. n - 1`, and the days before it cover jobs `0 .. j - 1` in `d - 1` days. The best way to do those earlier jobs does not depend on what happens on the last day. So we can solve smaller problems first and build on them.

### State

After planning `day` days, `best[i]` is the least total difficulty for doing exactly the first `i` jobs in those days, or infinity if that is impossible.

- Before any day, `best[0] = 0` and every other entry is infinity.
- For a new day that ends after job `i - 1` and starts at job `j`:

```
next[i] = min over j of ( best[j] + max(jobs[j .. i - 1]) )
```

After `d` days, the answer is `best[n]`.

### Keeping the Maximum Cheaply

For a fixed `i`, walk `j` from `i - 1` down to the smallest allowed start. Each step adds one more job to the front of today's group, so the running `hardest` is just `max(hardest, jobs[j])`. No extra loop is needed.

### Skipping Impossible States

Every day needs at least one job. So after `day` days at least `day` jobs are done, and at least `days - day` jobs must still be left for the remaining days. We only fill `next[i]` for `day <= i <= n - (days - day)`, and `j` never goes below `day - 1`.

If there are fewer jobs than days, no schedule exists and we return `-1` straight away.

### Why Not Give Each Day Its Hardest Job Alone?

A tempting greedy is to put the biggest jobs on days of their own. That fails because a big job can **hide** other jobs for free. In example 1, `[6, 5, 4, 3, 2, 1]` with 2 days, putting the first five jobs on day one costs only `6`, since `6` already covers `5, 4, 3, 2`. The best second day is the single job `1`. Separating the big jobs would only add more large daily maximums.

### Dry Run

`jobs = [7, 1, 7, 1, 7, 1]`, `days = 3`

After day 1, `best[i]` is the maximum of the first `i` jobs: `best[1..4] = 7, 7, 7, 7` (only `i <= 4` is allowed, since 2 days must remain).

Day 2, a few entries (allowed `i` is `2 .. 5`):

| i | Best start j | Today's jobs | Value |
|:---|:---|:---|:---|
| 2 | 1 | [1] | 7 + 1 = 8 |
| 3 | 2 | [7] | 7 + 7 = 14 |
| 5 | 4 | [7] | 7 + 7 = 14 |

Day 3, `i = 6`: the best start is `j = 5` with today's job `[1]`, giving `14 + 1 = 15`. The answer is `15`.

### Java Code

```java
import java.util.*;

public class MinimumDifficultyJobSchedule {

    public MinimumDifficultyJobSchedule() {
    }

    public int minimumDifficulty(List<Integer> jobDifficulty, int days) {
        int n = jobDifficulty.size();
        if (n < days) {
            return -1;
        }
        int infinity = Integer.MAX_VALUE / 2;

        // best[i] = least total for doing the first i jobs in the days so far
        int[] best = new int[n + 1];
        Arrays.fill(best, infinity);
        best[0] = 0;

        for (int day = 1; day <= days; day++) {
            int[] next = new int[n + 1];
            Arrays.fill(next, infinity);
            // today ends after job i - 1, and earlier days need day - 1 jobs at least
            for (int i = day; i <= n - (days - day); i++) {
                int hardest = 0;
                // today covers jobs j .. i - 1
                for (int j = i - 1; j >= day - 1; j--) {
                    hardest = Math.max(hardest, jobDifficulty.get(j));
                    if (best[j] < infinity) {
                        next[i] = Math.min(next[i], best[j] + hardest);
                    }
                }
            }
            best = next;
        }
        return best[n];
    }
}
```

### Complexity

- **Time:** `O(d · n²)`. For each day, every end `i` tries up to `n` starts `j`. That is at most about 900,000 steps.
- **Space:** `O(n)`. We only keep the previous day's `best` row and the new one.
