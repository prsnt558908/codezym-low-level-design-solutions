# Guess the Password From Three-Letter Hints in Java

#### Problem Statement
[https://codezym.com/question/511-guess-password-letter-hints](https://codezym.com/question/511-guess-password-letter-hints)

Each hint `"xyz"` only says that `x` comes before `y` and `y` comes before `z`. Draw these rules as arrows between letters, and a password that fits every hint is an order of the letters in which every arrow points forward, which is a topological order of a graph with at most 26 nodes. The password is unique exactly when, at every step, only one letter has nothing left that must come before it. So we check that the hints use exactly `passwordLength` letters, turn the hints into arrows, and place the letters one by one from the left, giving up as soon as there are two choices or none.

---

## Approach 1: Try Every Order

A password fits a hint when the three letters appear in it in the hint's order. No letter repeats, so `indexOf` finds each letter's only position.

```java
boolean fitsAllHints(String password, List<String> hints) {
    for (String hint : hints) {
        int first = password.indexOf(hint.charAt(0));
        int second = password.indexOf(hint.charAt(1));
        int third = password.indexOf(hint.charAt(2));
        if (first == -1 || second == -1 || third == -1 || first > second || second > third) {
            return false;
        }
    }
    return true;
}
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

### Java Code

```java
import java.util.*;

public class GuessPassword {

    public GuessPassword() {
    }

    public String guessPassword(List<String> hints, int passwordLength) {
        // before[x][y] is true when letter x must come before letter y
        boolean[][] before = new boolean[26][26];
        boolean[] used = new boolean[26];
        for (String hint : hints) {
            int first = hint.charAt(0) - 'a';
            int second = hint.charAt(1) - 'a';
            int third = hint.charAt(2) - 'a';
            before[first][second] = true;
            before[second][third] = true;
            used[first] = true;
            used[second] = true;
            used[third] = true;
        }
        int letterCount = 0;
        for (boolean isUsed : used) {
            if (isUsed) {
                letterCount++;
            }
        }
        // Too many letters cannot fit, too few leave a letter free to go anywhere
        if (letterCount != passwordLength) {
            return "";
        }
        // waiting[y]: letters that must come before y and are not placed yet
        int[] waiting = new int[26];
        for (int x = 0; x < 26; x++) {
            for (int y = 0; y < 26; y++) {
                if (before[x][y]) {
                    waiting[y]++;
                }
            }
        }
        boolean[] placed = new boolean[26];
        StringBuilder password = new StringBuilder();
        for (int step = 0; step < passwordLength; step++) {
            int nextLetter = -1;
            for (int letter = 0; letter < 26; letter++) {
                if (used[letter] && !placed[letter] && waiting[letter] == 0) {
                    if (nextLetter != -1) {
                        return ""; // two letters could come next
                    }
                    nextLetter = letter;
                }
            }
            if (nextLetter == -1) {
                return ""; // every letter left waits for another one: the hints contradict
            }
            placed[nextLetter] = true;
            password.append((char) ('a' + nextLetter));
            for (int y = 0; y < 26; y++) {
                if (before[nextLetter][y]) {
                    waiting[y]--;
                }
            }
        }
        return password.toString();
    }
}
```

### Complexity

Let `h` be the number of hints.

- **Time:** `O(h + 26^2)`. Each hint is read once, and placing up to 26 letters scans 26 letters at each step.
- **Space:** `O(26^2)` for the table, which is constant.
