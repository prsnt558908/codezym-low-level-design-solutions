# Sort Decimal Real Number Strings in Java

#### Problem Statement
[https://codezym.com/question/299-sort-decimal-number-strings](https://codezym.com/question/299-sort-decimal-number-strings)

Turn each string into a clean key once: its sign, its integer digits with leading zeros removed, and its fraction digits with trailing zeros removed. After that cleanup, comparing two magnitudes is purely a string job: a longer integer part is bigger, equal lengths compare digit by digit, and fractions compare as plain strings. A stable sort with this comparator keeps equal values in input order and runs in `O(N log N)` comparisons.

---

## Why Not Just Parse?

The rules forbid turning the digits into any number type, and the values can have thousands of digits anyway (`100000000000000000000.1` already overflows a `long`). So the whole comparison must be done on characters.

---

## Approach 1: Compare the Raw Strings Directly

A first idea is to sort the raw strings with some padding trick, or to clean them up inside the comparator on every call.

```java
numbers.sort((a, b) -> {
    String[] x = clean(a);   // strips zeros and splits on every single call
    String[] y = clean(b);
    return compareCleaned(x, y);
});
```

### What Is the Problem?

Sorting calls the comparator about `N log N` times, and every call here strips zeros and builds new substrings again. A long string like `"0000...0001.5000...000"` gets cleaned over and over. The fix is to clean each string **once** and keep the pieces.

---

## Approach 2: Normalize Once, Then Compare Keys

### Building the Key

For each input string build a `NumberKey`:

1. **Sign:** note whether it starts with `-`.
2. **Integer part:** the digits before the dot, with leading zeros removed. Zero becomes the empty string.
3. **Fraction part:** the digits after the dot, with trailing zeros removed. No dot, or all zeros, becomes the empty string.
4. **Negative zero:** if both parts are empty the value is zero, so it is **not** negative. This makes `"-0"`, `"0.000"` and `"-000.0"` all equal.

### Comparing Two Keys

- If one is negative and the other is not, the negative one is smaller.
- Otherwise compare magnitudes:
  - A longer integer part is bigger, since there are no leading zeros left.
  - Same length: compare the integer strings character by character.
  - Same integer part: compare the fraction strings as plain strings. With trailing zeros gone, `"05"` is less than `"5"` (0.05 is less than 0.5), and `"5"` is less than `"51"`. Plain string order matches numeric order here.
- If both are negative, flip the result, because a bigger magnitude means a smaller number.

### Keeping Ties in Order

`List.sort` is stable, so strings with equal values, like `"5.40"`, `"005.4"` and `"5.4000"`, stay in their input order.

### Dry Run

| Input | Negative | Integer part | Fraction part |
|:---|:---|:---|:---|
| `-0002.50` | yes | `2` | `5` |
| `-11.7` | yes | `11` | `7` |
| `99.99` | no | `99` | `99` |
| `100000000000000000000.1` | no | `100000000000000000000` | `1` |

The two negatives come first. `-11.7` has the longer integer part, so it is the bigger magnitude and the smaller number. Among the positives, `99` is shorter than the 21-digit integer part. The order is `-11.7, -0002.50, 99.99, 100000000000000000000.1`.

### Java Code

```java
import java.util.*;

public class SortRealNumbers {

    public SortRealNumbers() {
    }

    public List<String> sortRealNumbers(List<String> numbers) {
        int n = numbers.size();
        List<NumberKey> keys = new ArrayList<>(n);
        for (String text : numbers) {
            keys.add(new NumberKey(text));
        }
        // List.sort is stable, so equal values keep their input order
        keys.sort(this::compareValues);
        List<String> result = new ArrayList<>(n);
        for (NumberKey key : keys) {
            result.add(key.original);
        }
        return result;
    }

    int compareValues(NumberKey a, NumberKey b) {
        if (a.negative != b.negative) {
            return a.negative ? -1 : 1;
        }
        int magnitude = compareMagnitudes(a, b);
        // For two negatives the bigger magnitude is the smaller number
        return a.negative ? -magnitude : magnitude;
    }

    int compareMagnitudes(NumberKey a, NumberKey b) {
        // No leading zeros, so a longer integer part means a bigger number
        if (a.integerPart.length() != b.integerPart.length()) {
            return Integer.compare(a.integerPart.length(), b.integerPart.length());
        }
        int byInteger = a.integerPart.compareTo(b.integerPart);
        if (byInteger != 0) {
            return byInteger;
        }
        // No trailing zeros, so plain string order on the fractions is numeric order
        return a.fractionPart.compareTo(b.fractionPart);
    }
}

class NumberKey {
    String original;
    boolean negative;
    // Integer digits without leading zeros, "" for zero
    String integerPart;
    // Fraction digits without trailing zeros, "" when there are none
    String fractionPart;

    NumberKey(String text) {
        original = text;
        int start = text.startsWith("-") ? 1 : 0;
        int dot = text.indexOf('.');
        int integerEnd = dot == -1 ? text.length() : dot;

        int i = start;
        while (i < integerEnd && text.charAt(i) == '0') {
            i++;
        }
        integerPart = text.substring(i, integerEnd);

        if (dot == -1) {
            fractionPart = "";
        } else {
            int j = text.length();
            while (j > dot + 1 && text.charAt(j - 1) == '0') {
                j--;
            }
            fractionPart = text.substring(dot + 1, j);
        }
        // "-0.000" is just zero, so it must not be treated as negative
        negative = start == 1 && !(integerPart.isEmpty() && fractionPart.isEmpty());
    }
}
```

### Complexity

- **Time:** `O(L + N log N · c)`, where `L` is the total length of all strings and `c` is the cost of one string comparison, which is bounded by the shorter key involved.
- **Space:** `O(L)` for the keys.
