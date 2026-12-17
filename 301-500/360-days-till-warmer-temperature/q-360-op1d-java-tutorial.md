# Days Until a Warmer Temperature in Java

#### Problem Statement
[https://codezym.com/question/360-days-till-warmer-temperature](https://codezym.com/question/360-days-till-warmer-temperature)

For each day we need the first later day that is strictly warmer. Keep a stack of days that are still waiting for their warmer day. Their temperatures never rise from bottom to top, so when a new day arrives it settles every colder day sitting on top of the stack. Each day is pushed once and popped at most once, so the whole pass is `O(n)`.

---

## Approach 1: Scan Forward From Every Day

For each day `i`, walk forward until a warmer day shows up.

```java
for (int i = 0; i < n; i++) {
    for (int j = i + 1; j < n; j++) {
        if (temperatures.get(j) > temperatures.get(i)) {
            wait[i] = j - i;
            break;
        }
    }
}
```

### What Is the Problem?

A falling run of temperatures makes every day scan to the end. With `30,000` days that is about `450` million comparisons in the worst case.

---

## Approach 2: Monotonic Stack

### Key Observation

Say day `a` comes before day `b` and both are still waiting. Then `temperatures[a] >= temperatures[b]`, because if `b` were warmer, `b` would already have answered `a`. So the waiting days form a stack whose temperatures never increase from bottom to top.

### Processing a New Day

When day `i` arrives with temperature `today`:

- While the top waiting day is colder than `today`, pop it. Day `i` is its first warmer day, so its answer is `i - day`.
- Stop at the first waiting day that is as warm or warmer. Everything under it is even warmer, so none of them can be settled by `today` either.
- Push `i`, since it now waits for its own warmer day.

Days still on the stack at the end never found a warmer day and keep the answer `0`.

### Equal Temperatures

The pop condition is strictly colder. An equal temperature is not warmer, so a day with the same temperature stays on the stack, exactly as the problem asks.

### Dry Run

`temperatures = [55, 55, 56, 55, 57]`.

| Day | Temp | Popped (answer) | Stack after (temps) |
|:---|:---|:---|:---|
| 0 | 55 | none | [55] |
| 1 | 55 | none | [55, 55] |
| 2 | 56 | day 1 (1), day 0 (2) | [56] |
| 3 | 55 | none | [56, 55] |
| 4 | 57 | day 3 (1), day 2 (2) | [57] |

Day 4 is left on the stack with answer `0`. The result is `[2, 1, 2, 1, 0]`.

### Java Code

```java
import java.util.*;

public class DailyTemperatures {

    public DailyTemperatures() {
    }

    public List<Integer> dailyTemperatures(List<Integer> temperatures) {
        int n = temperatures.size();
        Integer[] wait = new Integer[n];
        Arrays.fill(wait, 0);
        // Days still waiting for a warmer day, coldest on top
        Deque<Integer> waiting = new ArrayDeque<>();
        for (int i = 0; i < n; i++) {
            int today = temperatures.get(i);
            // Today is the first warmer day for every colder day on top of the stack
            while (!waiting.isEmpty() && temperatures.get(waiting.peek()) < today) {
                int day = waiting.pop();
                wait[day] = i - day;
            }
            waiting.push(i);
        }
        return new ArrayList<>(Arrays.asList(wait));
    }
}
```

### Complexity

- **Time:** `O(n)`. Every day is pushed once and popped at most once.
- **Space:** `O(n)` for the stack and the answer list.
