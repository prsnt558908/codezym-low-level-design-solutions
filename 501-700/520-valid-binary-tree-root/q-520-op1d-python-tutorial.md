# Find a Valid Binary Tree Root in Python

#### Problem Statement
[https://codezym.com/question/520-valid-binary-tree-root](https://codezym.com/question/520-valid-binary-tree-root)

Every node has at most three neighbors. Once a root is chosen, every other node uses one of its neighbors as the parent, so it has at most two children. Only the root has no parent, so only the root can break the rule. It does so exactly when it has three neighbors.


So finding a root needs no search at all, only a count of neighbors. The follow-ups add colors, and those can be checked edge by edge.

---

## Approach 1: Try Every Node as the Root

Take each node as the root, walk through the tree from there, and check that nobody has more than two children.

```python
for root in range(n):
    parent = [-1] * n
    valid = True
    queue = deque([root])
    while queue:
        node = queue.popleft()
        children = 0
        for nxt in neighbors[node]:
            if nxt != parent[node]:
                parent[nxt] = node
                children += 1
                queue.append(nxt)
        if children > 2:
            valid = False
    if valid:
        return root
return -1
```

### What Is the Problem?

Each try walks through the whole tree. Almost half of the nodes can have three neighbors, and if those nodes have the smallest numbers, all of them fail before a valid root is found. With `100,000` nodes that is billions of steps.

---

## Approach 2: Count Neighbors and Check Edges

### Finding the Root

- All neighbors of the root are its children, so the root needs at most two neighbors.
- Every other node has one parent, so at most `3 - 1 = 2` of its neighbors are children. It can never be a problem.


So a node is a valid root exactly when it has at most two neighbors. Return the smallest such node.

### Follow-up 1: Alternating Colors

An edge always connects two neighboring levels. If levels alternate between black and white, the two ends of every edge must have different colors.


The opposite is also true. If every edge has two different colors, the colors alternate from level to level, no matter which node is the root. So one edge with the same color on both ends means `-1`, and otherwise the answer is the same as before.

### Follow-up 2: Disconnected Graph

Go through the nodes from `0` upwards. The first node that is not visited yet is the smallest node of a new component. This also gives the results in the order the problem asks for.


Walk through this component with a queue and collect two things: the smallest node with at most two neighbors, and whether some edge connects two nodes of the same color.


A connected graph is just one component, so `findAlternatingRoot` can use the first result of `findComponentRoots`.

### Follow-up 3: Three Colors

Colors now follow the cycle `R → W → B → R` from parent to child. For two different colors only one direction fits: `R` is the parent of `W`, `W` is the parent of `B`, and `B` is the parent of `R`. So every edge already tells us who the parent is.


In code, `"RWBR"` contains exactly the three allowed pairs `RW`, `WB` and `BR`. For each edge, count one more parent for its child end.

- **Same color on both ends:** no direction fits, return `-1`.
- **A node with two parents:** not possible in a tree, return `-1`.
- **Otherwise:** the `n - 1` edges give one parent each to `n - 1` different nodes. Exactly one node is left without a parent, and it is the only possible root. It still needs at most two neighbors.

### Dry Run

`findThreeColorRoot(5, ["2,0", "2,1", "1,3", "3,4"], "BBWRW")`

| Edge | Colors | Parent | Child |
|:---|:---|:---|:---|
| 2,0 | W and B | 2 | 0 |
| 2,1 | W and B | 2 | 1 |
| 1,3 | B and R | 1 | 3 |
| 3,4 | R and W | 3 | 4 |

Only node `2` has no parent, and it has two neighbors. The answer is `2`.


In Example 5 the colors are `RWR` on the path `0, 1, 2`. Both red nodes want to be the parent of node `1`, so the answer is `-1`.

### Python Code

```python
from collections import deque
from typing import List


class FindValidBinaryTreeRoot:

    def __init__(self):
        pass

    def findRoot(self, n: int, edges: List[str]) -> int:
        neighbors = self.buildGraph(n, edges)
        for node in range(n):
            if len(neighbors[node]) <= 2:
                return node
        return -1

    def findAlternatingRoot(self, n: int, edges: List[str], colors: str) -> int:
        # The graph is connected, so there is exactly one component
        return self.findComponentRoots(n, edges, colors)[0]

    def findComponentRoots(self, n: int, edges: List[str], colors: str) -> List[int]:
        neighbors = self.buildGraph(n, edges)
        visited = [False] * n
        roots = []
        for start in range(n):
            if visited[start]:
                continue
            # start is the smallest node of a new component
            root = n
            alternating = True
            queue = deque([start])
            visited[start] = True
            while queue:
                node = queue.popleft()
                if len(neighbors[node]) <= 2:
                    root = min(root, node)
                for nxt in neighbors[node]:
                    if colors[node] == colors[nxt]:
                        alternating = False
                    if not visited[nxt]:
                        visited[nxt] = True
                        queue.append(nxt)
            roots.append(root if alternating else -1)
        return roots

    def findThreeColorRoot(self, n: int, edges: List[str], colors: str) -> int:
        neighbors = self.buildGraph(n, edges)
        root = -1
        for node in range(n):
            parents = 0
            for nxt in neighbors[node]:
                if colors[node] == colors[nxt]:
                    return -1
                # RW, WB and BR are the only allowed parent and child pairs
                if colors[nxt] + colors[node] in "RWBR":
                    parents += 1
            if parents > 1:
                return -1
            if parents == 0:
                root = node
        return root if len(neighbors[root]) <= 2 else -1

    def buildGraph(self, n: int, edges: List[str]) -> List[List[int]]:
        neighbors = [[] for _ in range(n)]
        for edge in edges:
            u, v = map(int, edge.split(","))
            neighbors[u].append(v)
            neighbors[v].append(u)
        return neighbors
```

### Complexity

- **Time:** `O(n)` for every method. A graph without cycles has fewer than `n` edges, and each node and edge is looked at a fixed number of times.
- **Space:** `O(n)` for the neighbor lists.
