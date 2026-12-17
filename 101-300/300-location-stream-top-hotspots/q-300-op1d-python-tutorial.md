# Location Stream: Nearest Locations and Top Hotspots in Python

#### Problem Statement
[https://codezym.com/question/300-location-stream-top-hotspots](https://codezym.com/question/300-location-stream-top-hotspots)

Round every coordinate once and store it as a **whole number of millionths** of a degree. With integers, equal locations are exactly equal, squared distances are exact, and the output format is plain digit work. Keep one entry per distinct location with its frequency. Both queries scan the distinct locations once with `heapq.nsmallest`, which keeps only the best 10 or 5 as it goes.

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

```python
def getTopHotspots(self):
    counts = {}
    for point in self.allPoints:                       # every call ever recorded
        counts[point] = counts.get(point, 0) + 1
    ordered = sorted(counts, key=lambda p: (-counts[p], p[0], p[1]))   # full sort for just 5 results
    return [self.format(lat) + "," + self.format(lon) for lat, lon in ordered[:5]]
```

### What Is the Problem?

Every query re-groups all recorded points and sorts them, `O(R log R)` for `R` recorded points, even though we only want 10 or 5 of them. Repeated points are also stored many times.

---

## Approach 2: Distinct Locations With Frequencies

### Storing Locations

A map from the rounded `(latitude, longitude)` pair to its frequency. Adding a point is one lookup and an increment.

### Nearest Locations

Scan every distinct location and keep only the best 10 with a bounded selection. The ranking key is `(squaredDistance, latitude, longitude)`, smallest first, which covers both tie-break rules. In Python, `heapq.nsmallest(10, locations, key=rank)` does exactly this. It keeps a heap of at most 10 entries while scanning, and returns them already sorted.

### Top Hotspots

The same tool works with a different key: `heapq.nsmallest(5, locations, key=(-frequency, latitude, longitude))`. Python has no built-in sorted set, so instead of keeping a ranked structure up to date on every add, we pay one `O(D)` scan per hotspot query, which is simple and fast for this input size.

### Dry Run

Example 3 records `(12.3456784, 45.6000004)`, `(12.3456782, 45.6000001)` and `(-12.3456788, 30.0000002)`.

| Input | Rounded millionths | Printed |
|:---|:---|:---|
| 12.3456784, 45.6000004 | 12345678, 45600000 | `12.345678,45.6` |
| 12.3456782, 45.6000001 | 12345678, 45600000 | same location |
| -12.3456788, 30.0000002 | -12345679, 30000000 | `-12.345679,30` |

The first location has frequency 2, so the hotspots are `["12.345678,45.6", "-12.345679,30"]`.

### Python Code

```python
import heapq
import math
from typing import List


class LocationStream:
    def __init__(self):
        # (latMicros, lonMicros) -> how many times it was recorded
        self.frequency = {}

    def addLocation(self, latitude: float, longitude: float) -> None:
        key = (self.toMicros(latitude), self.toMicros(longitude))
        self.frequency[key] = self.frequency.get(key, 0) + 1

    def getNearestLocations(self, latitude: float, longitude: float) -> List[str]:
        queryLat, queryLon = self.toMicros(latitude), self.toMicros(longitude)

        def rank(key):
            dLat, dLon = key[0] - queryLat, key[1] - queryLon
            return (dLat * dLat + dLon * dLon, key[0], key[1])

        nearest = heapq.nsmallest(10, self.frequency, key=rank)
        return [self.format(lat) + "," + self.format(lon) for lat, lon in nearest]

    def getTopHotspots(self) -> List[str]:
        top = heapq.nsmallest(5, self.frequency, key=lambda key: (-self.frequency[key], key[0], key[1]))
        return [self.format(lat) + "," + self.format(lon) for lat, lon in top]

    # Half up rounding to 6 decimals, kept as a whole number of millionths
    def toMicros(self, value: float) -> int:
        micros = math.floor(abs(value) * 1_000_000 + 0.5)
        return -micros if value < 0 else micros

    def format(self, micros: int) -> str:
        if micros == 0:
            return "0"
        sign = "-" if micros < 0 else ""
        whole, fraction = divmod(abs(micros), 1_000_000)
        fractionText = f"{fraction:06d}".rstrip("0")
        return f"{sign}{whole}.{fractionText}" if fractionText else f"{sign}{whole}"
```

### Complexity

Let `D` be the number of distinct locations.

- **addLocation:** `O(1)` on average.
- **getNearestLocations:** `O(D log 10)`, which is `O(D)`.
- **getTopHotspots:** `O(D log 5)`, which is `O(D)`.
- **Space:** `O(D)`.
