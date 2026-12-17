# Minimum Bracket Reversals for a Balanced String in Python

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

```python
best = -1
for mask in range(1 << n):
    candidate = reverseChosen(brackets, mask)  # flip bracket i when bit i is set
    if self.isBalanced(candidate):
        flips = bin(mask).count("1")
        if best == -1 or flips < best:
            best = flips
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

### Python Code

```python
class BracketBalancer:

    def __init__(self):
        # 0 for round, 1 for square, 2 for curly brackets
        self.typeOf = {"(": 0, ")": 0, "[": 1, "]": 1, "{": 2, "}": 2}

    def isBalanced(self, brackets: str) -> bool:
        stack = []
        for c in brackets:
            if c in "([{":
                stack.append(c)
            elif not stack or self.typeOf[stack.pop()] != self.typeOf[c]:
                return False  # nothing to close, or the wrong type
        return not stack

    def minimumReversals(self, brackets: str) -> int:
        n = len(brackets)
        if n % 2 == 1:
            return -1  # an odd number of brackets can never pair up
        impossible = float("inf")
        # cost[i][j] = fewest reversals to balance brackets[i:j], an empty range costs 0
        cost = [[0] * (n + 1) for _ in range(n + 1)]

        for length in range(2, n + 1, 2):
            for i in range(n - length + 1):
                j = i + length
                best = impossible

                # option 1: the first bracket pairs with the last one
                first, last = brackets[i], brackets[j - 1]
                if self.typeOf[first] == self.typeOf[last]:
                    flips = (first not in "([{") + (last in "([{")
                    best = flips + cost[i + 1][j - 1]
                # option 2: the range splits into two balanced parts
                for k in range(i + 2, j, 2):
                    if cost[i][k] + cost[k][j] < best:
                        best = cost[i][k] + cost[k][j]
                cost[i][j] = best
        return -1 if cost[0][n] == impossible else cost[0][n]
```

`float("inf")` marks an impossible range. Adding to infinity stays infinity, so the split step needs no special case. `True` and `False` add up as 1 and 0, which is why the two direction checks can simply be added to get `flips`.

### Complexity

- **isBalanced:** `O(n)` time and `O(n)` space for the stack.
- **minimumReversals:** `O(n³)` time, because each of the `O(n²)` ranges tries `O(n)` split points. `O(n²)` space for the table. With `n ≤ 200` this is only a few million steps.
