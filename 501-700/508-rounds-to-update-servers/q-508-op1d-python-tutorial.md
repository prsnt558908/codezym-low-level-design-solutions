# Minimum Rounds to Update Every Server in Python

#### Problem Statement
[https://codezym.com/question/508-rounds-to-update-servers](https://codezym.com/question/508-rounds-to-update-servers)

The update spreads one cable per round from every updated server at once, so the round in which a server gets it is its shortest distance to the nearest `'U'`. A breadth first search that starts from all `'U'` servers together, processed one level per round, gives every distance in one pass. The answer is the number of levels needed to reach the last old server, or `-1` if some old server is never reached.

---

## Approach 1: Simulate Round by Round on the Grid

Each round, scan the whole rack and mark every old server that has an updated neighbour. Stop when nothing changes.

```python
rows, cols = len(rack), len(rack[0])
grid = [list(row) for row in rack]
rounds = 0
while True:
    updated = []
    anyOld = False
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] != 'O':
                continue
            anyOld = True
            for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 'U':
                    updated.append((r, c))
                    break
    if not anyOld:
        return rounds
    if not updated:
        return -1
    for r, c in updated:
        grid[r][c] = 'U'
    rounds += 1
```

### What Is the Problem?

Each round rescans every slot, even the ones the update reached long ago. A long winding path of servers can take about `rows · cols` rounds, so the work grows to `(rows · cols)^2`. The rack here is small, so this still passes, but the same question on a large grid needs the work to be linear.

---

## Approach 2: Multi-Source BFS

### Start From Every Updated Server

Put all `'U'` servers into one queue before the search starts. This is the same as adding an imaginary source wired to every one of them, so the BFS distance of each server is its distance to the nearest updated server.

### One Level Equals One Round

Process the queue in levels. Everything in the queue at the start of a level was updated by the end of the previous round. Each of them updates its old neighbours, which join the queue for the next level. Changing `'O'` to `'U'` when a server is reached marks it as visited, so no server enters the queue twice.

### When to Stop

Count the old servers at the start and subtract one every time a server is reached.

- The count is `0` at the start: no rounds are needed, return `0`.
- The count reaches `0`: return the number of levels processed.
- The queue empties first: some old server is cut off by empty slots, or there was no `'U'` at all, return `-1`.

### Dry Run

`rack = ["OUO", "O.O", "O.O", ".O."]`

| Round | Newly updated | Old servers left |
|:---|:---|:---|
| Start | (0,1) is the source | 7 |
| 1 | (0,0), (0,2) | 5 |
| 2 | (1,0), (1,2) | 3 |
| 3 | (2,0), (2,2) | 1 |

The queue then runs dry while `(3,1)` is still old, since all its neighbours are empty slots. The answer is `-1`.

### Python Code

```python
from collections import deque
from typing import List


class MinimumRoundsToUpdateEveryServer:

    def __init__(self):
        pass

    def roundsToUpdateEveryServer(self, rack: List[str]) -> int:
        rows, cols = len(rack), len(rack[0])
        grid = [list(row) for row in rack]
        # Every updated server starts in the queue, so they all send at once
        queue = deque()
        oldServers = 0
        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == 'U':
                    queue.append((r, c))
                elif grid[r][c] == 'O':
                    oldServers += 1
        rounds = 0
        while oldServers > 0 and queue:
            # Everything in the queue now was updated by the end of the last round
            for _ in range(len(queue)):
                row, col = queue.popleft()
                for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                    r, c = row + dr, col + dc
                    if 0 <= r < rows and 0 <= c < cols and grid[r][c] == 'O':
                        grid[r][c] = 'U'
                        oldServers -= 1
                        queue.append((r, c))
            rounds += 1
        return rounds if oldServers == 0 else -1
```

### Complexity

Let `S = rows · cols`.

- **Time:** `O(S)`. Each slot enters the queue at most once and checks four neighbours.
- **Space:** `O(S)` for the grid copy and the queue.
