# Reverse Characters in Each Word of String in Java

#### Problem Statement
[https://codezym.com/question/298-reverse-character-each-word-of-string](https://codezym.com/question/298-reverse-character-each-word-of-string)

Words are separated by exactly one space, so every space marks the end of one word and the start of the next. Reverse each stretch between spaces in place and leave the spaces where they are. That touches every character a constant number of times, so it runs in `O(n)`.

---

## Approach 1: Build With Repeated String Concatenation

A first try reverses each word by putting every character in front of a growing string.

```java
for (String word : s.split(" ")) {
    String reversed = "";
    for (char ch : word.toCharArray()) {
        reversed = ch + reversed;   // copies the whole word built so far
    }
    words.add(reversed);
}
return String.join(" ", words);
```

### What Is the Problem?

Strings are immutable, so `ch + reversed` copies the whole word built so far on every character. A single word of 50,000 characters costs about `50,000² / 2` character copies. The result is correct, but the cost is quadratic in the longest word.

---

## Approach 2: Reverse Each Word Once

### Key Observation

Reversing a word only swaps characters inside that word. The positions of the spaces never change, because each word keeps its length.

Copy the string into a `char[]` and keep `start`, the first index of the current word. Scan with `i` up to `chars.length`. When `i` reaches a space or the end, the word is `start..i-1`. Reverse it with two pointers that swap and move towards each other, then set `start = i + 1`.

### Dry Run

`s = "Code builds skill"`.

| Word | Index range | Reversed |
|:---|:---|:---|
| Code | 0 to 3 | edoC |
| builds | 5 to 10 | sdliub |
| skill | 12 to 16 | lliks |

The spaces at 4 and 11 stay put, giving `"edoC sdliub lliks"`.

### Java Code

```java
public class ReverseCharactersInEachWord {

    public ReverseCharactersInEachWord() {
    }

    public String reverseWords(String s) {
        char[] chars = s.toCharArray();
        int start = 0;
        for (int i = 0; i <= chars.length; i++) {
            // A space or the end of the sentence closes the current word
            if (i == chars.length || chars[i] == ' ') {
                reverse(chars, start, i - 1);
                start = i + 1;
            }
        }
        return new String(chars);
    }

    void reverse(char[] chars, int left, int right) {
        while (left < right) {
            char temp = chars[left];
            chars[left] = chars[right];
            chars[right] = temp;
            left++;
            right--;
        }
    }
}
```

### Complexity

- **Time:** `O(n)`.
- **Space:** `O(n)` for the new string.
