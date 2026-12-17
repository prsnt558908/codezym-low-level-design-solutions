# Songs Played Too Soon in Java

#### Problem Statement
[https://codezym.com/question/401-songs-repeated](https://codezym.com/question/401-songs-repeated)

When a song plays at position `i`, the earlier play closest to it is the latest one. If even that play is more than `gapLimit` away, every older play is further still. So one map from song to its latest position is enough: a single left to right pass checks each play against it, and the song is added the first time a check succeeds.

---

## Approach 1: Look Back Over the Window

For each position, scan back up to `gapLimit` positions for the same song.

```java
List<Integer> result = new ArrayList<>();
Set<Integer> found = new HashSet<>();
for (int i = 0; i < playHistory.size(); i++) {
    int song = playHistory.get(i);
    for (int j = Math.max(0, i - gapLimit); j < i; j++) {
        if (playHistory.get(j) == song && found.add(song)) {
            result.add(song);
            break;
        }
    }
}
return result;
```

### What Is the Problem?

Both the list and `gapLimit` can be `100,000`, so the scans can reach about `10^10` steps. We only ever need one earlier play per song, the most recent one.

---

## Approach 2: Remember the Latest Play of Each Song

### Why the Latest Play Is Enough

Take a song with plays at positions `p1 < p2 < p3`. The closest pair always uses neighbouring plays, because `p3 - p1` is larger than `p3 - p2`. So checking each play against the play just before it covers every pair that could qualify.

### The Order of the Result

A song qualifies at the first position `i` whose check succeeds. Walking left to right and appending the song at that moment gives exactly the order the problem asks for. A set of songs already found stops a song from being added twice.

### Dry Run

`playHistory = [60, 70, 60, 70, 60]`, `gapLimit = 2`

| Position | Song | Latest earlier play | Distance | Result |
|:---|:---|:---|:---|:---|
| 0 | 60 | none | none | [] |
| 1 | 70 | none | none | [] |
| 2 | 60 | 0 | 2 | [60] |
| 3 | 70 | 1 | 2 | [60, 70] |
| 4 | 60 | 2 | 2 | already found |

### Java Code

```java
import java.util.*;

public class SongRepeatChecker {

    public SongRepeatChecker() {
    }

    public List<Integer> findSongsPlayedTooSoon(List<Integer> playHistory, int gapLimit) {
        // song -> position of its latest play so far
        Map<Integer, Integer> lastPlayed = new HashMap<>();
        Set<Integer> found = new HashSet<>();
        List<Integer> result = new ArrayList<>();
        for (int i = 0; i < playHistory.size(); i++) {
            int song = playHistory.get(i);
            Integer previous = lastPlayed.get(song);
            // The latest earlier play is the closest one, so it is the only one to check
            if (previous != null && i - previous <= gapLimit && found.add(song)) {
                result.add(song);
            }
            lastPlayed.put(song, i);
        }
        return result;
    }
}
```

### Complexity

Let `n` be the length of `playHistory`.

- **Time:** `O(n)` on average, one map lookup and update per play.
- **Space:** `O(n)` for the map and the set.
