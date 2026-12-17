# Third Maximum Distinct Number in List in Python

#### Problem Statement
[https://codezym.com/question/306-third-max-in-list](https://codezym.com/question/306-third-max-in-list)

Keep the three largest **distinct** values seen so far in three slots, `first`, `second` and `third`. Each new value is skipped if it equals one of them, otherwise it is slotted in and the smaller ones shift down. One pass with constant work per value gives `O(n)`. The slots start as `None` rather than as the smallest integer, because the smallest integer itself can appear in the list.

---

## Approach 1: Sort the Distinct Values

Put the values in a set, sort them in descending order and pick the third.

```python
distinct = sorted(set(nums), reverse=True)
return distinct[2] if len(distinct) >= 3 else distinct[0]
```

### What Is the Problem?

It is correct and short, but sorting costs `O(n log n)`, and the problem asks for `O(n)`. We only care about three values, so sorting everything is more than we need.

---

## Approach 2: Three Slots in One Pass

### Updating the Slots

For each `value`:

- If it equals `first`, `second` or `third`, skip it. Duplicates count once.
- If `first` is empty or `value > first`: shift `second` to `third`, `first` to `second`, and put `value` in `first`.
- Else if `second` is empty or `value > second`: shift `second` to `third` and put `value` in `second`.
- Else if `third` is empty or `value > third`: put `value` in `third`.

At the end, return `third` if it was filled, otherwise `first`.

### Why Not Start From the Smallest Integer?

A common trick is to start all three slots at `Integer.MIN_VALUE`. That breaks for `[1, 2, -2147483648]`: the third value really is `-2147483648`, but it would look like an empty slot and we would wrongly return `2`. Empty markers avoid that.

### Dry Run

`nums = [9, 2, 9, 6, 6, 1]`.

| Value | first | second | third |
|:---|:---|:---|:---|
| 9 | 9 | empty | empty |
| 2 | 9 | 2 | empty |
| 9 | skipped | | |
| 6 | 9 | 6 | 2 |
| 6 | skipped | | |
| 1 | 9 | 6 | 2 |

`third = 2`, so the answer is `2`.

### Python Code

```python
from typing import List


class ThirdMaximumDistinctNumber:

    def __init__(self):
        pass

    def thirdMax(self, nums: List[int]) -> int:
        # The three largest distinct values seen so far, None while not found yet
        first = second = third = None
        for value in nums:
            if value == first or value == second or value == third:
                continue
            if first is None or value > first:
                first, second, third = value, first, second
            elif second is None or value > second:
                second, third = value, second
            elif third is None or value > third:
                third = value
        return first if third is None else third
```

### Complexity

- **Time:** `O(n)`.
- **Space:** `O(1)`.
