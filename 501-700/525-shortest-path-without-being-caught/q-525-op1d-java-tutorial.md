# Shortest Path Without Being Caught in Java

#### Problem Statement
[https://codezym.com/question/525-shortest-path-without-being-caught](https://codezym.com/question/525-shortest-path-without-being-caught)

All three questions can be answered with distances. One breadth first search (BFS) that starts from the destination tells every node how far it still has to go.

- **Shortest path:** walk from Alice and always step to the smallest neighbor that is one step closer to the destination.
- **Nodes on shortest paths:** a node is on one if its distance from Alice plus its distance to the destination equals the length of a shortest path.
- **Escaping Bob:** Bob can catch Alice exactly when he can be at the destination no later than she can.

---

## Shortest Path With the Smallest Nodes

### A First Idea

Run BFS from Alice and remember for each node where we came from. This gives a shortest path, but which one depends on the order of the edges. To follow the tie rule we would have to compare whole paths with each other.

### Search From the Destination Instead

Run BFS from the destination. Now `distance[v]` is the number of steps from node `v` to the destination.


Start at Alice. Every neighbor with a distance that is one smaller lies on a shortest path, and all other neighbors do not. Among the good ones, step to the smallest node number. Repeat until the destination is reached.


Choosing the smallest node at every position is exactly what the tie rule asks for.

---

## Follow-up 1: All Nodes on Shortest Paths

Run a second BFS from Alice. For every node we now know both distances: from Alice, and to the destination.


The shortest trip through node `v` has the length `fromAlice[v] + toDestination[v]`. If this equals the length of a shortest path, `v` lies on one of them. Otherwise it is a detour.

---

## Follow-up 2: Escaping Bob

### Approach 1: Check Every Node on the Way

Alice is at node `v` after `fromAlice[v]` turns. Bob can arrive early and wait, so he can be there at that moment if his own distance to `v` is not bigger.


So `v` is safe if `fromBob[v] > fromAlice[v]`, and Alice needs a shortest path that uses only safe nodes. After three BFS runs we know all distances, and one more search looks for such a path.

```java
Set<Integer> reached = new HashSet<>();
Queue<Integer> queue = new ArrayDeque<>();
reached.add(alice);
queue.add(alice);
while (!queue.isEmpty()) {
    int node = queue.poll();
    for (int next : neighbors.get(node)) {
        boolean onTheWay = toDestination[next] == toDestination[node] - 1;
        boolean safe = fromBob[next] == -1 || fromBob[next] > fromAlice[next];
        // add() returns false when the node was reached before
        if (onTheWay && safe && reached.add(next)) {
            queue.add(next);
        }
    }
}
return reached.contains(destination);
```

This is correct, but it does far more work than needed.

### Approach 2: Only the Destination Matters

- **Bob can be at the destination in time.** Then he goes there and waits. Every shortest path ends there, so no choice helps Alice, and she is caught.
- **Bob cannot be there in time.** Then he cannot catch her earlier either. Suppose he could be at some node `v` at the same time as Alice. From `v` he could follow the rest of her path and reach the destination together with her. But we just said that he cannot.


So all the nodes in between do not matter. Alice escapes exactly when Bob's distance to the destination is bigger than hers. One BFS from the destination gives both numbers.


If Bob cannot reach the destination at all, he cannot reach any node of her path either, so she is safe.

### Dry Run

Example 1: edges `3-2, 2-0, 3-1, 1-0, 4-3`, Alice at `3`, destination `0`, Bob at `4`.

| Node | To the destination | From Alice | Sum |
|:---|:---|:---|:---|
| 0 | 0 | 2 | 2 |
| 1 | 1 | 1 | 2 |
| 2 | 1 | 1 | 2 |
| 3 | 2 | 0 | 2 |
| 4 | 3 | 1 | 4 |

- **Shortest path:** node `3` has distance `2`. Its neighbors `1` and `2` both have distance `1`, so step to `1`, then to `0`. The path is `[3, 1, 0]`.
- **Nodes on shortest paths:** the sum is `2` for the nodes `0, 1, 2, 3`.
- **Bob:** his distance is `3`, and Alice's is `2`. She escapes.

---

## Java Code

```java
import java.util.*;

public class ShortestPathWithoutBeingCaught {

    public ShortestPathWithoutBeingCaught() {
    }

    public List<Integer> shortestPath(int n, List<String> edges, int alice, int destination) {
        List<List<Integer>> neighbors = buildGraph(n, edges);
        int[] toDestination = distancesFrom(destination, neighbors);
        List<Integer> path = new ArrayList<>();
        if (toDestination[alice] == -1) {
            return path;
        }
        int node = alice;
        path.add(node);
        while (node != destination) {
            // Smallest neighbor that is one step closer to the destination
            int best = n;
            for (int next : neighbors.get(node)) {
                if (toDestination[next] == toDestination[node] - 1) {
                    best = Math.min(best, next);
                }
            }
            node = best;
            path.add(node);
        }
        return path;
    }

    public List<Integer> nodesOnShortestPaths(int n, List<String> edges, int alice, int destination) {
        List<List<Integer>> neighbors = buildGraph(n, edges);
        int[] fromAlice = distancesFrom(alice, neighbors);
        int[] toDestination = distancesFrom(destination, neighbors);
        List<Integer> nodes = new ArrayList<>();
        int shortest = fromAlice[destination];
        if (shortest == -1) {
            return nodes;
        }
        for (int node = 0; node < n; node++) {
            // Nodes that Alice cannot reach have -1 in both arrays, so they never match
            if (fromAlice[node] + toDestination[node] == shortest) {
                nodes.add(node);
            }
        }
        return nodes;
    }

    public boolean canEscapeBob(int n, List<String> edges, int alice, int destination, int bob) {
        if (alice == destination) {
            return true;
        }
        int[] toDestination = distancesFrom(destination, buildGraph(n, edges));
        if (toDestination[alice] == -1) {
            return false;
        }
        // Bob must be unable to reach the destination, or need more turns than Alice
        return toDestination[bob] == -1 || toDestination[bob] > toDestination[alice];
    }

    // Breadth first search: number of edges from start to every node, -1 if not reachable
    int[] distancesFrom(int start, List<List<Integer>> neighbors) {
        int[] distance = new int[neighbors.size()];
        Arrays.fill(distance, -1);
        distance[start] = 0;
        Queue<Integer> queue = new ArrayDeque<>();
        queue.add(start);
        while (!queue.isEmpty()) {
            int node = queue.poll();
            for (int next : neighbors.get(node)) {
                if (distance[next] == -1) {
                    distance[next] = distance[node] + 1;
                    queue.add(next);
                }
            }
        }
        return distance;
    }

    List<List<Integer>> buildGraph(int n, List<String> edges) {
        List<List<Integer>> neighbors = new ArrayList<>();
        for (int node = 0; node < n; node++) {
            neighbors.add(new ArrayList<>());
        }
        for (String edge : edges) {
            String[] parts = edge.split(",");
            int u = Integer.parseInt(parts[0]);
            int v = Integer.parseInt(parts[1]);
            neighbors.get(u).add(v);
            neighbors.get(v).add(u);
        }
        return neighbors;
    }
}
```

### Complexity

Let `m` be the number of edges.

- **Time:** `O(n + m)` for all three methods. Each runs at most two searches, and the walk looks at the neighbors of each node on the path once.
- **Space:** `O(n + m)` for the neighbor lists and the distances.
