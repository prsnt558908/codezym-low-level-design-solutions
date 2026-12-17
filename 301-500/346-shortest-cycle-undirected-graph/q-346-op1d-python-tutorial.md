# Find the Shortest Cycle in an Undirected Graph in Python

#### Problem Statement
[https://codezym.com/question/346-shortest-cycle-undirected-graph](https://codezym.com/question/346-shortest-cycle-undirected-graph)

Run a BFS from **every** vertex. During the BFS from `source`, whenever we see an edge `u - v` where `v` is already visited and `v` is not the parent of `u`, there is a cycle of at most `dist[u] + dist[v] + 1` edges. The smallest such value over all BFS runs is the length of the shortest cycle.

It runs in `O(V · (V + E))` time, where `V` is the number of vertices and `E` the number of edges.

---

## Approach 1: List Every Cycle

Use DFS to walk every simple path. Whenever a path returns to its starting vertex, it is a cycle, so keep the shortest one.

```python
# dfs walks simple paths that start at start
def dfs(self, start, u, length, onPath, parentEdge):
    for v, edgeId in self.adjacent[u]:
        if edgeId == parentEdge:
            continue
        if v == start:
            self.best = min(self.best, length + 1)
        elif not onPath[v]:
            onPath[v] = True
            self.dfs(start, v, length + 1, onPath, edgeId)
            onPath[v] = False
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

### Python Code

```python
from collections import deque
from typing import List


class ShortestCycle:

    def __init__(self):
        pass

    def shortestCycle(self, n: int, edges: List[str]) -> int:
        adjacent = [[] for _ in range(n)]
        for edge in edges:
            u, v = map(int, edge.split(","))
            adjacent[u].append(v)
            adjacent[v].append(u)

        best = float("inf")
        for source in range(n):
            best = min(best, self.shortestThrough(source, adjacent))
        return -1 if best == float("inf") else best

    # BFS from source, returns the shortest cycle it sees
    def shortestThrough(self, source: int, adjacent: List[List[int]]) -> float:
        n = len(adjacent)
        dist = [-1] * n
        parent = [-1] * n
        dist[source] = 0
        queue = deque([source])
        best = float("inf")

        while queue:
            u = queue.popleft()
            for v in adjacent[u]:
                if dist[v] == -1:
                    dist[v] = dist[u] + 1
                    parent[v] = u
                    queue.append(v)
                elif parent[u] != v:
                    # a second way to reach v closes a cycle
                    best = min(best, dist[u] + dist[v] + 1)
        return best
```

### Complexity

- **Time:** `O(V · (V + E))`. Each of the `V` BFS runs visits every vertex and edge once. With `V, E ≤ 1,000` that is about 2 million steps.
- **Space:** `O(V + E)` for the adjacency lists and the BFS arrays.
