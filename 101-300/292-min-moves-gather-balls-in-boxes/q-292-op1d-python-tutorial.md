# Minimum Moves to Gather Balls in Boxes in Python

#### Problem Statement
[https://codezym.com/question/292-min-moves-gather-balls-in-boxes](https://codezym.com/question/292-min-moves-gather-balls-in-boxes)

The answer for box `i` is the sum of distances from every ball to `i`. Split it into balls on the left and balls on the right. Moving the target one box to the right makes every ball on its left one step further away, so the left cost grows by the number of balls seen so far. One sweep from the left and one from the right fill the whole answer in `O(n)`.

---

## Approach 1: Sum the Distances for Every Box

A ball at index `j` needs `|i - j|` moves to reach box `i`, and balls move independently. So for each box, add up the distances of all balls.

```python
for i in range(n):
    moves = sum(abs(i - j) for j in range(n) if boxes[j] == '1')
    result.append(moves)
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

### Python Code

```python
from typing import List


class MinimumMovesToGatherBalls:

    def __init__(self):
        pass

    def minMoves(self, boxes: str) -> List[int]:
        n = len(boxes)
        answer = [0] * n

        # Left to right: cost of pulling every ball on the left into box i
        ballsSeen = cost = 0
        for i in range(n):
            answer[i] += cost
            if boxes[i] == '1':
                ballsSeen += 1
            cost += ballsSeen

        # Right to left: cost of pulling every ball on the right into box i
        ballsSeen = cost = 0
        for i in range(n - 1, -1, -1):
            answer[i] += cost
            if boxes[i] == '1':
                ballsSeen += 1
            cost += ballsSeen

        return answer
```

### Complexity

- **Time:** `O(n)`, two passes over the string.
- **Space:** `O(n)` for the answer, `O(1)` extra.
