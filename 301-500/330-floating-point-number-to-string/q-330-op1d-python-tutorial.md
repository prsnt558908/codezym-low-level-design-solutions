# Floating-Point Number to String in Python

#### Problem Statement
[https://codezym.com/question/330-floating-point-number-to-string](https://codezym.com/question/330-floating-point-number-to-string)

Multiply the size of the number by `10^precision` **once**, using exact arithmetic, and cut off what is after the decimal point. This gives one whole number that holds every digit we need. Then split it into the integer part and the fraction part, and write each part out digit by digit with plain arithmetic.

The sign is handled on its own: write `-` only when `num < 0`, which is false for `-0.0`.

---

## Approach 1: Peel Off One Digit at a Time With Float Math

The textbook way is to take the integer part, then repeatedly multiply the leftover fraction by 10 and take the next digit.

```python
value = abs(num)
integerPart = int(value)
fraction = value - integerPart
# ... write integerPart, then '.'
for _ in range(precision):
    fraction *= 10              # rounded every time
    digit = int(fraction)
    result.append(chr(ord("0") + digit))
    fraction -= digit
```

### What Is the Problem?

Every multiplication and subtraction on a `float` is rounded to the nearest `float`. These small errors can change a digit.

Take `0.7`. A 32 bit float cannot hold `0.7` exactly. The value really stored is `0.699999988079...`. The problem says to use the stored value, so with precision 1 the answer is `"0.6"`.

In Python there is a second trap. A Python `float` is 64 bit, so `0.7` is never rounded to the 32 bit value at all. Then `0.7 * 10` gives exactly `7.0`, and the loop prints `"0.7"`. We must first turn the input into the real 32 bit value, and then avoid rounding errors while pulling out the digits.

---

## Approach 2: Scale Once, Exactly, Then Write the Digits

### Key Observation

A 32 bit float has a 24 bit mantissa. `10^6` needs about 20 bits. So the exact product of a 32 bit float and `10^precision` always fits in the 53 bit mantissa of a `double`, and a Python `float` is such a `double`. The product is exact, and truncating it gives exactly the digits we want.

For `0.7` and precision 1, `0.699999988... × 10 = 6.99999988...`, which truncates to `6`, giving `"0.6"` as required.

### Steps

1. If `num < 0`, start the result with `-`. Since `-0.0 < 0` is false, negative zero gets no sign. A tiny negative number like `-0.004` does get the sign, even if it shows as `-0.00`.
2. Compute `scale = 10^precision` and `scaled = truncate(|num| × scale)`. This is a whole number.
3. `integerPart = scaled / scale` and `fractionPart = scaled % scale`.
4. Write `integerPart` with at least 1 digit, so values below 1 still show `0`.
5. If `precision > 0`, write `.` and then `fractionPart` padded with leading zeros to exactly `precision` digits.

The digits are written by the usual trick: take `value % 10`, turn it into a character with `'0' + digit`, divide by 10, and repeat. That gives the digits from right to left, so we reverse them at the end.

### Dry Run

`num = 0.0625`, `precision = 3`

- `scale = 1000`, `scaled = truncate(62.5) = 62`
- `integerPart = 0`, written as `"0"`
- `fractionPart = 62`, padded to 3 digits as `"062"`

Answer: `"0.062"`.

`num = -0.004`, `precision = 2`: the sign is written, `scaled = truncate(0.4) = 0`, giving `"-0.00"`.

### Python Code

```python
import struct


class FloatingPointToString:

    def __init__(self):
        pass

    def ftoa(self, num: float, precision: int) -> str:
        # Python floats are 64 bit. Round to the 32 bit float the problem is about.
        num = struct.unpack("f", struct.pack("f", num))[0]

        result = []
        if num < 0:
            result.append("-")  # -0.0 is not < 0, so it gets no sign

        scale = 10 ** precision
        # exact: the float mantissa has 24 bits, 10^6 adds about 20, a double holds 53
        scaled = int(abs(num) * scale)

        integerPart = scaled // scale
        fractionPart = scaled % scale

        result.append(self.toDigits(integerPart, 1))
        if precision > 0:
            result.append(".")
            result.append(self.toDigits(fractionPart, precision))
        return "".join(result)

    # writes value with at least minDigits digits, padding with leading zeros
    def toDigits(self, value: int, minDigits: int) -> str:
        digits = []
        while value > 0 or len(digits) < minDigits:
            digits.append(chr(ord("0") + value % 10))  # digits come out right to left
            value //= 10
        return "".join(reversed(digits))
```

The problem is about a 32 bit `float`, but Python only has 64 bit floats. `struct.pack("f", num)` stores the number as a 32 bit float and `struct.unpack` reads it back, so `num` becomes exactly the value a 32 bit `float` would hold. Without this step, `0.7` would stay `0.7` and the answer would wrongly be `"0.7"`.

### Complexity

- **Time:** `O(d)`, where `d` is the number of digits in the answer, at most about 17.
- **Space:** `O(d)` for the result.
