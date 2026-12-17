# Trie-Based Dynamic Multilingual Dictionary with Prefix Queries in Python

#### Problem Statement
[https://codezym.com/question/331-trie-dictionary-with-prefix-queries](https://codezym.com/question/331-trie-dictionary-with-prefix-queries)

Store the words in a **trie**. The node where a word ends keeps how many times the word occurs, both in total and per language. Every node also keeps how many word occurrences sit in its subtree, so empty branches can be removed.

A prefix query walks down to the prefix node and then visits its subtree with the children in sorted order. That gives the distinct words in lexicographic order with no extra sorting.

---

## Approach 1: A Map From Word to Counts

Keep a map from each word to its count per language. Inserting, removing and counting are quick.

```python
self.counts = {}  # word -> {language: count}

def findWordsByPrefix(self, prefix: str) -> List[str]:
    return sorted(word for word in self.counts if word.startswith(prefix))
```

### What Is the Problem?

`findWordsByPrefix` has to look at **every** stored word, check the prefix, and then sort the matches. With many words and many prefix queries, this repeats the same work again and again.

A trie keeps words that share a prefix in the same subtree, so a query only looks at the words that actually match.

---

## Approach 2: Trie With Counts

### What Each Node Stores

- `children`: the next character to child node, sorted only when a prefix query visits them.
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

### Python Code

```python
from typing import List


class TrieNode:

    def __init__(self):
        self.children = {}       # next character -> TrieNode
        self.languageCount = {}  # occurrences of the word ending here, per language
        self.wordCount = 0       # occurrences of the word ending here, all languages
        self.subtreeCount = 0    # occurrences of all words ending in this subtree


class MultilingualDictionary:

    def __init__(self):
        self.root = TrieNode()

    def insertWord(self, word: str, language: str) -> None:
        node = self.root
        node.subtreeCount += 1
        for c in word:
            if c not in node.children:
                node.children[c] = TrieNode()
            node = node.children[c]
            node.subtreeCount += 1
        node.wordCount += 1
        node.languageCount[language] = node.languageCount.get(language, 0) + 1

    def updateWord(self, oldWord: str, newWord: str, language: str) -> bool:
        if not self.hasOccurrence(oldWord, language):
            return False
        if oldWord == newWord:
            return True  # nothing changes
        self.removeWord(oldWord, language)
        self.insertWord(newWord, language)
        return True

    def removeWord(self, word: str, language: str) -> bool:
        if not self.hasOccurrence(word, language):
            return False
        node = self.root
        node.subtreeCount -= 1
        for c in word:
            child = node.children[c]
            child.subtreeCount -= 1
            if child.subtreeCount == 0:
                del node.children[c]  # nothing left below, drop the whole branch
                return True
            node = child
        node.wordCount -= 1
        node.languageCount[language] -= 1
        if node.languageCount[language] == 0:
            del node.languageCount[language]
        return True

    def countWord(self, word: str) -> int:
        node = self.findNode(word)
        return 0 if node is None else node.wordCount

    def findWordsByPrefix(self, prefix: str) -> List[str]:
        result = []
        node = self.findNode(prefix)
        if node is not None:
            self.collect(node, list(prefix), result)
        return result

    def hasOccurrence(self, word: str, language: str) -> bool:
        node = self.findNode(word)
        return node is not None and node.languageCount.get(language, 0) > 0

    # node reached by following text from the root, or None
    def findNode(self, text: str):
        node = self.root
        for c in text:
            node = node.children.get(c)
            if node is None:
                return None
        return node

    # a node's own word comes before longer words, children are visited in sorted order
    def collect(self, node: TrieNode, current: List[str], result: List[str]) -> None:
        if node.wordCount > 0:
            result.append("".join(current))
        for c in sorted(node.children):
            current.append(c)
            self.collect(node.children[c], current, result)
            current.pop()
```

`TrieNode` is a separate class, not nested inside the dictionary. Python has no built in sorted map, so the children live in a plain `dict` and `sorted(node.children)` orders them only when a prefix query needs it. Insert, remove and count stay fast.

### Complexity

Let `L` be the length of a word or prefix.

- **insertWord, removeWord, updateWord, countWord:** `O(L)`.
- **findWordsByPrefix:** `O(L + size of the prefix subtree)`, plus the time to build the output strings and to sort the children of each visited node.
- **Space:** `O(total characters of the distinct stored words)`.
