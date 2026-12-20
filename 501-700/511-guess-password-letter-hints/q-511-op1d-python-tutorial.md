# Guess the Password From Three-Letter Hints in Python

#### Problem Statement
[https://codezym.com/question/511-guess-password-letter-hints](https://codezym.com/question/511-guess-password-letter-hints)

Each hint `"xyz"` only says that `x` comes before `y` and `y` comes before `z`. Draw these rules as arrows between letters, and a password that fits every hint is an order of the letters in which every arrow points forward, which is a topological order of a graph with at most 26 nodes. The password is unique exactly when, at every step, only one letter has nothing left that must come before it. So we check that the hints use exactly `passwordLength` letters, turn the hints into arrows, and place the letters one by one from the left, giving up as soon as there are two choices or none.

---

## Approach 1: Try Every Order

A password fits a hint when the three letters appear in it in the hint's order. No letter repeats, so `find` gives each letter's only position.

```python
def fitsAllHints(password, hints):
    for hint in hints:
        first = password.find(hint[0])
        second = password.find(hint[1])
        third = password.find(hint[2])
        if first == -1 or second == -1 or third == -1 or first > second or second > third:
            return False
    return True
```

Now build every order of the hinted letters, keep the ones where `fitsAllHints` is true, and return the password if exactly one survives.

### What Is the Problem?

With 26 letters there are `26!` orders, about `4 * 10^26`.


Even a smarter search that stops after finding two passwords can still wander through a huge number of partial orders when most letters are loosely ordered and the contradiction sits at the very end.

---

## Approach 2: Place Letters One at a Time

### Step 1: Count the Letters

Every hinted letter must be in the password, and no letter can repeat.

- **More hinted letters than `passwordLength`:** they cannot all fit, so no password works.
- **Fewer hinted letters than `passwordLength`:** some letter is in no hint. It has no rules at all, so if one password works, moving that free letter to another position gives a second one.


So unless the count is exactly `passwordLength`, return `""`.

### Step 2: Turn Hints Into Arrows

For a hint `"xyz"`, add the arrows `x → y` and `y → z`. The rule "`x` before `z`" already follows from these two, so it needs no arrow of its own.


With only 26 letters, a `26 x 26` table `before[x][y]` is the simplest way to store the arrows. A repeated hint just sets the same cells again, so it changes nothing.


Then count the arrows pointing into each letter. `waiting[y]` is the number of letters that must come before `y` and are not placed yet.

### Step 3: Place Letters From the Left

At each step, look at the letters that are not placed yet and have `waiting == 0`. These are the letters that could go next.

- **Exactly one:** it must be the next letter. Place it, and lower `waiting` for every letter it points to.
- **Two or more:** there are at least two ways to continue. Whether that leads to many passwords or, because of a loop further on, to none, the answer is `""` either way.
- **None:** every remaining letter waits for another remaining letter. That is a loop like `a → b → c → a`, so the hints contradict each other. Return `""`.


If every step had exactly one choice, the whole password was forced, so it is the only one.

### Dry Run

Example 5: `hints = ["kpt", "jac", "cko", "apo", "pot", "jac"]`, `passwordLength = 7`.

The hints use 7 letters, `j a c k p o t`, which matches the length. The arrows are `k → p`, `p → t`, `j → a`, `a → c`, `c → k`, `k → o`, `a → p`, `p → o` and `o → t`.

| Step | Letters that could go next | Password so far |
|:---|:---|:---|
| 1 | j | j |
| 2 | a | ja |
| 3 | c | jac |
| 4 | k | jack |
| 5 | p | jackp |
| 6 | o | jackpo |
| 7 | t | jackpot |

Every step had exactly one choice, so the answer is `"jackpot"`.


For Example 3, `hints = ["dog", "dug"]`, the first step places `d`. Then both `o` and `u` are ready, so the answer is `""`.

### Python Code

```python
from typing import List


class GuessPassword:

    def __init__(self):
        pass

    def guessPassword(self, hints: List[str], passwordLength: int) -> str:
        # before[x][y] is True when letter x must come before letter y
        before = [[False] * 26 for _ in range(26)]
        used = [False] * 26
        for hint in hints:
            first, second, third = (ord(ch) - ord('a') for ch in hint)
            before[first][second] = True
            before[second][third] = True
            used[first] = used[second] = used[third] = True
        # Too many letters cannot fit, too few leave a letter free to go anywhere
        if sum(used) != passwordLength:
            return ""
        # waiting[y]: letters that must come before y and are not placed yet
        waiting = [0] * 26
        for x in range(26):
            for y in range(26):
                if before[x][y]:
                    waiting[y] += 1
        placed = [False] * 26
        password = []
        for _ in range(passwordLength):
            nextLetter = -1
            for letter in range(26):
                if used[letter] and not placed[letter] and waiting[letter] == 0:
                    if nextLetter != -1:
                        return ""  # two letters could come next
                    nextLetter = letter
            if nextLetter == -1:
                return ""  # every letter left waits for another one: the hints contradict
            placed[nextLetter] = True
            password.append(chr(ord('a') + nextLetter))
            for y in range(26):
                if before[nextLetter][y]:
                    waiting[y] -= 1
        return "".join(password)
```

### Complexity

Let `h` be the number of hints.

- **Time:** `O(h + 26^2)`. Each hint is read once, and placing up to 26 letters scans 26 letters at each step.
- **Space:** `O(26^2)` for the table, which is constant.
