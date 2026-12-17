# Candy Jar Pickup Score in Java

#### Problem Statement
[https://codezym.com/question/387-candy-jar-pickup-score](https://codezym.com/question/387-candy-jar-pickup-score)

A max heap hands us the fullest jar on every turn, with ties broken by the smaller index. The smallest positive count looks like it needs a second structure, but it does not. Only the picked jar changes, and it is the fullest one, so the minimum can only fall to that jar's new count. One variable is enough to track it.

---

## Approach 1: Scan All Jars Every Turn

Each turn, scan the jars for the largest count (first index on ties) and for the smallest positive count.

```java
int[] jars = new int[candiesInJars.size()];
for (int i = 0; i < jars.length; i++) {
    jars[i] = candiesInJars.get(i);
}
long score = 0;
for (int pick = 0; pick < candyPicks; pick++) {
    int fullest = -1;
    int smallest = Integer.MAX_VALUE;
    for (int i = 0; i < jars.length; i++) {
        if (jars[i] > 0 && (fullest == -1 || jars[i] > jars[fullest])) {
            fullest = i;
        }
        if (jars[i] > 0) {
            smallest = Math.min(smallest, jars[i]);
        }
    }
    if (fullest == -1) {
        break;
    }
    score += jars[fullest] + smallest;
    jars[fullest]--;
}
return score;
```

### What Is the Problem?

There can be `100,000` jars and `100,000` picks, so two scans per pick add up to about `2 · 10^10` steps. We need the largest jar fast, and the smallest positive count fast.

---

## Approach 2: Max Heap Plus One Minimum Variable

### Finding the Fullest Jar

Put every non-empty jar in a heap ordered by count, biggest first, and by index, smallest first. The top of the heap is always the jar the rules say to pick. After a pick, push the jar back with one candy less, unless it is now empty. Empty jars never enter the heap, which also tells us when to stop early.

### Tracking the Smallest Positive Count

Call it `smallestPositive`. Think about what one pick can do to it.

- The picked jar had the **largest** count `c`. It now has `c - 1`.
- Every other jar is unchanged.
- If `c - 1 > 0`, the new minimum is `min(smallestPositive, c - 1)`.
- If `c - 1 == 0`, the fullest jar held a single candy. So every non-empty jar held exactly one, and the minimum is still `1` for whatever is left.

So the minimum never needs a search, only one comparison per pick.

### Dry Run

`candiesInJars = [3, 1, 5]`, `candyPicks = 4`

| Turn | Fullest jar | Smallest positive | Score | Counts after |
|:---|:---|:---|:---|:---|
| 1 | 5 (index 2) | 1 | 6 | 3, 1, 4 |
| 2 | 4 (index 2) | 1 | 5 | 3, 1, 3 |
| 3 | 3 (index 0) | 1 | 4 | 2, 1, 3 |
| 4 | 3 (index 2) | 1 | 4 | 2, 1, 2 |

The total is `19`. In turn 3 the two jars holding `3` tie, and index `0` wins.

### Java Code

```java
import java.util.*;

public class CandyJarPickupScore {

    public CandyJarPickupScore() {
    }

    public long calculateCandyScore(List<Integer> candiesInJars, int candyPicks) {
        // {count, index}: biggest count first, smaller index on ties
        PriorityQueue<long[]> jars = new PriorityQueue<>((a, b) ->
                a[0] != b[0] ? Long.compare(b[0], a[0]) : Long.compare(a[1], b[1]));
        long smallestPositive = Long.MAX_VALUE;
        for (int i = 0; i < candiesInJars.size(); i++) {
            int count = candiesInJars.get(i);
            if (count > 0) {
                jars.add(new long[] {count, i});
                smallestPositive = Math.min(smallestPositive, count);
            }
        }
        long score = 0;
        for (int pick = 0; pick < candyPicks && !jars.isEmpty(); pick++) {
            long[] top = jars.poll();
            score += top[0] + smallestPositive;
            long left = top[0] - 1;
            if (left > 0) {
                // Only this jar changed, so the minimum can only drop to its new count
                smallestPositive = Math.min(smallestPositive, left);
                jars.add(new long[] {left, top[1]});
            }
            // When left is 0 the biggest jar held 1 candy, so every other
            // non-empty jar also holds 1 and the minimum stays 1
        }
        return score;
    }
}
```

### Complexity

Let `n` be the number of jars and `k` the number of picks.

- **Time:** `O(n + k log n)`. Building the heap is `O(n)`, and each pick is one pop and at most one push.
- **Space:** `O(n)` for the heap.
