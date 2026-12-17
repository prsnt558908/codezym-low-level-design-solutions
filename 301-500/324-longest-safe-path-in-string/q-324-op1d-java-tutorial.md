# Longest Safe Path in a String in Java

#### Problem Statement
[https://codezym.com/question/324-longest-safe-path-in-string](https://codezym.com/question/324-longest-safe-path-in-string)

Both parts are solved with **one left to right pass**.

For the first part, every `#` ends a run of letters. We measure each run as it ends and keep the longest.

For the follow-up, we keep a **sliding window with at most one `#`** in it. When a second `#` shows up, the window's left edge jumps to just after the older `#`. Both methods run in `O(n)` time.

---

## Approach 1: Check Every Substring

Try every start and every end, and keep the longest substring that has no `#` (or at most one `#` for the follow-up).

```java
String best = "";
for (int i = 0; i < path.length(); i++) {
    for (int j = i + 1; j <= path.length(); j++) {
        String part = path.substring(i, j);
        if (!part.contains("#") && part.length() > best.length()) {
            best = part;
        }
    }
}
```

### What Is the Problem?

There are about `n² / 2` substrings, and counting the `#` in each one costs even more. For `n = 100,000` this is billions of steps.

Notice how much work is repeated. When we extend a substring by one character, we already know everything about the shorter one. A single pass can reuse that.

---

## Approach 2: One Pass for Each Method

### Longest Path Without a Blocker

Keep `start`, the index where the current run of letters began.

- When we reach a `#`, the run `[start, i)` has just ended. If it is longer than the best so far, remember it. Then the next run starts at `i + 1`.
- We treat the end of the string like one more `#`, so the last run is measured too.

We replace the best only when the new run is **strictly** longer. A later run of the same length never wins, which gives us the run with the smallest start index, as the problem asks.

If the string has no letters at all, every run has length `0`, the best stays empty, and we return `""`.

### Longest Path Allowing One Blocker

Now the window `[left, right]` may hold one `#`. Keep `lastHash`, the index of the `#` inside the window (or `-1` if none has been seen).

For each new character at `right`:

- If it is a letter, the window simply grows.
- If it is a `#`, the window would now hold two blockers: the old one at `lastHash` and the new one. The longest legal window ending here starts right after the old one, so set `left = lastHash + 1`, then `lastHash = right`.

After that step the window is the longest one ending at `right`. Compare its length with the best, again with a strict `>` to keep the earliest start.

When there is no older `#`, `lastHash` is `-1` and `left` becomes `0`, which is correct.

### Dry Run

`path = "ab##cde#fghij"`, follow-up method

| right | char | left | lastHash | window | best |
|:---:|:---:|:---:|:---:|:---|:---|
| 0 | a | 0 | -1 | `a` | `a` |
| 1 | b | 0 | -1 | `ab` | `ab` |
| 2 | # | 0 | 2 | `ab#` | `ab#` |
| 3 | # | 3 | 3 | `#` | `ab#` |
| 4 | c | 3 | 3 | `#c` | `ab#` |
| 6 | e | 3 | 3 | `#cde` | `#cde` |
| 7 | # | 4 | 7 | `cde#` | `#cde` |
| 12 | j | 4 | 7 | `cde#fghij` | `cde#fghij` |

Rows where only the window grows by a letter are left out.

Answer: `"cde#fghij"`.

### Java Code

```java
public class SafePathFinder {

    public SafePathFinder() {
    }

    public String longestSafePath(String path) {
        int bestStart = 0, bestLength = 0;
        int start = 0; // where the current run of letters began

        // i == path.length() acts like one more '#' at the end, so the last run is measured
        for (int i = 0; i <= path.length(); i++) {
            if (i == path.length() || path.charAt(i) == '#') {
                // strict '>' keeps the earliest run on a tie
                if (i - start > bestLength) {
                    bestLength = i - start;
                    bestStart = start;
                }
                start = i + 1;
            }
        }
        return path.substring(bestStart, bestStart + bestLength);
    }

    public String longestSafePathWithOneHash(String path) {
        int bestStart = 0, bestLength = 0;
        int left = 0;       // window is path[left..right]
        int lastHash = -1;  // index of the '#' inside the window, -1 if none

        for (int right = 0; right < path.length(); right++) {
            if (path.charAt(right) == '#') {
                // drop the older '#' so only the new one stays inside the window
                left = lastHash + 1;
                lastHash = right;
            }
            if (right - left + 1 > bestLength) {
                bestLength = right - left + 1;
                bestStart = left;
            }
        }
        return path.substring(bestStart, bestStart + bestLength);
    }
}
```

We only remember the start and length of the best window and call `substring` once at the end. Building a new string every time the best changes would add needless copying.

### Complexity

- **Time:** `O(n)` for each method. Each character is looked at once. Building the answer string is also `O(n)`.
- **Space:** `O(1)` extra, apart from the returned string.
