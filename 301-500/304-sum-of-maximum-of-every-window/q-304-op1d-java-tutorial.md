# Sum of Maximum of Every Window in Java

#### Problem Statement
[https://codezym.com/question/304-sum-of-maximum-of-every-window](https://codezym.com/question/304-sum-of-maximum-of-every-window)

Slide the window with a monotonic deque of indices whose values decrease from front to back. The front is always the maximum of the current window. A new value removes every smaller or equal value behind it, because those can never be a maximum again, and the front is dropped once it slides out. Each index enters and leaves the deque once, so the whole sum takes `O(n)`. The sum can reach about `10^14`, so it is kept in a `long`.

---

## Approach 1: Scan Every Window

For each of the `n - k + 1` windows, scan its `k` values for the maximum.

```java
long sum = 0;
for (int start = 0; start + k <= nums.size(); start++) {
    int max = Integer.MIN_VALUE;
    for (int i = start; i < start + k; i++) {
        max = Math.max(max, nums.get(i));
    }
    sum += max;
}
```

### What Is the Problem?

This is `O(n · k)`. With `n = 100,000` and `k = 50,000` that is billions of steps. Neighbouring windows share `k - 1` values, so we keep re-scanning the same numbers.

---

## Approach 2: Monotonic Deque

### Key Observation

If index `j` comes after index `i` and `nums[j] >= nums[i]`, then `i` can never be the maximum of any window from now on. Every future window that still contains `i` also contains `j`, and `j` is at least as big and leaves later.

So the deque only keeps indices that could still become a maximum. Their values strictly decrease from front to back.

### Each Step

For index `i` with value `value`:

1. Pop from the back while the back value is `<= value`.
2. Push `i` at the back.
3. If the front index is `<= i - k`, it has left the window, so pop it from the front.
4. Once `i >= k - 1`, the front is the maximum of the window ending at `i`. Add it to the sum.

### Dry Run

`nums = [4, 2, 12, 3, 8, 7]`, `k = 3`.

| i | Value | Deque values after | Window max added |
|:---|:---|:---|:---|
| 0 | 4 | [4] | none |
| 1 | 2 | [4, 2] | none |
| 2 | 12 | [12] | 12 |
| 3 | 3 | [12, 3] | 12 |
| 4 | 8 | [12, 8] | 12 |
| 5 | 7 | [8, 7] | 8 |

At `i = 5` the index of `12` is `2`, which equals `5 - 3`, so it drops off. The sum is `12 + 12 + 12 + 8 = 44`.

### Java Code

```java
import java.util.*;

public class SumOfWindowMaximums {

    public SumOfWindowMaximums() {
    }

    public long sumOfWindowMaximums(List<Integer> nums, int k) {
        // Indices of the current window whose values decrease from front to back
        Deque<Integer> candidates = new ArrayDeque<>();
        long sum = 0;
        for (int i = 0; i < nums.size(); i++) {
            int value = nums.get(i);
            // A smaller value behind a newer, bigger one can never be a maximum again
            while (!candidates.isEmpty() && nums.get(candidates.peekLast()) <= value) {
                candidates.pollLast();
            }
            candidates.addLast(i);
            // Drop the front once it slides out of the window
            if (candidates.peekFirst() <= i - k) {
                candidates.pollFirst();
            }
            if (i >= k - 1) {
                sum += nums.get(candidates.peekFirst());
            }
        }
        return sum;
    }
}
```

### Complexity

- **Time:** `O(n)`. Each index is pushed once and popped at most once.
- **Space:** `O(k)` for the deque.
