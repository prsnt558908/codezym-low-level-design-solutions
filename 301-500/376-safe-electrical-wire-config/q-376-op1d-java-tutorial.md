# Safe Electrical Wire Configurations in Java

#### Problem Statement
[https://codezym.com/question/376-safe-electrical-wire-config](https://codezym.com/question/376-safe-electrical-wire-config)

There are `n` stations and `n` wires, and wire `i` goes out of station `i`. So every connected piece of the network has exactly one ring, with trees hanging off it. A directed cycle can only appear on a ring, and it appears only when all the ring's wires point the same way around. A ring of `L` wires therefore has `2^L - 2` safe settings, and every wire off a ring is free with `2` settings. Multiply these together modulo `1,000,000,007`.

---

## Approach 1: Try Every Direction Setting

Pick a direction for each wire and check the directed graph for a cycle, for example with a topological sort.

```java
for (int mask = 0; mask < (1 << n); mask++) {
    // wire i goes i to connectedStation[i] when bit i is 0, else the other way
    if (!hasDirectedCycle(mask)) {
        safe++;
    }
}
```

### What Is the Problem?

There are `2^n` settings, and `n` can be `200,000`.

---

## Approach 2: Find the Rings

### The Shape of the Network

Follow wire `i` from station `i` to `connectedStation[i]`. Every station has exactly one such outgoing step, so walking from any station must eventually repeat a station. Each connected piece holds as many wires as stations, which means it has exactly one ring. The rest of its wires form trees leading into that ring.

### Which Settings Create a Cycle

A directed cycle needs an undirected cycle underneath it, and the only undirected cycles are the rings. A wire that is not on a ring is never part of a cycle, so both of its directions are safe.

On a ring of `L` wires, a directed cycle exists only when every wire points the same way around: all clockwise or all counterclockwise. Out of `2^L` settings exactly `2` are bad. This also holds for `L = 2`, where two wires join the same pair of stations, and pointing them opposite ways around makes a cycle of two.

So the answer is

```
product over rings of (2^L - 2), times 2^(wires not on any ring)
```

### Finding Each Ring

Mark stations as unvisited, on the current walk, or finished. From every unvisited station, walk forward and record the step at which each station was reached. If the walk hits a station on the current walk, the ring is the part of the walk from that station onward, so its length is `walk.size() - stepOnWalk[station]`. If it hits a finished station, it only joined a piece found earlier, and there is no new ring. Every station is walked once.

### Dry Run

`connectedStation = [1, 2, 3, 0, 1, 4]`, `n = 6`.

| Walk from | Path | Ring found |
|:---|:---|:---|
| 0 | 0, 1, 2, 3, back to 0 | length 4 |
| 4 | 4, then 1 is finished | none |
| 5 | 5, then 4 is finished | none |

The ring gives `2^4 - 2 = 14`. Two wires are off the ring, giving `2^2 = 4`. The answer is `14 · 4 = 56`.

### Java Code

```java
import java.util.*;

public class SafeElectricalWireConfigurations {

    public SafeElectricalWireConfigurations() {
    }

    public int countSafeWireLayouts(List<Integer> connectedStation) {
        long mod = 1_000_000_007L;
        int n = connectedStation.size();
        // 0 = not visited, 1 = on the current walk, 2 = finished
        int[] state = new int[n];
        int[] stepOnWalk = new int[n];
        long answer = 1;
        int wiresOnRings = 0;
        for (int start = 0; start < n; start++) {
            if (state[start] != 0) {
                continue;
            }
            List<Integer> walk = new ArrayList<>();
            int station = start;
            // Follow wire i from station i until reaching a station seen before
            while (state[station] == 0) {
                state[station] = 1;
                stepOnWalk[station] = walk.size();
                walk.add(station);
                station = connectedStation.get(station);
            }
            if (state[station] == 1) {
                // Back on this walk: the stations from there on form a ring
                int ringLength = walk.size() - stepOnWalk[station];
                wiresOnRings += ringLength;
                // All directions except the two that run fully around the ring
                answer = answer * ((power(2, ringLength, mod) - 2 + mod) % mod) % mod;
            }
            for (int visited : walk) {
                state[visited] = 2;
            }
        }
        // A wire off every ring can never close a cycle, so both directions are safe
        answer = answer * power(2, n - wiresOnRings, mod) % mod;
        return (int) answer;
    }

    long power(long base, long exponent, long mod) {
        long result = 1;
        base %= mod;
        while (exponent > 0) {
            if ((exponent & 1) == 1) {
                result = result * base % mod;
            }
            base = base * base % mod;
            exponent >>= 1;
        }
        return result;
    }
}
```

### Complexity

- **Time:** `O(n log n)` at most, since every station is walked once and each ring needs one fast power.
- **Space:** `O(n)` for the station states and the walk.
