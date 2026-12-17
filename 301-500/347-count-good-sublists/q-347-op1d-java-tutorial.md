# Count Good Sublists Containing N Different Integers in Java

#### Problem Statement
[https://codezym.com/question/347-count-good-sublists](https://codezym.com/question/347-count-good-sublists)

Counting sublists with **exactly** `n` distinct values is awkward for a sliding window, but counting sublists with **at most** `n` distinct values is easy. So we use

```
exactly(n) = atMost(n) - atMost(n - 1)
```

Each `atMost` call is one sliding window pass, so the whole thing runs in `O(N)` time, where `N` is the length of `nums`.

---

## Approach 1: Check Every Sublist

Fix the start, grow the end one step at a time, and keep a set of the values seen. Count every end where the set has exactly `n` values.

```java
int good = 0;
for (int start = 0; start < nums.size(); start++) {
    Set<Integer> seen = new HashSet<>();
    for (int end = start; end < nums.size(); end++) {
        seen.add(nums.get(end));
        if (seen.size() == n) {
            good++;
        } else if (seen.size() > n) {
            break;
        }
    }
}
return good;
```

### What Is the Problem?

There are about `N² / 2` sublists. With `N = 20,000` that is 200 million steps, which is too slow.

---

## Approach 2: At Most Minus At Most

### Why "Exactly" Is Hard for a Window

A sliding window works when the condition behaves in one direction. If a window is valid, every smaller window inside it should be valid too.

"At most `n` distinct" has that property. Removing values can never add a new distinct value.

"Exactly `n` distinct" does not. In `[1, 2, 1]` with `n = 2`, the window `[1, 2, 1]` is good, but its part `[1]` is not. So for one right end there can be a whole **range** of good left ends, and a single window cannot track that range cleanly.

### Key Observation

Every sublist with at most `n` distinct values has either exactly `n`, or at most `n - 1`. So

```
exactly(n) = atMost(n) - atMost(n - 1)
```

### Counting atMost(limit)

Slide a window `[left, right]` and keep a count of each value inside it, plus the number of distinct values.

1. Move `right` one step and add `nums[right]`.
2. While the window has more than `limit` distinct values, remove `nums[left]` and move `left` forward.
3. Now the window is the **longest** valid window ending at `right`. Every start from `left` to `right` also gives a valid sublist, so add `right - left + 1`.

Values are between `1` and `N`, so a plain array of size `N + 1` can hold the counts.

### Dry Run

`nums = [1, 2, 1, 3]`, `n = 2`

**atMost(2)**

| right | value | window | added |
|:---|:---|:---|:---|
| 0 | 1 | [1] | 1 |
| 1 | 2 | [1, 2] | 2 |
| 2 | 1 | [1, 2, 1] | 3 |
| 3 | 3 | shrink to [1, 3] | 2 |

`atMost(2) = 8`.

**atMost(1)**

| right | value | window | added |
|:---|:---|:---|:---|
| 0 | 1 | [1] | 1 |
| 1 | 2 | shrink to [2] | 1 |
| 2 | 1 | shrink to [1] | 1 |
| 3 | 3 | shrink to [3] | 1 |

`atMost(1) = 4`. The answer is `8 - 4 = 4`.

### Will It Overflow?

There are at most `20,000 · 20,001 / 2`, about 200 million, sublists. That fits in an `int`, but the running totals use `long` anyway, so the subtraction is always safe.

### Java Code

```java
import java.util.*;

public class CountGoodSublists {

    public CountGoodSublists() {
    }

    public int sublistsWithNDistinct(List<Integer> nums, int n) {
        return (int) (atMost(nums, n) - atMost(nums, n - 1));
    }

    // number of sublists with at most limit distinct values
    long atMost(List<Integer> nums, int limit) {
        if (limit <= 0) {
            return 0;
        }
        int[] count = new int[nums.size() + 1];
        int distinct = 0;
        long total = 0;
        int left = 0;
        for (int right = 0; right < nums.size(); right++) {
            if (count[nums.get(right)]++ == 0) {
                distinct++;
            }
            while (distinct > limit) {
                if (--count[nums.get(left)] == 0) {
                    distinct--;
                }
                left++;
            }
            // every sublist ending at right and starting in [left, right]
            total += right - left + 1;
        }
        return total;
    }
}
```

### Complexity

- **Time:** `O(N)`. Each `atMost` call moves `left` and `right` across the array once.
- **Space:** `O(N)` for the count array.
