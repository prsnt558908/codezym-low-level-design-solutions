# Maximum Score From Numbered Balls in Java

#### Problem Statement
[https://codezym.com/question/382-max-score-from-numbered-balls](https://codezym.com/question/382-max-score-from-numbered-balls)

The best score simply takes the `removalCount` highest numbered balls overall. A tube with `k` balls offers the numbers `k, k-1, ..., 1`, and taking its top balls is the same as taking its highest numbers, so any set of top values can really be removed. The values are too many to list, so we binary search a threshold `t`: take every ball numbered above `t`, then fill the rest with balls numbered exactly `t`. Arithmetic series give the sums.

---

## Approach 1: Always Take the Biggest Top Ball

Put the top ball of every tube in a max heap. Pop the biggest, add it to the score, and push the next ball of that tube. Repeat `removalCount` times.

```java
PriorityQueue<Integer> tops = new PriorityQueue<>(Collections.reverseOrder());
tops.addAll(ballCounts);
long score = 0;
for (int move = 0; move < removalCount; move++) {
    int top = tops.poll();
    score += top;
    if (top > 1) {
        tops.add(top - 1);
    }
}
return score;
```

### What Is the Problem?

The greedy choice is right, but `removalCount` can be `2,000,000,000`. Two billion heap operations are far too slow. We need to take whole groups of balls at once.

---

## Approach 2: Binary Search the Smallest Value Taken

### Why the Greedy Order Does Not Matter

Inside one tube the numbers fall by one each step. So the balls taken from that tube are always its biggest numbers. Taking the `removalCount` biggest numbers across all tubes is therefore possible, and nothing can beat it.

### Counting Balls Above a Threshold

A tube with `count` balls has `count - t` balls numbered above `t` when `count > t`, and none otherwise. Call the total over all tubes `ballsAbove(t)`. It only goes down as `t` grows.

### Finding the Threshold

Find the smallest `t` with `ballsAbove(t) <= removalCount`. Binary search between `0` and the largest tube size works because the count is monotonic.

At that `t`:

- Every ball numbered above `t` is taken. There are `taken = ballsAbove(t)` of them.
- `ballsAbove(t - 1)` is more than `removalCount`, so there are enough balls numbered exactly `t` to fill the gap of `removalCount - taken`.

### Summing Without Loops

The balls above `t` in one tube are `t+1, t+2, ..., count`. Their sum is `sumUpTo(count) - sumUpTo(t)`, where `sumUpTo(x) = x(x+1)/2`. A tube can hold `10^9` balls, so `count · (count + 1)` is close to `10^18`. That still fits in a `long`, which is why all the math uses `long`.

### Dry Run

`ballCounts = [2, 5, 4]`, `removalCount = 7`

| t | ballsAbove(t) | at most 7? |
|:---|:---|:---|
| 1 | 1 + 4 + 3 = 8 | no |
| 2 | 0 + 3 + 2 = 5 | yes |

So `t = 2`. Above it we take `5, 4, 3` and `4, 3`, a sum of `19` from `5` balls. Two more balls numbered `2` add `4`. The score is `23`.

### Java Code

```java
import java.util.*;

public class MaximumScoreFromNumberedBalls {

    public MaximumScoreFromNumberedBalls() {
    }

    public long maximumBallScore(List<Integer> ballCounts, int removalCount) {
        // Find the smallest t such that at most removalCount balls are numbered above t
        long low = 0;
        long high = 0;
        for (int count : ballCounts) {
            high = Math.max(high, count);
        }
        while (low < high) {
            long mid = (low + high) / 2;
            if (ballsAbove(ballCounts, mid) <= removalCount) {
                high = mid;
            } else {
                low = mid + 1;
            }
        }
        long threshold = low;
        long score = 0;
        long taken = 0;
        for (int count : ballCounts) {
            if (count > threshold) {
                // Balls threshold+1 .. count from this tube
                score += sumUpTo(count) - sumUpTo(threshold);
                taken += count - threshold;
            }
        }
        // The rest are balls numbered exactly threshold
        score += (removalCount - taken) * threshold;
        return score;
    }

    long ballsAbove(List<Integer> ballCounts, long t) {
        long total = 0;
        for (int count : ballCounts) {
            if (count > t) {
                total += count - t;
            }
        }
        return total;
    }

    // 1 + 2 + ... + x
    long sumUpTo(long x) {
        return x * (x + 1) / 2;
    }
}
```

### Complexity

Let `n` be the number of tubes and `M` the largest tube.

- **Time:** `O(n log M)`. Each binary search step scans the tubes once.
- **Space:** `O(1)` extra.
