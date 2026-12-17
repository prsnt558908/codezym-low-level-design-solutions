# Location Stream: Nearest Locations and Top Hotspots in Java

#### Problem Statement
[https://codezym.com/question/300-location-stream-top-hotspots](https://codezym.com/question/300-location-stream-top-hotspots)

Round every coordinate once and store it as a **whole number of millionths** of a degree. With integers, equal locations are exactly equal, squared distances are exact, and the output format is plain digit work. Keep one entry per distinct location with its frequency. A `TreeSet` keeps every location ordered by hotspot rank, so the top 5 are just the first five entries. The nearest 10 come from one scan with a max heap of size 10.

---

## Why Integers Instead of Doubles

The rounding rule `floor(abs(value) · 1,000,000 + 0.5)` already produces a whole number. If we divide it back into a `double`, values like `0.1` cannot be stored exactly, and two locations that should tie on distance might not tie after floating point subtraction. Keeping the rounded value as an integer avoids all of that:

- Equality checks become integer comparisons.
- `dLat² + dLon²` fits easily: each difference is at most 360,000,000, so the sum stays under `2 · 10^17`, well inside a 64-bit integer.
- Formatting is splitting into whole degrees and a 6-digit fraction, then dropping trailing zeros.

Zero needs one extra thought. Both `-0.0` and `0.0` round to the integer `0`, and integers have no negative zero, so they are automatically the same location and print as `"0"`.

---

## Approach 1: Keep Every Recorded Point and Sort on Each Query

Store every `addLocation` call in a list. For a query, group equal points, sort them all and take the top 10 or top 5.

```java
public List<String> getTopHotspots() {
    Map<String, Integer> counts = new HashMap<>();
    for (long[] point : allPoints) {                  // every call ever recorded
        counts.merge(point[0] + "," + point[1], 1, Integer::sum);
    }
    List<String> keys = new ArrayList<>(counts.keySet());
    keys.sort(hotspotOrder(counts));                  // full sort for just 5 results
    return format(keys.subList(0, Math.min(5, keys.size())));
}
```

### What Is the Problem?

Every query re-groups all recorded points and sorts them, `O(R log R)` for `R` recorded points, even though we only want 10 or 5 of them. Repeated points are also stored many times.

---

## Approach 2: Distinct Locations With Frequencies

### Storing Locations

A map from the rounded `(latitude, longitude)` pair to its frequency. Adding a point is one lookup and an increment.

### Nearest Locations

Scan every distinct location and keep only the best 10 with a bounded selection. The ranking key is `(squaredDistance, latitude, longitude)`, smallest first, which covers both tie-break rules. In Java a max heap of size 10 does it: push each location, and when the heap grows to 11, pop the worst. At the end the heap holds the 10 nearest, and popping them gives them from worst to best, so we add each to the front of the result.

### Top Hotspots

Frequencies only change in `addLocation`, so we keep every distinct `Location` in a `TreeSet` ordered by `(-frequency, latitude, longitude)`. When a location is recorded again, we **remove it first**, then bump its frequency, then add it back. Removing after the change would fail, because the tree would look for it in the wrong place. `getTopHotspots` reads the first five entries.

### Dry Run

Example 3 records `(12.3456784, 45.6000004)`, `(12.3456782, 45.6000001)` and `(-12.3456788, 30.0000002)`.

| Input | Rounded millionths | Printed |
|:---|:---|:---|
| 12.3456784, 45.6000004 | 12345678, 45600000 | `12.345678,45.6` |
| 12.3456782, 45.6000001 | 12345678, 45600000 | same location |
| -12.3456788, 30.0000002 | -12345679, 30000000 | `-12.345679,30` |

The first location has frequency 2, so the hotspots are `["12.345678,45.6", "-12.345679,30"]`.

### Java Code

```java
import java.util.*;

public class LocationStream {

    public LocationStream() {
    }

    // "latMicros,lonMicros" -> the stored location and its frequency
    Map<String, Location> locations = new HashMap<>();
    // Every distinct location ordered by hotspot rank
    TreeSet<Location> byRank = new TreeSet<>((a, b) -> {
        if (a.frequency != b.frequency) {
            return Integer.compare(b.frequency, a.frequency);
        }
        if (a.latitude != b.latitude) {
            return Long.compare(a.latitude, b.latitude);
        }
        return Long.compare(a.longitude, b.longitude);
    });

    public void addLocation(double latitude, double longitude) {
        long lat = toMicros(latitude), lon = toMicros(longitude);
        String key = lat + "," + lon;
        Location location = locations.get(key);
        if (location == null) {
            location = new Location(lat, lon);
            locations.put(key, location);
        } else {
            // Take it out before its frequency changes, then put it back in its new place
            byRank.remove(location);
        }
        location.frequency++;
        byRank.add(location);
    }

    public List<String> getNearestLocations(double latitude, double longitude) {
        long queryLat = toMicros(latitude), queryLon = toMicros(longitude);
        // Max heap of the best 10 so far, the worst of them on top
        PriorityQueue<long[]> best = new PriorityQueue<>((a, b) -> {
            if (a[0] != b[0]) return Long.compare(b[0], a[0]);
            if (a[1] != b[1]) return Long.compare(b[1], a[1]);
            return Long.compare(b[2], a[2]);
        });
        for (Location location : locations.values()) {
            long dLat = location.latitude - queryLat, dLon = location.longitude - queryLon;
            best.add(new long[] {dLat * dLat + dLon * dLon, location.latitude, location.longitude});
            if (best.size() > 10) {
                best.poll();
            }
        }
        LinkedList<String> result = new LinkedList<>();
        while (!best.isEmpty()) {
            long[] entry = best.poll();
            result.addFirst(format(entry[1]) + "," + format(entry[2]));
        }
        return result;
    }

    public List<String> getTopHotspots() {
        List<String> result = new ArrayList<>();
        for (Location location : byRank) {
            if (result.size() == 5) {
                break;
            }
            result.add(format(location.latitude) + "," + format(location.longitude));
        }
        return result;
    }

    // Half up rounding to 6 decimals, kept as a whole number of millionths
    long toMicros(double value) {
        long micros = (long) Math.floor(Math.abs(value) * 1_000_000 + 0.5);
        return value < 0 ? -micros : micros;
    }

    String format(long micros) {
        if (micros == 0) {
            return "0";
        }
        String sign = micros < 0 ? "-" : "";
        long abs = Math.abs(micros);
        String fraction = String.format("%06d", abs % 1_000_000);
        int end = fraction.length();
        while (end > 0 && fraction.charAt(end - 1) == '0') {
            end--;
        }
        String whole = sign + (abs / 1_000_000);
        return end == 0 ? whole : whole + "." + fraction.substring(0, end);
    }
}

class Location {
    // Coordinates in millionths of a degree, so equality and distances are exact
    long latitude;
    long longitude;
    int frequency = 0;

    Location(long latitude, long longitude) {
        this.latitude = latitude;
        this.longitude = longitude;
    }
}
```

### Complexity

Let `D` be the number of distinct locations.

- **addLocation:** `O(log D)` for the `TreeSet` update.
- **getNearestLocations:** `O(D log 10)`, which is `O(D)`.
- **getTopHotspots:** `O(log D)` to reach the first five entries.
- **Space:** `O(D)`.
