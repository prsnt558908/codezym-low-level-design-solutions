# Count Number of Perfect Pairs in Java

#### Problem Statement
[https://codezym.com/question/349-count-perfect-pairs](https://codezym.com/question/349-count-perfect-pairs)

The two conditions look scary, but they simplify to one rule. Let `x = |a|` and `y = |b|` with `x <= y`. The pair is perfect exactly when `y <= 2x`. So we take absolute values, sort them, and for each value count how many later values are at most twice it, using two pointers.

It runs in `O(n log n)` time because of the sort.

---

## Simplifying the Conditions

The signs only decide which of `|a - b|` and `|a + b|` is which. Together they are always the pair `y - x` and `x + y`:

- If `a` and `b` have the same sign, `|a - b| = y - x` and `|a + b| = x + y`.
- If they have opposite signs, it is the other way round.

So `min(|a - b|, |a + b|) = y - x` and `max(|a - b|, |a + b|) = x + y`. The conditions become:

1. `y - x <= x`, which is `y <= 2x`.
2. `x + y >= y`, which is `x >= 0`. That is always true.

So only one rule is left: **the bigger absolute value is at most twice the smaller one.**

Check it on example 2, `[0, 0, 3, -5, 10]`. The absolute values are `0, 0, 3, 5, 10`. The good pairs are `(0, 0)` because `0 <= 0`, `(3, 5)` because `5 <= 6`, and `(5, 10)` because `10 <= 10`. The pair `(3, 10)` fails because `10 > 6`. That gives 3.

---

## Approach 1: Check Every Pair

Test both conditions for every pair of indices.

```java
long pairs = 0;
for (int i = 0; i < n; i++) {
    for (int j = i + 1; j < n; j++) {
        long a = nums.get(i), b = nums.get(j);
        long diff = Math.abs(a - b), sum = Math.abs(a + b);
        long small = Math.min(Math.abs(a), Math.abs(b));
        long big = Math.max(Math.abs(a), Math.abs(b));
        if (Math.min(diff, sum) <= small && Math.max(diff, sum) >= big) {
            pairs++;
        }
    }
}
return pairs;
```

### What Is the Problem?

With 100,000 values there are about 5 billion pairs. That is far too slow.

---

## Approach 2: Sort and Two Pointers

### Key Observation

The rule only uses absolute values, and the answer counts index pairs, so the order of the input does not matter. Sort the absolute values into `sizes`.

For a fixed `left`, the partners that work are the later values `sizes[j]` with `sizes[j] <= 2 · sizes[left]`. Since `sizes` is sorted, these form one block `left + 1 .. right - 1`, where `right` is the first index whose value is too big.

When `left` moves forward, `2 · sizes[left]` can only grow, so `right` never needs to move back. Both pointers move forward only, which makes the whole scan `O(n)`.

We also keep `right` at least `left + 1`, so we never pair a value with itself.

### Dry Run

`nums = [-4, -2, 1, 8]`, sorted absolute values `[1, 2, 4, 8]`

| left | value | limit 2x | right stops at | partners |
|:---|:---|:---|:---|:---|
| 0 | 1 | 2 | 2 (value 4) | 1 (the 2) |
| 1 | 2 | 4 | 3 (value 8) | 1 (the 4) |
| 2 | 4 | 8 | 4 (end) | 1 (the 8) |
| 3 | 8 | 16 | 4 (end) | 0 |

The answer is `3`: the pairs `(1, 2)`, `(2, 4)` and `(4, 8)`, which are `(-2, 1)`, `(-4, -2)` and `(-4, 8)` in the input.

### Will It Overflow?

Absolute values reach `10^9`, so `2 · sizes[left]` reaches `2 · 10^9`. The count of pairs reaches about `5 · 10^9`. Both are past the `int` range, so the absolute values and the count are `long`. Taking the absolute value as a `long` also avoids trouble with the most negative `int`.

### Java Code

```java
import java.util.*;

public class PerfectPairs {

    public PerfectPairs() {
    }

    public long perfectPairs(List<Integer> nums) {
        int n = nums.size();
        long[] sizes = new long[n];
        for (int i = 0; i < n; i++) {
            sizes[i] = Math.abs((long) nums.get(i));
        }
        Arrays.sort(sizes);

        // a pair works when the bigger size is at most twice the smaller
        long pairs = 0;
        int right = 0;
        for (int left = 0; left < n; left++) {
            if (right < left + 1) {
                right = left + 1;
            }
            while (right < n && sizes[right] <= 2 * sizes[left]) {
                right++;
            }
            // partners of left are indices left + 1 .. right - 1
            pairs += right - left - 1;
        }
        return pairs;
    }
}
```

### Complexity

- **Time:** `O(n log n)` for the sort, plus `O(n)` for the two pointer scan.
- **Space:** `O(n)` for the sorted absolute values.
