# Minimum Rounds to Update Every Server in Java

#### Problem Statement
[https://codezym.com/question/508-rounds-to-update-servers](https://codezym.com/question/508-rounds-to-update-servers)

The update spreads one cable per round from every updated server at once, so the round in which a server gets it is its shortest distance to the nearest `'U'`. A breadth first search that starts from all `'U'` servers together, processed one level per round, gives every distance in one pass. The answer is the number of levels needed to reach the last old server, or `-1` if some old server is never reached.

---

## Approach 1: Simulate Round by Round on the Grid

Each round, scan the whole rack and mark every old server that has an updated neighbour. Stop when nothing changes.

```java
int rows = rack.size();
int cols = rack.get(0).length();
char[][] grid = new char[rows][];
for (int r = 0; r < rows; r++) {
    grid[r] = rack.get(r).toCharArray();
}
int[][] moves = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
int rounds = 0;
while (true) {
    List<int[]> updated = new ArrayList<>();
    boolean anyOld = false;
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            if (grid[r][c] != 'O') {
                continue;
            }
            anyOld = true;
            for (int[] move : moves) {
                int nr = r + move[0];
                int nc = c + move[1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] == 'U') {
                    updated.add(new int[] {r, c});
                    break;
                }
            }
        }
    }
    if (!anyOld) {
        return rounds;
    }
    if (updated.isEmpty()) {
        return -1;
    }
    for (int[] server : updated) {
        grid[server[0]][server[1]] = 'U';
    }
    rounds++;
}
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

### Java Code

```java
import java.util.*;

public class MinimumRoundsToUpdateEveryServer {

    public MinimumRoundsToUpdateEveryServer() {
    }

    public int roundsToUpdateEveryServer(List<String> rack) {
        int rows = rack.size();
        int cols = rack.get(0).length();
        char[][] grid = new char[rows][];
        // Every updated server starts in the queue, so they all send at once
        Queue<int[]> queue = new ArrayDeque<>();
        int oldServers = 0;
        for (int r = 0; r < rows; r++) {
            grid[r] = rack.get(r).toCharArray();
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 'U') {
                    queue.add(new int[] {r, c});
                } else if (grid[r][c] == 'O') {
                    oldServers++;
                }
            }
        }
        int[][] moves = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        int rounds = 0;
        while (oldServers > 0 && !queue.isEmpty()) {
            // Everything in the queue now was updated by the end of the last round
            int size = queue.size();
            for (int i = 0; i < size; i++) {
                int[] server = queue.poll();
                for (int[] move : moves) {
                    int r = server[0] + move[0];
                    int c = server[1] + move[1];
                    if (r >= 0 && r < rows && c >= 0 && c < cols && grid[r][c] == 'O') {
                        grid[r][c] = 'U';
                        oldServers--;
                        queue.add(new int[] {r, c});
                    }
                }
            }
            rounds++;
        }
        return oldServers == 0 ? rounds : -1;
    }
}
```

### Complexity

Let `S = rows · cols`.

- **Time:** `O(S)`. Each slot enters the queue at most once and checks four neighbours.
- **Space:** `O(S)` for the grid copy and the queue.
