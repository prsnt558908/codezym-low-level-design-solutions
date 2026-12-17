# Count Prime-Numbered Lockers Under Inspection in Java

#### Problem Statement
[https://codezym.com/question/374-count-prime-number-lockers](https://codezym.com/question/374-count-prime-number-lockers)

Locker numbers stop at `1,000,000`, so we can afford one pass over all of them. A sieve of Eratosthenes marks which numbers are prime. A difference array marks where each zone starts and stops, and a running sum over it tells whether a locker is covered by any zone. Count the lockers that are both covered and prime.

---

## Approach 1: Walk Every Zone

For each zone, test every locker in it for primality and put the primes in a set.

```java
Set<Integer> primes = new HashSet<>();
for (int[] zone : zones) {
    for (int locker = zone[0]; locker <= zone[1]; locker++) {
        if (isPrime(locker)) {
            primes.add(locker);
        }
    }
}
return primes.size();
```

### What Is the Problem?

There can be `100,000` zones, each up to a million lockers long. Overlapping zones repeat the same lockers again and again, and each primality test costs up to `1,000` divisions.

---

## Approach 2: Sieve Plus a Difference Array

### Which Numbers Are Prime

The sieve starts with every number marked as possibly prime. For each `p` from `2` while `p · p <= limit`, if `p` is still unmarked, mark `p · p, p · p + p, ...` as composite. Starting at `p · p` is enough, since smaller multiples already have a smaller prime factor. Numbers `0` and `1` are not prime, so the count starts at `2`.

### Which Lockers Are Covered

For a zone `[first, last]`, add `1` at `change[first]` and subtract `1` at `change[last + 1]`. Then a running sum of `change` up to locker `x` equals the number of zones that cover `x`. A locker is covered when that sum is above zero. Each zone costs `O(1)` no matter how long it is, and overlaps do not cause double counting.

### Putting It Together

Walk lockers `1..highest`, keep the running sum, and count the lockers that are covered and prime.

### Dry Run

`inspectionZones = ["4,10", "7,15", "10,12"]`.

| Locker range | Zones covering | Primes counted |
|:---|:---|:---|
| 1 to 3 | 0 | none |
| 4 to 6 | 1 | 5 |
| 7 to 9 | 2 | 7 |
| 10 | 3 | none |
| 11 to 12 | 2 | 11 |
| 13 to 15 | 1 | 13 |

The answer is `4`.

### Java Code

```java
import java.util.*;

public class CountPrimeNumberedLockersUnderInspection {

    public CountPrimeNumberedLockersUnderInspection() {
    }

    public int countInspectedPrimeLockers(List<String> inspectionZones) {
        int[][] zones = new int[inspectionZones.size()][];
        int highest = 1;
        for (int i = 0; i < zones.length; i++) {
            String[] parts = inspectionZones.get(i).split(",");
            zones[i] = new int[]{Integer.parseInt(parts[0].trim()), Integer.parseInt(parts[1].trim())};
            highest = Math.max(highest, zones[i][1]);
        }
        // Mark the start and the end of every zone, then a running sum tells how many zones cover a locker
        int[] change = new int[highest + 2];
        for (int[] zone : zones) {
            change[zone[0]]++;
            change[zone[1] + 1]--;
        }
        boolean[] composite = sieve(highest);
        int count = 0;
        int covering = 0;
        for (int locker = 1; locker <= highest; locker++) {
            covering += change[locker];
            if (covering > 0 && locker >= 2 && !composite[locker]) {
                count++;
            }
        }
        return count;
    }

    // Sieve of Eratosthenes: composite[x] is true when x has a divisor other than 1 and x
    boolean[] sieve(int limit) {
        boolean[] composite = new boolean[limit + 1];
        for (int p = 2; (long) p * p <= limit; p++) {
            if (!composite[p]) {
                for (int multiple = p * p; multiple <= limit; multiple += p) {
                    composite[multiple] = true;
                }
            }
        }
        return composite;
    }
}
```

### Complexity

- **Time:** `O(z + L log log L)` where `z` is the number of zones and `L` is the highest locker number.
- **Space:** `O(L)` for the sieve and the difference array.
