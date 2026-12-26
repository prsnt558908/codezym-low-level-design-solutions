# Minimum Fuel Station Visits and Roads in Java

#### Problem Statement
[https://codezym.com/question/518-min-stations-and-roads](https://codezym.com/question/518-min-stations-and-roads)

The city alone does not tell us what the car can do next. The fuel left matters too, so we search over pairs of city and fuel. A priority queue always takes out the state with the fewest station visits, and among those the one with the fewest roads. The first time the destination comes out, we have the best route.


One more rule keeps the search small: coming back to a city is only useful if the car now has more fuel than on every earlier visit.

---

## Why Visited Cities Are Not Enough

In Example 3 the best route is `0 → 1 → 2 → 6 → 2 → 3 → 4 → 5`. City `2` appears twice. The first time the car has `2` kg of fuel left. The second time it comes from the station in city `6` and has `3` kg.


A normal breadth first search marks city `2` as visited and never comes back, so it would miss this route. The same city with a different amount of fuel is a different situation. That is why a state must be the pair `(city, fuel)`.

---

## Approach 1: Search Every State

Every state also has a cost: the station visits and the roads used so far.

- Driving along a road adds one road and uses `1` kg of fuel.
- If the road ends at a station, it also adds one visit and sets the fuel back to `p`.


Take states out of a priority queue from the cheapest to the most expensive: fewest visits first, then fewest roads. This is Dijkstra's algorithm with a pair of numbers as the distance.

```java
// Each state is {station visits, roads used, city, fuel left}
PriorityQueue<int[]> queue = new PriorityQueue<>(
        (a, b) -> a[0] != b[0] ? Integer.compare(a[0], b[0]) : Integer.compare(a[1], b[1]));
boolean[][] done = new boolean[n][p + 1];
queue.add(new int[] {0, 0, source, p});
while (!queue.isEmpty()) {
    int[] state = queue.poll();
    int city = state[2];
    int fuel = state[3];
    if (city == destination) {
        return Arrays.asList(state[0], state[1]);
    }
    if (done[city][fuel] || fuel == 0) {
        continue;
    }
    done[city][fuel] = true;
    for (int next : neighbors.get(city)) {
        if (stationSet.contains(next)) {
            queue.add(new int[] {state[0] + 1, state[1] + 1, next, p});
        } else {
            queue.add(new int[] {state[0], state[1] + 1, next, fuel - 1});
        }
    }
}
return Arrays.asList(-1, -1);
```

### What Is the Problem?

This is correct, but there can be `500 * 501`, about `250,000` states, with around `2,000,000` moves between them. Most of these states are useless: the car drives in circles and reaches the same cities again with less and less fuel.

---

## Approach 2: Only Come Back With More Fuel

### When a State Can Be Skipped

States leave the queue from the cheapest to the most expensive. So when a city comes out again, the car has paid at least as much as on every earlier visit.


If it also has the same fuel or less, there is nothing it can do now that it could not do before at a lower cost. Only more fuel can open a new route.


So one number per city is enough. `bestFuel[city]` is the most fuel the car had on any earlier visit. If the fuel now is not bigger than that, skip the state.

### Small Details

- **Fuel 0:** the car may arrive with an empty tank. At a station it refuels, and at the destination the trip is over. In any other city it is stuck.
- **Station at the destination:** arriving there counts as a visit like at any other station, so it needs no special code.
- **Source is the destination:** the first state taken out is already at the destination with cost `[0, 0]`.

### Dry Run

Example 3: roads `0-1, 1-2, 2-3, 3-4, 4-5, 2-6`, a station in city `6`, `p = 4`, from `0` to `5`. States that are skipped are not shown.

| Visits | Roads | City | Fuel | What happens |
|:---|:---|:---|:---|:---|
| 0 | 0 | 0 | 4 | start |
| 0 | 1 | 1 | 3 | drive on |
| 0 | 2 | 2 | 2 | drive on to 3 and 6 |
| 0 | 3 | 3 | 1 | drive on |
| 0 | 4 | 4 | 0 | the tank is empty, one road before city 5 |
| 1 | 3 | 6 | 4 | refuel |
| 1 | 4 | 2 | 3 | city 2 again, but 3 is more than 2 |
| 1 | 5 | 3 | 2 | 2 is more than 1 |
| 1 | 6 | 4 | 1 | 1 is more than 0 |
| 1 | 7 | 5 | 0 | destination |

The answer is `[1, 7]`.

### Java Code

```java
import java.util.*;

public class MinimumFuelStationVisitsAndRoads {

    public MinimumFuelStationVisitsAndRoads() {
    }

    public List<Integer> minStationsAndRoads(int n, List<String> roads, List<Integer> stations, int p, int source, int destination) {
        List<List<Integer>> neighbors = new ArrayList<>();
        for (int city = 0; city < n; city++) {
            neighbors.add(new ArrayList<>());
        }
        for (String road : roads) {
            String[] parts = road.split(",");
            int u = Integer.parseInt(parts[0]);
            int v = Integer.parseInt(parts[1]);
            neighbors.get(u).add(v);
            neighbors.get(v).add(u);
        }
        Set<Integer> stationSet = new HashSet<>(stations);
        // bestFuel[city]: most fuel the car had on any earlier visit to this city
        int[] bestFuel = new int[n];
        Arrays.fill(bestFuel, -1);
        // Each state is {station visits, roads used, city, fuel left}.
        // Fewest visits come out first, and among those the fewest roads.
        PriorityQueue<int[]> queue = new PriorityQueue<>(
                (a, b) -> a[0] != b[0] ? Integer.compare(a[0], b[0]) : Integer.compare(a[1], b[1]));
        queue.add(new int[] {0, 0, source, p});
        while (!queue.isEmpty()) {
            int[] state = queue.poll();
            int visits = state[0];
            int roadsUsed = state[1];
            int city = state[2];
            int fuel = state[3];
            if (city == destination) {
                return Arrays.asList(visits, roadsUsed);
            }
            // An earlier visit was not more expensive and had at least as much fuel
            if (fuel <= bestFuel[city]) {
                continue;
            }
            bestFuel[city] = fuel;
            if (fuel == 0) {
                continue; // the car is stuck here
            }
            for (int next : neighbors.get(city)) {
                if (stationSet.contains(next)) {
                    queue.add(new int[] {visits + 1, roadsUsed + 1, next, p});
                } else {
                    queue.add(new int[] {visits, roadsUsed + 1, next, fuel - 1});
                }
            }
        }
        return Arrays.asList(-1, -1);
    }
}
```

### Complexity

Let `m` be the number of roads.

- **Time:** `O(m * p * log(m * p))` in the worst case. The best fuel of a city goes up every time we continue from it, so that happens at most `p + 1` times per city. In practice it is only a few times.
- **Space:** `O(m * p)` in the worst case for the states waiting in the queue.
