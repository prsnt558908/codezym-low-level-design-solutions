# Longest and Lexicographically Greatest Palindromic Substrings in Java

#### Problem Statement
[https://codezym.com/question/370-longest-greatest-palindromes](https://codezym.com/question/370-longest-greatest-palindromes)

Every palindrome has a center, either on a letter or between two letters, and a string of length `n` has `2n - 1` centers. Grow a palindrome outward from each center while the letters on both sides match. Walking the centers from left to right meets palindromes in order of their start, so keeping only strictly longer ones gives the earliest longest one. For the second method, also replace the current best when a palindrome of the same length is lexicographically greater.

---

## Approach 1: Check Every Substring

Try every start and end, test whether the substring reads the same backwards, and keep the best.

```java
for (int i = 0; i < n; i++) {
    for (int j = i + 1; j <= n; j++) {
        String part = s.substring(i, j);
        if (part.equals(new StringBuilder(part).reverse().toString())
                && part.length() > best.length()) {
            best = part;
        }
    }
}
```

### What Is the Problem?

There are about `n² / 2` substrings and each check costs up to `n`. For `n = 1,000` that is around `500` million steps.

---

## Approach 2: Expand Around Every Center

### Key Observation

If `s[l..r]` is a palindrome, so is `s[l+1..r-1]`. So every palindrome grows out of its center one letter on each side at a time. From a center we can find the longest palindrome there by expanding while `s[left] == s[right]`.

### Numbering the Centers

Use one number `center` from `0` to `2n - 2`.

- An even `center` sits on letter `center / 2`, giving odd length palindromes.
- An odd `center` sits between letters `center / 2` and `center / 2 + 1`, giving even length palindromes.

So `left = center / 2` and `right = left + center % 2`.

### Why Only the Longest per Center Matters

A shorter palindrome around the same center is never longer than the longest one, so it can never become the answer. Only the longest one at each center is a candidate.

### Handling Ties

- **First longest:** centers are visited left to right, and two candidates of the same length start in the same order as their centers. Replacing the best only on a strictly longer palindrome keeps the earliest start.
- **Greatest longest:** replace the best when the new candidate is longer, or has the same length and compares greater.

### Dry Run

`s = "abacdc"`. The longest palindrome at each letter center:

| Center letter | Palindrome |
|:---|:---|
| a (0) | a |
| b (1) | aba |
| a (2) | a |
| c (3) | c |
| d (4) | cdc |
| c (5) | c |

No two neighbours match, so the centers between letters give no palindrome at all. The first method keeps `"aba"` because `"cdc"` is not strictly longer. The second method swaps to `"cdc"` because it is greater than `"aba"`.

### Java Code

```java
public class PalindromicSubstrings {

    public PalindromicSubstrings() {
    }

    public String longestPalindrome(String s) {
        String best = "";
        for (int center = 0; center < 2 * s.length() - 1; center++) {
            String found = expand(s, center);
            // Strictly longer only, so the earliest start wins a tie
            if (found.length() > best.length()) {
                best = found;
            }
        }
        return best;
    }

    public String greatestLongestPalindrome(String s) {
        String best = "";
        for (int center = 0; center < 2 * s.length() - 1; center++) {
            String found = expand(s, center);
            if (found.length() > best.length()
                    || (found.length() == best.length() && found.compareTo(best) > 0)) {
                best = found;
            }
        }
        return best;
    }

    // Longest palindrome around a center: even centers sit on a letter, odd ones between two letters
    String expand(String s, int center) {
        int left = center / 2;
        int right = left + center % 2;
        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
            left--;
            right++;
        }
        return s.substring(left + 1, right);
    }
}
```

### Complexity

- **Time:** `O(n²)`. Each of the `2n - 1` centers expands at most `n / 2` steps, and copying a candidate costs at most `n`.
- **Space:** `O(n)` for the current best substring.
