# Fewest Moves to Send a Message to Every Signal Tower in Java

#### Problem Statement
[https://codezym.com/question/510-signal-tower-relay-moves](https://codezym.com/question/510-signal-tower-relay-moves)

Every move costs exactly one, whether it is a direct send or a relay, so the fewest moves to a tower is a shortest path in an unweighted graph. A breadth first search (BFS) from `source` finds all of them. The only hard part is the relay send. It reaches the neighbours of a neighbour, and checking all of them on every relay is far too slow when one tower has many cables. Sorting each tower's neighbours by strength and keeping one pointer per middle tower lets every relay through a tower continue where the previous relay through it stopped, so the whole search runs in `O(n + m log m)` for `m` cables.

---

## What One Move Can Do

Say tower `a` holds the message and `b` is one of its neighbours.

- **Direct send to `b`:** allowed when `strength[b] <= strength[a]`.
- **Relay through `b` to `c`:** needs the same rule `strength[b] <= strength[a]`, plus `2 * strength[a] >= strength[b] + strength[c]`.


Move `strength[b]` to the other side of the second rule and it becomes a simple upper limit on `c`:

`strength[c] <= 2 * strength[a] - strength[b]`

So for every neighbour `b` that is not stronger than `a`, tower `b` gets a direct send, and every neighbour of `b` with strength up to this **relay limit** gets a relay send.


Keep the rule in this form and never divide by `2`. Integer division rounds down, so a check like `strength[a] >= (strength[b] + strength[c]) / 2` would wrongly accept `500000000 >= 1000000001 / 2`.

---

## Approach 1: BFS That Tries Every Relay

BFS takes towers out of the queue in order of their move count. All moves cost the same, so the first time a tower is reached, it is reached with the fewest moves. For each tower taken from the queue, try both kinds of send.


Here `power[t]` is the strength of tower `t`, and `moves` starts as `-1` for every tower except `source`.

```java
while (!queue.isEmpty()) {
    int a = queue.poll();
    for (int b : neighbors.get(a)) {
        if (power[b] > power[a]) {
            continue;
        }
        if (moves[b] == -1) { // direct send a -> b
            moves[b] = moves[a] + 1;
            queue.add(b);
        }
        long limit = 2 * power[a] - power[b];
        for (int c : neighbors.get(b)) { // relay send a -> b -> c
            if (moves[c] == -1 && power[c] <= limit) {
                moves[c] = moves[a] + 1;
                queue.add(c);
            }
        }
    }
}
```

### What Is the Problem?

The inner loop scans every neighbour of `b` each time some tower relays through `b`.


Picture a weak hub joined to `d` towers. Each of those towers that gets the message can relay through the hub, and each relay rescans all `d` cables of the hub. That is up to `d * d` checks, about `10^10` for `d = 100,000`.

---

## Approach 2: BFS With Sorted Neighbours and a Pointer per Middle Tower

### Two Observations

1. In BFS, once a tower has a move count, it never gets a better one. So a relay only needs to find towers that are **not reached yet**.
2. If the neighbours of `b` are sorted from weakest to strongest, the towers one relay through `b` can reach (strength up to the limit) form a **prefix** of that list.

### The Pointer

Keep `nextIndex[b]` for every tower `b`. Every neighbour of `b` before this index already has the message.


When tower `a` relays through `b`, walk forward from `nextIndex[b]` while the next neighbour's strength is within the limit. Every tower we pass that has no move count yet gets `moves[a] + 1`. Then leave the pointer where the walk stopped.

- A later relay through `b` with a **smaller** limit stops at once. Everything it could reach is already behind the pointer.
- A later relay with a **bigger** limit continues from the pointer, so towers that were too strong before can still be reached.


The pointer only moves forward. Over the whole search it passes each neighbour of `b` at most once, so all relays together cost `O(m)` steps.

### Dry Run

A weak hub: `n = 5`, `cables = ["0,1", "0,2", "0,3", "0,4"]`, `strength = [1, 2, 3, 5, 9]`, `source = 1`.

The hub's neighbours, sorted by strength, are towers `1, 2, 3, 4` with strengths `2, 3, 5, 9`. Every leaf is stronger than the hub, so each leaf can relay through it with limit `2 * strength[leaf] - 1`.

| Taken from queue | Moves | Relay limit through hub | Pointer passes | Newly reached |
|:---|:---|:---|:---|:---|
| tower 1 | 0 | 2 * 2 - 1 = 3 | towers 1, 2 | hub 0 (direct), tower 2 in 1 move |
| hub 0 | 1 | no sends, all its neighbours are stronger | | |
| tower 2 | 1 | 2 * 3 - 1 = 5 | tower 3 | tower 3 in 2 moves |
| tower 3 | 2 | 2 * 5 - 1 = 9 | tower 4 | tower 4 in 3 moves |
| tower 4 | 3 | 2 * 9 - 1 = 17 | nothing left | |

The first relay stopped in front of tower 3, and the second relay picked up exactly there. The answer is `[1, 0, 1, 2, 3]`.

### Java Code

```java
import java.util.*;

public class FewestMovesToSendAMessageToEverySignalTower {

    public FewestMovesToSendAMessageToEverySignalTower() {
    }

    public List<Integer> fewestMoves(int n, List<String> cables, List<Integer> strength, int source) {
        // 2 * strength can reach 2,000,000,000, close to the int limit, so keep strengths as long
        long[] power = new long[n];
        List<List<Integer>> neighbors = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            power[i] = strength.get(i);
            neighbors.add(new ArrayList<>());
        }
        for (String cable : cables) {
            String[] parts = cable.split(",");
            int a = Integer.parseInt(parts[0]);
            int b = Integer.parseInt(parts[1]);
            neighbors.get(a).add(b);
            neighbors.get(b).add(a);
        }
        // Weakest neighbour first: the towers one relay can reach form a prefix of the list
        for (List<Integer> list : neighbors) {
            list.sort((x, y) -> Long.compare(power[x], power[y]));
        }
        // nextIndex[b]: every neighbour of b before this index already has the message
        int[] nextIndex = new int[n];
        int[] moves = new int[n];
        Arrays.fill(moves, -1);
        moves[source] = 0;
        Queue<Integer> queue = new ArrayDeque<>();
        queue.add(source);
        while (!queue.isEmpty()) {
            int a = queue.poll();
            for (int b : neighbors.get(a)) {
                // Both kinds of send need strength[a] >= strength[b]
                if (power[b] > power[a]) {
                    continue;
                }
                // Direct send a -> b
                if (moves[b] == -1) {
                    moves[b] = moves[a] + 1;
                    queue.add(b);
                }
                // Relay send a -> b -> c reaches every neighbour c of b up to this strength
                long limit = 2 * power[a] - power[b];
                List<Integer> around = neighbors.get(b);
                while (nextIndex[b] < around.size() && power[around.get(nextIndex[b])] <= limit) {
                    int c = around.get(nextIndex[b]);
                    if (moves[c] == -1) {
                        moves[c] = moves[a] + 1;
                        queue.add(c);
                    }
                    nextIndex[b]++;
                }
            }
        }
        List<Integer> result = new ArrayList<>();
        for (int count : moves) {
            result.add(count);
        }
        return result;
    }
}
```

### Complexity

Let `m` be the number of cables.

- **Time:** `O(n + m log m)`. Sorting the neighbour lists costs `O(m log m)`. The BFS takes each tower out of the queue once and looks at each cable from both ends, and the pointers move `O(m)` steps in total.
- **Space:** `O(n + m)` for the neighbour lists, the pointers and the queue.
