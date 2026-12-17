# Next Bigger Number with Same Digits in Python

#### Problem Statement
[https://codezym.com/question/329-next-bigger-number-same-digits](https://codezym.com/question/329-next-bigger-number-same-digits)

This is the **next permutation** of the digits. From the right, find the first digit that is smaller than the digit after it. Swap it with the smallest bigger digit to its right, then reverse everything after it. If no such digit exists, the digits are already in their largest order and we return the number itself.

It runs in `O(d)` time, where `d` is the number of digits.

---

## Approach 1: Try Every Arrangement

Generate every arrangement of the digits and keep the smallest one that is bigger than `number`.

```python
from itertools import permutations

best = None
for arrangement in permutations(str(number)):
    value = int("".join(arrangement))
    if value > number and (best is None or value < best):
        best = value
return number if best is None else best
```

### What Is the Problem?

An 18 digit number has up to `18!` arrangements, which is more than 6 million billion. The problem also says not to do this.

---

## Approach 2: Next Permutation

### Key Observation

To get the next bigger number, we want to change the digits as far to the right as possible, because a change further left makes the number jump by more.

Look at the digits from the right. As long as they keep going up (`... 7, 4, 1` read right to left is `1, 4, 7`), that tail is already the **largest** arrangement of its digits. Nothing inside it can be rearranged into something bigger.

So we walk left until a digit is **smaller** than the one after it. Call it the **pivot**. This is the rightmost place where the number can grow.

### Three Steps

1. **Find the pivot:** the rightmost index `i` with `digits[i] < digits[i + 1]`. If there is none, return `number`.
2. **Swap:** in the tail after the pivot, find the smallest digit that is still bigger than the pivot, and swap the two. Because the tail never goes up from left to right, this is simply the **rightmost** digit bigger than the pivot.
3. **Reverse the tail:** after the swap the tail is still in descending order. Reversing it puts it in ascending order, which is its smallest arrangement.

Repeated digits need no special care. We use `>=` when looking for the pivot and `<=` when looking for the swap digit, so equal digits are skipped.

### Dry Run

`number = 230241`, digits `2 3 0 2 4 1`

| Step | Digits | Note |
|:---|:---|:---|
| Find pivot | 2 3 0 **2** 4 1 | `4 > 1` keeps going, `2 < 4` stops, pivot is the `2` at index 3 |
| Swap | 2 3 0 **4** 2 1 | rightmost digit bigger than `2` in the tail `4 1` is `4` |
| Reverse tail | 2 3 0 4 **1 2** | tail `2 1` becomes `1 2` |

Answer: `230412`.

For `144`, the pivot is `1`, it swaps with the last `4` to give `441`, and reversing the tail `41` gives `414`.

### Will It Overflow?

No. The answer has the same digits, so it also has at most 18 digits. The largest 18 digit number is smaller than the largest signed 64 bit integer, and Python integers have no limit anyway.

### Python Code

```python
class NextBiggerNumber:

    def __init__(self):
        pass

    def nextBiggerNumber(self, number: int) -> int:
        digits = list(str(number))
        n = len(digits)

        # 1. rightmost digit that is smaller than the digit after it
        pivot = n - 2
        while pivot >= 0 and digits[pivot] >= digits[pivot + 1]:
            pivot -= 1
        if pivot < 0:
            return number  # digits are already in their largest order

        # 2. rightmost digit in the tail that is bigger than the pivot
        swapWith = n - 1
        while digits[swapWith] <= digits[pivot]:
            swapWith -= 1
        digits[pivot], digits[swapWith] = digits[swapWith], digits[pivot]

        # 3. reverse the tail to make it as small as possible
        digits[pivot + 1:] = reversed(digits[pivot + 1:])
        return int("".join(digits))
```

### Complexity

- **Time:** `O(d)`, where `d ≤ 18` is the number of digits. Each step walks the digits at most once.
- **Space:** `O(d)` for the digit array.
