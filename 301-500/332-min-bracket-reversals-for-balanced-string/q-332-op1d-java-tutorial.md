# Minimum Bracket Reversals for a Balanced String in Java

#### Problem Statement
[https://codezym.com/question/332-min-bracket-reversals-for-balanced-string](https://codezym.com/question/332-min-bracket-reversals-for-balanced-string)

Checking balance is the classic **stack** walk.

For the minimum reversals, notice that a reversal never changes a bracket's type, only its direction. So the question is how to pair up brackets of the same type in a properly nested way, paying 1 for each bracket that faces the wrong way. We solve it with **interval dynamic programming**: `cost[i][j]` is the fewest reversals that balance the part of the string from `i` up to `j`. The string has at most 200 characters, so `O(n³)` is fast.

---

## Checking Whether the String Is Balanced

Walk through the string with a stack.

- An opening bracket is pushed.
- A closing bracket must match the type of the bracket on top of the stack. If the stack is empty or the types differ, the string is not balanced.

At the end the stack must be empty.

---

## Approach 1: Try Every Set of Reversals

Each bracket is either reversed or not. Try all `2^n` choices, check each result with the stack walk, and keep the fewest reversals.

```java
int best = -1;
for (int mask = 0; mask < (1 << n); mask++) {
    String candidate = reverseChosen(brackets, mask); // flip bracket i when bit i is set
    if (isBalanced(candidate)) {
        int flips = Integer.bitCount(mask);
        if (best == -1 || flips < best) best = flips;
    }
}
```

### What Is the Problem?

`2^200` is far beyond anything we can run.

---

## Why the One Type Trick Does Not Work

With only round brackets there is a well known greedy: cancel matched pairs with a stack, then fix what is left with a short formula. With three types it breaks down, because the **order** of the types matters, not only the counts.

`"([)]"` has one bracket of each kind it needs, yet it can never be balanced. Whatever we reverse, the round pair and the square pair still cross each other. A counting rule cannot see this.

---

## Approach 2: Interval Dynamic Programming

### Key Observation

Look at any balanced string from `i` to `j - 1`. Its first bracket is matched with some bracket at position `k - 1`. There are only two cases:

- The match is the **last** bracket (`k = j`). Then the inside, from `i + 1` to `j - 2`, must be balanced on its own.
- The match is earlier (`k < j`). Then the string **splits** into two balanced parts: `i` to `k - 1`, and `k` to `j - 1`.

So the best cost of a range is the better of these:

- **Pair the ends:** allowed only if the first and last brackets have the same type. Pay 1 if the first one is not an opening bracket, plus 1 if the last one is not a closing bracket, plus `cost[i + 1][j - 1]`.
- **Split:** `cost[i][k] + cost[k][j]` for every even split point `k`.

An empty range costs 0. A range of odd length can never be balanced, so we only fill even lengths, from short to long. If no option works, the range is impossible.

The answer is `cost[0][n]`, or `-1` if it is impossible. An already balanced string gets cost 0 naturally.

### Dry Run

`brackets = ")(]["`

| Range | Brackets | Pair the ends | Best split | cost |
|:---|:---|:---|:---|:---:|
| 0 to 2 | `)(` | same type, both face the wrong way: 2 | none | 2 |
| 1 to 3 | `(]` | types differ | none | impossible |
| 2 to 4 | `][` | same type, both wrong: 2 | none | 2 |
| 0 to 4 | `)(][` | types differ | `)(` + `][` = 2 + 2 | 4 |

Answer: **4**, by reversing every bracket to get `()[]`.

### Java Code

```java
import java.util.*;

public class BracketBalancer {

    public BracketBalancer() {
    }

    public boolean isBalanced(String brackets) {
        Deque<Character> stack = new ArrayDeque<>();
        for (char c : brackets.toCharArray()) {
            if (isOpening(c)) {
                stack.push(c);
            } else if (stack.isEmpty() || typeOf(stack.pop()) != typeOf(c)) {
                return false; // nothing to close, or the wrong type
            }
        }
        return stack.isEmpty();
    }

    public int minimumReversals(String brackets) {
        int n = brackets.length();
        if (n % 2 == 1) {
            return -1; // an odd number of brackets can never pair up
        }
        int impossible = Integer.MAX_VALUE / 2; // large, but adding two of them does not overflow
        // cost[i][j] = fewest reversals to balance brackets[i..j-1], an empty range costs 0
        int[][] cost = new int[n + 1][n + 1];

        for (int length = 2; length <= n; length += 2) {
            for (int i = 0; i + length <= n; i++) {
                int j = i + length;
                int best = impossible;

                // option 1: the first bracket pairs with the last one
                char first = brackets.charAt(i), last = brackets.charAt(j - 1);
                if (typeOf(first) == typeOf(last)) {
                    int flips = (isOpening(first) ? 0 : 1) + (isOpening(last) ? 1 : 0);
                    best = Math.min(best, flips + cost[i + 1][j - 1]);
                }
                // option 2: the range splits into two balanced parts
                for (int k = i + 2; k < j; k += 2) {
                    best = Math.min(best, cost[i][k] + cost[k][j]);
                }
                cost[i][j] = best;
            }
        }
        return cost[0][n] >= impossible ? -1 : cost[0][n];
    }

    boolean isOpening(char c) {
        return c == '(' || c == '[' || c == '{';
    }

    // 0 for round, 1 for square, 2 for curly brackets
    int typeOf(char c) {
        if (c == '(' || c == ')') return 0;
        if (c == '[' || c == ']') return 1;
        return 2;
    }
}
```

`impossible` is `Integer.MAX_VALUE / 2` and not `Integer.MAX_VALUE`. A split adds two costs together, and two halves of the maximum still fit in an `int`.

### Complexity

- **isBalanced:** `O(n)` time and `O(n)` space for the stack.
- **minimumReversals:** `O(n³)` time, because each of the `O(n²)` ranges tries `O(n)` split points. `O(n²)` space for the table. With `n ≤ 200` this is only a few million steps.
