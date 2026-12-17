# Possible Final Sensor Readings in Python

#### Problem Statement
[https://codezym.com/question/369-possible-final-sensor-readings](https://codezym.com/question/369-possible-final-sensor-readings)

A reading can be the last one standing exactly when it is smaller than every reading before it, or larger than every reading after it. A beginning cleanup can then wipe out its left side, or an ending cleanup can wipe out its right side, and the other side can always be handled too. Two linear scans, one for prefix minima and one for suffix maxima, mark every such reading.

---

## Approach 1: Explore Every Sequence

Start from the full list and apply every possible cleanup, remembering the sequences already seen. Every single reading that shows up as a whole sequence can be the last reading left.

```python
stack = [tuple(readings)]
seen = {tuple(readings)}
while stack:
    current = stack.pop()
    if len(current) == 1:
        finals.add(current[0])
    for j in range(1, len(current) + 1):
        for nxt in ((min(current[:j]),) + current[j:],
                    current[:len(current) - j] + (max(current[len(current) - j:]),)):
            if nxt not in seen:
                seen.add(nxt)
                stack.append(nxt)
```

### What Is the Problem?

The number of reachable sequences grows very fast, and each one offers up to `2n` moves. It only works for a handful of readings, while `n` can be `200,000`.

---

## Approach 2: Prefix Minima and Suffix Maxima

### When a Reading Can Survive

Call reading `i` a prefix minimum if it is smaller than everything before it, and a suffix maximum if it is larger than everything after it.

**If reading `i` is a prefix minimum,** a beginning cleanup on positions `0` to `i` keeps only reading `i`. If nothing is on its right, we are done. Otherwise let `M` be the largest reading on its right.

- If `M` is larger than reading `i`, an ending cleanup on the right part leaves `[reading i, M]`, and a beginning cleanup on both keeps the smaller one, which is reading `i`.
- If `M` is smaller, reading `i` is larger than everything after it, so one ending cleanup on the whole sequence keeps it.

**If reading `i` is a suffix maximum,** the same steps work in mirror image.

### When It Cannot Survive

Suppose reading `i` is neither. Then some reading `a` before it is smaller and some reading `b` after it is larger. Any beginning cleanup either stops before `i`, which keeps something no larger than `a` on its left, or covers `i`, which keeps something smaller than reading `i` and removes `i`. An ending cleanup works the same way with `b` on the right. So there is always a smaller reading on the left and a larger reading on the right while `i` is alive, and `i` can never be alone.

### Dry Run

`readings = [7, 12, 3, 15, 5, 9]`.

| i | Reading | Prefix min? | Suffix max? | Mark |
|:---|:---|:---|:---|:---|
| 0 | 7 | yes | no | 1 |
| 1 | 12 | no | no | 0 |
| 2 | 3 | yes | no | 1 |
| 3 | 15 | no | yes | 1 |
| 4 | 5 | no | no | 0 |
| 5 | 9 | no | yes | 1 |

The answer is `"101101"`.

### Python Code

```python
from typing import List


class PossibleFinalReadings:

    def __init__(self):
        pass

    def possibleFinalReadings(self, readings: List[int]) -> str:
        n = len(readings)
        possible = [False] * n
        # A reading smaller than everything before it can survive a beginning cleanup
        smallest = float("inf")
        for i in range(n):
            if readings[i] < smallest:
                smallest = readings[i]
                possible[i] = True
        # A reading larger than everything after it can survive an ending cleanup
        largest = float("-inf")
        for i in range(n - 1, -1, -1):
            if readings[i] > largest:
                largest = readings[i]
                possible[i] = True
        return "".join("1" if p else "0" for p in possible)
```

### Complexity

- **Time:** `O(n)` for two scans and building the string.
- **Space:** `O(n)` for the marks and the result.
