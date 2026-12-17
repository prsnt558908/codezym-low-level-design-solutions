# Load Balancing Requests to Available Servers in Java

#### Problem Statement
[https://codezym.com/question/321-load-balancing-server-requests](https://codezym.com/question/321-load-balancing-server-requests)

Keep **two min-heaps**. One holds the numbers of the free servers. The other holds the busy servers, ordered by the time they finish.

When a request arrives, first move every busy server that has finished by now back into the free heap. Then give the request the smallest free server number, or `-1` if no server is free. Each request costs only a few heap operations, so the whole run is `O((n + m) log n)`.

---

## Approach 1: Scan Every Server for Each Request

Remember for every server the time it becomes free. For each request, walk from server `1` to server `n` and take the first one whose free time is not after the arrival time.

```java
long[] freeAt = new long[n + 1]; // all 0, so every server starts free
for (int i = 0; i < arrival.size(); i++) {
    int chosen = -1;
    for (int server = 1; server <= n; server++) {
        if (freeAt[server] <= arrival.get(i)) {
            chosen = server;
            break;
        }
    }
    if (chosen != -1) {
        freeAt[chosen] = (long) arrival.get(i) + burstTime.get(i);
    }
    result.add(chosen);
}
```

This follows the rules exactly and is easy to get right.

### What Is the Problem?

Every request may look at all `n` servers. With `n = 100,000` servers and `m = 100,000` requests, that is up to 10 billion checks. Far too slow.

We need a quick way to answer two questions for each request:

- Which servers have become free by now?
- Among the free servers, which has the smallest number?

---

## Approach 2: Two Min-Heaps

### Key Observation

Arrival times never go down. So once a server is free at the arrival time of some request, it is also free for every later request, until we give it a new job.

This means we never have to look at the free time of a server twice. We can release busy servers in order of their finish time, exactly when the next arrival passes it.

That gives us two heaps:

- **freeServers:** a min-heap of free server numbers. Its top is always the lowest numbered free server.
- **busyServers:** a min-heap of `(finishTime, serverNumber)` pairs. Its top is the server that finishes first.

### Steps for Each Request

1. Let `now` be the arrival time.
2. While the top of `busyServers` has `finishTime <= now`, pop it and push its server number into `freeServers`. The `<=` matters, because a server can take a request that arrives exactly when it finishes.
3. If `freeServers` is empty, the request is dropped. Add `-1` and touch nothing else.
4. Otherwise pop the smallest server, push `(now + burstTime, server)` into `busyServers`, and add the server to the answer.

Requests with the same arrival time are handled in input order simply because we walk through the list in order.

### Why We Use `long`

Arrival and burst time can each be up to `1,000,000,000`, so their sum can reach `2,000,000,000`. That does not fit in an `int`, so finish times are stored as `long`.

### Dry Run

`n = 3`, `arrival = [1, 2, 2, 5, 6]`, `burstTime = [5, 2, 3, 1, 2]`

| Request | now | Released before assigning | Free servers | Assigned | Busy after (finish, server) |
|:---:|:---:|:---|:---|:---:|:---|
| 0 | 1 | none | 1, 2, 3 | 1 | (6, 1) |
| 1 | 2 | none | 2, 3 | 2 | (4, 2), (6, 1) |
| 2 | 2 | none | 3 | 3 | (4, 2), (5, 3), (6, 1) |
| 3 | 5 | servers 2 and 3 | 2, 3 | 2 | (6, 1), (6, 2) |
| 4 | 6 | servers 1 and 2 | 1, 2, 3 | 1 | (8, 1) |

Answer: `[1, 2, 3, 2, 1]`.

### Java Code

```java
import java.util.*;

public class LoadBalancer {

    public LoadBalancer() {
    }

    public List<Integer> assignRequests(int n, List<Integer> arrival, List<Integer> burstTime) {
        // Free server numbers, smallest number on top
        PriorityQueue<Integer> freeServers = new PriorityQueue<>();
        for (int server = 1; server <= n; server++) {
            freeServers.add(server);
        }

        // Busy servers as {finishTime, serverNumber}, earliest finish on top
        PriorityQueue<long[]> busyServers = new PriorityQueue<>((a, b) -> Long.compare(a[0], b[0]));

        List<Integer> result = new ArrayList<>();
        for (int i = 0; i < arrival.size(); i++) {
            long now = arrival.get(i);

            // Every server that has finished by now is free again
            while (!busyServers.isEmpty() && busyServers.peek()[0] <= now) {
                freeServers.add((int) busyServers.poll()[1]);
            }

            if (freeServers.isEmpty()) {
                result.add(-1); // dropped, nothing else changes
                continue;
            }

            int server = freeServers.poll();
            busyServers.add(new long[]{now + burstTime.get(i), server});
            result.add(server);
        }
        return result;
    }
}
```

`busyServers` stores plain `long[]` pairs and orders them by the first value. We only need the finish time for ordering, so there is no need for a separate class.

### Complexity

- **Time:** `O((n + m) log n)`. Filling the free heap takes `O(n log n)`. Every request pushes and pops at most once from each heap, and each server is released at most once per request it served.
- **Space:** `O(n)` for the two heaps, plus `O(m)` for the answer.
