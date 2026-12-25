# Two Sum With One or All Pairs in Python

#### Problem Statement
[https://codezym.com/question/311-two-sum-one-or-all-pairs](https://codezym.com/question/311-two-sum-one-or-all-pairs)

For every number there is only one value that completes the pair: `target - number`. So we do not have to try all the other numbers. We only ask a dictionary whether this value exists, and at which index.


To find one pair, the dictionary stores one index per value. To find all pairs, it stores the list of all indexes of a value, because every repeated value gives more pairs.

---

## Approach 1: Check Every Pair

Two loops go through all pairs `i < j`.

```python
result = []
for i in range(len(nums)):
    for j in range(i + 1, len(nums)):
        if nums[i] + nums[j] == target:
            result.append(f"{i},{j}")
return result
```

The pairs even come out in the right order. For `twoSum` we could return the first pair we find.

### What Is the Problem?

This takes `O(n^2)` time. `10,000` numbers have about 50 million pairs, and usually only a few of them have the right sum.

---

## Approach 2: Ask a Dictionary for the Missing Value

### One Pair

Go through the list once, and remember every value with its index in a dictionary. For each number, first look for `target - number` in the dictionary.

- **It is there:** return the stored index and the current index. The stored one was seen earlier, so it is always the smaller one.
- **It is not there:** store the current number and go on.


The order matters: look first, store later. Otherwise a single `6` would find itself when the target is `12`.

### All Pairs

One index per value is not enough here. In `[2, 2, 2, 2]` with target `4`, every index forms a pair with every other index.


So first build a dictionary from each value to the list of all its indexes. Then go through the numbers again. For index `i`, take the list of `target - nums[i]`, and add a pair for every index `j` in this list that is bigger than `i`.


The check `j > i` does two jobs. Every pair is added only once, and no element is paired with itself.


Sorting is not needed. `i` only goes up, and the indexes in every list go up too, so the pairs are already in the right order.

### Dry Run

`twoSumAll(nums = [4, 1, 5, 3, 3, 7, -1], target = 6)`


The dictionary is `4: [0]`, `1: [1]`, `5: [2]`, `3: [3, 4]`, `7: [5]`, `-1: [6]`.

| i | nums[i] | Missing value | Its indexes | New pairs |
|:---|:---|:---|:---|:---|
| 0 | 4 | 2 | none | none |
| 1 | 1 | 5 | 2 | `1,2` |
| 2 | 5 | 1 | 1 | none, 1 is before 2 |
| 3 | 3 | 3 | 3, 4 | `3,4` |
| 4 | 3 | 3 | 3, 4 | none |
| 5 | 7 | -1 | 6 | `5,6` |
| 6 | -1 | 7 | 5 | none |

The answer is `["1,2", "3,4", "5,6"]`.

### Python Code

```python
class TwoSumPairs:

    def __init__(self):
        pass

    def twoSum(self, nums: list[int], target: int) -> list[int]:
        # Value -> index where it was seen
        seenAt = {}
        for j, value in enumerate(nums):
            missing = target - value
            if missing in seenAt:
                return [seenAt[missing], j]
            # Store it after the check, so a number never finds itself
            seenAt[value] = j
        return []  # never happens, there is always one pair

    def twoSumAll(self, nums: list[int], target: int) -> list[str]:
        # Value -> all its indexes, smallest first
        indexes = {}
        for i, value in enumerate(nums):
            indexes.setdefault(value, []).append(i)
        result = []
        for i, value in enumerate(nums):
            for j in indexes.get(target - value, []):
                # Smaller indexes already had their turn
                if j > i:
                    result.append(f"{i},{j}")
        return result
```

### Complexity

Let `n` be the size of the list and `p` the number of pairs in the answer.

- **`twoSum`:** `O(n)` time and space.
- **`twoSumAll`:** `O(n + p)` time. Every pair is looked at twice, once from each of its two indexes. The dictionary needs `O(n)` space.


If all numbers are equal, `p` itself can be about `n^2 / 2`. No method can be faster than writing down its own answer.
