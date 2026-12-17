# Next Bigger Number with Same Digits in Java

#### Problem Statement
[https://codezym.com/question/329-next-bigger-number-same-digits](https://codezym.com/question/329-next-bigger-number-same-digits)

This is the **next permutation** of the digits. From the right, find the first digit that is smaller than the digit after it. Swap it with the smallest bigger digit to its right, then reverse everything after it. If no such digit exists, the digits are already in their largest order and we return the number itself.

It runs in `O(d)` time, where `d` is the number of digits.

---

## Approach 1: Try Every Arrangement

Generate every arrangement of the digits and keep the smallest one that is bigger than `number`.

```java
// permutations(digits) yields every arrangement of the digits
long best = Long.MAX_VALUE;
for (String arrangement : permutations(Long.toString(number))) {
    long value = Long.parseLong(arrangement);
    if (value > number) {
        best = Math.min(best, value);
    }
}
return best == Long.MAX_VALUE ? number : best;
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

No. The answer has the same digits, so it also has at most 18 digits. The largest 18 digit number is smaller than the largest `long`.

### Java Code

```java
public class NextBiggerNumber {

    public NextBiggerNumber() {
    }

    public long nextBiggerNumber(long number) {
        char[] digits = Long.toString(number).toCharArray();
        int n = digits.length;

        // 1. rightmost digit that is smaller than the digit after it
        int pivot = n - 2;
        while (pivot >= 0 && digits[pivot] >= digits[pivot + 1]) {
            pivot--;
        }
        if (pivot < 0) {
            return number; // digits are already in their largest order
        }

        // 2. rightmost digit in the tail that is bigger than the pivot
        int swapWith = n - 1;
        while (digits[swapWith] <= digits[pivot]) {
            swapWith--;
        }
        char temp = digits[pivot];
        digits[pivot] = digits[swapWith];
        digits[swapWith] = temp;

        // 3. reverse the tail to make it as small as possible
        for (int left = pivot + 1, right = n - 1; left < right; left++, right--) {
            temp = digits[left];
            digits[left] = digits[right];
            digits[right] = temp;
        }
        return Long.parseLong(new String(digits));
    }
}
```

### Complexity

- **Time:** `O(d)`, where `d ≤ 18` is the number of digits. Each step walks the digits at most once.
- **Space:** `O(d)` for the digit array.
