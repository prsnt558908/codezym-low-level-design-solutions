# Check If an Undirected Graph Is Bipartite in Java

#### Problem Statement
[https://codezym.com/question/342-check-undirected-graph-bipartite](https://codezym.com/question/342-check-undirected-graph-bipartite)

Try to color every node with one of two colors so that every edge joins two different colors. Start each component with color 1 and run a BFS. Every neighbour gets the opposite color of the node we came from. If we ever see an edge whose two ends already have the **same** color, the graph is not bipartite.

It runs in `O(V + E)` time, where `V` is the number of nodes and `E` the number of edges.

---

## Bipartite Means Two Colorable

Splitting the nodes into two sets with every edge going across is the same as painting each node with one of two colors so that no edge has both ends the same color. The two colors are the two sets.

---

## Approach 1: Try Every Coloring

Give every node color 0 or 1 in every possible way, and check all edges each time.

```java
for (int mask = 0; mask < (1 << n); mask++) {
    boolean valid = true;
    for (int u = 0; u < n && valid; u++) {
        for (int v : neighbors.get(u)) {
            if ((mask >> u & 1) == (mask >> v & 1)) {
                valid = false;
                break;
            }
        }
    }
    if (valid) {
        return true;
    }
}
return false;
```

### What Is the Problem?

With 100 nodes there are `2^100` colorings. That will never finish.

---

## Approach 2: BFS Coloring

### Key Observation

Inside one connected component, the color of the first node decides everything else. If node `u` has color 1, every neighbour of `u` **must** have color 2, every neighbour of those **must** have color 1, and so on. There is no choice to make, so there is nothing to search.

So we pick any uncolored node, give it color 1 and spread the colors with a BFS:

- An uncolored neighbour `v` of `u` gets `3 - color[u]`, which turns 1 into 2 and 2 into 1.
- An already colored neighbour with the **same** color as `u` is a conflict. Its color was forced by one path, and `u` forces the other color by a second path. No coloring can fix that, so we return `false`.

When the BFS of one component ends, we move to the next uncolored node. The graph can be disconnected, and each component starts fresh.

### Why a Conflict Means an Odd Cycle

A conflict happens when two forced paths reach the same edge with matching colors. Together they form a cycle with an **odd** number of edges. A graph is bipartite exactly when it has no odd cycle. A triangle is the smallest example: whichever colors you give the first two nodes, the third one clashes with one of them.

### Parsing the Input

Node `u` comes as a string like `"1,2"`, or `""` when it has no neighbours. We skip empty strings, and split the others on commas with `Integer.parseInt` for each part.

### Dry Run

`graph = ["1,2", "0,2", "0,1"]`

| Step | Node taken | Neighbour | Result |
|:---|:---|:---|:---|
| 1 | 0 (color 1) | 1 | uncolored, gets color 2 |
| 2 | 0 | 2 | uncolored, gets color 2 |
| 3 | 1 (color 2) | 0 | color 1, fine |
| 4 | 1 | 2 | color 2, same as node 1, conflict |

The answer is `false`. The three nodes form an odd cycle.

### Java Code

```java
import java.util.*;

public class CheckIfUndirectedGraphIsBipartite {

    public CheckIfUndirectedGraphIsBipartite() {
    }

    public boolean isBipartite(List<String> graph) {
        int n = graph.size();
        List<List<Integer>> neighbors = parse(graph);

        // color[v] = 0 means not visited yet, otherwise 1 or 2
        int[] color = new int[n];
        ArrayDeque<Integer> queue = new ArrayDeque<>();

        for (int start = 0; start < n; start++) {
            if (color[start] != 0) {
                continue;
            }
            // new component: start it with color 1
            color[start] = 1;
            queue.add(start);
            while (!queue.isEmpty()) {
                int u = queue.poll();
                for (int v : neighbors.get(u)) {
                    if (color[v] == 0) {
                        color[v] = 3 - color[u];
                        queue.add(v);
                    } else if (color[v] == color[u]) {
                        return false; // an edge inside one side
                    }
                }
            }
        }
        return true;
    }

    List<List<Integer>> parse(List<String> graph) {
        List<List<Integer>> neighbors = new ArrayList<>();
        for (String line : graph) {
            List<Integer> list = new ArrayList<>();
            if (!line.isEmpty()) {
                for (String part : line.split(",")) {
                    list.add(Integer.parseInt(part.trim()));
                }
            }
            neighbors.add(list);
        }
        return neighbors;
    }
}
```

### Complexity

- **Time:** `O(V + E)`. Each node enters the queue once and each edge is looked at from both ends. Parsing the strings is linear in their total length.
- **Space:** `O(V + E)` for the neighbour lists, the colors and the queue.
