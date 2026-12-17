# Top K Frequent Error Codes in Java

#### Problem Statement
[https://codezym.com/question/337-top-k-frequent-error-codes](https://codezym.com/question/337-top-k-frequent-error-codes)

Count every error code with a hash map. Then keep only the `k` best codes in a min heap whose root is the **weakest** code kept so far. When the heap grows past `k`, throw away the root. At the end, pop the heap and reverse to get the best code first.

It runs in `O(n + d log k)` time, where `n` is the number of log lines and `d` is the number of distinct codes.

---

## What Makes One Code Better Than Another

The order has two rules:

1. Higher frequency comes first.
2. For equal frequency, the lexicographically smaller code comes first.

The comparison is case sensitive, so `"AB"` comes before `"Ab"`, and `"Ab"` comes before `"aB"`. `String.compareTo` in Java already compares this way, character by character.

---

## Approach 1: Count Each Code by Scanning the List

For every distinct code, walk the whole list again and count how often it appears. Then sort the distinct codes by the two rules and take the first `k`.

```java
List<String> distinct = new ArrayList<>(new HashSet<>(errorCodes));
Map<String, Integer> counts = new HashMap<>();
for (String code : distinct) {
    int count = 0;
    for (String line : errorCodes) {
        if (line.equals(code)) {
            count++;
        }
    }
    counts.put(code, count);
}
distinct.sort((a, b) -> counts.get(a).equals(counts.get(b))
        ? a.compareTo(b) : counts.get(b) - counts.get(a));
return distinct.subList(0, k);
```

### What Is the Problem?

Counting costs `O(n)` per distinct code. With 100,000 lines that are mostly different, this is close to 10 billion steps.

---

## Approach 2: Hash Map Count and a Full Sort

Count all codes in **one** pass with a hash map. Then sort the `d` distinct codes with a comparator that uses the two rules, and return the first `k`.

```java
Map<String, Integer> counts = new HashMap<>();
for (String code : errorCodes) {
    counts.merge(code, 1, Integer::sum);
}
List<String> distinct = new ArrayList<>(counts.keySet());
distinct.sort((a, b) -> counts.get(a).equals(counts.get(b))
        ? a.compareTo(b) : counts.get(b) - counts.get(a));
return distinct.subList(0, k);
```

This is `O(n + d log d)` and is already fast enough. But it sorts all `d` codes even when we only want the top few. If `k` is much smaller than `d`, we can do better.

---

## Approach 3: Hash Map Count and a Heap of Size k

### Key Observation

We only need the best `k` codes. So we keep a heap of at most `k` codes, and the root of the heap is the **weakest** of them, meaning:

- the lowest count, and
- for equal counts, the lexicographically **larger** code.

Every new code is pushed into the heap. If the heap now holds `k + 1` codes, we pop the root. The code that leaves is the weakest of the `k + 1`, so it cannot be in the top `k`. Every heap operation costs `O(log k)` because the heap never holds more than `k + 1` codes.

Java's `PriorityQueue` keeps the smallest element at the root, so we give it a comparator that calls the weaker code smaller.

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

### Java Code

```java
import java.util.*;

public class TopKFrequentErrorCodes {

    public TopKFrequentErrorCodes() {
    }

    public List<String> topKFrequentErrorCodes(List<String> errorCodes, int k) {
        Map<String, Integer> counts = new HashMap<>();
        for (String code : errorCodes) {
            counts.merge(code, 1, Integer::sum);
        }

        // the root is the weakest code kept so far:
        // lowest count, and for equal counts the larger code
        PriorityQueue<String> weakestFirst = new PriorityQueue<>((a, b) -> {
            int countA = counts.get(a), countB = counts.get(b);
            if (countA != countB) {
                return Integer.compare(countA, countB);
            }
            return b.compareTo(a);
        });

        for (String code : counts.keySet()) {
            weakestFirst.offer(code);
            if (weakestFirst.size() > k) {
                weakestFirst.poll();
            }
        }

        LinkedList<String> result = new LinkedList<>();
        while (!weakestFirst.isEmpty()) {
            result.addFirst(weakestFirst.poll());
        }
        return result;
    }
}
```

### Complexity

- **Time:** `O(n)` to count, plus `O(d log k)` for the heap. Comparing two codes can look at up to 100 characters, which is a constant factor.
- **Space:** `O(d)` for the counts and `O(k)` for the heap.
