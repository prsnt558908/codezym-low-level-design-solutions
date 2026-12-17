# Count Valid Cleanup Plans in Java

#### Problem Statement
[https://codezym.com/question/378-count-valid-cleanup-plans](https://codezym.com/question/378-count-valid-cleanup-plans)

Every rule only looks at one number: how many residents join. So instead of picking residents, pick the group size `k`. Once `k` is fixed, each resident has at most one choice that works, so there is at most one plan of size `k`. That plan exists exactly when the residents forced to join number `k` and nobody is stuck. Counting the sizes that pass gives the answer in one pass.

---

## Approach 1: Try Every Plan

Each resident joins or stays home, so there are `2^n` plans. Check each one against the rules.

```java
int n = companionNeeds.size();
int plans = 0;
for (int mask = 0; mask < (1 << n); mask++) {
    int joiners = Integer.bitCount(mask);
    boolean valid = true;
    for (int i = 0; i < n && valid; i++) {
        int need = companionNeeds.get(i);
        boolean joins = (mask >> i & 1) == 1;
        valid = joins ? joiners - 1 >= need : joiners < need;
    }
    if (valid) {
        plans++;
    }
}
return plans;
```

### What Is the Problem?

With `n` up to `100,000`, `2^n` plans can never be listed. We need to see why almost all of them fail without looking at them.

---

## Approach 2: Fix the Number of Joiners

### What One Resident Can Do

Say exactly `k` residents join, and look at resident `i` with need `c`.

- **Joining** needs at least `c` other joiners. The other joiners number `k - 1`, so this needs `c <= k - 1`, which is `c < k`.
- **Staying home** needs `k < c`.

So for a fixed `k`:

| Need `c` | Joining works | Staying works | Result |
|:---|:---|:---|:---|
| `c < k` | yes | no | must join |
| `c > k` | no | yes | must stay home |
| `c == k` | no | no | no plan of size `k` |

Nobody ever has a free choice. That is why there is at most one plan for each `k`.

### When Size k Works

The plan of size `k` is valid when:

1. No resident has need exactly `k`.
2. The residents who must join, those with need below `k`, number exactly `k`. Otherwise the group does not have size `k` after all.

### Counting Quickly

Store `needCount[v]`, the number of residents with need `v`. Walk `k` from `0` to `n` and keep `needBelow`, the number of residents with need smaller than `k`. Check the two conditions, then add `needCount[k]` to `needBelow` before moving to the next `k`. Needs are smaller than `n`, so the array has `n + 1` slots.

### Dry Run

`companionNeeds = [0, 2, 2, 4, 6, 6, 6]`

| k | needBelow | needCount[k] | Valid? |
|:---|:---|:---|:---|
| 0 | 0 | 1 | no, someone needs 0 |
| 1 | 1 | 0 | yes |
| 2 | 1 | 2 | no |
| 3 | 3 | 0 | yes |
| 4 | 3 | 1 | no |
| 5 | 4 | 0 | no, 4 is not 5 |
| 6 | 4 | 3 | no |
| 7 | 7 | 0 | yes |

The answer is `3`, the plans with `1`, `3` and `7` joiners.

### Java Code

```java
import java.util.*;

public class CountValidCleanupPlans {

    public CountValidCleanupPlans() {
    }

    public int countValidCleanupPlans(List<Integer> companionNeeds) {
        int n = companionNeeds.size();
        // needCount[v] = how many residents need exactly v companions
        int[] needCount = new int[n + 1];
        for (int need : companionNeeds) {
            needCount[need]++;
        }
        int plans = 0;
        int needBelow = 0; // residents whose need is smaller than k
        for (int k = 0; k <= n; k++) {
            // Exactly k joiners works only when the forced joiners number k
            // and nobody is stuck with need equal to k
            if (needBelow == k && needCount[k] == 0) {
                plans++;
            }
            needBelow += needCount[k];
        }
        return plans;
    }
}
```

### Complexity

- **Time:** `O(n)`.
- **Space:** `O(n)` for the count array.
