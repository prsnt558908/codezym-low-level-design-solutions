# Adjacent Characters Are Not the Same in Python

#### Problem Statement
[https://codezym.com/question/361-different-adjacent-characters](https://codezym.com/question/361-different-adjacent-characters)

Build the answer one position at a time and always try the smallest letter first. A letter is allowed if it differs from the previous one and the letters that remain can still be arranged with no equal neighbours. That second check is a simple counting rule, so each position costs only `26 · 26` steps, and the greedy choice gives the lexicographically smallest valid string.

---

## Approach 1: Try Every Arrangement

Generate the distinct permutations in sorted order and return the first one where no two neighbours match.

```python
for candidate in sorted(set(itertools.permutations(s))):
    if all(candidate[i] != candidate[i + 1] for i in range(len(candidate) - 1)):
        return "".join(candidate)
return ""
```

### What Is the Problem?

A string of length `500` has an astronomical number of permutations. Even with only a few letter types, this never finishes.

---

## Approach 2: Greedy With a Feasibility Check

### When Can Letters Be Arranged?

Take `remaining` letters with counts `count[x]`. They can be arranged with no equal neighbours exactly when no letter appears more than `(remaining + 1) / 2` times. The most common letter needs a different letter between every two of its copies, and that bound is the most a valid string can hold.

We also need a version with a blocked first letter, because the next letter must differ from the one we just placed. The bound only becomes tight when `remaining` is odd and some letter has exactly `(remaining + 1) / 2` copies. That letter must then sit at positions `0, 2, 4, ...`, so it has to go first. If that letter is the blocked one, the rest cannot be finished. In every other case a valid arrangement that avoids the blocked letter at the front exists.

So the check `canFinish(count, remaining, blocked)` is:

- every `count[x] <= (remaining + 1) / 2`, and
- not (`remaining` is odd and `count[blocked] == (remaining + 1) / 2`).

### Building the Answer

First call `canFinish` on the whole string with nothing blocked. If it fails, return `""`.

Then for each position, try letters from `'a'` to `'z'`. Skip the previous letter and letters with no copies left. Take one copy and ask `canFinish` for the rest with this letter blocked. The first letter that passes is placed. Because the check guarantees the rest can always be finished, the loop never gets stuck, and picking the smallest letter at every step gives the smallest string overall.

### Dry Run

`s = "aaabbc"`, counts `a:3, b:2, c:1`.

| Position | Try | Remaining after | Check | Placed |
|:---|:---|:---|:---|:---|
| 0 | a | a2 b2 c1, 5 left | ok | a |
| 1 | b | a2 b1 c1, 4 left | ok | b |
| 2 | a | a1 b1 c1, 3 left | ok | a |
| 3 | b | a1 c1, 2 left | ok | b |
| 4 | a | c1, 1 left | ok | a |
| 5 | c | none | ok | c |

The result is `"ababac"`.

### Python Code

```python
class RearrangeString:

    def __init__(self):
        pass

    def rearrangeString(self, s: str) -> str:
        count = [0] * 26
        for c in s:
            count[ord(c) - ord('a')] += 1
        n = len(s)
        if not self.canFinish(count, n, -1):
            return ""
        result = []
        previous = -1
        for position in range(n):
            # Take the smallest letter that still lets the rest be finished
            for letter in range(26):
                if letter == previous or count[letter] == 0:
                    continue
                count[letter] -= 1
                if self.canFinish(count, n - position - 1, letter):
                    result.append(chr(ord('a') + letter))
                    previous = letter
                    break
                count[letter] += 1
        return "".join(result)

    # Can the remaining letters form a valid string whose first letter is not blocked?
    def canFinish(self, count, remaining, blocked):
        limit = (remaining + 1) // 2
        for letter in range(26):
            if count[letter] > limit:
                return False
            # With an odd length, a letter holding half rounded up must go first
            if remaining % 2 == 1 and letter == blocked and count[letter] == limit:
                return False
        return True
```

### Complexity

- **Time:** `O(n · 26 · 26)`. Each position tries up to 26 letters and each check looks at 26 counts.
- **Space:** `O(n)` for the result, plus 26 counters.
