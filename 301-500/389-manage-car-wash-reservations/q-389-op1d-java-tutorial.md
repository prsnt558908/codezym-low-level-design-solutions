# Manage Non-Overlapping Car Wash Bay Reservations in Java

#### Problem Statement
[https://codezym.com/question/389-manage-car-wash-reservations](https://codezym.com/question/389-manage-car-wash-reservations)

Accepted reservations never overlap, so when they are kept sorted by start time, they are also sorted by end time. A new request can only clash with its two neighbours in that order: the reservation that starts just before it and the one that starts just after it. Checking those two is enough.

---

## Approach 1: Compare With Every Reservation

Keep a plain list of accepted reservations. Two half-open ranges `[s1, e1)` and `[s2, e2)` overlap when `s1 < e2` and `s2 < e1`. Check the new request against all of them.

```java
List<int[]> reservations = new ArrayList<>();

public boolean reserve(int washStart, int washEnd) {
    for (int[] booked : reservations) {
        if (washStart < booked[1] && booked[0] < washEnd) {
            return false;
        }
    }
    reservations.add(new int[] {washStart, washEnd});
    return true;
}
```

### Is It Good Enough?

With at most `1,000` calls this is about half a million comparisons, which is fine. But each call is `O(n)`, and a sorted structure brings that down to `O(log n)` with very little extra code. That is the answer an interviewer will look for.

---

## Approach 2: Sorted Reservations, Check Two Neighbours

### Why Only Two Neighbours Matter

Picture the accepted reservations on a line, sorted by start. Because none overlap, each one ends before the next one starts.

- Any reservation starting **at or before** `washStart` ends no later than the closest such one. So if that closest one ends by `washStart`, all earlier ones do too.
- Any reservation starting **after** `washStart` starts no earlier than the closest such one. So if that closest one starts at or after `washEnd`, all later ones do too.

### The Two Checks

1. The reservation with the largest start that is at most `washStart` must have `end <= washStart`.
2. The reservation with the smallest start that is greater than `washStart` must have `start >= washEnd`.

If both hold, save the request and return `true`. A request that starts exactly when another ends passes check 1, because the ranges are half-open.

### Using a TreeMap

A `TreeMap<Integer, Integer>` maps each accepted start to its end, kept sorted. `floorEntry(washStart)` gives the neighbour before and `higherKey(washStart)` gives the start of the neighbour after. Both run in `O(log n)`.

### Dry Run

| Request | Neighbour before | Neighbour after | Result |
|:---|:---|:---|:---|
| [75, 95) | none | none | true |
| [40, 75) | none | [75, 95) starts at 75 | true |
| [90, 110) | [75, 95) ends at 95 | none | false |
| [95, 130) | [75, 95) ends at 95 | none | true |

### Java Code

```java
import java.util.*;

public class WashBaySchedule {

    public WashBaySchedule() {
    }

    // start -> end of every accepted reservation, sorted by start
    TreeMap<Integer, Integer> reservations = new TreeMap<>();

    public boolean reserve(int washStart, int washEnd) {
        // The closest reservation starting at or before washStart must end by washStart
        Map.Entry<Integer, Integer> before = reservations.floorEntry(washStart);
        if (before != null && before.getValue() > washStart) {
            return false;
        }
        // The closest reservation starting after washStart must start at or after washEnd
        Integer nextStart = reservations.higherKey(washStart);
        if (nextStart != null && nextStart < washEnd) {
            return false;
        }
        reservations.put(washStart, washEnd);
        return true;
    }
}
```

### Complexity

- **Time:** `O(log n)` per `reserve` call.
- **Space:** `O(n)` for the accepted reservations.
