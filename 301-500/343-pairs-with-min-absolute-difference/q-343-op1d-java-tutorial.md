# Find All Pairs With Minimum Absolute Difference in Java

#### Problem Statement
[https://codezym.com/question/343-pairs-with-min-absolute-difference](https://codezym.com/question/343-pairs-with-min-absolute-difference)

Sort the values. The two closest values are always **next to each other** in sorted order, so the smallest difference is the smallest gap between neighbours. Make one pass to find that gap, and a second pass to collect every neighbouring pair with exactly that gap. Because the array is sorted, the pairs come out already in the right order.

It runs in `O(n log n)` time because of the sort.

---

## Approach 1: Compare Every Pair

Look at all pairs, find the smallest difference, then collect the pairs that have it and sort them.

```java
long minGap = Long.MAX_VALUE;
for (int i = 0; i < n; i++) {
    for (int j = i + 1; j < n; j++) {
        minGap = Math.min(minGap, Math.abs((long) arr.get(i) - arr.get(j)));
    }
}
List<List<Integer>> result = new ArrayList<>();
for (int i = 0; i < n; i++) {
    for (int j = i + 1; j < n; j++) {
        int a = arr.get(i), b = arr.get(j);
        if (Math.abs((long) a - b) == minGap) {
            result.add(Arrays.asList(Math.min(a, b), Math.max(a, b)));
        }
    }
}
result.sort((p, q) -> Integer.compare(p.get(0), q.get(0)));
return result;
```

### What Is the Problem?

With 100,000 values there are about 5 billion pairs. That is far too slow.

---

## Approach 2: Sort and Compare Neighbours

### Key Observation

After sorting, take any two values that are **not** next to each other, say `values[i]` and `values[j]` with `j > i + 1`. The value `values[i + 1]` sits between them, so the gap `values[i + 1] - values[i]` is smaller than `values[j] - values[i]`. The values are distinct, so it is strictly smaller.

So a pair that is not neighbouring can never have the smallest difference. We only need to check the `n - 1` neighbouring pairs.

### Two Passes

1. Walk the sorted array once and find `minGap`, the smallest `values[i] - values[i - 1]`.
2. Walk it again and add `[values[i - 1], values[i]]` every time the gap equals `minGap`.

Each pair is written smaller value first, because the array is sorted. The pairs are also produced from left to right, so they are already ordered by their first value.

### Dry Run

`arr = [-8, 14, -3, 19, 7, 2]`, sorted: `[-8, -3, 2, 7, 14, 19]`

| Pair | Gap |
|:---|:---|
| -8, -3 | 5 |
| -3, 2 | 5 |
| 2, 7 | 5 |
| 7, 14 | 7 |
| 14, 19 | 5 |

`minGap = 5`, so the answer is `[[-8, -3], [-3, 2], [2, 7], [14, 19]]`.

### Will It Overflow?

With values between `-1,000,000` and `1,000,000`, gaps fit easily in an `int`. The code still subtracts in `long`. That costs nothing, and it keeps the answer right even if the values ever span the whole `int` range, where `2147483647 - (-2147483648)` would overflow an `int`.

### Java Code

```java
import java.util.*;

public class MinimumAbsDifference {

    public MinimumAbsDifference() {
    }

    public List<List<Integer>> minimumAbsDifference(List<Integer> arr) {
        int[] values = new int[arr.size()];
        for (int i = 0; i < values.length; i++) {
            values[i] = arr.get(i);
        }
        Arrays.sort(values);

        // pass 1: smallest gap between neighbours
        // long, because the gap between two ints can pass the int range
        long minGap = Long.MAX_VALUE;
        for (int i = 1; i < values.length; i++) {
            minGap = Math.min(minGap, (long) values[i] - values[i - 1]);
        }

        // pass 2: every neighbouring pair with that gap
        List<List<Integer>> result = new ArrayList<>();
        for (int i = 1; i < values.length; i++) {
            if ((long) values[i] - values[i - 1] == minGap) {
                result.add(Arrays.asList(values[i - 1], values[i]));
            }
        }
        return result;
    }
}
```

### Complexity

- **Time:** `O(n log n)` for the sort, plus two `O(n)` passes.
- **Space:** `O(n)` for the sorted copy and the result.
