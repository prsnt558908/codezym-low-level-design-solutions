# Move Zeroes and Count Minimum Writes in Java

#### Problem Statement
[https://codezym.com/question/289-move-zeros-count-minimum-writes](https://codezym.com/question/289-move-zeros-count-minimum-writes)

The reordered list is easy to describe without building it: the `k`-th non-zero value of `nums` ends up at index `k`, and every index after the last non-zero value holds `0`. So `moveZeroes` copies the non-zero values and pads with zeroes, and `countMinimumWrites` walks `nums` once, comparing each index with the value that will land there, with no extra list at all. Both run in `O(n)`.

---

## What Counts as a Write

A write only happens when an index ends up with a **different value**. Writing the same value back is free. So the minimum write count is just the number of indices where the original list and the reordered list differ.

In `[0, 5, 0, 5]`, the result is `[5, 5, 0, 0]`. Index 1 holds `5` before and after, and index 2 holds `0` before and after, so only indices 0 and 3 change. The answer is `2`, not the number of values that "moved".

---

## Approach 1: Build Then Compare

The most direct way is to build the reordered list and compare it with the input index by index.

```java
public int countMinimumWrites(List<Integer> nums) {
    List<Integer> target = moveZeroes(nums);
    int writes = 0;
    for (int i = 0; i < nums.size(); i++) {
        if (!nums.get(i).equals(target.get(i))) {
            writes++;
        }
    }
    return writes;
}
```

This is already `O(n)` and correct. It just allocates a second list of size `n` inside `countMinimumWrites` when the count alone is enough.

---

## Approach 2: Count Without Building

### Key Observation

We never need the whole reordered list at once. While scanning `nums`, keep `nextSlot`, the index where the next non-zero value will land.

- When we meet a non-zero `value`, it lands at `nextSlot`. If `nums[nextSlot] != value`, that index needs a write. Then move `nextSlot` forward.
- After the scan, every index from `nextSlot` to the end must hold `0`. Each of them that is non-zero needs a write.

Reading `nums[nextSlot]` is safe because `nextSlot` never passes the current index, and we never modify `nums`.

### Dry Run

`nums = [4, 0, -2, 0, 7, 0, 5]`, which becomes `[4, -2, 7, 5, 0, 0, 0]`.

| Non-zero value | Lands at | Value there now | Write? |
|:---|:---|:---|:---|
| 4 | 0 | 4 | no |
| -2 | 1 | 0 | yes |
| 7 | 2 | -2 | yes |
| 5 | 3 | 0 | yes |

Indices 4, 5 and 6 must become `0`. They hold `7`, `0` and `5`, so indices 4 and 6 need writes. The total is `3 + 2 = 5`.

### Java Code

```java
import java.util.*;

public class MoveZeroesAndCountMinimumWrites {

    public MoveZeroesAndCountMinimumWrites() {
    }

    public List<Integer> moveZeroes(List<Integer> nums) {
        List<Integer> result = new ArrayList<>(nums.size());
        for (int value : nums) {
            if (value != 0) {
                result.add(value);
            }
        }
        while (result.size() < nums.size()) {
            result.add(0);
        }
        return result;
    }

    public int countMinimumWrites(List<Integer> nums) {
        int writes = 0;
        int nextSlot = 0;
        // The k-th non-zero value lands at index k
        for (int value : nums) {
            if (value != 0) {
                if (nums.get(nextSlot) != value) {
                    writes++;
                }
                nextSlot++;
            }
        }
        // Every index from nextSlot onward must hold 0
        for (int i = nextSlot; i < nums.size(); i++) {
            if (nums.get(i) != 0) {
                writes++;
            }
        }
        return writes;
    }
}
```

### Complexity

- **Time:** `O(n)` for each method.
- **Space:** `O(n)` for the list returned by `moveZeroes`, and `O(1)` extra for `countMinimumWrites`.
