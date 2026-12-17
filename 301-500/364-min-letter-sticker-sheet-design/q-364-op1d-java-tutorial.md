# Minimum Letter Sticker Sheet Design in Java

#### Problem Statement
[https://codezym.com/question/364-min-letter-sticker-sheet-design](https://codezym.com/question/364-min-letter-sticker-sheet-design)

If we print `c` copies of the sheet, a letter that appears `cnt` times in the word needs at least `ceil(cnt / c)` stickers on one sheet. The total of those numbers only shrinks as `c` grows, so we can binary search for the smallest `c` whose total fits on the sheet. Then each letter gets exactly that many stickers, the spare slots all become `'a'`, and sorting the letters gives the smallest design.

---

## Approach 1: Try Copies One by One

Start from one copy and keep adding copies until the needed stickers fit.

```java
int copies = 1;
while (slotsNeeded(count, copies) > stickersPerSheet) {
    copies++;
}
```

### What Is the Problem?

The answer can be as large as the word length, `100,000`, and each try sums over 26 letters. That is fine in this problem, but the binary search below does the same job in about `17` tries and shows the monotonic idea more clearly.

---

## Approach 2: Binary Search on the Number of Copies

### Stickers Needed for c Copies

With `c` copies, a letter needed `cnt` times must appear `ceil(cnt / c)` times per sheet. Fewer would give at most `c · (ceil(cnt / c) - 1) < cnt` stickers in total. So the sheet needs

```
slotsNeeded(c) = sum over letters of ceil(count[letter] / c)
```

stickers. A design with `c` copies exists exactly when `slotsNeeded(c) <= stickersPerSheet`.

### When Is It Impossible?

Each letter of the word needs at least one sticker on the sheet, whatever the number of copies. So if the word has more distinct letters than `stickersPerSheet`, return `"-1"`. Otherwise `c` equal to the word length always works, since every letter then needs exactly one sticker.

### Binary Search

`slotsNeeded(c)` never grows as `c` grows. So search `c` in `[1, word.length()]` for the smallest value with `slotsNeeded(c) <= stickersPerSheet`.

### Building the Smallest Design

With the best `c` fixed, each letter must have at least `ceil(count / c)` stickers. Put exactly that many of each, then give every spare slot to `'a'`. Among all sheets of the same size, the sorted string with the most `'a'` letters at the front is the smallest, and the required letters cannot be reduced. Writing the letters in sorted order finishes the design.

### Dry Run

`word = "mississippi"`, `stickersPerSheet = 5`. Counts: `i:4, m:1, p:2, s:4`.

| Copies c | Stickers per letter (i, m, p, s) | Total | Fits in 5? |
|:---|:---|:---|:---|
| 1 | 4, 1, 2, 4 | 11 | no |
| 2 | 2, 1, 1, 2 | 6 | no |
| 3 | 2, 1, 1, 2 | 6 | no |
| 4 | 1, 1, 1, 1 | 4 | yes |

So `c = 4`. The letters are `i, m, p, s` plus one spare `'a'`, giving `"aimps"`.

### Java Code

```java
public class MinimumLetterStickerSheetDesign {

    public MinimumLetterStickerSheetDesign() {
    }

    public String designStickerSheet(String word, int stickersPerSheet) {
        int[] count = new int[26];
        for (char c : word.toCharArray()) {
            count[c - 'a']++;
        }
        int distinct = 0;
        for (int c : count) {
            if (c > 0) {
                distinct++;
            }
        }
        // Every needed letter must appear at least once on the sheet
        if (distinct > stickersPerSheet) {
            return "-1";
        }
        int low = 1;
        int high = word.length();
        while (low < high) {
            int copies = (low + high) / 2;
            if (slotsNeeded(count, copies) <= stickersPerSheet) {
                high = copies;
            } else {
                low = copies + 1;
            }
        }
        int[] onSheet = new int[26];
        int used = 0;
        for (int letter = 0; letter < 26; letter++) {
            onSheet[letter] = (count[letter] + low - 1) / low;
            used += onSheet[letter];
        }
        // Spare slots go to 'a', the smallest letter
        onSheet[0] += stickersPerSheet - used;
        StringBuilder sheet = new StringBuilder();
        for (int letter = 0; letter < 26; letter++) {
            for (int i = 0; i < onSheet[letter]; i++) {
                sheet.append((char) ('a' + letter));
            }
        }
        return sheet.toString();
    }

    // Stickers one sheet needs so that the given number of copies covers the word
    long slotsNeeded(int[] count, int copies) {
        long slots = 0;
        for (int c : count) {
            slots += (c + copies - 1) / copies;
        }
        return slots;
    }
}
```

### Complexity

- **Time:** `O(w + 26 · log w + s)` where `w` is the word length and `s` is `stickersPerSheet`.
- **Space:** `O(s)` for the returned sheet.
