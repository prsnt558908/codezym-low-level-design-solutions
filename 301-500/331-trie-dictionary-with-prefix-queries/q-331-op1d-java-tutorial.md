# Trie-Based Dynamic Multilingual Dictionary with Prefix Queries in Java

#### Problem Statement
[https://codezym.com/question/331-trie-dictionary-with-prefix-queries](https://codezym.com/question/331-trie-dictionary-with-prefix-queries)

Store the words in a **trie**. The node where a word ends keeps how many times the word occurs, both in total and per language. Every node also keeps how many word occurrences sit in its subtree, so empty branches can be removed.

A prefix query walks down to the prefix node and then visits its subtree with the children in sorted order. That gives the distinct words in lexicographic order with no extra sorting.

---

## Approach 1: A Map From Word to Counts

Keep a map from each word to its count per language. Inserting, removing and counting are quick.

```java
Map<String, Map<String, Integer>> counts = new HashMap<>();

public List<String> findWordsByPrefix(String prefix) {
    List<String> result = new ArrayList<>();
    for (String word : counts.keySet()) {
        if (word.startsWith(prefix)) {
            result.add(word);
        }
    }
    Collections.sort(result);
    return result;
}
```

### What Is the Problem?

`findWordsByPrefix` has to look at **every** stored word, check the prefix, and then sort the matches. With many words and many prefix queries, this repeats the same work again and again.

A trie keeps words that share a prefix in the same subtree, so a query only looks at the words that actually match.

---

## Approach 2: Trie With Counts

### What Each Node Stores

- `children`: the next character to child node, kept in a `TreeMap` so it is always sorted.
- `wordCount`: how many occurrences of the word that ends here, across all languages. `countWord` just reads this.
- `languageCount`: the same, split by language. It tells us whether a given `(word, language)` occurrence exists.
- `subtreeCount`: how many word occurrences end in this node or below it.

### Insert

Walk down the characters, creating nodes as needed, and add 1 to `subtreeCount` of every node on the path, the root included. At the last node, add 1 to `wordCount` and to `languageCount[language]`.

### Remove

First check that the node for `word` exists and has `languageCount[language] > 0`. If not, return `false`.

Then walk down again and subtract 1 from `subtreeCount` on the path. If a child's `subtreeCount` drops to 0, nothing is left below it, so we cut that branch off and stop. Otherwise, at the end, subtract 1 from `wordCount` and from `languageCount[language]`.

Longer words that share the prefix are untouched, because their `subtreeCount` keeps the shared nodes alive.

### Update

An update is a remove of `(oldWord, language)` followed by an insert of `(newWord, language)`. If the old occurrence does not exist we return `false`. If both words are the same and the occurrence exists, we return `true` and change nothing.

### Find Words by Prefix

Walk down to the prefix node. If it does not exist, the answer is empty. Otherwise do a depth first search from it:

- If the node has `wordCount > 0`, add the current word. A node's own word is added **before** its children, so `"radio"` comes before `"radiology"`.
- Visit the children in sorted character order.

This produces each distinct word once, in lexicographic order. An empty prefix starts at the root and lists every word.

### Dry Run

Example 1:

| Call | Effect | Returns |
|:---|:---|:---|
| insertWord("radio", "English") | `radio` node: wordCount 1 | |
| insertWord("radio", "Spanish") | `radio` node: wordCount 2 | |
| insertWord("radiology", "English") | new branch below `radio` | |
| countWord("radio") | reads wordCount | 2 |
| findWordsByPrefix("radi") | `radio` first, then its child branch | ["radio", "radiology"] |
| updateWord("radio", "radios", "Spanish") | remove one Spanish `radio`, insert `radios` | true |
| countWord("radio") | | 1 |
| findWordsByPrefix("radio") | `l` comes before `s` among the children | ["radio", "radiology", "radios"] |

### Java Code

```java
import java.util.*;

class TrieNode {
    TreeMap<Character, TrieNode> children = new TreeMap<>(); // sorted by character
    Map<String, Integer> languageCount = new HashMap<>();   // occurrences of the word ending here, per language
    int wordCount = 0;      // occurrences of the word ending here, all languages
    int subtreeCount = 0;   // occurrences of all words ending in this subtree
}

public class MultilingualDictionary {

    TrieNode root = new TrieNode();

    public MultilingualDictionary() {
    }

    public void insertWord(String word, String language) {
        TrieNode node = root;
        node.subtreeCount++;
        for (char c : word.toCharArray()) {
            node = node.children.computeIfAbsent(c, k -> new TrieNode());
            node.subtreeCount++;
        }
        node.wordCount++;
        node.languageCount.merge(language, 1, Integer::sum);
    }

    public boolean updateWord(String oldWord, String newWord, String language) {
        if (!hasOccurrence(oldWord, language)) {
            return false;
        }
        if (oldWord.equals(newWord)) {
            return true; // nothing changes
        }
        removeWord(oldWord, language);
        insertWord(newWord, language);
        return true;
    }

    public boolean removeWord(String word, String language) {
        if (!hasOccurrence(word, language)) {
            return false;
        }
        TrieNode node = root;
        node.subtreeCount--;
        for (char c : word.toCharArray()) {
            TrieNode child = node.children.get(c);
            child.subtreeCount--;
            if (child.subtreeCount == 0) {
                node.children.remove(c); // nothing left below, drop the whole branch
                return true;
            }
            node = child;
        }
        node.wordCount--;
        int left = node.languageCount.get(language) - 1;
        if (left == 0) {
            node.languageCount.remove(language);
        } else {
            node.languageCount.put(language, left);
        }
        return true;
    }

    public int countWord(String word) {
        TrieNode node = findNode(word);
        return node == null ? 0 : node.wordCount;
    }

    public List<String> findWordsByPrefix(String prefix) {
        List<String> result = new ArrayList<>();
        TrieNode node = findNode(prefix);
        if (node != null) {
            collect(node, new StringBuilder(prefix), result);
        }
        return result;
    }

    boolean hasOccurrence(String word, String language) {
        TrieNode node = findNode(word);
        return node != null && node.languageCount.getOrDefault(language, 0) > 0;
    }

    // node reached by following text from the root, or null
    TrieNode findNode(String text) {
        TrieNode node = root;
        for (char c : text.toCharArray()) {
            node = node.children.get(c);
            if (node == null) {
                return null;
            }
        }
        return node;
    }

    // a node's own word comes before longer words, children are visited in sorted order
    void collect(TrieNode node, StringBuilder current, List<String> result) {
        if (node.wordCount > 0) {
            result.add(current.toString());
        }
        for (Map.Entry<Character, TrieNode> entry : node.children.entrySet()) {
            current.append(entry.getKey());
            collect(entry.getValue(), current, result);
            current.setLength(current.length() - 1);
        }
    }
}
```

`TrieNode` is a separate top level class in the same file. A `TreeMap` keyed by `Character` keeps the children in the same order that `String.compareTo` uses, so the depth first search lists the words in exactly the order the problem expects.

### Complexity

Let `L` be the length of a word or prefix.

- **insertWord, removeWord, updateWord, countWord:** `O(L)` times a small `log` factor for the `TreeMap`.
- **findWordsByPrefix:** `O(L + size of the prefix subtree)`, plus the time to build the output strings.
- **Space:** `O(total characters of the distinct stored words)`.
