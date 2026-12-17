# Minimum Moves to Gather Balls in Boxes in Java

#### Problem Statement
[https://codezym.com/question/292-min-moves-gather-balls-in-boxes](https://codezym.com/question/292-min-moves-gather-balls-in-boxes)

The answer for box `i` is the sum of distances from every ball to `i`. Split it into balls on the left and balls on the right. Moving the target one box to the right makes every ball on its left one step further away, so the left cost grows by the number of balls seen so far. One sweep from the left and one from the right fill the whole answer in `O(n)`.

---

## Approach 1: Sum the Distances for Every Box

A ball at index `j` needs `|i - j|` moves to reach box `i`, and balls move independently. So for each box, add up the distances of all balls.

```java
for (int i = 0; i < n; i++) {
    int moves = 0;
    for (int j = 0; j < n; j++) {
        if (boxes.charAt(j) == '1') {
            moves += Math.abs(i - j);
        }
    }
    result.add(moves);
}
```

### What Is the Problem?

This is `O(n²)`. With `n <= 2,000` that is about 4 million steps, which still passes, but the same idea breaks quickly for larger inputs. A neighbour's answer almost gives ours, so we are repeating work.

---

## Approach 2: Two Running Sweeps

### Key Observation

Let `leftCost[i]` be the moves needed to bring every ball in boxes `0..i-1` into box `i`. Going from box `i` to box `i + 1`, each of those balls needs one more step, and the ball in box `i` itself (if any) now needs one step too. So:

```
leftCost[i + 1] = leftCost[i] + (number of balls in boxes 0..i)
```

The right side is the same idea, swept from the other end. The answer for box `i` is the left cost plus the right cost.

In code, `cost` carries the running cost and `ballsSeen` counts balls passed so far. We first add `cost` to the answer, then count the current box, then add `ballsSeen` to `cost` for the next box.

### Dry Run

`boxes = "10101"`.

| Box | Left cost | Right cost | Answer |
|:---|:---|:---|:---|
| 0 | 0 | 6 | 6 |
| 1 | 1 | 4 | 5 |
| 2 | 2 | 2 | 4 |
| 3 | 4 | 1 | 5 |
| 4 | 6 | 0 | 6 |

For box 3, the left balls sit at 0 and 2, at distances 3 and 1, so the left cost is 4. The right ball at 4 is 1 away.

### Java Code

```java
import java.util.*;

public class MinimumMovesToGatherBalls {

    public MinimumMovesToGatherBalls() {
    }

    public List<Integer> minMoves(String boxes) {
        int n = boxes.length();
        int[] answer = new int[n];

        // Left to right: cost of pulling every ball on the left into box i
        int ballsSeen = 0, cost = 0;
        for (int i = 0; i < n; i++) {
            answer[i] += cost;
            if (boxes.charAt(i) == '1') {
                ballsSeen++;
            }
            cost += ballsSeen;
        }

        // Right to left: cost of pulling every ball on the right into box i
        ballsSeen = 0;
        cost = 0;
        for (int i = n - 1; i >= 0; i--) {
            answer[i] += cost;
            if (boxes.charAt(i) == '1') {
                ballsSeen++;
            }
            cost += ballsSeen;
        }

        List<Integer> result = new ArrayList<>(n);
        for (int moves : answer) {
            result.add(moves);
        }
        return result;
    }
}
```

### Complexity

- **Time:** `O(n)`, two passes over the string.
- **Space:** `O(n)` for the answer, `O(1)` extra.
