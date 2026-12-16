# Reach the Last Index with Minimum Jumps in Java

#### Problem Statement
[https://codezym.com/question/313-reach-last-index-with-min-jumps](https://codezym.com/question/313-reach-last-index-with-min-jumps)

The core idea is to think about **how far we can reach**, instead of trying every possible path.

For `canJump`, we walk from left to right and remember just one number: the farthest index we can reach so far. If we ever stand on an index that is beyond this farthest point, we are stuck.

For `jump`, we use the same idea, but we group the indexes into rounds. Round 1 has every index we can reach with 1 jump, round 2 has every new index we can reach with 2 jumps, and so on. The round that covers the last index is the answer.

We will start with a simple solution that tries every jump, see why it is slow, and then improve it to a greedy solution that looks at each index only once.

---

## Approach 1: Try Every Jump

### canJump

Keep a `reachable` array. Index `0` is reachable. For every reachable index `i`, mark every index from `i + 1` to `i + nums.get(i)` as reachable.

```java
boolean[] reachable = new boolean[n];
reachable[0] = true;

for (int i = 0; i < n; i++) {
    if (!reachable[i]) continue;
    int maxReach = Math.min(n - 1, i + nums.get(i));
    for (int next = i + 1; next <= maxReach; next++) {
        reachable[next] = true;
    }
}

return reachable[n - 1];
```

### jump

Keep a `minJumps` array, where `minJumps[i]` is the smallest number of jumps needed to land on index `i`. From every index, try every jump and update the indexes where it lands.

```java
int[] minJumps = new int[n];
Arrays.fill(minJumps, Integer.MAX_VALUE);
minJumps[0] = 0;

for (int i = 0; i < n; i++) {
    if (minJumps[i] == Integer.MAX_VALUE) continue; // not reachable
    int maxReach = Math.min(n - 1, i + nums.get(i));
    for (int next = i + 1; next <= maxReach; next++) {
        minJumps[next] = Math.min(minJumps[next], minJumps[i] + 1);
    }
}

return minJumps[n - 1];
```

### What Is the Problem?

From every index we may loop over almost every index after it.

- **Time:** `O(n²)`. For `n = 10,000` that is up to 50 million updates.
- **Space:** `O(n)` for the extra array.

Most of this work is repeated. The same indexes get marked or updated again and again, even when we already know everything we need about them.

---

## Approach 2: Greedy, Track the Farthest Reach

### Key Observation

The reachable indexes always form **one continuous block** that starts at index `0`.

Why? If we can land on index `j`, we jumped there from some index `i` before it. A shorter jump from the same `i` lands on any index between `i + 1` and `j`. So every index before `j` is reachable too.

This means we never need an array of reachable indexes. One number is enough: the **farthest index reachable so far**.

### canJump

Walk through the list from left to right.

- If the current index `i` is greater than `farthest`, we can never stand on it. Return `false`.
- Otherwise, update `farthest = max(farthest, i + nums.get(i))`.
- As soon as `farthest` covers the last index, return `true`.

### jump: Think in Rounds

Start at index `0`. Every index we can land on with one jump forms round 1. Every new index we can land on from round 1 with one more jump forms round 2. And so on.

Because reachable indexes form a continuous block, each round is also a continuous range of indexes. So two numbers are enough:

- `currentEnd`: the last index of the current round.
- `farthest`: the farthest index the next round can reach, using any index seen so far.

We scan the list. When `i` reaches `currentEnd`, the current round is fully explored. To go further we must take one more jump, so `jumps` goes up by one and the next round ends at `farthest`.

The loop stops before the last index, because once we stand on it we do not need to jump again. We can also stop early as soon as `currentEnd` covers the last index.

### Dry Run

`nums = [1, 3, 2, 1, 1]`, last index is `4`.

| i | nums[i] | farthest | i == currentEnd? | jumps | currentEnd |
|:---:|:---:|:---:|:---:|:---:|:---:|
| start | - | 0 | - | 0 | 0 |
| 0 | 1 | 1 | yes | 1 | 1 |
| 1 | 3 | 4 | yes | 2 | 4 (covers the last index, stop) |

Answer: `2`. Jump from index `0` to index `1`, then from index `1` to index `4`.

For `canJump` with `nums = [2, 0, 0, 1]`, `farthest` becomes `2` at index `0` and stays `2`. At index `3` we have `3 > 2`, so the answer is `false`.

### Java Code

```java
import java.util.*;

public class JumpGame {

    public JumpGame() {
    }

    /**
     * Returns true if the last index can be reached from index 0.
     * We only track the farthest index that we can reach so far.
     */
    public boolean canJump(List<Integer> nums) {
        int lastIndex = nums.size() - 1;
        int farthest = 0;

        for (int i = 0; i <= lastIndex; i++) {
            // We can never stand on an index that is beyond our farthest reach
            if (i > farthest) {
                return false;
            }
            farthest = Math.max(farthest, i + nums.get(i));
            if (farthest >= lastIndex) {
                return true;
            }
        }
        return true;
    }

    /**
     * Returns the minimum number of jumps needed to reach the last index.
     * Indexes are explored round by round: round k holds every index
     * that we can reach with exactly k jumps.
     */
    public int jump(List<Integer> nums) {
        int lastIndex = nums.size() - 1;
        int jumps = 0;
        int currentEnd = 0; // last index of the current round
        int farthest = 0;   // farthest index the next round can reach

        for (int i = 0; i < lastIndex; i++) {
            farthest = Math.max(farthest, i + nums.get(i));

            // Every index of the current round is explored,
            // so we must take one more jump to go further
            if (i == currentEnd) {
                jumps++;
                currentEnd = farthest;
                if (currentEnd >= lastIndex) {
                    break;
                }
            }
        }
        return jumps;
    }
}
```

### Complexity

- **Time:** `O(n)` for both methods. Each index is visited at most once.
- **Space:** `O(1)`. We only keep a few integer variables.

**Why `int` is enough:** `i + nums.get(i)` is at most `9,999 + 100,000`, which easily fits in an `int`.
