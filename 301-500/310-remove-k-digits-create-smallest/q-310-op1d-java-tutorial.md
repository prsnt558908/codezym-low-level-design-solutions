# Remove K Digits to Create Smallest Possible Number in Java

#### Problem Statement
[https://codezym.com/question/310-remove-k-digits-create-smallest](https://codezym.com/question/310-remove-k-digits-create-smallest)

We always remove exactly `k` digits, so every possible result has the same length. The smallest one is the one with the smallest digits at the front.


This gives a simple rule: a digit should go when a smaller digit comes right after it. One pass over the number with a stack applies this rule everywhere in `O(n)` time.

---

## Which Digit Should Go First?

When we remove a digit, the next digit moves into its place. The number gets smaller only if that next digit is smaller. And the earlier this happens, the better, because the first digits count the most.


So remove the first digit that is bigger than the digit right after it. In `7650281` that is the `7`, because `6` comes next.


If there is no such digit, the digits never go down, like in `1234`. Then remove the last digit, because it is the biggest one.

---

## Approach 1: Remove One Digit at a Time

Apply this rule `k` times.

```java
StringBuilder digits = new StringBuilder(num);
for (int round = 0; round < k; round++) {
    // Find the first digit that is bigger than the next one, or stop at the last digit
    int i = 0;
    while (i < digits.length() - 1 && digits.charAt(i) <= digits.charAt(i + 1)) {
        i++;
    }
    digits.deleteCharAt(i);
}
```

After that, only the leading zeros have to be removed.

### What Is the Problem?

Every round starts again at the first digit, so this takes `O(n * k)` steps. For `10,001` equal digits that can be about 50 million.


But the digits before the removed one were already in order. There is no need to check them again.

---

## Approach 2: One Pass With a Stack

### How It Works

Go through the number from left to right, and keep the digits that stay in a stack. Before adding a new digit, look at the last digit we kept. If it is bigger than the new one and we still have removals left, remove it. Then look at the digit before it, and so on.


One new digit can remove several others. In `1593` with `k = 2`, the `3` removes the `9` and then the `5`, which leaves `13`.


The stack is also the answer we are building. So a `StringBuilder` is a good choice for it: we only add and remove at its end.

### Small Details

- **Removals left at the end:** in this case the kept digits never go down, so the biggest ones are at the end. Cut off the last digits. For `1234` with `k = 2` this gives `12`.
- **Leading zeros:** skip them at the very end. If nothing is left, the answer is `"0"`.
- **Long numbers:** a number with `10,000` digits does not fit into a `long`, so we work with characters all the time.

### Dry Run

`num = "7650281"`, `k = 3`

| New digit | Removed | Kept digits | Removals left |
|:---|:---|:---|:---|
| 7 | | 7 | 3 |
| 6 | 7 | 6 | 2 |
| 5 | 6 | 5 | 1 |
| 0 | 5 | 0 | 0 |
| 2 | | 02 | 0 |
| 8 | | 028 | 0 |
| 1 | | 0281 | 0 |

At the end `8` is bigger than `1`, but there are no removals left. Without the leading zero the answer is `281`.

### Java Code

```java
public class RemoveKDigits {

    public RemoveKDigits() {
    }

    public String removeKdigits(String num, int k) {
        // Digits that stay, used as a stack: the last digit is the top
        StringBuilder kept = new StringBuilder();
        for (char digit : num.toCharArray()) {
            // A bigger digit in front of a smaller one makes the number bigger
            while (k > 0 && kept.length() > 0 && kept.charAt(kept.length() - 1) > digit) {
                kept.deleteCharAt(kept.length() - 1);
                k--;
            }
            kept.append(digit);
        }
        // With removals left, the kept digits never go down, so cut off the end
        kept.setLength(kept.length() - k);
        // Skip leading zeros
        int start = 0;
        while (start < kept.length() && kept.charAt(start) == '0') {
            start++;
        }
        return start == kept.length() ? "0" : kept.substring(start);
    }
}
```

### Complexity

Let `n` be the number of digits.

- **Time:** `O(n)`. Every digit is added once and removed at most once.
- **Space:** `O(n)` for the kept digits.
