# Find a Failing Pair of Tests Using Range Checks in Java

#### Problem Statement
[https://codezym.com/question/509-find-failing-test-pair](https://codezym.com/question/509-find-failing-test-pair)

Both range checks we need are monotonic, so two binary searches find the pair. Growing the range `[0, b]` can only add pairs, so the smallest `b` for which it fails is exactly the smallest second test of any pair. Then, with `b` fixed, shrinking `[a, b]` from the left can only remove pairs, so the largest `a` for which it still fails is the largest first test paired with that `b`. That is `O(log n)` range checks in total.

---

## The Range Check Itself

`hasFailingPair(start, end)` is the oracle. The constructor parses each `"a,b"` string once, and the check loops over the pairs looking for one with `start <= a` and `b <= end`. There are at most `1,000` pairs, so each check is cheap. The interesting part is how few checks `findFailingPair` needs.

---

## Approach 1: Try Every Pair of Tests

Ask the oracle about every candidate pair, in the order the tie rule prefers.

```java
for (int b = 1; b < n; b++) {
    for (int a = b - 1; a >= 0; a--) {
        if (hasFailingPair(a, b)) {
            return Arrays.asList(a, b);
        }
    }
}
return new ArrayList<>();
```

### What Is the Problem?

`hasFailingPair(a, b)` on its own is true for any range that contains a pair, not only for `[a, b]` itself, so the checks above are only correct because we go in the preferred order. Worse, with `n = 100,000` this can take about `5 · 10^9` checks. The problem asks for `O(log n)`.

---

## Approach 2: Two Binary Searches

### Step 1: The Smallest Second Test

Define `fails(b) = hasFailingPair(0, b)`.

- If `b` is smaller than every pair's second test, no pair fits and the answer is `false`.
- Once `b` reaches the smallest second test `b*`, the pair with that second test fits, since its first test is at least `0`.
- Any larger `b` keeps that pair inside the range.

So `fails` is `false, false, ..., true, true`, and the first `true` is at `b*`. Binary search over `1..n-1` finds it. The search can start at `1` because every second test is greater than its first test, which is at least `0`.

### Step 2: The Largest First Test for That `b`

Now define `fails(a) = hasFailingPair(a, b*)`.

- Any pair inside `[a, b*]` has a second test of at most `b*`. Nothing is smaller than `b*`, so it must be exactly `b*`.
- That makes `fails(a)` true exactly when some pair `[x, b*]` has `x >= a`.
- As `a` grows, that becomes harder to satisfy, so `fails` is `true, true, ..., false, false`.

The last `true` is the largest first test paired with `b*`, which is the tie rule the problem asks for. Binary search over `0..b*-1` finds it. The `mid` rounds up here so the search always moves forward when `low` stays.

### Dry Run

`n = 8`, pairs `[2,7], [0,5], [3,5]`

Step 1 over `b` in `1..7`:

| low | high | mid | hasFailingPair(0, mid) |
|:---|:---|:---|:---|
| 1 | 7 | 4 | false |
| 5 | 7 | 6 | true |
| 5 | 6 | 5 | true |

So `b = 5`. Step 2 over `a` in `0..4`:

| low | high | mid | hasFailingPair(mid, 5) |
|:---|:---|:---|:---|
| 0 | 4 | 2 | true |
| 2 | 4 | 3 | true |
| 3 | 4 | 4 | false |

So `a = 3`, and the answer is `[3, 5]` after six range checks.

### Java Code

```java
import java.util.*;

public class FailingTestPairFinder {
    int n;
    int[] firstTests;
    int[] secondTests;

    public FailingTestPairFinder(int n, List<String> failingPairs) {
        this.n = n;
        firstTests = new int[failingPairs.size()];
        secondTests = new int[failingPairs.size()];
        for (int i = 0; i < failingPairs.size(); i++) {
            String[] parts = failingPairs.get(i).split(",");
            firstTests[i] = Integer.parseInt(parts[0]);
            secondTests[i] = Integer.parseInt(parts[1]);
        }
    }

    public boolean hasFailingPair(int start, int end) {
        for (int i = 0; i < firstTests.length; i++) {
            if (start <= firstTests[i] && secondTests[i] <= end) {
                return true;
            }
        }
        return false;
    }

    public List<Integer> findFailingPair() {
        // Smallest b such that the range [0, b] fails
        int low = 1;
        int high = n - 1;
        while (low < high) {
            int mid = (low + high) / 2;
            if (hasFailingPair(0, mid)) {
                high = mid;
            } else {
                low = mid + 1;
            }
        }
        int b = low;
        // Largest a such that the range [a, b] fails
        low = 0;
        high = b - 1;
        while (low < high) {
            int mid = (low + high + 1) / 2;
            if (hasFailingPair(mid, b)) {
                low = mid;
            } else {
                high = mid - 1;
            }
        }
        return Arrays.asList(low, b);
    }
}
```

### Complexity

Let `n` be the number of tests and `p` the number of failing pairs.

- **Range checks used by `findFailingPair`:** `O(log n)`, two binary searches.
- **Time:** `O(p)` per `hasFailingPair`, so `O(p log n)` for `findFailingPair`. The constructor is `O(p)`.
- **Space:** `O(p)` for the parsed pairs.
