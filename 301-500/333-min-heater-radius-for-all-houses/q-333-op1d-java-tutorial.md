# Minimum Heater Radius for All Houses in Java

#### Problem Statement
[https://codezym.com/question/333-min-heater-radius-for-all-houses](https://codezym.com/question/333-min-heater-radius-for-all-houses)

Every house only cares about its **nearest** heater. So the answer is the largest of all those nearest distances. Sort the heaters once, then for each house use binary search to find the heaters just left and just right of it, and keep the smaller distance.

It runs in `O((n + m) log m)` time, where `n` is the number of houses and `m` is the number of heaters.

---

## Why the Answer Is a Maximum of Minimums

Pick any radius `r`. A house is warm when at least one heater is within distance `r`. That happens exactly when its **nearest** heater is within `r`.

So every house needs `r ≥ nearest(house)`. The smallest `r` that works for all houses is:

```
radius = max over houses of nearest(house)
```

The whole problem becomes: find the nearest heater for each house quickly.

---

## Approach 1: Check Every Heater for Every House

For each house, look at every heater and keep the closest one.

```java
int radius = 0;
for (int house : houses) {
    int nearest = Integer.MAX_VALUE;
    for (int heater : heaters) {
        nearest = Math.min(nearest, Math.abs(house - heater));
    }
    radius = Math.max(radius, nearest);
}
return radius;
```

### What Is the Problem?

With 25,000 houses and 25,000 heaters this is 625 million distance checks. That is far too slow.

---

## Approach 2: Sort the Heaters and Binary Search

### Key Observation

Once the heaters are sorted, the nearest heater to a house is always one of **two** heaters:

- the first heater at or to the right of the house
- the heater just before it, which is to the left of the house

Any heater further right is further away than the first right one. Any heater further left is further away than the closest left one. So we never need to look beyond these two.

### Finding the Two Heaters

Binary search for `firstRight`, the first index with `spots[index] >= house`.

- If `firstRight` is a valid index, the right distance is `spots[firstRight] - house`.
- If `firstRight > 0`, the left distance is `house - spots[firstRight - 1]`.

At least one of them always exists, because there is at least one heater. The nearest distance is the smaller of the two.

Duplicate positions need no special care. Two heaters at the same spot just give the same distance twice.

### Dry Run

`houses = [0, 4, 10, 14]`, `heaters = [1, 12]` (already sorted)

| House | firstRight | Right distance | Left distance | Nearest |
|:---|:---|:---|:---|:---|
| 0 | 0 (heater 1) | 1 | none | 1 |
| 4 | 1 (heater 12) | 8 | 3 (heater 1) | 3 |
| 10 | 1 (heater 12) | 2 | 9 (heater 1) | 2 |
| 14 | 2 (past the end) | none | 2 (heater 12) | 2 |

The largest nearest distance is `3`, from the house at `4`.

### Will It Overflow?

Positions go up to `1,000,000,000`. Every distance we compute is the difference of two positions between `0` and `1,000,000,000`, so it also fits in that range. The sum `low + high` could be large, so the code writes the middle as `low + (high - low) / 2`.

### A Two Pointer Variation

If we also sort the houses, the nearest heater only moves right as we walk through the houses. A single pointer over the heaters then replaces the binary search. Sorting still costs `O(n log n + m log m)`, so the overall time does not improve. The binary search version keeps the houses in their given order, which is a little simpler.

### Java Code

```java
import java.util.*;

public class MinimumHeaterRadius {

    public MinimumHeaterRadius() {
    }

    public int findRadius(List<Integer> houses, List<Integer> heaters) {
        int[] spots = new int[heaters.size()];
        for (int i = 0; i < spots.length; i++) {
            spots[i] = heaters.get(i);
        }
        Arrays.sort(spots);

        int radius = 0;
        for (int house : houses) {
            int nearest = nearestDistance(spots, house);
            radius = Math.max(radius, nearest);
        }
        return radius;
    }

    // distance from house to the closest heater in sorted spots
    int nearestDistance(int[] spots, int house) {
        int low = 0, high = spots.length - 1;
        // find the first heater at or after the house
        int firstRight = spots.length;
        while (low <= high) {
            int mid = low + (high - low) / 2;
            if (spots[mid] >= house) {
                firstRight = mid;
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        }
        int best = Integer.MAX_VALUE;
        if (firstRight < spots.length) {
            best = spots[firstRight] - house;
        }
        if (firstRight > 0) {
            best = Math.min(best, house - spots[firstRight - 1]);
        }
        return best;
    }
}
```

### Complexity

- **Time:** `O(m log m)` to sort the heaters, plus `O(n log m)` for one binary search per house.
- **Space:** `O(m)` for the sorted copy of the heaters.
