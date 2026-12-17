# Generate Word Card Codes in Java

#### Problem Statement
[https://codezym.com/question/392-generate-word-card-codes](https://codezym.com/question/392-generate-word-card-codes)

Every code takes one letter from each card, in card order. That is a **backtracking** problem: pick a letter from the first card, then recurse into the rest, and undo the choice before trying the next letter. Trying letters from left to right on every card produces the codes in exactly the order the problem expects.

---

## Approach 1: One Loop Per Card

If the number of cards were fixed, nested loops would do it. For two cards:

```java
List<String> codes = new ArrayList<>();
for (char first : wordCards.get(0).toCharArray()) {
    for (char second : wordCards.get(1).toCharArray()) {
        codes.add("" + first + second);
    }
}
return codes;
```

### What Is the Problem?

The number of cards changes from `1` to `4`, so we would need a different number of loops for each input. Recursion gives us "one loop per card" for any number of cards.

---

## Approach 2: Backtracking

### The Recursion

`build(index, current)` means: letters for cards before `index` are already in `current`.

1. If `index` equals the number of cards, `current` is a complete code. Save it.
2. Otherwise, for each letter of card `index` from left to right, add it to `current`, call `build(index + 1, current)`, then remove it again.

Removing the letter after the call is the "backtrack" step. It lets one shared buffer be reused for every code instead of building new strings at each level.

### Why the Order Is Right

The first card's letters are tried in the outermost loop and the last card's letters in the innermost one. So the last card changes fastest, which is the order shown in the examples.

### Dry Run

`wordCards = ["ace", "fit"]`

```
a -> af, ai, at
c -> cf, ci, ct
e -> ef, ei, et
```

That gives `["af", "ai", "at", "cf", "ci", "ct", "ef", "ei", "et"]`.

### Java Code

```java
import java.util.*;

public class WordCardCodesGenerator {

    public WordCardCodesGenerator() {
    }

    public List<String> generateWordCardCodes(List<String> wordCards) {
        List<String> codes = new ArrayList<>();
        build(wordCards, 0, new StringBuilder(), codes);
        return codes;
    }

    // Picks one character from card index onward, left to right
    void build(List<String> wordCards, int index, StringBuilder current, List<String> codes) {
        if (index == wordCards.size()) {
            codes.add(current.toString());
            return;
        }
        for (char letter : wordCards.get(index).toCharArray()) {
            current.append(letter);
            build(wordCards, index + 1, current, codes);
            current.deleteCharAt(current.length() - 1);
        }
    }
}
```

### Complexity

Let `k` be the number of cards and `L` the longest card (at most `4`).

- **Time:** `O(L^k · k)`. There are at most `L^k` codes and each takes `k` steps to copy out. That is at most `256` codes here.
- **Space:** `O(k)` for the recursion and buffer, plus the output.
