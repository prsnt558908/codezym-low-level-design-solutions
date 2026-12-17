# Find the Shortest Cycle in an Undirected Graph in Java

#### Problem Statement
[https://codezym.com/question/346-shortest-cycle-undirected-graph](https://codezym.com/question/346-shortest-cycle-undirected-graph)

Run a BFS from **every** vertex. During the BFS from `source`, whenever we see an edge `u - v` where `v` is already visited and `v` is not the parent of `u`, there is a cycle of at most `dist[u] + dist[v] + 1` edges. The smallest such value over all BFS runs is the length of the shortest cycle.

It runs in `O(V · (V + E))` time, where `V` is the number of vertices and `E` the number of edges.

---

## Approach 1: List Every Cycle

Use DFS to walk every simple path. Whenever a path returns to its starting vertex, it is a cycle, so keep the shortest one.

```java
// dfs walks simple paths that start at start
void dfs(int start, int u, int length, boolean[] onPath, int parentEdge) {
    for (int[] edge : adjacent.get(u)) {      // edge = {neighbour, edgeId}
        int v = edge[0], id = edge[1];
        if (id == parentEdge) {
            continue;
        }
        if (v == start) {
            best = Math.min(best, length + 1);
        } else if (!onPath[v]) {
            onPath[v] = true;
            dfs(start, v, length + 1, onPath, id);
            onPath[v] = false;
        }
    }
}
```

### What Is the Problem?

The number of simple paths can grow exponentially. A graph with 1,000 vertices and 1,000 edges can hold a huge number of them, so this does not scale.

---

## Approach 2: BFS From Every Vertex

### Key Observation

BFS finds shortest distances. It also builds a **BFS tree**: every vertex except `source` is reached through exactly one tree edge, from its `parent`. Any other edge that we meet joins two vertices that are already reached. That extra edge closes a loop.

Say BFS from `source` meets the edge `u - v` and `v` was already reached by another route. Then

```
source → ... → u → v → ... → source
```

uses `dist[u]` edges, then one edge, then `dist[v]` edges. That closed walk contains a cycle of at most `dist[u] + dist[v] + 1` edges. If the two tree paths share their first few edges, the real cycle is shorter, but it is still a cycle, so the value never undercounts.

Now take a shortest cycle `C` of length `L` and look at the BFS started from a vertex `s` **on** `C`. The BFS tree has no cycles, so at least one edge `u - v` of `C` is not a tree edge, and BFS reports it. Remove that edge from `C` and what is left is a path of `L - 1` edges from `u` to `v` that passes through `s`. So `dist[u] + dist[v] ≤ L - 1`, because BFS distances are never longer than any path. The value recorded for that edge is at most `L`.

So every value we record is at least the true answer, and the BFS from a vertex on the shortest cycle records at most the true answer. The minimum over all sources is exactly `L`.

### The Parent Check

In an undirected graph, the edge `u - parent[u]` is the tree edge we just came in on. Without the check `parent[u] != v`, every tree edge would look like a cycle of length 2. The problem says there are no repeated edges, so a real cycle always has at least 3 edges and the check is safe.

### Dry Run

Example 1: edges `0-1`, `1-2`, `2-3`, `3-0`, `0-2`. BFS from `0`:

| Step | Vertex taken | Neighbour | Result |
|:---|:---|:---|:---|
| 1 | 0 (dist 0) | 1, 3, 2 | all new, dist 1, parent 0 |
| 2 | 1 (dist 1) | 0 | parent, skip |
| 3 | 1 | 2 | already reached, not the parent, cycle `1 + 1 + 1 = 3` |

The answer is `3`, the triangle `0 → 1 → 2 → 0`. No cycle can be shorter, so the other BFS runs cannot improve it.

### Another Way With the Same Cost

You can also remove one edge `u - v` at a time and BFS for the shortest path from `u` to `v` without it. That path plus the removed edge is the shortest cycle through that edge. This is `O(E · (V + E))`, which is about the same here.

### Java Code

```java
import java.util.*;

public class ShortestCycle {

    public ShortestCycle() {
    }

    public int shortestCycle(int n, List<String> edges) {
        List<List<Integer>> adjacent = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            adjacent.add(new ArrayList<>());
        }
        for (String edge : edges) {
            String[] parts = edge.split(",");
            int u = Integer.parseInt(parts[0].trim());
            int v = Integer.parseInt(parts[1].trim());
            adjacent.get(u).add(v);
            adjacent.get(v).add(u);
        }

        int best = Integer.MAX_VALUE;
        int[] dist = new int[n];
        int[] parent = new int[n];
        for (int source = 0; source < n; source++) {
            best = Math.min(best, shortestThrough(source, adjacent, dist, parent));
        }
        return best == Integer.MAX_VALUE ? -1 : best;
    }

    // BFS from source, returns the shortest cycle it sees
    int shortestThrough(int source, List<List<Integer>> adjacent, int[] dist, int[] parent) {
        Arrays.fill(dist, -1);
        dist[source] = 0;
        parent[source] = -1;
        ArrayDeque<Integer> queue = new ArrayDeque<>();
        queue.add(source);
        int best = Integer.MAX_VALUE;

        while (!queue.isEmpty()) {
            int u = queue.poll();
            for (int v : adjacent.get(u)) {
                if (dist[v] == -1) {
                    dist[v] = dist[u] + 1;
                    parent[v] = u;
                    queue.add(v);
                } else if (parent[u] != v) {
                    // a second way to reach v closes a cycle
                    best = Math.min(best, dist[u] + dist[v] + 1);
                }
            }
        }
        return best;
    }
}
```

### Complexity

- **Time:** `O(V · (V + E))`. Each of the `V` BFS runs visits every vertex and edge once. With `V, E ≤ 1,000` that is about 2 million steps.
- **Space:** `O(V + E)` for the adjacency lists and the BFS arrays.
