# Transmission Path with Maximum Efficiency in Java

#### Problem Statement
[https://codezym.com/question/521-maximum-efficiency-path](https://codezym.com/question/521-maximum-efficiency-path)

Every efficiency is at most `1`, so adding a line to a path can never make its product bigger. That is exactly what Dijkstra's algorithm needs. We always settle the node with the best product next, and on a tie the one with fewer lines.


We run the search from the destination. After it, every node knows the best result it can still reach. Then we walk from the source and always step to the smallest node that keeps the best result, which settles the last tie rule.


Two things need care: products must be compared exactly, and lines with efficiency `0` need a second run.

---

## Approach 1: Try Every Path

Walk along every path from the source, keep the product so far, and remember the best path that reaches the destination.


Here `efficiency[u][v]` is the efficiency of the line between `u` and `v`, or `null` when there is no line. `path` already contains `source` when the search starts.

```java
void explore(int node, BigDecimal product, List<Integer> path) {
    if (node == destination) {
        saveIfBetter(product, path); // compares product, then lines, then node numbers
        return;
    }
    for (int next = 0; next < n; next++) {
        if (efficiency[node][next] != null && !path.contains(next)) {
            path.add(next);
            explore(next, product.multiply(efficiency[node][next]), path);
            path.remove(path.size() - 1);
        }
    }
}
```

### What Is the Problem?

The number of paths grows exponentially. A small network of `20` nodes where everyone is connected already has more than `10^16` paths between two of them.

---

## Approach 2: Dijkstra From the Destination

### What to Store

For every node `v` keep the best known way from `v` to the destination:

- `best[v]`: the product of its efficiencies.
- `count[v]`: its number of lines.


A bigger product is better. If the products are equal, fewer lines are better.

### Settling Nodes One by One

The destination starts with product `1` and `0` lines. In each round, take the best node that is not settled yet and offer its neighbors a path through it.


Nothing can improve a settled node later. Every other path to it goes through a node that is not better, then adds at least one more line. The product does not grow, and the line count does.


With at most `1,000` nodes, a simple loop is enough to find the best node of each round. No priority queue is needed.

### Exact Products

`double` cannot store most decimals exactly. In Java, `0.8 * 0.75` gives `0.6000000000000001`, so in Example 2 it would beat the other path with `0.6`, although both are equal. There it picks the right path only by luck.


`BigDecimal` keeps every digit when it multiplies, so products can be compared exactly. Use `compareTo` for that, because `equals` treats `0.6` and `0.60` as different.

### Lines With Efficiency 0

Suppose node `v` has two ways to the destination: one with product `0.9` and 5 lines, and one with product `0.1` and 1 line. Dijkstra keeps only the first one.


Now let the source be connected to `v` by a line with efficiency `0`. Both ways give the product `0`, so the shorter one should win. But we have already thrown it away.


The fix is to split the problem into two runs.

1. Use only lines with a positive efficiency. Any path found here has a product above `0`, so it beats every path with a `0` line.
2. If there is no such path, all remaining paths have product `0`. Only the number of lines and the node numbers matter now. Give every line efficiency `1` and run the same search again. All products are equal, so it finds the path with the fewest lines.

### Reading the Path

Start at the source. From node `u`, a step to `v` keeps the best result if both are true:

- `efficiency[u][v] * best[v]` equals `best[u]`.
- `count[v] + 1` equals `count[u]`.


Try the nodes from `0` upwards and take the first one that fits. Choosing the smallest node at every step gives the path that wins the tie.

### Dry Run

Example 2: lines `0-2 (0.6)`, `2-3 (1)`, `0-1 (0.8)`, `1-3 (0.75)`, from `0` to `3`.

| Settled node | best | count | Offers |
|:---|:---|:---|:---|
| 3 | 1 | 0 | node 1 gets 0.75, node 2 gets 1 |
| 2 | 1 | 1 | node 0 gets 0.6 with 2 lines |
| 1 | 0.75 | 1 | node 0 is offered 0.6 with 2 lines, a tie |
| 0 | 0.6 | 2 | |

Now walk from `0`. Node `1` fits, because `0.8 * 0.75 = 0.6` and `1 + 1 = 2`. Node `2` fits too, but `1` is smaller. The path is `[0, 1, 3]`.

### Java Code

```java
import java.math.BigDecimal;
import java.util.*;

public class TransmissionPathWithMaximumEfficiency {

    public TransmissionPathWithMaximumEfficiency() {
    }

    public List<Integer> maxEfficiencyPath(int n, List<String> lines, int source, int destination) {
        // null means that there is no line between two nodes
        BigDecimal[][] positive = new BigDecimal[n][n];
        BigDecimal[][] allLines = new BigDecimal[n][n];
        for (String line : lines) {
            String[] parts = line.split(",");
            int u = Integer.parseInt(parts[0]);
            int v = Integer.parseInt(parts[1]);
            BigDecimal efficiency = new BigDecimal(parts[2]);
            if (efficiency.signum() > 0) {
                positive[u][v] = efficiency;
                positive[v][u] = efficiency;
            }
            allLines[u][v] = BigDecimal.ONE;
            allLines[v][u] = BigDecimal.ONE;
        }
        List<Integer> path = bestPath(n, positive, source, destination);
        if (path.isEmpty()) {
            // Every path has efficiency 0 now, so only lines and node numbers matter
            path = bestPath(n, allLines, source, destination);
        }
        return path;
    }

    List<Integer> bestPath(int n, BigDecimal[][] efficiency, int source, int destination) {
        // Best way from each node to the destination: product and number of lines
        BigDecimal[] best = new BigDecimal[n];
        int[] count = new int[n];
        boolean[] settled = new boolean[n];
        best[destination] = BigDecimal.ONE;
        while (true) {
            // Best node that is reached but not settled yet
            int u = -1;
            for (int v = 0; v < n; v++) {
                if (!settled[v] && best[v] != null
                        && (u == -1 || isBetter(best[v], count[v], best[u], count[u]))) {
                    u = v;
                }
            }
            if (u == -1) {
                break;
            }
            settled[u] = true;
            for (int v = 0; v < n; v++) {
                if (settled[v] || efficiency[u][v] == null) {
                    continue;
                }
                BigDecimal product = best[u].multiply(efficiency[u][v]);
                if (best[v] == null || isBetter(product, count[u] + 1, best[v], count[v])) {
                    best[v] = product;
                    count[v] = count[u] + 1;
                }
            }
        }
        List<Integer> path = new ArrayList<>();
        if (best[source] == null) {
            return path; // the destination cannot be reached
        }
        int node = source;
        path.add(node);
        while (node != destination) {
            // Step to the smallest node that keeps the best product and the fewest lines
            for (int next = 0; next < n; next++) {
                if (efficiency[node][next] != null && count[next] + 1 == count[node]
                        && efficiency[node][next].multiply(best[next]).compareTo(best[node]) == 0) {
                    node = next;
                    path.add(node);
                    break;
                }
            }
        }
        return path;
    }

    // A bigger product wins, and on a tie fewer lines win
    boolean isBetter(BigDecimal productA, int linesA, BigDecimal productB, int linesB) {
        int compared = productA.compareTo(productB);
        return compared > 0 || (compared == 0 && linesA < linesB);
    }
}
```

### Complexity

Let `n` be the number of nodes and `m` the number of lines.

- **Time:** `O(n^2 + m)` steps. A step may compare or multiply numbers with up to `4 * n` digits.
- **Space:** `O(n^2)` for the tables, plus the digits of one product per node.
