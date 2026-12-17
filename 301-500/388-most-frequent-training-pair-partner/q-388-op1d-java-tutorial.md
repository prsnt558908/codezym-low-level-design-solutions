# Most Frequent Training Partner Pair in Java

#### Problem Statement
[https://codezym.com/question/388-most-frequent-training-pair-partner](https://codezym.com/question/388-most-frequent-training-pair-partner)

Count pairs straight from the sessions. Sort the player IDs of each session, then every pair `(players[i], players[j])` with `i < j` already has the smaller ID first. That gives every unordered pair one fixed key, and a hash map counts them. One scan of the map picks the pair with the highest count, breaking ties by the smaller pair.

---

## Approach 1: Check Every Pair of Players

Collect all distinct player IDs. For every pair of them, count the sessions that contain both.

```java
Set<String> ids = new TreeSet<>();
for (String session : practiceSessions) {
    ids.addAll(Arrays.asList(session.split(",")));
}
List<String> players = new ArrayList<>(ids);
List<String> best = null;
int bestCount = 0;
for (int i = 0; i < players.size(); i++) {
    for (int j = i + 1; j < players.size(); j++) {
        int count = 0;
        for (String session : practiceSessions) {
            List<String> present = Arrays.asList(session.split(","));
            if (present.contains(players.get(i)) && present.contains(players.get(j))) {
                count++;
            }
        }
        // players is sorted, so the first pair found with a count wins ties
        if (count > bestCount) {
            best = Arrays.asList(players.get(i), players.get(j));
            bestCount = count;
        }
    }
}
return best;
```

### What Is the Problem?

With `50` sessions of `50` players there can be `2,500` distinct players. That is about three million pairs, each checked against every session, while most of those pairs never trained together. Counting only pairs that actually appear is much cheaper.

---

## Approach 2: Count Pairs Inside Each Session

### One Key Per Pair

After sorting a session, the pair `(players[i], players[j])` with `i < j` always lists the smaller ID first. So `P03, P01` and `P01, P03` both become `(P01, P03)`, and the answer is already in the order the problem asks for. The map key is the two IDs joined by a comma, which is safe because IDs hold only letters and digits. A small helper `isSmaller()` compares two pairs for ties.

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

### Java Code

```java
import java.util.*;

public class MostFrequentTrainingPair {

    public MostFrequentTrainingPair() {
    }

    public List<String> findMostFrequentTrainingPair(List<String> practiceSessions) {
        // "first,second" with first < second -> sessions where both trained
        Map<String, Integer> pairCount = new HashMap<>();
        for (String session : practiceSessions) {
            String[] players = session.split(",");
            Arrays.sort(players);
            for (int i = 0; i < players.length; i++) {
                for (int j = i + 1; j < players.length; j++) {
                    pairCount.merge(players[i] + "," + players[j], 1, Integer::sum);
                }
            }
        }
        String[] best = null;
        int bestCount = 0;
        for (Map.Entry<String, Integer> entry : pairCount.entrySet()) {
            String[] pair = entry.getKey().split(",");
            int count = entry.getValue();
            if (count > bestCount || (count == bestCount && isSmaller(pair, best))) {
                best = pair;
                bestCount = count;
            }
        }
        return Arrays.asList(best[0], best[1]);
    }

    // Compares by the first player and then by the second player
    boolean isSmaller(String[] a, String[] b) {
        int byFirst = a[0].compareTo(b[0]);
        if (byFirst != 0) {
            return byFirst < 0;
        }
        return a[1].compareTo(b[1]) < 0;
    }
}
```

### Complexity

Let `S` be the number of sessions and `m` the players in one session (at most `50`).

- **Time:** `O(S · m²)` to count, plus one scan of the map.
- **Space:** one map entry per distinct pair that appears.
