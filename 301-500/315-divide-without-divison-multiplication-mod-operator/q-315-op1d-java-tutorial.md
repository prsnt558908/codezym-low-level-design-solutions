# Divide Two Numbers Without Division, Multiplication or Modulus in Java

#### Problem Statement
[https://codezym.com/question/315-divide-without-divison-multiplication-mod-operator](https://codezym.com/question/315-divide-without-divison-multiplication-mod-operator)

Division is just repeated subtraction. The answer to `22 / 7` is "how many times can we take 7 away from 22".

Subtracting one copy of the divisor at a time is far too slow for big numbers. So we subtract big chunks instead: 2 copies, 4 copies, 8 copies and so on. We build these chunks with the left shift operator `<<`, which doubles a number without using `*`.

The two digits after the decimal point come from the same idea we use in school long division: multiply the remainder by 10 (again with shifts) and see how many times the divisor fits.

We will start with plain repeated subtraction, see why it is slow, and then improve it.

---

## Step 0: Handle the Sign Separately

The sign and the size of the answer are two separate problems.

- The answer is negative when exactly one of the two numbers is negative.
- After noting the sign, we work only with positive values.

There is one trap. `Math.abs(-2147483648)` does not fit in an `int`. So we convert both numbers to `long` before taking the absolute value.

```java
boolean negative = (dividend < 0) != (divisor < 0);
long a = Math.abs((long) dividend);
long b = Math.abs((long) divisor);
```

---

## Approach 1: Subtract One Divisor at a Time

Keep subtracting `b` from `a` while it fits, and count the subtractions.

```java
long quotient = 0;
while (a >= b) {
    a -= b;
    quotient++;
}
// a is now the remainder
```

### What Is the Problem?

The loop runs once for every unit of the answer.

For `divide(-2147483648, 1)` the answer is `2147483648`, so the loop runs over 2 billion times. That is much too slow.

---

## Approach 2: Subtract Doubled Chunks Using Bit Shifts

### Key Observation

Every whole number can be written as a sum of powers of two. For example `13 = 8 + 4 + 1`.

So the quotient is also a sum of powers of two. Instead of subtracting `b` one at a time, we try to subtract `b << 31`, then `b << 30`, and so on down to `b << 0`.

`b << k` means `b` doubled `k` times, which is `b` times `2^k`. Shifts are bitwise operations, so they are allowed.

If `b << k` still fits into `a`, we subtract it and add `1 << k` to the quotient. Going from the largest shift to the smallest makes sure each power of two is used at most once.

```java
long quotient = 0;
for (int shift = 31; shift >= 0; shift--) {
    if ((b << shift) <= a) {
        a -= b << shift;
        quotient += 1L << shift;
    }
}
```

Shift 31 is enough because `a` is at most `2^31`. Since `b` is at most `2^31` too, `b << 31` is at most `2^62`, which still fits in a `long`.

### The Two Fractional Digits

After the loop, `a` holds the remainder, which is smaller than `b`.

In long division we would now write a `0` next to the remainder (multiply it by 10) and see how many times `b` fits. That count is the next digit. It is always between 0 and 9, so a small subtraction loop is enough.

Multiplying by 10 is done with shifts: `10 * x = 8 * x + 2 * x = (x << 3) + (x << 1)`.

To get the second digit, we take away what the first digit used up and repeat.

We stop after two digits. Since we never look at the third digit, the answer is truncated and never rounded.

### Building the Output String

- Put a `-` in front only if the answer is negative **and** something non-zero was produced. This avoids `"-0"`, for example in `divide(-1, 1000)`.
- If the second digit is not zero, print both digits.
- Else if only the first digit is not zero, print just that digit. This turns `1.50` into `1.5`.
- Else print no decimal point at all.

### Dry Run

`divide(22, 7)`

| Step | Work | a | quotient |
|:---:|:---|:---:|:---:|
| start | `a = 22`, `b = 7` | 22 | 0 |
| shift 2 | `7 << 2 = 28` does not fit | 22 | 0 |
| shift 1 | `7 << 1 = 14` fits | 8 | 2 |
| shift 0 | `7 << 0 = 7` fits | 1 | 3 |
| digit 1 | `1 * 10 = 10`, 7 fits once | 10 - 7 = 3 | 3 |
| digit 2 | `3 * 10 = 30`, 7 fits 4 times | | 3 |

Digits are `1` and `4`, so the answer is `"3.14"`.

### Java Code

```java
public class DivideWithoutOperators {

    public DivideWithoutOperators() {
    }

    /**
     * Divides dividend by divisor using only addition, subtraction,
     * comparisons and bit shifts. Keeps at most two fractional digits,
     * truncated toward zero.
     */
    public String divide(int dividend, int divisor) {
        if (dividend == 0) {
            return "0";
        }

        // The answer is negative when exactly one input is negative
        boolean negative = (dividend < 0) != (divisor < 0);

        // Work with positive values in long, so that -2147483648 fits after negation
        long a = Math.abs((long) dividend);
        long b = Math.abs((long) divisor);

        // Integer part: subtract the biggest shifted copy of b that still fits
        long quotient = 0;
        for (int shift = 31; shift >= 0; shift--) {
            if ((b << shift) <= a) {
                a -= b << shift;
                quotient += 1L << shift;
            }
        }

        // a is now the remainder. Get two more digits like long division.
        int firstDigit = nextDigit(a, b);
        a = timesTen(a) - digitTimes(b, firstDigit);
        int secondDigit = nextDigit(a, b);

        StringBuilder result = new StringBuilder();
        if (negative && (quotient > 0 || firstDigit > 0 || secondDigit > 0)) {
            result.append('-');
        }
        result.append(quotient);

        // Skip trailing zeroes and the decimal point when they are not needed
        if (secondDigit > 0) {
            result.append('.').append(firstDigit).append(secondDigit);
        } else if (firstDigit > 0) {
            result.append('.').append(firstDigit);
        }
        return result.toString();
    }

    /** Returns 10 * value using shifts: 8 * value + 2 * value. */
    long timesTen(long value) {
        return (value << 3) + (value << 1);
    }

    /** Returns digit * b by adding b to itself (digit is at most 9). */
    long digitTimes(long b, int digit) {
        long total = 0;
        for (int i = 0; i < digit; i++) {
            total += b;
        }
        return total;
    }

    /** Counts how many times b fits into 10 * remainder. Always 0 to 9. */
    int nextDigit(long remainder, long b) {
        long value = timesTen(remainder);
        int digit = 0;
        while (value >= b) {
            value -= b;
            digit++;
        }
        return digit;
    }
}
```

### Complexity

- **Time:** `O(1)`. The shift loop always runs 32 times, and each fractional digit needs at most 9 subtractions.
- **Space:** `O(1)`. We only keep a few numbers.

**Why `long` is needed:** `-2147483648` has no positive `int` partner, and `b << 31` can be as large as `2^62`. Both fit comfortably in a `long`.
