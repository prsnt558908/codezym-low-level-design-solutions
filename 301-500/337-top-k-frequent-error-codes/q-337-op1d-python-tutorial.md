# Top K Frequent Error Codes in Python

#### Problem Statement
[https://codezym.com/question/337-top-k-frequent-error-codes](https://codezym.com/question/337-top-k-frequent-error-codes)

Count every error code with a hash map. Then keep only the `k` best codes in a min heap whose root is the **weakest** code kept so far. When the heap grows past `k`, throw away the root. At the end, pop the heap and reverse to get the best code first.

It runs in `O(n + d log k)` time, where `n` is the number of log lines and `d` is the number of distinct codes.

---

## What Makes One Code Better Than Another

The order has two rules:

1. Higher frequency comes first.
2. For equal frequency, the lexicographically smaller code comes first.

The comparison is case sensitive, so `"AB"` comes before `"Ab"`, and `"Ab"` comes before `"aB"`. Python compares strings this way by default, character by character.

---

## Approach 1: Count Each Code by Scanning the List

For every distinct code, walk the whole list again and count how often it appears. Then sort the distinct codes by the two rules and take the first `k`.

```python
distinct = list(set(errorCodes))
counts = {}
for code in distinct:
    counts[code] = sum(1 for line in errorCodes if line == code)
distinct.sort(key=lambda code: (-counts[code], code))
return distinct[:k]
```

### What Is the Problem?

Counting costs `O(n)` per distinct code. With 100,000 lines that are mostly different, this is close to 10 billion steps.

---

## Approach 2: Hash Map Count and a Full Sort

Count all codes in **one** pass with a hash map. Then sort the `d` distinct codes with a comparator that uses the two rules, and return the first `k`.

```python
counts = {}
for code in errorCodes:
    counts[code] = counts.get(code, 0) + 1
distinct = sorted(counts, key=lambda code: (-counts[code], code))
return distinct[:k]
```

This is `O(n + d log d)` and is already fast enough. But it sorts all `d` codes even when we only want the top few. If `k` is much smaller than `d`, we can do better.

---

## Approach 3: Hash Map Count and a Heap of Size k

### Key Observation

We only need the best `k` codes. So we keep a heap of at most `k` codes, and the root of the heap is the **weakest** of them, meaning:

- the lowest count, and
- for equal counts, the lexicographically **larger** code.

Every new code is pushed into the heap. If the heap now holds `k + 1` codes, we pop the root. The code that leaves is the weakest of the `k + 1`, so it cannot be in the top `k`. Every heap operation costs `O(log k)` because the heap never holds more than `k + 1` codes.

Python's `heapq` keeps the smallest element at the root. We wrap each code in a small `HeapEntry` class whose `__lt__` calls the weaker entry smaller, so `heappop` always removes the weakest code.

Note that the tie rule is flipped inside the heap. In the answer, the smaller code wins a tie. So in the heap, the larger code is the weaker one and must come out first.

### Building the Answer

After the loop the heap holds exactly the top `k` codes. Popping gives them from weakest to strongest, so we reverse that order.

### Dry Run

`errorCodes = ["NETWORK", "DISK", "NETWORK", "MEMORY", "DISK", "NETWORK", "MEMORY", "MEMORY"]`, `k = 1`

Counts: `NETWORK = 3`, `DISK = 2`, `MEMORY = 3`. Suppose the map hands them to us in that order.

| Push | Heap before pop | Popped (weakest) | Heap after |
|:---|:---|:---|:---|
| NETWORK (3) | NETWORK | none | NETWORK |
| DISK (2) | NETWORK, DISK | DISK, lower count | NETWORK |
| MEMORY (3) | NETWORK, MEMORY | NETWORK, same count but larger code | MEMORY |

The answer is `["MEMORY"]`.

### Python Code

```python
import heapq
from typing import List


class HeapEntry:
    def __init__(self, count: int, code: str):
        self.count = count
        self.code = code

    # the weakest entry comes out of the heap first:
    # lowest count, and for equal counts the larger code
    def __lt__(self, other: "HeapEntry") -> bool:
        if self.count != other.count:
            return self.count < other.count
        return self.code > other.code


class TopKFrequentErrorCodes:

    def __init__(self):
        pass

    def topKFrequentErrorCodes(self, errorCodes: List[str], k: int) -> List[str]:
        counts = {}
        for code in errorCodes:
            counts[code] = counts.get(code, 0) + 1

        weakestFirst = []
        for code, count in counts.items():
            heapq.heappush(weakestFirst, HeapEntry(count, code))
            if len(weakestFirst) > k:
                heapq.heappop(weakestFirst)

        result = []
        while weakestFirst:
            result.append(heapq.heappop(weakestFirst).code)
        result.reverse()
        return result
```

### Complexity

- **Time:** `O(n)` to count, plus `O(d log k)` for the heap. Comparing two codes can look at up to 100 characters, which is a constant factor.
- **Space:** `O(d)` for the counts and `O(k)` for the heap.
