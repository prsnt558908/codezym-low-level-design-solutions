# Maximum Demolition Profit in Java

#### Problem Statement
[https://codezym.com/question/371-max-demolition-profit](https://codezym.com/question/371-max-demolition-profit)

Each operation removes two buildings, and demolition stops at one building for an odd count or two for an even count. So the buildings left standing always form one block of fixed size, and any position of that block can be reached. The collected value is the total minus the block, so the answer is the total minus the smallest sum of such a block.

---

## Approach 1: Try Every Sequence of Operations

Let `best(l, r)` be the best value from the row `l..r-1`. Try the three operations and recurse.

```java
int best(int l, int r) {
    if (r - l <= 2) {
        return 0;
    }
    int takeFront = v[l] + v[l + 1] + best(l + 2, r);
    int takeBack = v[r - 1] + v[r - 2] + best(l, r - 2);
    int takeBoth = v[l] + v[r - 1] + best(l + 1, r - 1);
    return Math.max(takeFront, Math.max(takeBack, takeBoth));
}
```

### What Is the Problem?

Even with memoization there are `O(n²)` states, and `n` can be `100,000`. That is about `10^10` states.

---

## Approach 2: Pick the Block That Stays

### How Many Buildings Stay

Every operation removes exactly two buildings, and the crew must keep going while more than two remain. So with `n` buildings, the row ends with `2` buildings when `n` is even and `1` when `n` is odd. Call that number `left`. The buildings that stay are always next to each other, because only the two ends are ever removed.

### Every Block Position Is Reachable

Say we want the block that starts at index `start`. Then `start` buildings must go from the front and `back = n - left - start` from the back, and `start + back` is even.

- If both are even, remove the front ones two at a time and the back ones two at a time.
- If both are odd, use one "first and last" operation, and then both counts are even.

So any block of `left` consecutive buildings can be the one that stays.

### Turning It Into a Minimum

Every building outside the block is collected, so the value is `total - blockSum`. To make that as large as possible, pick the block with the smallest sum. With `left` at most `2`, that is a simple scan.

When `n` is `1` or `2`, the block is the whole row and the answer is `0`, which matches the rule that nothing is demolished.

### Dry Run

`buildingValues = [5, -4, 8, 1, -2, 6]`. The total is `14` and `n` is even, so two neighbours stay.

| Block | Sum |
|:---|:---|
| 5, -4 | 1 |
| -4, 8 | 4 |
| 8, 1 | 9 |
| 1, -2 | -1 |
| -2, 6 | 4 |

The smallest block sum is `-1`, so the answer is `14 - (-1) = 15`.

### Java Code

```java
import java.util.*;

public class MaximumDemolitionProfit {

    public MaximumDemolitionProfit() {
    }

    public int maximumDemolitionProfit(List<Integer> buildingValues) {
        int n = buildingValues.size();
        // Demolition always stops with 2 buildings left for an even count and 1 for an odd count
        int left = n % 2 == 0 ? 2 : 1;
        int total = 0;
        for (int value : buildingValues) {
            total += value;
        }
        int smallestKept = Integer.MAX_VALUE;
        for (int start = 0; start + left <= n; start++) {
            int kept = 0;
            for (int i = start; i < start + left; i++) {
                kept += buildingValues.get(i);
            }
            smallestKept = Math.min(smallestKept, kept);
        }
        // Every building outside the kept block is collected
        return total - smallestKept;
    }
}
```

### Complexity

- **Time:** `O(n)`, since the block has at most two buildings.
- **Space:** `O(1)` extra space.

The total is at most `100,000 · 10,000 = 10^9` in size, which fits in a 32-bit integer.
