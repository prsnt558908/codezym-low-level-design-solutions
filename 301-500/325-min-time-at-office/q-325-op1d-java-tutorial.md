# Minimum Time at the Office After Skipping Meetings in Java

#### Problem Statement
[https://codezym.com/question/325-min-time-at-office](https://codezym.com/question/325-min-time-at-office)

The solution has two layers.

First, for each day on its own, we work out the fewest hours needed if we skip `s` of that day's meetings, for every `s` from `0` to `k`. The skipped meetings should always come from the two ends of the day, so we only try keeping a block of consecutive meetings.

Then we share the `k` skips across the days with a **knapsack style dynamic programming** table: `best[s]` is the least total time for the days seen so far when exactly `s` skips are used.

---

## Approach 1: Try Every Set of Skipped Meetings

Pick up to `k` meetings from the whole schedule, skip them, and add up each day's time.

```java
// meetings = every (day, hour) pair that holds a meeting
// for each subset of up to k meetings to skip:
//     total = sum over days of (last attended hour - first attended hour + 1)
//     answer = Math.min(answer, total)
```

### What Is the Problem?

The schedule can hold `200 × 200 = 40,000` meetings, and we may skip up to `200` of them. The number of ways to choose them is astronomically large.

---

## Why Greedy Skipping Fails

A tempting idea is to skip one meeting at a time, always the one that saves the most hours right now.

Take `k = 2` with these two days:

- Day A `"10010000000"`: meetings at hours 0 and 3, so 4 hours.
- Day B `"11000000011"`: meetings at hours 0, 1, 9 and 10, so 11 hours.

The greedy first skips a meeting on Day A, because that saves 3 hours while any single skip on Day B saves only 1. Its second skip saves 1 more hour. The total becomes `0 + 11 = 11`.

The best plan spends both skips on Day B. Skipping hours 0 and 1 leaves only hours 9 and 10, so Day B takes 2 hours. The total is `4 + 2 = 6`.

A skip can look useless alone and be very useful together with a second one. We need to look at every way of splitting the skips.

---

## Approach 2: Per Day Cost, Then Knapsack Over Days

### Step 1: Cost of One Day for Each Number of Skips

List the hours of a day's meetings in order, for example `[0, 1, 9, 10]`. The day lasts from the first attended meeting to the last one.

Skipping a meeting in the middle never shortens the day. Only meetings at the two ends can move the first or last hour. So if we skip `s` meetings, the attended ones are a block of `keep = total - s` **consecutive meetings** from the list.

So `dayCost[s]` is the smallest `meetings[last] - meetings[first] + 1` over all blocks of `keep` consecutive meetings. When `keep <= 0`, every meeting is skipped and the cost is `0`.

### Step 2: Share the Skips Across Days

Let `best[used]` be the least total time of the days seen so far when exactly `used` skips have been spent. Before any day, `best[used] = 0` for every `used`.

For a new day with costs `dayCost`, build the next table:

`next[used + skip] = min(next[used + skip], best[used] + dayCost[skip])`

for every `used` and `skip` with `used + skip <= k`.

After the last day, the answer is the smallest value in `best`, because we may use **at most** `k` skips.

### Dry Run

`schedule = ["1000001", "0011100", "0100010"]`, `k = 3`

Cost of each day for 0, 1, 2 and 3 skips:

| Day | Meetings | dayCost |
|:---:|:---|:---|
| 1 | 0, 6 | 7, 1, 0, 0 |
| 2 | 2, 3, 4 | 3, 2, 1, 0 |
| 3 | 1, 5 | 5, 1, 0, 0 |

The table `best` for 0, 1, 2 and 3 skips used:

| After day | best |
|:---:|:---|
| 1 | 7, 1, 0, 0 |
| 2 | 10, 4, 3, 2 |
| 3 | 15, 9, 5, 4 |

For example, after day 2 with 1 skip: either skip on day 2 (`7 + 2 = 9`) or on day 1 (`1 + 3 = 4`). The smaller one is `4`.

The smallest value at the end is **4**.

### Java Code

```java
import java.util.*;

public class MinimumTimeAtTheOffice {

    public MinimumTimeAtTheOffice() {
    }

    public int getMinimumTime(List<String> schedule, int k) {
        // best[s] = least total hours for the days seen so far using exactly s skips
        int[] best = new int[k + 1];

        for (String day : schedule) {
            int[] dayCost = costForEachSkipCount(day, k);
            int[] next = new int[k + 1];
            Arrays.fill(next, Integer.MAX_VALUE);
            for (int used = 0; used <= k; used++) {
                for (int skip = 0; used + skip <= k; skip++) {
                    next[used + skip] = Math.min(next[used + skip], best[used] + dayCost[skip]);
                }
            }
            best = next;
        }

        // at most k skips, so take the best over every count
        int answer = Integer.MAX_VALUE;
        for (int value : best) {
            answer = Math.min(answer, value);
        }
        return answer;
    }

    // dayCost[s] = fewest hours on this day when s of its meetings are skipped
    int[] costForEachSkipCount(String day, int k) {
        List<Integer> meetings = new ArrayList<>();
        for (int hour = 0; hour < day.length(); hour++) {
            if (day.charAt(hour) == '1') {
                meetings.add(hour);
            }
        }

        int total = meetings.size();
        int[] dayCost = new int[k + 1];
        for (int skip = 0; skip <= k; skip++) {
            int keep = total - skip;
            if (keep <= 0) {
                dayCost[skip] = 0; // every meeting skipped, no time at the office
                continue;
            }
            // attend a block of keep consecutive meetings, skip the rest at the two ends
            int least = Integer.MAX_VALUE;
            for (int first = 0; first + keep - 1 < total; first++) {
                int last = first + keep - 1;
                least = Math.min(least, meetings.get(last) - meetings.get(first) + 1);
            }
            dayCost[skip] = least;
        }
        return dayCost;
    }
}
```

`dayCost` is computed for every `s` up to `k`, even when a day has fewer meetings. Those extra entries are simply `0`, which keeps the merge loop free of special cases.

### Complexity

Let `n` be the number of days and `m` the hours per day.

- **Time:** `O(n × (k × m + k²))`. For each day, finding the best block for each `s` takes `O(m)`, and merging into the table takes `O(k²)`. With all limits at 200 this is about 16 million simple steps.
- **Space:** `O(k + m)` for the table and one day's meeting list.
