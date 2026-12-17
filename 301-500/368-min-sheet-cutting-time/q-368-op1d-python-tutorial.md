# Minimum Sheet Cutting Time in Python

#### Problem Statement
[https://codezym.com/question/368-min-sheet-cutting-time](https://codezym.com/question/368-min-sheet-cutting-time)

A laser that cuts `m` sheets needs `m` cutting seconds and `m - 1` cooling seconds, so the total time is `2m - 1` where `m` is the largest load on any laser. Sort sheets from hardest to easiest. The `i + 1` hardest sheets can only go to lasers rated at least the grade of sheet `i`, so some laser must take at least `ceil((i + 1) / strongLasers)` of them. The largest of these lower bounds is reachable, and it gives the answer directly.

---

## Approach 1: Try Every Assignment

Give each sheet to some laser that can cut it, and keep the assignment with the smallest largest load.

```python
def assign(sheet, load):
    if sheet == len(sheets):
        self.best = min(self.best, 2 * max(load) - 1)
        return
    for laser in range(len(lasers)):
        if lasers[laser] >= sheets[sheet]:
            load[laser] += 1
            assign(sheet + 1, load)
            load[laser] -= 1
```

### What Is the Problem?

There are up to `lasers^sheets` assignments, which is hopeless for `100,000` sheets.

---

## Approach 2: Count Strong Lasers for the Hardest Sheets

### Time From the Load

If the busiest laser cuts `m` sheets, it works `m` seconds and cools `m - 1` times between them. All lasers run in parallel, so the time is `2m - 1`. Minimizing time is the same as minimizing the largest load `m`.

### A Lower Bound for Each Prefix of Hard Sheets

Sort the sheets from hardest to easiest. Let `strongLasers` be the number of lasers rated at least the grade of sheet `i`. Every one of the `i + 1` hardest sheets needs one of those lasers, so some laser cuts at least

```
ceil((i + 1) / strongLasers)
```

sheets. If `strongLasers` is `0`, that sheet cannot be cut at all and the answer is `-1`.

### The Bound Is Reachable

Let `m` be the largest of these bounds. Hand the sheets out from hardest to easiest, giving each one to the strongest laser that still has fewer than `m` sheets. When sheet `i` arrives, the `strongLasers` lasers that can cut it hold `m · strongLasers >= i + 1` slots in total. Only the `i` harder sheets used any of them, so a free slot is always left. So every sheet gets a laser and no laser takes more than `m`.

### Dry Run

`sheetGrades = [12, 12, 12, 12, 2, 2]`, `laserRatings = [12, 5, 5]`.

| i | Grade | Strong lasers | Bound |
|:---|:---|:---|:---|
| 0 | 12 | 1 | 1 |
| 1 | 12 | 1 | 2 |
| 2 | 12 | 1 | 3 |
| 3 | 12 | 1 | 4 |
| 4 | 2 | 3 | 2 |
| 5 | 2 | 3 | 2 |

The largest bound is `m = 4`, so the time is `2 · 4 - 1 = 7`.

### Python Code

```python
from typing import List


class MinimumSheetCuttingTime:

    def __init__(self):
        pass

    def minimumCuttingTime(self, sheetGrades: List[int], laserRatings: List[int]) -> int:
        sheets = sorted(sheetGrades, reverse=True)
        lasers = sorted(laserRatings, reverse=True)
        sheetsPerLaser = 0
        strongLasers = 0
        # Walk the sheets from hardest to easiest
        for i, grade in enumerate(sheets):
            # Count lasers whose rating is at least this grade
            while strongLasers < len(lasers) and lasers[strongLasers] >= grade:
                strongLasers += 1
            if strongLasers == 0:
                return -1
            # The i + 1 hardest sheets can only go to these lasers
            needed = (i + strongLasers) // strongLasers
            sheetsPerLaser = max(sheetsPerLaser, needed)
        # m sheets on one laser take m cutting seconds and m - 1 cooling seconds
        return 2 * sheetsPerLaser - 1
```

### Complexity

- **Time:** `O(s log s + l log l)` for sorting sheets and lasers. The scan is linear.
- **Space:** `O(s + l)` for the sorted copies.
