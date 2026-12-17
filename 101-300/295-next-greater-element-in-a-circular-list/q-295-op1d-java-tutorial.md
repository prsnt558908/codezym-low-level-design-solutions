# Next Greater Element in a Circular List in Java

#### Problem Statement
[https://codezym.com/question/295-next-greater-element-in-a-circular-list](https://codezym.com/question/295-next-greater-element-in-a-circular-list)

Use a monotonic stack of indices still waiting for their answer, and walk the list **twice**. The second lap plays the role of wrapping around. When a value arrives, it answers every waiting index with a smaller value, popping them off the stack. Each index is pushed once and popped at most once, so the whole thing is `O(n)`.

---

## Approach 1: Search Forward From Every Index

For each `i`, step forward up to `n - 1` times, wrapping with `% n`, and stop at the first bigger value.

```java
for (int i = 0; i < n; i++) {
    int answer = -1;
    for (int step = 1; step < n; step++) {
        int value = nums.get((i + step) % n);
        if (value > nums.get(i)) {
            answer = value;
            break;
        }
    }
    result.add(answer);
}
```

### What Is the Problem?

In the worst case (for example many equal values) every search runs the full `n - 1` steps. That is `O(n²)`, about 100 million steps for `n = 10,000`.

---

## Approach 2: Monotonic Stack Over Two Laps

### Key Observation

Keep a stack of indices that have not found a bigger value yet. Their values never increase from the bottom of the stack to the top. If a smaller value sat under a bigger one, the bigger one would have answered it already.

When a new `value` arrives, every index on top of the stack with a smaller value has found its answer: it is `value`. Pop them and record it. Then push the current index.

### Handling the Circle

The answer for an index near the end may sit near the start. Walking indices `0..2n-1` and reading `nums[step % n]` visits every element a second time. During the second lap we only **answer** waiting indices, we do not push again, so each index is pushed exactly once.

Anything still on the stack after two laps has no bigger value anywhere, so it keeps `-1`. Equal values do not count as greater, which is why the pop test is a strict `<`.

### Dry Run

`nums = [3, 1, 2]`.

| Step | Value | Popped and answered | Stack after (indices) |
|:---|:---|:---|:---|
| 0 | 3 | none | [0] |
| 1 | 1 | none | [0, 1] |
| 2 | 2 | index 1 gets 2 | [0, 2] |
| 3 | 3 | index 2 gets 3 | [0] |
| 4 | 1 | none | [0] |
| 5 | 2 | none | [0] |

Index 0 is never answered, so the result is `[-1, 2, 3]`.

### Java Code

```java
import java.util.*;

public class NextGreaterCircular {

    public NextGreaterCircular() {
    }

    public List<Integer> nextGreaterElements(List<Integer> nums) {
        int n = nums.size();
        int[] answer = new int[n];
        Arrays.fill(answer, -1);
        // Indices still waiting for a greater value, their values never increase from bottom to top
        Deque<Integer> waiting = new ArrayDeque<>();
        for (int step = 0; step < 2 * n; step++) {
            int i = step % n;
            int value = nums.get(i);
            while (!waiting.isEmpty() && nums.get(waiting.peek()) < value) {
                answer[waiting.pop()] = value;
            }
            if (step < n) {
                waiting.push(i);
            }
        }
        List<Integer> result = new ArrayList<>(n);
        for (int value : answer) {
            result.add(value);
        }
        return result;
    }
}
```

### Complexity

- **Time:** `O(n)`. There are `2n` steps, and each index is pushed and popped at most once.
- **Space:** `O(n)` for the stack and the answer.
