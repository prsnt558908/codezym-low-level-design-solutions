# Minimum Parcel Transfer Trips in Java

#### Problem Statement
[https://codezym.com/question/377-min-parcel-transfer-tips](https://codezym.com/question/377-min-parcel-transfer-tips)

Every trip carries one or two parcels, so the goal is to make as many good pairs as possible. Sort the weights and look at the heaviest parcel left. It leaves on this trip no matter what. The only question is whether the lightest parcel left can ride with it. Two pointers, one at each end of the sorted list, answer that in a single pass.

---

## Approach 1: Try Every Pairing

A brute force answer picks the first parcel still waiting, then tries sending it alone and with every other parcel that fits. It keeps the smallest trip count found.

```java
// mask holds the parcels still waiting
int minTrips(List<Integer> w, int maximumLoad, int mask) {
    if (mask == 0) {
        return 0;
    }
    int first = Integer.numberOfTrailingZeros(mask);
    int rest = mask & ~(1 << first);
    int best = 1 + minTrips(w, maximumLoad, rest);
    for (int j = 0; j < w.size(); j++) {
        if ((rest >> j & 1) == 1 && w.get(first) + w.get(j) <= maximumLoad) {
            best = Math.min(best, 1 + minTrips(w, maximumLoad, rest & ~(1 << j)));
        }
    }
    return best;
}
```

### What Is the Problem?

The number of ways to pair parcels grows faster than exponentially. With up to `100,000` parcels this is hopeless. We need a rule that tells us the right partner straight away.

---

## Approach 2: Sort and Pair the Ends

### Why the Heaviest Parcel Goes First

Look at the heaviest parcel `H`. It must travel at some point, so give it the best chance of a partner. The parcel most likely to fit next to it is the lightest one `L`, because any other parcel is at least as heavy.

- If `L + H` fits, send them together. Swapping `L` for any other partner can never help, because `L` is the easiest parcel to fit anywhere.
- If `L + H` does not fit, then no parcel fits with `H`. It travels alone.

Either way one trip is used and `H` is gone. The same reasoning repeats on the parcels that are left.

### Two Pointers

After sorting, `light` points at the smallest weight and `heavy` points at the largest.

1. If `light < heavy` and the two weights add up to at most `maximumLoad`, move `light` forward. The light parcel joins this trip.
2. Always move `heavy` back. The heavy parcel leaves on this trip.
3. Count one trip.

The loop runs while `light <= heavy`. When they meet on the same parcel, that parcel travels alone. The weights are sorted in a copy, so the input list stays as it was.

### Dry Run

`parcelWeights = [15, 25, 35, 45, 55]`, `maximumLoad = 70`

| Trip | Lightest | Heaviest | Fits? | Carried |
|:---|:---|:---|:---|:---|
| 1 | 15 | 55 | 70, yes | 15 + 55 |
| 2 | 25 | 45 | 70, yes | 25 + 45 |
| 3 | 35 | 35 | same parcel | 35 alone |

The answer is `3`.

With `[29, 34, 47, 68]` and `80`: `29 + 68 = 97` is too heavy, so `68` goes alone. Then `29 + 47 = 76` fits. Then `34` goes alone. That is `3` trips.

### Java Code

```java
import java.util.*;

public class MinimumParcelTransferTrips {

    public MinimumParcelTransferTrips() {
    }

    public int minimumTransferTrips(List<Integer> parcelWeights, int maximumLoad) {
        // Sort a copy so the input list is left as it was
        List<Integer> weights = new ArrayList<>(parcelWeights);
        Collections.sort(weights);
        int light = 0;
        int heavy = weights.size() - 1;
        int trips = 0;
        while (light <= heavy) {
            // The heaviest parcel always leaves now. The lightest joins it if they fit together.
            if (light < heavy && (long) weights.get(light) + weights.get(heavy) <= maximumLoad) {
                light++;
            }
            heavy--;
            trips++;
        }
        return trips;
    }
}
```

### Complexity

- **Time:** `O(n log n)` for the sort. The two pointer pass is `O(n)`.
- **Space:** `O(n)` for the sorted copy.
