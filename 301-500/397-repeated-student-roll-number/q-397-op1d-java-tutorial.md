# Repeated Student Roll Number in Java

#### Problem Statement
[https://codezym.com/question/397-repeated-student-roll-number](https://codezym.com/question/397-repeated-student-roll-number)

Read the list as a linked structure: from index `i`, follow an arrow to index `rollNumbers[i]`. Every value is between `1` and `n`, so the arrows never leave the list, and index `0` has no arrow pointing into it. Two indexes holding the same roll number point to the same place, and that place is where the path from `0` enters a cycle. Floyd's tortoise and hare finds the start of a cycle with two pointers and no extra memory.

---

## Approach 1: Compare Every Pair

Check each pair of positions for equal values.

```java
for (int i = 0; i < rollNumbers.size(); i++) {
    for (int j = i + 1; j < rollNumbers.size(); j++) {
        if (rollNumbers.get(i).equals(rollNumbers.get(j))) {
            return rollNumbers.get(i);
        }
    }
}
return -1;
```

### What Is the Problem?

It respects both rules, but `n` can be `100,000`, so the pairs add up to about `5 · 10^9` comparisons. Sorting or a hash set would be fast, but sorting changes the list and a set uses extra space that grows with `n`.

---

## Approach 2: Binary Search on the Value

Before the linear answer, there is a useful middle step. For a guess `mid`, count how many entries are `<= mid`. If there is no repeat among `1..mid`, that count is at most `mid`. If the repeated value is `<= mid`, the count is more than `mid`. So the smallest `mid` whose count exceeds `mid` is the answer. Each count is one pass over the list, which gives `O(n log n)` time and `O(1)` space. That already meets the rules, but the follow-up asks for linear time.

---

## Approach 3: Floyd's Cycle Detection

### Why There Is a Cycle

There are `n + 1` indexes and only `n` possible values, so by the pigeonhole principle some value appears twice. That also answers the first follow-up question.

Start at index `0` and keep following arrows. The path can never come back to `0`, because no value is `0`. It can only visit `n + 1` places, so it must eventually reach a place it has seen before. The first such place has two arrows pointing into it, one from the path and one from inside the cycle. Two arrows into one place means two indexes share a value, so that place is the repeated roll number.

### Phase 1: Meet Inside the Cycle

Move `slow` one step and `fast` two steps at a time. Once both are inside the cycle, `fast` gains one step per move, so they must meet.

### Phase 2: Find the Cycle Entrance

Say the path before the cycle has length `L`, the cycle has length `C`, and they met `x` steps after the entrance. `slow` walked `L + x` steps and `fast` walked twice that, which is a whole number of extra loops. So `L + x` is a multiple of `C`, which means walking `L` more steps from the meeting point lands exactly on the entrance. Put one pointer back at index `0`, move both one step at a time, and they meet at the entrance after `L` steps.

### Dry Run

`rollNumbers = [2, 4, 1, 3, 1]`

The path from index `0` is `0 → 2 → 1 → 4 → 1 → 4 ...`, so the cycle is `1 → 4 → 1` and its entrance is `1`.

| Step | slow | fast |
|:---|:---|:---|
| Start | 2 | 1 |
| 1 | 1 | 1 |

They meet at `1`. In phase 2, one pointer restarts at `0`: `0 → 2 → 1` and `1 → 4 → 1`, so both reach `1` together. The answer is `1`.

### Java Code

```java
import java.util.*;

public class RepeatedStudentRollNumber {

    public RepeatedStudentRollNumber() {
    }

    public int findDuplicateRollNumber(List<Integer> rollNumbers) {
        // Treat each index i as a node with an arrow to rollNumbers[i].
        // The repeated roll number is where the cycle starts.
        int slow = rollNumbers.get(0);
        int fast = rollNumbers.get(rollNumbers.get(0));
        // Phase 1: fast moves two steps, slow one, until they meet inside the cycle
        while (slow != fast) {
            slow = rollNumbers.get(slow);
            fast = rollNumbers.get(rollNumbers.get(fast));
        }
        // Phase 2: restart one pointer from the beginning, both move one step
        slow = 0;
        while (slow != fast) {
            slow = rollNumbers.get(slow);
            fast = rollNumbers.get(fast);
        }
        return slow;
    }
}
```

### Complexity

- **Time:** `O(n)`. Each phase moves the pointers at most a few times around the path and the cycle.
- **Space:** `O(1)`. Only two pointers, and the list is never changed.
