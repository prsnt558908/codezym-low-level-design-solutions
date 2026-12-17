# Minimum Operations to Remove All Nodes in Java

#### Problem Statement
[https://codezym.com/question/352-min-operations-remove-all-nodes](https://codezym.com/question/352-min-operations-remove-all-nodes)

Convert each value into the number of hits it needs, `hits[v] = ceil(value / k)`. A node can only be hit through its parent while the parent is alive, so at most `hits[parent]` operations from above can reach it. Whatever is left, `max(0, hits[child] - hits[parent])`, must be operations started at the child itself. The answer is `hits[root]` plus that difference over every edge, which is one pass over the edges in `O(n)`.

---

## From Values to Hit Counts

Every operation that touches a node lowers it by exactly `k`. So the only thing that matters about a node is how many operations must touch it before it is removed: `ceil(value / k)`. In integer arithmetic that is `(value + k - 1) / k`.

For Example 1 with `k = 3`, values `[5, 9, 3, 12, 6]` become hits `[2, 3, 1, 4, 2]`.

---

## Approach 1: Simulate the Greedy Top Down

A natural plan is to always operate on the top of each surviving component, since an operation there hits the most nodes at once. Repeat until every node is gone.

```java
long operations = 0;
while (anyAlive()) {
    for (int top : topsOfComponents()) {      // alive nodes whose parent is gone
        for (int v : aliveSubtree(top)) {     // walks the whole component
            value[v] -= k;
        }
        operations++;
    }
    removeDeadNodes();
}
```

### What Is the Problem?

Each operation walks a whole component, and the number of operations can be about `10^14` (values up to `10^9` with `k = 1`, on `10^5` nodes). That simulation can never finish. But it hints at a pattern: what a child receives from above depends only on its parent.

---

## Approach 2: Count Per Edge

### Lower Bound

Take a node `v` with parent `p`. Any operation that touches `v` either starts at `v`, or starts higher up and passes through `p`. An operation can only pass through `p` while `p` is alive, and `p` dies on its `hits[p]`-th touch. Values drop at the same time, so the touch that kills `p` still reaches `v`. So at most `hits[p]` operations reach `v` from above, and at least `hits[v] - hits[p]` must start at `v`.

The root has no parent, so all `hits[root]` of its touches start at the root. Adding these up gives a lower bound:

```
hits[root] + sum over every edge (p, v) of max(0, hits[v] - hits[p])
```

### The Bound Is Reachable

Work from the top down. Start `hits[root]` operations at the root. After that, look at each node `v` whose parent `p` is gone and that is still alive, and start its remaining operations there.

Every touch of `p` also reaches `v` while `v` is alive, so `v` has been touched `min(hits[v], hits[p])` times by the time `p` is gone. If that is not enough, `v` needs `hits[v] - hits[p]` more, started at `v`. Either way `v` is touched exactly `hits[v]` times in total, and its own children see the same picture one level lower. So the plan uses exactly the count from the lower bound.

### No Traversal Needed

Each edge already tells us the parent and the child. So we never build the tree or walk it. We just loop over the edges once.

### Dry Run

Example 2: values `[8, 2, 11]`, chain `1 -> 2 -> 3`, `k = 3`. Hits are `[3, 1, 4]`.

| Part | Contribution |
|:---|:---|
| root, node 1 | 3 |
| edge 1 -> 2 | max(0, 1 - 3) = 0 |
| edge 2 -> 3 | max(0, 4 - 1) = 3 |

The total is `6`. Node 2 dies on the first touch, so node 3 only gets one touch from above and needs three more of its own.

### Java Code

```java
import java.util.*;

public class MinimumOperationsToRemoveAllNodes {

    public MinimumOperationsToRemoveAllNodes() {
    }

    public long minimumOperations(List<Integer> nodeValues, List<String> edges, int k) {
        // hits[v] = operations that must reach node v before it is removed
        long[] hits = new long[nodeValues.size() + 1];
        for (int v = 1; v <= nodeValues.size(); v++) {
            hits[v] = (nodeValues.get(v - 1) + (long) k - 1) / k;
        }
        // The root gets all its hits from operations at the root itself
        long total = hits[1];
        for (String edge : edges) {
            int comma = edge.indexOf(',');
            int parent = Integer.parseInt(edge.substring(0, comma).trim());
            int child = Integer.parseInt(edge.substring(comma + 1).trim());
            // At most hits[parent] operations pass through the parent, the rest start at the child
            total += Math.max(0, hits[child] - hits[parent]);
        }
        return total;
    }
}
```

### Complexity

- **Time:** `O(n)`, one pass over the values and one over the edges.
- **Space:** `O(n)` for the hit counts.
