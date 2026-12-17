# All Unique Combinations That Sum Up to Target Number in Java

#### Problem Statement
[https://codezym.com/question/301-unique-combinations-sum-to-target](https://codezym.com/question/301-unique-combinations-sum-to-target)

Sort the candidates, then backtrack while only allowing picks from the **current index onward**. That rule makes every combination nondecreasing, so each one is built exactly once and duplicates never appear. Because the search tries smaller values first, the combinations also come out already in the required lexicographic order. Stopping as soon as a value overshoots the remaining target keeps the search small.

---

## Approach 1: Try Every Sequence, Then Remove Duplicates

Pick any candidate at every step until the sum reaches the target, then sort each found sequence and put it in a set.

```java
void search(int remaining, List<Integer> path, Set<List<Integer>> found) {
    if (remaining == 0) {
        List<Integer> copy = new ArrayList<>(path);
        Collections.sort(copy);
        found.add(copy);                 // the same multiset arrives many times
        return;
    }
    for (int value : candidates) {       // any value, in any order
        if (value <= remaining) {
            path.add(value);
            search(remaining - value, path, found);
            path.remove(path.size() - 1);
        }
    }
}
```

### What Is the Problem?

The same combination is found many times in different orders. `2,2,4` is also reached as `2,4,2` and `4,2,2`. The number of orderings grows very fast with the length, so most of the work is wasted, and we still need one more sort of the set at the end.

---

## Approach 2: Backtracking in Nondecreasing Order

### Key Observation

A combination is a multiset. If we always build it in nondecreasing order, each multiset has exactly **one** way to be built. So the recursion takes a `start` index and only picks candidates at `start` or later. Picking index `i` again is allowed (reuse), but going back to an earlier index is not.

### Pruning

Candidates are sorted ascending. If `sorted[i]` is already bigger than the remaining target, every later value is too, so we `break` out of the loop instead of trying them.

### Why the Output Is Already Sorted

At every level the loop tries values from small to large. So all combinations whose next value is smaller are produced before those with a larger next value. That is exactly lexicographic order by integer values. Two valid combinations can never be prefixes of each other, because all values are positive and both sum to the same target.

### Dry Run

`candidates = [2, 4, 5]`, `target = 8`.

| Path | Remaining | Action |
|:---|:---|:---|
| 2 | 6 | go deeper |
| 2, 2 | 4 | go deeper |
| 2, 2, 2 | 2 | go deeper |
| 2, 2, 2, 2 | 0 | record `2,2,2,2` |
| 2, 2, 4 | 0 | record `2,2,4` |
| 2, 4 | 2 | 4 and 5 overshoot, back up |
| 4, 4 | 0 | record `4,4` |
| 5 | 3 | 5 overshoots, back up |

The result is `["2,2,2,2", "2,2,4", "4,4"]`.

### Java Code

```java
import java.util.*;

public class CombinationSum {

    public CombinationSum() {
    }

    public List<String> combinationSum(List<Integer> candidates, int target) {
        List<Integer> sorted = new ArrayList<>(candidates);
        Collections.sort(sorted);
        List<String> result = new ArrayList<>();
        build(sorted, 0, target, new ArrayList<>(), result);
        return result;
    }

    // Only picks candidates from index start onward, so every combination stays nondecreasing
    void build(List<Integer> sorted, int start, int remaining, List<Integer> chosen, List<String> result) {
        if (remaining == 0) {
            StringBuilder text = new StringBuilder();
            for (int i = 0; i < chosen.size(); i++) {
                if (i > 0) {
                    text.append(',');
                }
                text.append(chosen.get(i));
            }
            result.add(text.toString());
            return;
        }
        for (int i = start; i < sorted.size(); i++) {
            int value = sorted.get(i);
            // Sorted ascending, so every later value overshoots too
            if (value > remaining) {
                break;
            }
            chosen.add(value);
            build(sorted, i, remaining - value, chosen, result);
            chosen.remove(chosen.size() - 1);
        }
    }
}
```

### Complexity

- **Time:** proportional to the number of search paths, which is small for `target <= 40` because of the nondecreasing rule and the early `break`. Each recorded combination also costs its length to turn into a string.
- **Space:** `O(target)` for the recursion depth and the current path, plus the output.
