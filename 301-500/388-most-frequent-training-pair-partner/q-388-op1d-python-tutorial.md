# Most Frequent Training Partner Pair in Python

#### Problem Statement
[https://codezym.com/question/388-most-frequent-training-pair-partner](https://codezym.com/question/388-most-frequent-training-pair-partner)

Count pairs straight from the sessions. Sort the player IDs of each session, then every pair `(players[i], players[j])` with `i < j` already has the smaller ID first. That gives every unordered pair one fixed key, and a hash map counts them. One scan of the map picks the pair with the highest count, breaking ties by the smaller pair.

---

## Approach 1: Check Every Pair of Players

Collect all distinct player IDs. For every pair of them, count the sessions that contain both.

```python
players = sorted({player for session in practiceSessions
                  for player in session.split(",")})
best = None
bestCount = 0
for i in range(len(players)):
    for j in range(i + 1, len(players)):
        count = 0
        for session in practiceSessions:
            present = session.split(",")
            if players[i] in present and players[j] in present:
                count += 1
        # players is sorted, so the first pair found with a count wins ties
        if count > bestCount:
            best = [players[i], players[j]]
            bestCount = count
return best
```

### What Is the Problem?

With `50` sessions of `50` players there can be `2,500` distinct players. That is about three million pairs, each checked against every session, while most of those pairs never trained together. Counting only pairs that actually appear is much cheaper.

---

## Approach 2: Count Pairs Inside Each Session

### One Key Per Pair

After sorting a session, the pair `(players[i], players[j])` with `i < j` always lists the smaller ID first. So `P03, P01` and `P01, P03` both become `(P01, P03)`, and the answer is already in the order the problem asks for. The map key is a tuple of the two IDs, and tuples compare by the first item and then the second, which is exactly the tie rule.

IDs within a session are distinct, so each pair is counted at most once per session without any extra check.

### Picking the Answer

Scan the map. Keep the pair with the highest count, and on a tie keep the pair that is smaller by its first ID and then by its second ID.

### Dry Run

```
"T05,T02,T09"  ->  T02, T05, T09   pairs: T02-T05, T02-T09, T05-T09
"T02,T05"      ->  T02, T05        pairs: T02-T05
"T07,T02,T05"  ->  T02, T05, T07   pairs: T02-T05, T02-T07, T05-T07
"T09,T07"      ->  T07, T09        pairs: T07-T09
```

`T02-T05` appears `3` times, more than any other pair, so the answer is `["T02", "T05"]`.

### Python Code

```python
from typing import List


class MostFrequentTrainingPair:

    def __init__(self):
        pass

    def findMostFrequentTrainingPair(self, practiceSessions: List[str]) -> List[str]:
        # (first, second) with first < second -> sessions where both trained
        pairCount = {}
        for session in practiceSessions:
            players = sorted(session.split(","))
            for i in range(len(players)):
                for j in range(i + 1, len(players)):
                    pair = (players[i], players[j])
                    pairCount[pair] = pairCount.get(pair, 0) + 1
        best = None
        bestCount = 0
        for pair, count in pairCount.items():
            # Tuples compare by the first player and then by the second player
            if count > bestCount or (count == bestCount and pair < best):
                best = pair
                bestCount = count
        return list(best)
```

### Complexity

Let `S` be the number of sessions and `m` the players in one session (at most `50`).

- **Time:** `O(S · m²)` to count, plus one scan of the map.
- **Space:** one map entry per distinct pair that appears.
