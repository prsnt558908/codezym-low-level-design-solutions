# Target Sum Symbol Assignments in Java

#### Problem Statement
[https://codezym.com/question/302-target-sum-symbol-assignments](https://codezym.com/question/302-target-sum-symbol-assignments)

Split the numbers into a plus group with sum `P` and a minus group with sum `M`. Then `P - M = target` and `P + M = total`, so `P = (total + target) / 2`. Counting symbol assignments becomes counting subsets that add up to `P`, which is a classic 0/1 knapsack count in `O(n · P)` time.

---

## Approach 1: Try Every Symbol Assignment

Each number gets `+` or `-`, so recurse over both choices and count the paths that end at `target`.

```java
int count(int index, int sum) {
    if (index == nums.size()) {
        return sum == target ? 1 : 0;
    }
    int value = nums.get(index);
    return count(index + 1, sum + value) + count(index + 1, sum - value);
}
```

### What Is the Problem?

There are `2^n` assignments. With `n = 20` that is about a million, which is borderline but survivable here. It does not scale, and it ignores the fact that the sums are small (at most 1,000).

---

## Approach 2: Count Subsets With Sum P

### The Algebra

Every assignment splits `nums` into a plus group (sum `P`) and a minus group (sum `M`).

```
P - M = target
P + M = total
=> 2P = total + target
```

So an assignment is valid exactly when its plus group sums to `P = (total + target) / 2`. Two quick checks first:

- If `|target| > total`, even putting every symbol the same way cannot reach it, so the answer is `0`.
- If `total + target` is odd, `P` is not a whole number, so the answer is `0`.

### The Count Table

`ways[s]` is the number of subsets seen so far that add up to `s`. Start with `ways[0] = 1` (the empty subset). For each value, update `s` from `P` **down** to `value`:

```
ways[s] += ways[s - value]
```

Going downwards makes sure each value is used at most once in a subset.

### Zeros Count Twice

A `0` can go in the plus group or the minus group without changing any sum. The update `ways[s] += ways[s - 0]` doubles every entry, which is exactly that. So `[0, 0, 3]` with target `3` gives `4`.

### Dry Run

`nums = [2, 1, 1]`, `target = 2`. `total = 4`, so `P = 3`.

| After value | ways[0] | ways[1] | ways[2] | ways[3] |
|:---|:---|:---|:---|:---|
| start | 1 | 0 | 0 | 0 |
| 2 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 1 |
| 1 | 1 | 2 | 2 | 2 |

`ways[3] = 2`, matching `+2+1-1` and `+2-1+1`.

### Java Code

```java
import java.util.*;

public class TargetSumSymbolAssignments {

    public TargetSumSymbolAssignments() {
    }

    public int findTargetSumWays(List<Integer> nums, int target) {
        int total = 0;
        for (int value : nums) {
            total += value;
        }
        // The plus group P must satisfy 2 * P = total + target
        if (Math.abs(target) > total || (total + target) % 2 != 0) {
            return 0;
        }
        int plusSum = (total + target) / 2;
        // ways[s] = number of ways to choose a plus group adding up to s
        int[] ways = new int[plusSum + 1];
        ways[0] = 1;
        for (int value : nums) {
            for (int s = plusSum; s >= value; s--) {
                ways[s] += ways[s - value];
            }
        }
        return ways[plusSum];
    }
}
```

### Complexity

- **Time:** `O(n · P)`, at most `20 · 1,000` updates.
- **Space:** `O(P)`.
