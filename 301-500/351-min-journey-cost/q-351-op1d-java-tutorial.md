# Minimum Journey Cost To Reach Destination Within Time in Java

#### Problem Statement
[https://codezym.com/question/351-min-journey-cost](https://codezym.com/question/351-min-journey-cost)

Add time to the state. Let `cost[t][v]` be the least total fee to be standing in city `v` after exactly `t` minutes. Every road `u - v` taking `time` minutes moves us from `cost[t][u]` to `cost[t + time][v]`, paying the fee of `v`. Since every road takes at least one minute, filling the table in order of `t` always uses finished values. The answer is the smallest `cost[t][n - 1]` over all `t <= maxTime`.

It runs in `O(maxTime · E)` time, where `E` is the number of roads.

---

## Why Plain Dijkstra Is Not Enough

There are two things to watch: the fee we want to keep small and the time we must keep under `maxTime`.

A tempting idea is to run Dijkstra on fees and keep only the cheapest arrival at each city. That fails because the cheapest arrival might be too slow to finish in time, while a pricier but faster arrival would have made it.

Running Dijkstra on time instead has the opposite problem: the fastest route can be expensive. Example 2 shows this too. The fastest route, through city 1, costs `106`, while the route through city 2 takes exactly 6 minutes and costs only `9`.

So for each city we need to remember the best fee **for each possible arrival time**, not just one number.

---

## Approach 1: Try Every Journey

Use DFS to walk every journey from city 0, as long as the time stays within `maxTime`. Each time we stand in city `n - 1`, record the fee.

```java
// adjacent.get(u) holds {neighbour, minutes} for every road out of u
void walk(int city, int timeUsed, int feePaid) {
    if (city == destination) {
        best = Math.min(best, feePaid);
    }
    for (int[] road : adjacent.get(city)) {
        int next = road[0], minutes = road[1];
        if (timeUsed + minutes <= maxTime) {
            walk(next, timeUsed + minutes, feePaid + passingFees.get(next));
        }
    }
}
```

### What Is the Problem?

Cities can be visited again, so the number of journeys grows exponentially with the time limit. With `maxTime = 1,000` this never finishes.

---

## Approach 2: Dynamic Programming Over Time

### Key Observation

Once we know the arrival time, the fee is a simple shortest path problem. So the state is the pair **(minute, city)**.

- `cost[0][0] = passingFees[0]`, because we pay for the starting city.
- Every other entry starts at infinity.
- For each minute `t`, and each road `u - v` taking `time` minutes with `t + time <= maxTime`:

```
cost[t + time][v] = min(cost[t + time][v], cost[t][u] + fee[v])
cost[t + time][u] = min(cost[t + time][u], cost[t][v] + fee[u])
```

Roads go both ways, so we relax both directions.

### Why the Order Works

Every road takes at least one minute. So `cost[t][...]` only receives values from earlier minutes. By the time the loop reaches minute `t`, every way of arriving at minute `t` has already been tried, and `cost[t]` will not change again.

### Revisits Are Handled for Free

The problem charges a fee on every visit, even a repeat one. The table does exactly that, because each road taken adds the fee of the city it enters. A journey that goes back and forth is just a longer path through the `(minute, city)` table.

### Reading the Answer

We may reach city `n - 1` at any minute up to `maxTime`, so the answer is the smallest `cost[t][n - 1]` over all `t`. If every entry is still infinity, return `-1`.

### Dry Run

Example 2: `maxTime = 6`, roads `0-1 (1)`, `1-3 (1)`, `0-2 (4)`, `2-3 (2)`, fees `[2, 100, 3, 4]`.

| Minute | City | Fee so far | Reached by |
|:---|:---|:---|:---|
| 0 | 0 | 2 | start |
| 1 | 1 | 102 | 0 → 1 |
| 2 | 3 | 106 | 1 → 3 |
| 4 | 2 | 5 | 0 → 2 |
| 6 | 3 | 9 | 2 → 3 |

Other table entries come from going back and forth, but none of them reach city 3 more cheaply in time. City 3 is reached for `106` at minute 2 and for `9` at minute 6, so the answer is `9`.

### Java Code

```java
import java.util.*;

public class MinimumJourneyCost {

    public MinimumJourneyCost() {
    }

    public int minimumJourneyCost(int maxTime, List<String> roads, List<Integer> passingFees) {
        int n = passingFees.size();
        int[][] edges = new int[roads.size()][];
        for (int i = 0; i < roads.size(); i++) {
            String[] parts = roads.get(i).split(",");
            edges[i] = new int[] {
                Integer.parseInt(parts[0].trim()),
                Integer.parseInt(parts[1].trim()),
                Integer.parseInt(parts[2].trim())
            };
        }

        int infinity = Integer.MAX_VALUE / 2;
        // cost[t][v] = least fee to stand in city v after exactly t minutes
        int[][] cost = new int[maxTime + 1][n];
        for (int[] row : cost) {
            Arrays.fill(row, infinity);
        }
        cost[0][0] = passingFees.get(0);

        for (int t = 0; t <= maxTime; t++) {
            for (int[] edge : edges) {
                int u = edge[0], v = edge[1], time = edge[2];
                if (t + time > maxTime) {
                    continue;
                }
                // the road works in both directions
                if (cost[t][u] < infinity) {
                    cost[t + time][v] = Math.min(cost[t + time][v], cost[t][u] + passingFees.get(v));
                }
                if (cost[t][v] < infinity) {
                    cost[t + time][u] = Math.min(cost[t + time][u], cost[t][v] + passingFees.get(u));
                }
            }
        }

        int best = infinity;
        for (int t = 0; t <= maxTime; t++) {
            best = Math.min(best, cost[t][n - 1]);
        }
        return best == infinity ? -1 : best;
    }
}
```

### Complexity

- **Time:** `O(maxTime · E)`. Each minute relaxes every road in both directions. That is about 2 million updates at most.
- **Space:** `O(maxTime · n)` for the table, about one million entries.
