# Cheapest Journey Between Cities in Java

#### Problem Statement
[https://codezym.com/question/323-cheapest-journey-between-cities](https://codezym.com/question/323-cheapest-journey-between-cities)

Switching to a cheaper taxi is never a bad move, so the taxi we ride is always the **cheapest rate seen so far on the route**. That makes our state a pair: the city we are in and the rate we are paying.

We run **Dijkstra over these (city, rate) states**. When a city is settled with some rate, any later visit to that city with the same or a higher rate can be thrown away, because it already costs more and keeps costing more per minute. The first time the destination comes off the queue, its cost is the answer.

---

## Why a Normal Shortest Path Is Not Enough

In a normal shortest path problem, the cheapest way to reach a city is all we need to remember. Here that is not true, because two arrivals at the same city can carry different taxis.

Take rates `[10, 1, 10, 10]` and roads `"1,3,1"`, `"1,2,2"`, `"2,3,1"`, `"3,4,100"`, going from City 1 to City 4.

- Going straight to City 3 costs `1 × 10 = 10`, but we arrive still paying `10` per minute. The last road then costs `100 × 10 = 1000`, for a total of `1010`.
- Going through City 2 costs `2 × 10 = 20` and lets us switch to the rate `1` taxi. Reaching City 3 then costs `21` in total, a bit more than `10`. But the last road now costs only `100 × 1 = 100`, for a total of **121**.

A normal Dijkstra settles City 3 at cost `10` and never looks at the arrival with cost `21`. So it returns `1010`, which is wrong.

---

## Approach 1: One State for Every Taxi You Could Be Using

The taxi in use is always the taxi of some city we already passed. So we could run Dijkstra on pairs `(city, cityWhereTaxiWasHired)`.

```java
// dist[city][taxiCity] = cheapest cost to stand in city while using taxiCity's taxi
long[][] dist = new long[n + 1][n + 1];
```

### What Is the Problem?

There can be `n × n` pairs. For `n = 100,000` that is 10 billion states, far too many to store or explore.

We need to remember less.

---

## Approach 2: Dijkstra on (City, Current Rate) With Pruning

### Key Observation 1: Always Switch to a Cheaper Taxi

Suppose we reach a city whose taxi is cheaper than ours. Whatever route we take next, the cheaper taxi pays less for every road on it. It also does not lose us any useful future switch, because a city that is not cheaper than the new taxi would not have helped anyway.

So we always switch when we can. The rate we pay is just the smallest taxi rate among the cities on the route so far. We only need to remember that rate, not which city it came from.

### Key Observation 2: A Settled Visit Beats Later Visits With a Higher Rate

Dijkstra takes states out of the queue in order of cost. Say City `v` comes out with cost `c` and rate `r`. Any later state for City `v` has cost at least `c`.

If that later state also has rate `>= r`, it is no better in any way. It arrived paying more, and it will pay at least as much for every road after this. We skip it.

So for each city we keep `bestRateSettled[city]`, the lowest rate with which it has been settled. A new state for that city is only useful if its rate is strictly lower.

### Steps

1. If `startCity == destinationCity`, return `0`.
2. Build the road list for each city. Parse every `"city1,city2,time"` string once.
3. Push `(cost 0, startCity, rate of startCity)` into a min-heap by cost.
4. Pop the cheapest state `(cost, city, rate)`:
   - If `city` is the destination, return `cost`.
   - If `rate >= bestRateSettled[city]`, skip it.
   - Otherwise set `bestRateSettled[city] = rate`. For each road `(next, time)`, the new cost is `cost + rate × time`, and the new rate is `min(rate, rate of next)`. Push it if that rate is lower than `bestRateSettled[next]`.
5. If the heap runs empty, the destination cannot be reached. Return `-1`.

The road cost is paid with the old `rate`, because we only switch after arriving in `next`.

### Dry Run

`taxiRates = [8, 5, 10, 2, 7]`, roads `1-2:3`, `2-5:5`, `2-3:1`, `3-4:2`, `4-5:4`, from City 1 to City 5.

| Popped (cost, city, rate) | What happens |
|:---|:---|
| (0, 1, 8) | settle City 1 at rate 8, push (24, 2, 5) |
| (24, 2, 5) | settle City 2 at rate 5, push (29, 3, 5), (39, 1, 5), (49, 5, 5) |
| (29, 3, 5) | settle City 3 at rate 5, push (39, 4, 2) |
| (39, 1, 5) | City 1 now settled at the lower rate 5, nothing new to push |
| (39, 4, 2) | settle City 4 at rate 2, push (43, 3, 2), (47, 5, 2) |
| (43, 3, 2) | City 3 settled again at the lower rate 2, push (45, 2, 2) |
| (45, 2, 2) | City 2 settled again at rate 2, push (51, 1, 2), (55, 5, 2) |
| (47, 5, 2) | destination reached |

Answer: **47**. The state `(49, 5, 5)` was in the queue too, but `(47, 5, 2)` came out first.

### Java Code

```java
import java.util.*;

public class CheapestJourney {

    public CheapestJourney() {
    }

    public long minimumJourneyCost(List<Integer> taxiRates, List<String> roads, int startCity, int destinationCity) {
        if (startCity == destinationCity) {
            return 0;
        }

        // graph.get(city) holds {neighbour, travelTime} pairs
        int n = taxiRates.size();
        List<List<int[]>> graph = new ArrayList<>();
        for (int i = 0; i <= n; i++) {
            graph.add(new ArrayList<>());
        }
        for (String road : roads) {
            String[] parts = road.split(",");
            int a = Integer.parseInt(parts[0].trim());
            int b = Integer.parseInt(parts[1].trim());
            int time = Integer.parseInt(parts[2].trim());
            graph.get(a).add(new int[]{b, time});
            graph.get(b).add(new int[]{a, time});
        }

        // Lowest taxi rate with which each city has been settled
        long[] bestRateSettled = new long[n + 1];
        Arrays.fill(bestRateSettled, Long.MAX_VALUE);

        // States are {costSoFar, city, rateOfTaxiInUse}, cheapest cost on top
        PriorityQueue<long[]> queue = new PriorityQueue<>((a, b) -> Long.compare(a[0], b[0]));
        queue.add(new long[]{0, startCity, taxiRates.get(startCity - 1)});

        while (!queue.isEmpty()) {
            long[] state = queue.poll();
            long cost = state[0];
            int city = (int) state[1];
            long rate = state[2];

            if (city == destinationCity) {
                return cost;
            }
            // An earlier, cheaper visit already had a rate this low or lower
            if (rate >= bestRateSettled[city]) {
                continue;
            }
            bestRateSettled[city] = rate;

            for (int[] edge : graph.get(city)) {
                int next = edge[0];
                // Pay this road with the current taxi, then switch if next is cheaper
                long nextRate = Math.min(rate, taxiRates.get(next - 1));
                if (nextRate < bestRateSettled[next]) {
                    queue.add(new long[]{cost + rate * edge[1], next, nextRate});
                }
            }
        }
        return -1;
    }
}
```

All costs are `long`. A single road can cost up to `1,000,000 × 1,000,000`, which does not fit in an `int`. The product `rate * edge[1]` is safe because `rate` is already a `long`.

### Complexity

Let `V` be the number of cities and `E` the number of roads.

- **Time:** Each time a city is settled again, its rate goes strictly down. If a city is settled at most `R` times, the work is `O(R × (V + E) log(R × E))`. In practice `R` is small, because a city is only settled again when a cheaper taxi reaches it.
- **Space:** `O(V + E)` for the roads, plus the heap.
