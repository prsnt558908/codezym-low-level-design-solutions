# Earliest Water Tank Target Time in Java

#### Problem Statement
[https://codezym.com/question/385-earliest-water-tank-target-time](https://codezym.com/question/385-earliest-water-tank-target-time)

Water in the tank never goes down, so the total collected by minute `t` only grows as `t` grows. That makes the answer a perfect fit for binary search on the minute. For any guess `t`, the formula `max(0, min(t, e) - s + 1)` from the problem tells how much each pump has added, and one pass adds them up.

---

## Approach 1: Walk Minute by Minute

Start at minute `1` and keep adding the water of that minute until the target is met.

```java
long collected = 0;
for (long minute = 1; minute <= lastMinute; minute++) {
    for (int i = 0; i < starts.length; i++) {
        if (starts[i] <= minute && minute <= ends[i]) {
            collected++;
        }
    }
    if (collected >= targetLiters) {
        return (int) minute;
    }
}
return -1;
```

### What Is the Problem?

Minutes go up to `1,000,000,000`, and each minute looks at every pump. That is far too many steps. Since the total only grows, we can jump straight to the right minute instead.

---

## Approach 2: Binary Search on the Minute

### Water Collected by Minute t

A pump working from `s` to `e` has run for `min(t, e) - s + 1` minutes by minute `t`, or not at all if that is below `1`. Adding this over all pumps gives `waterBy(t)`. With `100,000` pumps running up to a billion minutes each, the total can reach `10^14`, so it is kept in a `long`.

### Checking If the Target Is Possible

No pump runs after the latest `endMinute`, so the tank holds the most water it ever will at that minute. If even that is below `targetLiters`, return `-1`.

### Finding the Earliest Minute

`waterBy(t)` never decreases. So search between `1` and the latest end for the smallest `t` with `waterBy(t) >= targetLiters`. If the middle minute already has enough water, the answer is at or before it. Otherwise it is after it.

### Dry Run

`pumpWindows = ["1,3", "2,5", "4,6"]`, `targetLiters = 8`

| t | pump 1-3 | pump 2-5 | pump 4-6 | total |
|:---|:---|:---|:---|:---|
| 3 | 3 | 2 | 0 | 5 |
| 4 | 3 | 3 | 1 | 7 |
| 5 | 3 | 4 | 2 | 9 |

The search settles on minute `5`, the first minute with at least `8` liters.

### Java Code

```java
import java.util.*;

public class EarliestWaterTankTargetTime {

    public EarliestWaterTankTargetTime() {
    }

    public int earliestFillMinute(List<String> pumpWindows, long targetLiters) {
        int n = pumpWindows.size();
        long[] starts = new long[n];
        long[] ends = new long[n];
        long lastMinute = 0;
        for (int i = 0; i < n; i++) {
            String[] parts = pumpWindows.get(i).split(",");
            starts[i] = Long.parseLong(parts[0]);
            ends[i] = Long.parseLong(parts[1]);
            lastMinute = Math.max(lastMinute, ends[i]);
        }
        // After the last pump stops, no more water arrives
        if (waterBy(starts, ends, lastMinute) < targetLiters) {
            return -1;
        }
        long low = 1;
        long high = lastMinute;
        while (low < high) {
            long mid = (low + high) / 2;
            if (waterBy(starts, ends, mid) >= targetLiters) {
                high = mid;
            } else {
                low = mid + 1;
            }
        }
        return (int) low;
    }

    // Liters collected by the end of minute t
    long waterBy(long[] starts, long[] ends, long t) {
        long total = 0;
        for (int i = 0; i < starts.length; i++) {
            long minutes = Math.min(t, ends[i]) - starts[i] + 1;
            if (minutes > 0) {
                total += minutes;
            }
        }
        return total;
    }
}
```

### Complexity

Let `n` be the number of pumps and `M` the latest end minute.

- **Time:** `O(n log M)`. About `30` search steps, each one pass over the pumps.
- **Space:** `O(n)` for the parsed windows.
