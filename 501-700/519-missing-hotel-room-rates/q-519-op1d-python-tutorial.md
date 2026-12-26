# Missing Hotel Room Rates in Python

#### Problem Statement
[https://codezym.com/question/519-missing-hotel-room-rates](https://codezym.com/question/519-missing-hotel-room-rates)

Follow the rules by hand for a few nights and a simple pattern shows up. A `P` night gets a rate only if every night before it is also `P`. Then the copying goes all the way back to the confirmed rate before the range. An `N` night gets a rate only if every night after it is also `N`.


So only the `P` nights at the very start and the `N` nights at the very end have a rate. Every other open night is missing one. Counting them takes `O(n)` time and no extra memory.

---

## Approach 1: Follow the Rules for Every Night

Start at each open night and keep moving: one night back for `P`, one night forward for `N`. Stop when we leave the range, reach a closed night, or come back to a night we have already visited.

```python
n = len(rateRules)
missing = 0
for start in range(n):
    if rateRules[start] == 'C':
        continue
    visited = set()
    night = start
    while 0 <= night < n and rateRules[night] != 'C' and night not in visited:
        visited.add(night)
        night += -1 if rateRules[night] == 'P' else 1
    # Leaving the range means we reached a confirmed rate
    if 0 <= night < n:
        missing += 1
return missing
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

### Python Code

```python
class MissingHotelRoomRates:

    def __init__(self):
        pass

    def countMissingRates(self, rateRules: str) -> int:
        n = len(rateRules)
        openNights = n - rateRules.count('C')
        # P nights at the start reach the confirmed rate before the range
        fromStart = 0
        while fromStart < n and rateRules[fromStart] == 'P':
            fromStart += 1
        # N nights at the end reach the confirmed rate after the range
        fromEnd = 0
        while fromEnd < n and rateRules[n - 1 - fromEnd] == 'N':
            fromEnd += 1
        return openNights - fromStart - fromEnd
```

### Complexity

Let `n` be the number of nights.

- **Time:** `O(n)`. Counting the closed nights and both loops go over the string at most once.
- **Space:** `O(1)`. We only keep three counters.
