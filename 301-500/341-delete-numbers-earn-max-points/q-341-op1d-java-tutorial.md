# Delete Numbers to Earn Maximum Points in Java

#### Problem Statement
[https://codezym.com/question/341-delete-numbers-earn-max-points](https://codezym.com/question/341-delete-numbers-earn-max-points)

If we take one copy of a value, we should take **every** copy of it, because its neighbours `x - 1` and `x + 1` are already gone. So collect `points[v] = v * (count of v)` for every value `v`. Now the problem is: pick values so that no two picked values are next to each other, and make the total of `points` as large as possible. That is the classic **house robber** dynamic programming over the values `1 .. max`.

It runs in `O(n + M)` time, where `n` is the size of `nums` and `M` is the largest value.

---

## Why We Take All Copies or None

Say we delete one copy of `x` and earn `x`. The rule removes every `x - 1` and `x + 1`. The other copies of `x` are still there, and nothing stops us from deleting them one by one. Each of them only removes `x - 1` and `x + 1` again, which are already gone. So every extra copy is free points.

That means each distinct value is either **taken** (all copies, earning `points[v]`) or **not taken**. And two taken values can never differ by exactly `1`.

---

## Approach 1: Try Every Set of Values

Try every subset of the distinct values. Skip subsets that contain two neighbouring values, and keep the best total.

```java
// values = the distinct values, points[v] = v * (count of v)
int best = 0;
for (int mask = 0; mask < (1 << values.length); mask++) {
    int total = 0;
    boolean valid = true;
    for (int i = 0; i < values.length; i++) {
        if ((mask >> i & 1) == 0) {
            continue;
        }
        for (int j = 0; j < values.length; j++) {
            if ((mask >> j & 1) == 1 && values[j] == values[i] + 1) {
                valid = false;
            }
        }
        total += points[values[i]];
    }
    if (valid) {
        best = Math.max(best, total);
    }
}
return best;
```

### What Is the Problem?

There can be up to 10,000 distinct values, so there are up to `2^10000` subsets.

---

## Approach 2: House Robber Over the Values

### Key Observation

Lay the values out in a row `1, 2, 3, ..., M` with `points[v]` at position `v`. We want to pick positions with no two next to each other. This is exactly the house robber problem, where you rob houses on a street but can never rob two neighbours.

Values that do not appear in `nums` just have `points[v] = 0`, so they fit in the row with no special handling.

### The Two States

As we walk `v` from `1` to `M`, we keep two numbers:

- `take`: the best total for values `1 .. v` when `v` **is** taken
- `skip`: the best total for values `1 .. v` when `v` is **not** taken

The moves are:

```
take(v) = skip(v - 1) + points[v]       // v - 1 must not be taken
skip(v) = max(skip(v - 1), take(v - 1)) // v - 1 can be either
```

The answer is `max(skip, take)` after the last value.

### Dry Run

`nums = [5, 5, 5, 6, 7, 7]` gives `points[5] = 15`, `points[6] = 6`, `points[7] = 14`. Values `1` to `4` have `0` points, so both states stay `0` until `v = 5`.

| v | points[v] | take | skip |
|:---|:---|:---|:---|
| 5 | 15 | 0 + 15 = 15 | max(0, 0) = 0 |
| 6 | 6 | 0 + 6 = 6 | max(0, 15) = 15 |
| 7 | 14 | 15 + 14 = 29 | max(15, 6) = 15 |

The answer is `max(15, 29) = 29`: take all the `5`s and all the `7`s.

### Will It Overflow?

The largest possible total is `20,000 * 10,000 = 200,000,000`, which fits in a 32 bit integer.

### What If the Values Were Huge?

Here the values are at most 10,000, so an array of size `M + 1` is tiny. If values could reach a billion, we would instead sort the distinct values and walk them in order. When two neighbouring distinct values differ by more than `1`, the current value can be taken no matter what came before.

### Java Code

```java
import java.util.*;

public class DeleteNumbersToEarnMaximumPoints {

    public DeleteNumbersToEarnMaximumPoints() {
    }

    public int deleteAndEarn(List<Integer> nums) {
        int maxValue = 0;
        for (int x : nums) {
            maxValue = Math.max(maxValue, x);
        }

        // points[v] = what we earn by taking every copy of v
        int[] points = new int[maxValue + 1];
        for (int x : nums) {
            points[x] += x;
        }

        // skip = best up to v when v is not taken
        // take = best up to v when v is taken
        int skip = 0, take = 0;
        for (int v = 1; v <= maxValue; v++) {
            int newTake = skip + points[v];
            int newSkip = Math.max(skip, take);
            take = newTake;
            skip = newSkip;
        }
        return Math.max(skip, take);
    }
}
```

### Complexity

- **Time:** `O(n)` to fill `points`, plus `O(M)` for the walk over the values.
- **Space:** `O(M)` for the `points` array. The dynamic programming itself only keeps two numbers.
