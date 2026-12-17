# Remove Duplicates from a Sorted List in Java

#### Problem Statement
[https://codezym.com/question/355-remove-duplicates-from-sorted-list](https://codezym.com/question/355-remove-duplicates-from-sorted-list)

Because the list is sorted, all copies of a value sit next to each other. While building the result, a new value is allowed in unless the result already holds `frequency` copies of it, and that is true exactly when the element `frequency` places from the end of the result equals the new value. One comparison per element gives `O(n)`, and `removeDuplicates` is just the same method with `frequency = 1`.

---

## Approach 1: Count Every Value

Count how many times each value appears, then write each value `min(count, frequency)` times.

```java
Map<Integer, Integer> counts = new TreeMap<>();
for (int value : nums) {
    counts.merge(value, 1, Integer::sum);
}
List<Integer> result = new ArrayList<>();
for (Map.Entry<Integer, Integer> entry : counts.entrySet()) {
    for (int c = 0; c < Math.min(entry.getValue(), frequency); c++) {
        result.add(entry.getKey());
    }
}
```

### What Is the Problem?

It is correct, but it builds a whole extra counting map and walks the values twice. It also ignores the one thing the input gives for free: the list is sorted, so copies are already grouped together.

---

## Approach 2: Look Back `frequency` Places

### Key Observation

The result is sorted too. If it already ends with `frequency` copies of `value`, then the element `frequency` places from the end is also `value`. If that element is anything else, the result holds fewer than `frequency` copies, and adding one more is allowed.

So for each `value`:

- If the result has fewer than `frequency` elements, add it.
- Otherwise add it only when `result[size - frequency] != value`.

`removeDuplicates` is the special case `frequency = 1`: a value is added only when it differs from the last element added.

The input list is never changed, because we only read from it and write to a new list.

### Dry Run

`nums = [-4, -4, -4, -1, -1, 2, 2, 2, 2, 7]`, `frequency = 2`.

| Value | Element 2 back | Added? | Result |
|:---|:---|:---|:---|
| -4 | none | yes | [-4] |
| -4 | none | yes | [-4, -4] |
| -4 | -4 | no | [-4, -4] |
| -1 | -4 | yes | [-4, -4, -1] |
| -1 | -4 | yes | [-4, -4, -1, -1] |
| 2 | -1 | yes | [..., 2] |
| 2 | -1 | yes | [..., 2, 2] |
| 2 | 2 | no | unchanged |
| 2 | 2 | no | unchanged |
| 7 | 2 | yes | [-4, -4, -1, -1, 2, 2, 7] |

### Java Code

```java
import java.util.*;

public class RemoveDuplicatesFromSortedList {

    public RemoveDuplicatesFromSortedList() {
    }

    public List<Integer> removeDuplicates(List<Integer> nums) {
        return retainDuplicates(nums, 1);
    }

    public List<Integer> retainDuplicates(List<Integer> nums, int frequency) {
        List<Integer> result = new ArrayList<>();
        for (int value : nums) {
            // In sorted order, the value frequency places back is a copy only if this value is already full
            int size = result.size();
            if (size < frequency || result.get(size - frequency) != value) {
                result.add(value);
            }
        }
        return result;
    }
}
```

### Complexity

- **Time:** `O(n)` for each method.
- **Space:** `O(n)` for the returned list.
