# Shortest Path Without Being Caught in Python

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

```python
reached = {alice}
queue = deque([alice])
while queue:
    node = queue.popleft()
    for nxt in neighbors[node]:
        onTheWay = toDestination[nxt] == toDestination[node] - 1
        safe = fromBob[nxt] == -1 or fromBob[nxt] > fromAlice[nxt]
        if onTheWay and safe and nxt not in reached:
            reached.add(nxt)
            queue.append(nxt)
return destination in reached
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

## Python Code

```python
from collections import deque


class ShortestPathWithoutBeingCaught:

    def __init__(self):
        pass

    def shortestPath(self, n: int, edges: list[str], alice: int, destination: int) -> list[int]:
        neighbors = self.buildGraph(n, edges)
        toDestination = self.distancesFrom(destination, neighbors)
        if toDestination[alice] == -1:
            return []
        path = [alice]
        while path[-1] != destination:
            node = path[-1]
            # Smallest neighbor that is one step closer to the destination
            path.append(min(nxt for nxt in neighbors[node]
                            if toDestination[nxt] == toDestination[node] - 1))
        return path

    def nodesOnShortestPaths(self, n: int, edges: list[str], alice: int, destination: int) -> list[int]:
        neighbors = self.buildGraph(n, edges)
        fromAlice = self.distancesFrom(alice, neighbors)
        toDestination = self.distancesFrom(destination, neighbors)
        shortest = fromAlice[destination]
        if shortest == -1:
            return []
        # Nodes that Alice cannot reach have -1 in both lists, so they never match
        return [node for node in range(n) if fromAlice[node] + toDestination[node] == shortest]

    def canEscapeBob(self, n: int, edges: list[str], alice: int, destination: int, bob: int) -> bool:
        if alice == destination:
            return True
        toDestination = self.distancesFrom(destination, self.buildGraph(n, edges))
        if toDestination[alice] == -1:
            return False
        # Bob must be unable to reach the destination, or need more turns than Alice
        return toDestination[bob] == -1 or toDestination[bob] > toDestination[alice]

    # Breadth first search: number of edges from start to every node, -1 if not reachable
    def distancesFrom(self, start: int, neighbors: list) -> list[int]:
        distance = [-1] * len(neighbors)
        distance[start] = 0
        queue = deque([start])
        while queue:
            node = queue.popleft()
            for nxt in neighbors[node]:
                if distance[nxt] == -1:
                    distance[nxt] = distance[node] + 1
                    queue.append(nxt)
        return distance

    def buildGraph(self, n: int, edges: list[str]) -> list:
        neighbors = [[] for _ in range(n)]
        for edge in edges:
            u, v = map(int, edge.split(","))
            neighbors[u].append(v)
            neighbors[v].append(u)
        return neighbors
```

### Complexity

Let `m` be the number of edges.

- **Time:** `O(n + m)` for all three methods. Each runs at most two searches, and the walk looks at the neighbors of each node on the path once.
- **Space:** `O(n + m)` for the neighbor lists and the distances.
