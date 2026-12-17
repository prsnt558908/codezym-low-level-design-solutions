# Floating-Point Number to String in Java

#### Problem Statement
[https://codezym.com/question/330-floating-point-number-to-string](https://codezym.com/question/330-floating-point-number-to-string)

Multiply the size of the number by `10^precision` **once**, using exact arithmetic, and cut off what is after the decimal point. This gives one whole number that holds every digit we need. Then split it into the integer part and the fraction part, and write each part out digit by digit with plain arithmetic.

The sign is handled on its own: write `-` only when `num < 0`, which is false for `-0.0`.

---

## Approach 1: Peel Off One Digit at a Time With Float Math

The textbook way is to take the integer part, then repeatedly multiply the leftover fraction by 10 and take the next digit.

```java
float value = Math.abs(num);
long integerPart = (long) value;
float fraction = value - integerPart;
// ... write integerPart, then '.'
for (int i = 0; i < precision; i++) {
    fraction *= 10;              // rounded to the nearest float every time
    int digit = (int) fraction;
    result.append((char) ('0' + digit));
    fraction -= digit;
}
```

### What Is the Problem?

Every multiplication and subtraction on a `float` is rounded to the nearest `float`. These small errors can change a digit.

Take `0.7f`. A `float` cannot hold `0.7` exactly. The value really stored is `0.699999988079...`. The problem says to use the stored value, so with precision 1 the answer is `"0.6"`.

But `0.699999988f × 10` is rounded back to exactly `7.0f`, so the loop prints `"0.7"`. The rounding inside the loop hid the real digits.

---

## Approach 2: Scale Once, Exactly, Then Write the Digits

### Key Observation

A `float` has a 24 bit mantissa. `10^6` needs about 20 bits. So the exact product of a `float` and `10^precision` always fits in the 53 bit mantissa of a `double`, so we do it in `double`. The product is exact, and truncating it gives exactly the digits we want.

For `0.7f` and precision 1, `0.699999988... × 10 = 6.99999988...`, which truncates to `6`, giving `"0.6"` as required.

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

### Java Code

```java
public class FloatingPointToString {

    public FloatingPointToString() {
    }

    public String ftoa(float num, int precision) {
        StringBuilder result = new StringBuilder();
        if (num < 0) {
            result.append('-'); // -0.0f is not < 0, so it gets no sign
        }

        long scale = 1;
        for (int i = 0; i < precision; i++) {
            scale *= 10;
        }
        // exact in double: the float mantissa has 24 bits, 10^6 adds about 20
        long scaled = (long) (Math.abs((double) num) * scale);

        long integerPart = scaled / scale;
        long fractionPart = scaled % scale;

        appendDigits(result, integerPart, 1);
        if (precision > 0) {
            result.append('.');
            appendDigits(result, fractionPart, precision);
        }
        return result.toString();
    }

    // writes value with at least minDigits digits, padding with leading zeros
    void appendDigits(StringBuilder out, long value, int minDigits) {
        char[] buffer = new char[20];
        int length = 0;
        while (value > 0 || length < minDigits) {
            buffer[length++] = (char) ('0' + value % 10); // digits come out right to left
            value /= 10;
        }
        for (int i = length - 1; i >= 0; i--) {
            out.append(buffer[i]);
        }
    }
}
```

`(double) num` widens the `float` without changing its value, and the cast to `long` truncates toward zero. `Math.abs` is applied before the cast, so the truncation never goes the wrong way for negative numbers.

### Complexity

- **Time:** `O(d)`, where `d` is the number of digits in the answer, at most about 17.
- **Space:** `O(d)` for the result.
