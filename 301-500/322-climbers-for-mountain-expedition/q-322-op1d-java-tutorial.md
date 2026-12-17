# Climbers For Mountain Expedition in Java

#### Problem Statement
[https://codezym.com/question/322-climbers-for-mountain-expedition](https://codezym.com/question/322-climbers-for-mountain-expedition)

In a group of `k` climbers sorted by experience, the climber in position `j` (counting from 0) always has exactly `j` members below and `k - 1 - j` members above. So for a fixed group size `k`, we can check in one left to right pass whether a valid group exists, by greedily taking every climber who fits the next open position.

If a group of size `k` is possible, then every smaller size is possible too. That lets us **binary search on the group size**, which gives an `O(n log n)` solution.

---

## Approach 1: Try Every Subset

Pick any subset of climbers, keep them in experience order, and check each member's two limits.

```java
int best = 0;
for (int mask = 1; mask < (1 << n); mask++) {
    List<Integer> group = new ArrayList<>();
    for (int i = 0; i < n; i++) {
        if ((mask & (1 << i)) != 0) group.add(i);
    }
    int k = group.size();
    boolean valid = true;
    for (int j = 0; j < k; j++) {
        int c = group.get(j);
        if (lessExperienced.get(c) < j || moreExperienced.get(c) < k - 1 - j) valid = false;
    }
    if (valid) best = Math.max(best, k);
}
```

### What Is the Problem?

There are `2^n` subsets. That is already too many for `n = 30`, and `n` can be `200,000`.

We need to stop thinking about which climbers to pick, and start thinking about **how many**.

---

## Approach 2: Fix the Group Size

### Key Observation

Suppose we already know we want a group of exactly `k` climbers. Line them up by experience. The member in position `j` has:

- exactly `j` selected climbers with lower experience
- exactly `k - 1 - j` selected climbers with higher experience

So position `j` only accepts a climber with `lessExperienced >= j` and `moreExperienced >= k - 1 - j`. The requirement depends only on the position, not on who else is in the group.

### Greedy Check for One Size

Walk through the climbers from least to most experienced. Keep `chosen`, the number of climbers taken so far. The next open position is `chosen`.

- If the current climber fits position `chosen`, take them and increase `chosen`.
- Otherwise skip them.

If `chosen` reaches `k`, a group of size `k` exists.

### Why Taking the Earliest Fitting Climber Is Safe

Say some valid group uses a later climber `x` for position `j`, while an earlier climber `i` also fits position `j` and is not used. Replace `x` with `i`.

Position `j` only cares about the two limits, and `i` meets them. Climber `i` still comes after the member in position `j - 1` and before the member in position `j + 1`, so the order is unchanged. Nobody else is affected, because their positions did not change.

So if any group of size `k` exists, the greedy pass also finds one.

Trying every `k` from `n` down to `1` with this check works, but costs `O(n²)` in the worst case. We can do better.

---

## Approach 3: Binary Search on the Group Size

### Why the Answer Is Monotonic

Take a valid group of size `k` and remove any one member. Every remaining member now has the same number or fewer selected climbers below and above them. Their limits are still satisfied.

So if size `k` is possible, size `k - 1` is possible too. The possible sizes form a block `1, 2, ..., best`, and we can binary search for `best`.

Size `1` is always possible, because every limit is at least `0`. So the search runs over `[1, n]`.

### Dry Run

`lessExperienced = [0, 1, 1, 3, 2]`, `moreExperienced = [2, 2, 1, 1, 0]`

**Check k = 3**

| Climber | less | more | Position needed (below, above) | Taken? | chosen |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 0 | 2 | (0, 2) | yes | 1 |
| 2 | 1 | 2 | (1, 1) | yes | 2 |
| 3 | 1 | 1 | (2, 0) | no, less is 1 | 2 |
| 4 | 3 | 1 | (2, 0) | yes | 3 |

`chosen` reached 3, so size 3 works.

**Check k = 4**

Position 0 needs `moreExperienced >= 3`. No climber has that, so `chosen` stays `0`. Size 4 fails.

The binary search tries `mid = 3` (works), then `mid = 4` (fails), and stops at **3**.

### Java Code

```java
import java.util.*;

public class ClimbersForMountainExpedition {

    public ClimbersForMountainExpedition() {
    }

    public int maximumExpeditionSize(List<Integer> lessExperienced, List<Integer> moreExperienced) {
        // A group of size 1 always works, a group of size n is the most we can hope for
        int low = 1, high = lessExperienced.size();
        while (low < high) {
            int mid = (low + high + 1) / 2;
            if (canSelect(mid, lessExperienced, moreExperienced)) {
                low = mid;      // mid works, try bigger
            } else {
                high = mid - 1; // mid fails, so does every bigger size
            }
        }
        return low;
    }

    // Checks whether some valid group of exactly groupSize climbers exists
    boolean canSelect(int groupSize, List<Integer> lessExperienced, List<Integer> moreExperienced) {
        int chosen = 0;
        for (int i = 0; i < lessExperienced.size() && chosen < groupSize; i++) {
            int below = chosen;                 // selected climbers before this one
            int above = groupSize - 1 - chosen; // selected climbers that must come after
            if (lessExperienced.get(i) >= below && moreExperienced.get(i) >= above) {
                chosen++;
            }
        }
        return chosen == groupSize;
    }
}
```

`mid` is rounded up with `(low + high + 1) / 2`. Without the `+ 1`, the loop could keep picking `mid = low` and never finish when `low = mid` is the next step.

### Complexity

- **Time:** `O(n log n)`. The binary search makes `O(log n)` checks, and each check is one pass over the climbers.
- **Space:** `O(1)` extra space besides the input lists.
