# Transmission Path with Maximum Efficiency in Python

#### Problem Statement
[https://codezym.com/question/521-maximum-efficiency-path](https://codezym.com/question/521-maximum-efficiency-path)

Every efficiency is at most `1`, so adding a line to a path can never make its product bigger. That is exactly what Dijkstra's algorithm needs. We always settle the node with the best product next, and on a tie the one with fewer lines.


We run the search from the destination. After it, every node knows the best result it can still reach. Then we walk from the source and always step to the smallest node that keeps the best result, which settles the last tie rule.


Two things need care: products must be compared exactly, and lines with efficiency `0` need a second run.

---

## Approach 1: Try Every Path

Walk along every path from the source, keep the product so far, and remember the best path that reaches the destination.


Here `efficiency[u]` maps every neighbor of `u` to the efficiency of the line between them. `path` already contains `source` when the search starts.

```python
def explore(node, product, path):
    if node == destination:
        saveIfBetter(product, path)  # compares product, then lines, then node numbers
        return
    for nxt, lineEfficiency in efficiency[node].items():
        if nxt not in path:
            explore(nxt, product * lineEfficiency, path + [nxt])
```

### What Is the Problem?

The number of paths grows exponentially. A small network of `20` nodes where everyone is connected already has more than `10^16` paths between two of them.

---

## Approach 2: Dijkstra From the Destination

### What to Store

For every node keep the best way from this node to the destination: the product of its efficiencies and its number of lines.


A bigger product is better. If the products are equal, fewer lines are better.

### Settling Nodes One by One

The destination starts with product `1` and `0` lines. A priority queue holds all the offers we have found so far. Take out the best offer. If its node is new, this result is final, and we offer all its neighbors a path through it.


Nothing can improve a settled node later. Every other path to it goes through a node that is not better, then adds at least one more line. The product does not grow, and the line count does.


`heapq` always takes out the smallest tuple. So we store `(-product, lines, node)`: the biggest product comes out first, and on a tie the fewest lines.

### Exact Products

`float` cannot store most decimals exactly. In Python, `0.8 * 0.75` gives `0.6000000000000001`, so in Example 2 it would beat the other path with `0.6`, although both are equal. There it picks the right path only by luck.


`Decimal` stores decimals exactly, but by default it rounds results to 28 digits. A path has fewer than `n` lines with at most four decimal places each, so a precision of `4 * n` digits is enough to never round.

### Lines With Efficiency 0

Suppose node `v` has two ways to the destination: one with product `0.9` and 5 lines, and one with product `0.1` and 1 line. Dijkstra keeps only the first one.


Now let the source be connected to `v` by a line with efficiency `0`. Both ways give the product `0`, so the shorter one should win. But we have already thrown it away.


The fix is to split the problem into two runs.

1. Use only lines with a positive efficiency. Any path found here has a product above `0`, so it beats every path with a `0` line.
2. If there is no such path, all remaining paths have product `0`. Only the number of lines and the node numbers matter now. Give every line efficiency `1` and run the same search again. All products are equal, so it finds the path with the fewest lines.

### Reading the Path

Start at the source. From node `u`, a step to `v` keeps the best result if both are true:

- the efficiency of the line times the best product of `v` equals the best product of `u`.
- the line count of `v` plus one equals the line count of `u`.


Among all neighbors that fit, take the smallest one. Choosing the smallest node at every step gives the path that wins the tie.

### Dry Run

Example 2: lines `0-2 (0.6)`, `2-3 (1)`, `0-1 (0.8)`, `1-3 (0.75)`, from `0` to `3`.

| Settled node | Product | Lines | Offers |
|:---|:---|:---|:---|
| 3 | 1 | 0 | 0.75 to node 1, 1 to node 2 |
| 2 | 1 | 1 | 0.6 with 2 lines to node 0 |
| 1 | 0.75 | 1 | 0.6 with 2 lines to node 0, a tie |
| 0 | 0.6 | 2 | |

Now walk from `0`. Node `1` fits, because `0.8 * 0.75 = 0.6` and `1 + 1 = 2`. Node `2` fits too, but `1` is smaller. The path is `[0, 1, 3]`.

### Python Code

```python
from decimal import Decimal, getcontext
from heapq import heappop, heappush


class TransmissionPathWithMaximumEfficiency:

    def __init__(self):
        pass

    def maxEfficiencyPath(self, n: int, lines: list[str], source: int, destination: int) -> list[int]:
        # Fewer than n lines with at most 4 decimal places each: this many digits never round
        getcontext().prec = 4 * n
        # For every node: neighbor -> efficiency of the line between them
        positive = [{} for _ in range(n)]
        allLines = [{} for _ in range(n)]
        for line in lines:
            first, second, value = line.split(",")
            u, v, efficiency = int(first), int(second), Decimal(value)
            if efficiency > 0:
                positive[u][v] = positive[v][u] = efficiency
            allLines[u][v] = allLines[v][u] = Decimal(1)
        path = self.bestPath(positive, source, destination)
        if not path:
            # Every path has efficiency 0 now, so only lines and node numbers matter
            path = self.bestPath(allLines, source, destination)
        return path

    def bestPath(self, efficiency: list, source: int, destination: int) -> list[int]:
        # Settled node -> (product, number of lines) of its best way to the destination
        best = {}
        # Biggest product first, then fewest lines
        queue = [(Decimal(-1), 0, destination)]
        while queue:
            negativeProduct, count, node = heappop(queue)
            if node in best:
                continue
            best[node] = (-negativeProduct, count)
            for nxt, lineEfficiency in efficiency[node].items():
                if nxt not in best:
                    heappush(queue, (negativeProduct * lineEfficiency, count + 1, nxt))
        if source not in best:
            return []  # the destination cannot be reached
        path = [source]
        while path[-1] != destination:
            node = path[-1]
            product, count = best[node]
            # Step to the smallest node that keeps the best product and the fewest lines
            path.append(min(nxt for nxt, lineEfficiency in efficiency[node].items()
                            if best[nxt][1] + 1 == count and best[nxt][0] * lineEfficiency == product))
        return path
```

### Complexity

Let `n` be the number of nodes and `m` the number of lines.

- **Time:** `O(n + m log m)` steps. A step may compare or multiply numbers with up to `4 * n` digits.
- **Space:** `O(n + m)` numbers for the graph and the priority queue.
