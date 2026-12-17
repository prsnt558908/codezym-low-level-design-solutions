# Add Two Large Numbers Represented as Strings in Java

#### Problem Statement
[https://codezym.com/question/334-add-two-large-numbers](https://codezym.com/question/334-add-two-large-numbers)

Add the numbers the way we learn in school. Start from the last digit of both strings, add the two digits and the carry, write down `sum % 10` and carry `sum / 10` to the next column. Keep going until both strings and the carry are used up, then reverse the digits we wrote.

It runs in `O(max(a, b))` time, where `a` and `b` are the lengths of the two strings.

---

## Approach 1: Convert to a Number and Add

The first idea is to turn both strings into numbers and add them.

```java
long first = Long.parseLong(firstNumber);
long second = Long.parseLong(secondNumber);
return Long.toString(first + second);
```

### What Is the Problem?

A `long` holds at most 19 digits. The inputs can have 100,000 digits, so `Long.parseLong` throws an exception, and even 19 digit inputs can overflow when added.

The problem also says we must not use a big integer library or convert the whole strings into numbers. So we have to add digit by digit ourselves.

---

## Approach 2: Column Addition From the Right

### Key Observation

In column addition each column only needs three things: the digit from the first number, the digit from the second number and the carry from the column to its right. The carry is always `0` or `1`, because the largest column sum is `9 + 9 + 1 = 19`.

So we never need the whole number at once. We only need one column at a time.

### Steps

1. Put pointer `i` on the last digit of `firstNumber` and pointer `j` on the last digit of `secondNumber`. Set `carry = 0`.
2. While `i >= 0` or `j >= 0` or `carry > 0`:
   - Start with `sum = carry`.
   - If `i` is still inside the string, add its digit and move `i` left. Do the same for `j`.
   - Write down the digit `sum % 10` and set `carry = sum / 10`.
3. The digits were written from right to left, so reverse them.

When one string runs out first, its digit simply counts as `0`. That is how `"0"` plus a 20 digit number works without any special case.

The loop also runs one extra time when a carry is left over at the end. That is where the new leading `1` in `999 + 1 = 1000` comes from.

### Why There Are No Leading Zeros

The inputs have no leading zeros, except the number `"0"` itself.

- If both inputs are `"0"`, the loop runs once and writes `"0"`.
- Otherwise the longer input starts with a non zero digit. The leftmost column we write is either that digit plus a carry, or the extra carry `1`. Neither one can be `0`.

So the result never needs trimming.

### Dry Run

`firstNumber = "875"`, `secondNumber = "968"`

| Column | Digit from first | Digit from second | Carry in | Sum | Write | Carry out |
|:---|:---|:---|:---|:---|:---|:---|
| ones | 5 | 8 | 0 | 13 | 3 | 1 |
| tens | 7 | 6 | 1 | 14 | 4 | 1 |
| hundreds | 8 | 9 | 1 | 18 | 8 | 1 |
| extra | none | none | 1 | 1 | 1 | 0 |

We wrote `3, 4, 8, 1`. Reversed, the answer is `"1843"`.

### Why Build in Reverse?

Adding a character to the front of a string copies the whole string each time. With 100,000 digits that becomes `O(n²)` work. Appending to a `StringBuilder` is cheap, so we append each digit at the end and call `reverse()` once.

### Java Code

```java
public class AddLargeNumbers {

    public AddLargeNumbers() {
    }

    public String addLargeNumbers(String firstNumber, String secondNumber) {
        StringBuilder result = new StringBuilder();
        int i = firstNumber.length() - 1;
        int j = secondNumber.length() - 1;
        int carry = 0;

        while (i >= 0 || j >= 0 || carry > 0) {
            int sum = carry;
            if (i >= 0) {
                sum += firstNumber.charAt(i) - '0';
                i--;
            }
            if (j >= 0) {
                sum += secondNumber.charAt(j) - '0';
                j--;
            }
            result.append((char) ('0' + sum % 10));
            carry = sum / 10;
        }
        return result.reverse().toString();
    }
}
```

### Complexity

- **Time:** `O(max(a, b))`. Each column is handled once, and the reverse is one more pass.
- **Space:** `O(max(a, b))` for the result.
