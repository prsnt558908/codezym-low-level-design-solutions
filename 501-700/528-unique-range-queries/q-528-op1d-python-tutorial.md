# Check Array Ranges for Unique Values in Python

#### Problem Statement
[https://codezym.com/question/528-unique-range-queries](https://codezym.com/question/528-unique-range-queries)

For a single range, put its values into a set and stop at the first value that is already there.


For many ranges, that would read the same numbers over and over. Instead, find for every index the earliest start from which a range ending there has no repeats. One pass with a dictionary gives all these starts, and then each query is a single comparison.

---

## Single Range: Use a Set

A set holds each value only once. Go from `start` to `end`, and if a value is already in the set, the range has a repeat.

```python
seen = set()
for i in range(start, end + 1):
    if nums[i] in seen:
        return False
    seen.add(nums[i])
return True
```

This takes `O(k)` time for a range of `k` values. That is the best we can do for one range, because every value may need a look.

---

## Follow-up: Multiple Ranges

### Approach 1: Check Every Range on Its Own

We could call `isRangeUnique` for every range. But one range can cover all `100,000` numbers, and there can be `100,000` ranges. That is up to `10^10` steps, and long ranges that overlap read the same numbers again and again.

### Approach 2: Earliest Start for Every End

For each index `i`, let `earliestStart[i]` be the smallest start for which the range `[start, i]` has only unique values.


If a range that ends at `i` has no repeats, then a shorter range with the same end has none either. So all starts from `earliestStart[i]` up to `i` are fine, and all smaller starts are not. This gives a very simple test:

`[start, end]` is unique exactly when `start >= earliestStart[end]`

### Fill the List in One Pass

Move from index `i - 1` to `i`. The only new value is `nums[i]`, so there are two things to respect.

- **Old repeats:** everything that blocked the range ending at `i - 1` still blocks it, so the start cannot be smaller than `earliestStart[i - 1]`.
- **A new repeat:** if `nums[i]` was last seen at index `j`, the range must start after `j`.


Take the larger of the two:

`earliestStart[i] = max(earliestStart[i - 1], j + 1)`


A dictionary from each value to its last index gives us `j`. Only the last index matters, because starting after it also leaves out all older copies.

### Dry Run

`nums = [7, 4, 1, 4, 8]`

| i | nums[i] | Last seen at | earliestStart[i] |
|:---|:---|:---|:---|
| 0 | 7 | never | 0 |
| 1 | 4 | never | 0 |
| 2 | 1 | never | 0 |
| 3 | 4 | 1 | 2 |
| 4 | 8 | never | 2 |

- Range `1,3`: `earliestStart[3]` is `2`, and `1 >= 2` is false. The answer is `False`.
- Range `2,4`: `earliestStart[4]` is `2`, and `2 >= 2` is true. The answer is `True`.
- Range `0,2`: `earliestStart[2]` is `0`, and `0 >= 0` is true. The answer is `True`.

### Python Code

```python
class CheckArrayRangesForUniqueValues:

    def __init__(self):
        pass

    def isRangeUnique(self, nums: list[int], start: int, end: int) -> bool:
        seen = set()
        for i in range(start, end + 1):
            if nums[i] in seen:
                return False
            seen.add(nums[i])
        return True

    def checkRanges(self, nums: list[int], ranges: list[str]) -> list[bool]:
        # earliestStart[i]: smallest start for which the range [start, i] has no repeats
        earliestStart = []
        # Value -> index where it was seen last
        lastIndex = {}
        start = 0
        for i, value in enumerate(nums):
            if value in lastIndex:
                # Older repeats still count, so the start never moves back
                start = max(start, lastIndex[value] + 1)
            earliestStart.append(start)
            lastIndex[value] = i
        result = []
        for text in ranges:
            first, last = map(int, text.split(","))
            result.append(first >= earliestStart[last])
        return result
```

### Complexity

Let `n` be the size of `nums` and `q` the number of ranges.

- **`isRangeUnique`:** `O(k)` time and space for a range of `k` values.
- **`checkRanges`:** `O(n + q)` time. Preparing the list takes `O(n)`, and each range takes `O(1)`.
- **Space for `checkRanges`:** `O(n)` for the list and the dictionary.
