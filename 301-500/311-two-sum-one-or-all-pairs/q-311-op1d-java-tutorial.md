# Two Sum With One or All Pairs in Java

#### Problem Statement
[https://codezym.com/question/311-two-sum-one-or-all-pairs](https://codezym.com/question/311-two-sum-one-or-all-pairs)

For every number there is only one value that completes the pair: `target - number`. So we do not have to try all the other numbers. We only ask a map whether this value exists, and at which index.


To find one pair, the map stores one index per value. To find all pairs, it stores the list of all indexes of a value, because every repeated value gives more pairs.

---

## Approach 1: Check Every Pair

Two loops go through all pairs `i < j`.

```java
List<String> result = new ArrayList<>();
for (int i = 0; i < nums.size(); i++) {
    for (int j = i + 1; j < nums.size(); j++) {
        if (nums.get(i) + nums.get(j) == target) {
            result.add(i + "," + j);
        }
    }
}
return result;
```

The pairs even come out in the right order. For `twoSum` we could return the first pair we find.

### What Is the Problem?

This takes `O(n^2)` time. `10,000` numbers have about 50 million pairs, and usually only a few of them have the right sum.

---

## Approach 2: Ask a Map for the Missing Value

### One Pair

Go through the list once, and remember every value with its index in a map. For each number, first look for `target - number` in the map.

- **It is there:** return the stored index and the current index. The stored one was seen earlier, so it is always the smaller one.
- **It is not there:** store the current number and go on.


The order matters: look first, store later. Otherwise a single `6` would find itself when the target is `12`.

### All Pairs

One index per value is not enough here. In `[2, 2, 2, 2]` with target `4`, every index forms a pair with every other index.


So first build a map from each value to the list of all its indexes. Then go through the numbers again. For index `i`, take the list of `target - nums[i]`, and add a pair for every index `j` in this list that is bigger than `i`.


The check `j > i` does two jobs. Every pair is added only once, and no element is paired with itself.


Sorting is not needed. `i` only goes up, and the indexes in every list go up too, so the pairs are already in the right order.

### Dry Run

`twoSumAll(nums = [4, 1, 5, 3, 3, 7, -1], target = 6)`


The map is `4: [0]`, `1: [1]`, `5: [2]`, `3: [3, 4]`, `7: [5]`, `-1: [6]`.

| i | nums[i] | Missing value | Its indexes | New pairs |
|:---|:---|:---|:---|:---|
| 0 | 4 | 2 | none | none |
| 1 | 1 | 5 | 2 | `1,2` |
| 2 | 5 | 1 | 1 | none, 1 is before 2 |
| 3 | 3 | 3 | 3, 4 | `3,4` |
| 4 | 3 | 3 | 3, 4 | none |
| 5 | 7 | -1 | 6 | `5,6` |
| 6 | -1 | 7 | 5 | none |

The answer is `["1,2", "3,4", "5,6"]`.

### Java Code

```java
import java.util.*;

public class TwoSumPairs {

    public TwoSumPairs() {
    }

    public List<Integer> twoSum(List<Integer> nums, int target) {
        // Value -> index where it was seen
        Map<Integer, Integer> seenAt = new HashMap<>();
        for (int j = 0; j < nums.size(); j++) {
            int missing = target - nums.get(j);
            if (seenAt.containsKey(missing)) {
                return Arrays.asList(seenAt.get(missing), j);
            }
            // Store it after the check, so a number never finds itself
            seenAt.put(nums.get(j), j);
        }
        return new ArrayList<>(); // never happens, there is always one pair
    }

    public List<String> twoSumAll(List<Integer> nums, int target) {
        // Value -> all its indexes, smallest first
        Map<Integer, List<Integer>> indexes = new HashMap<>();
        for (int i = 0; i < nums.size(); i++) {
            indexes.computeIfAbsent(nums.get(i), k -> new ArrayList<>()).add(i);
        }
        List<String> result = new ArrayList<>();
        for (int i = 0; i < nums.size(); i++) {
            int missing = target - nums.get(i);
            for (int j : indexes.getOrDefault(missing, new ArrayList<>())) {
                // Smaller indexes already had their turn
                if (j > i) {
                    result.add(i + "," + j);
                }
            }
        }
        return result;
    }
}
```

### Complexity

Let `n` be the size of the list and `p` the number of pairs in the answer.

- **`twoSum`:** `O(n)` time and space.
- **`twoSumAll`:** `O(n + p)` time. Every pair is looked at twice, once from each of its two indexes. The map needs `O(n)` space.


If all numbers are equal, `p` itself can be about `n^2 / 2`. No method can be faster than writing down its own answer.
