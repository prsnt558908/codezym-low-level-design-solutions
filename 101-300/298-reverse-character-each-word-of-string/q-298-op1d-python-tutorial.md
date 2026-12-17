# Reverse Characters in Each Word of String in Python

#### Problem Statement
[https://codezym.com/question/298-reverse-character-each-word-of-string](https://codezym.com/question/298-reverse-character-each-word-of-string)

Words are separated by exactly one space, so every space marks the end of one word and the start of the next. Reverse each stretch between spaces in place and leave the spaces where they are. That touches every character a constant number of times, so it runs in `O(n)`.

---

## Approach 1: Build With Repeated String Concatenation

A first try reverses each word by putting every character in front of a growing string.

```python
for word in s.split(" "):
    reversed = ""
    for ch in word:
        reversed = ch + reversed   # copies the whole word built so far
    words.append(reversed)
return " ".join(words)
```

### What Is the Problem?

Strings are immutable, so `ch + reversed` copies the whole word built so far on every character. A single word of 50,000 characters costs about `50,000² / 2` character copies. The result is correct, but the cost is quadratic in the longest word.

---

## Approach 2: Reverse Each Word Once

### Key Observation

Reversing a word only swaps characters inside that word. The positions of the spaces never change, because each word keeps its length.

In Python, `s.split(" ")` gives the words, `word[::-1]` reverses one word in a single linear copy, and `" ".join(...)` puts the single spaces back. Splitting on `" "` rather than on any whitespace matters, because words may hold other printable characters and we only split where the sentence uses a space.

### Dry Run

`s = "Code builds skill"`.

| Word | Index range | Reversed |
|:---|:---|:---|
| Code | 0 to 3 | edoC |
| builds | 5 to 10 | sdliub |
| skill | 12 to 16 | lliks |

The spaces at 4 and 11 stay put, giving `"edoC sdliub lliks"`.

### Python Code

```python
class ReverseCharactersInEachWord:

    def __init__(self):
        pass

    def reverseWords(self, s: str) -> str:
        return " ".join(word[::-1] for word in s.split(" "))
```

### Complexity

- **Time:** `O(n)`.
- **Space:** `O(n)` for the new string.
