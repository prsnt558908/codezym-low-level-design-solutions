# Missing Hotel Room Rates in Java

#### Problem Statement
[https://codezym.com/question/519-missing-hotel-room-rates](https://codezym.com/question/519-missing-hotel-room-rates)

Follow the rules by hand for a few nights and a simple pattern shows up. A `P` night gets a rate only if every night before it is also `P`. Then the copying goes all the way back to the confirmed rate before the range. An `N` night gets a rate only if every night after it is also `N`.


So only the `P` nights at the very start and the `N` nights at the very end have a rate. Every other open night is missing one. Counting them takes `O(n)` time and no extra memory.

---

## Approach 1: Follow the Rules for Every Night

Start at each open night and keep moving: one night back for `P`, one night forward for `N`. Stop when we leave the range, reach a closed night, or come back to a night we have already visited.

```java
int n = rateRules.length();
int missing = 0;
for (int start = 0; start < n; start++) {
    if (rateRules.charAt(start) == 'C') {
        continue;
    }
    Set<Integer> visited = new HashSet<>();
    int night = start;
    // add() returns false when this night was visited before
    while (night >= 0 && night < n && rateRules.charAt(night) != 'C' && visited.add(night)) {
        night = rateRules.charAt(night) == 'P' ? night - 1 : night + 1;
    }
    // Leaving the range means we reached a confirmed rate
    if (night >= 0 && night < n) {
        missing++;
    }
}
return missing;
```

### What Is the Problem?

In a string of `100,000` times `P`, night `i` walks back `i` steps. Together that is about 5 billion steps, and the same nights are visited over and over.

---

## Approach 2: Count the Nights That Do Get a Rate

### What Can Stop a `P` Night

A `P` night copies the night before it. Look at the rule of that night.

- **`P`:** keep walking back.
- **`C`:** the hotel is closed there, so the rate is missing.
- **`N`:** it copies the next night, which is the night we just came from. The two nights copy each other forever, so the rate is missing.


The walk only succeeds if it meets nothing but `P` until it leaves the range at the front.


For an `N` night everything is mirrored. It succeeds only if it meets nothing but `N` until it leaves the range at the end.

### The Formula

`missing = open nights - P nights at the start - N nights at the end`


The two groups can never overlap, because they use different letters.

### Dry Run

| rateRules | Open nights | P at the start | N at the end | Missing |
|:---|:---|:---|:---|:---|
| PNNPPN | 6 | 1 | 1 | 4 |
| NCPPN | 4 | 0 | 1 | 3 |
| PPCNN | 4 | 2 | 2 | 0 |

In `PNNPPN`, night 3 is `N` and night 4 is `P`. They copy each other, and nights 2 and 5 lead into this pair. That is why these four nights have no rate.

### Java Code

```java
public class MissingHotelRoomRates {

    public MissingHotelRoomRates() {
    }

    public int countMissingRates(String rateRules) {
        int n = rateRules.length();
        int openNights = 0;
        for (int i = 0; i < n; i++) {
            if (rateRules.charAt(i) != 'C') {
                openNights++;
            }
        }
        // P nights at the start reach the confirmed rate before the range
        int fromStart = 0;
        while (fromStart < n && rateRules.charAt(fromStart) == 'P') {
            fromStart++;
        }
        // N nights at the end reach the confirmed rate after the range
        int fromEnd = 0;
        while (fromEnd < n && rateRules.charAt(n - 1 - fromEnd) == 'N') {
            fromEnd++;
        }
        return openNights - fromStart - fromEnd;
    }
}
```

### Complexity

Let `n` be the number of nights.

- **Time:** `O(n)`. Each of the three loops goes over the string at most once.
- **Space:** `O(1)`. We only keep three counters.
