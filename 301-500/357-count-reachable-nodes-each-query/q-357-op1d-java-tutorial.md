# Count Other Nodes Reachable for Each Query in Java

#### Problem Statement
[https://codezym.com/question/357-count-reachable-nodes-each-query](https://codezym.com/question/357-count-reachable-nodes-each-query)

Every node in a connected component can reach every other node in it, so the answer for a query is just its component size minus one. Build the components once with a Disjoint Set Union (union-find) that also tracks the size of each set, then answer every query with one `find`. That costs about `O((n + E + q) · α(n))`, which is practically linear.

---

## Approach 1: Search From Every Query

For each query, run a BFS or DFS from that node and count the nodes it visits.

```java
for (int start : queries) {
    boolean[] seen = new boolean[nodeCount];
    Deque<Integer> queue = new ArrayDeque<>(List.of(start));
    seen[start] = true;
    int count = 0;
    while (!queue.isEmpty()) {
        for (int next : adjacent.get(queue.poll())) {
            if (!seen[next]) {
                seen[next] = true;
                count++;
                queue.add(next);
            }
        }
    }
    result.add(count);
}
```

### What Is the Problem?

One search can visit the whole graph, `O(n + E)`. With 100,000 queries on one big component, that is about `10^10` steps. Queries also repeat, and nodes in the same component always share the same answer, so we keep redoing the same work.

---

## Approach 2: Union-Find With Sizes

### Key Observation

Reachability does not depend on the query. Once we know which component each node belongs to and how big that component is, every query is a lookup.

### Building the Components

- Start with every node as its own set of size 1.
- For each edge `a,b`, find the roots of `a` and `b`. If they are the same (a self-loop, a duplicate edge, or two nodes already connected), skip it.
- Otherwise attach the smaller tree under the bigger one and add the sizes.

`find` uses path halving: while walking up, each node is pointed at its grandparent. Together with union by size, this keeps the trees almost flat.

### Answering Queries

For a query node, the result is `size[find(node)] - 1`. An isolated node is its own set of size 1, so it gets `0`.

### Dry Run

Example 1: 7 nodes, edges `0,1`, `1,2`, `3,4`, `4,5`.

| Edge | Sets afterwards |
|:---|:---|
| 0,1 | {0, 1} {2} {3} {4} {5} {6} |
| 1,2 | {0, 1, 2} {3} {4} {5} {6} |
| 3,4 | {0, 1, 2} {3, 4} {5} {6} |
| 4,5 | {0, 1, 2} {3, 4, 5} {6} |

Queries `0, 3, 6, 2` give `3 - 1 = 2`, `3 - 1 = 2`, `1 - 1 = 0` and `2`.

### Java Code

```java
import java.util.*;

public class CountOtherNodesReachable {

    public CountOtherNodesReachable() {
    }

    public List<Integer> countReachableNodes(int nodeCount, List<String> edges, List<Integer> queries) {
        int[] parent = new int[nodeCount];
        int[] size = new int[nodeCount];
        for (int v = 0; v < nodeCount; v++) {
            parent[v] = v;
            size[v] = 1;
        }
        for (String edge : edges) {
            int comma = edge.indexOf(',');
            int a = find(parent, Integer.parseInt(edge.substring(0, comma)));
            int b = find(parent, Integer.parseInt(edge.substring(comma + 1)));
            if (a == b) {
                continue;   // self-loop, duplicate edge or already connected
            }
            // Hang the smaller tree under the bigger one
            if (size[a] < size[b]) {
                int temp = a;
                a = b;
                b = temp;
            }
            parent[b] = a;
            size[a] += size[b];
        }
        List<Integer> result = new ArrayList<>(queries.size());
        for (int node : queries) {
            result.add(size[find(parent, node)] - 1);
        }
        return result;
    }

    int find(int[] parent, int v) {
        while (parent[v] != v) {
            parent[v] = parent[parent[v]];   // path halving
            v = parent[v];
        }
        return v;
    }
}
```

### Complexity

- **Time:** `O((n + E + q) · α(n))`, where `α` is the inverse Ackermann function, which is at most 4 in practice.
- **Space:** `O(n)` for the parent and size arrays.
