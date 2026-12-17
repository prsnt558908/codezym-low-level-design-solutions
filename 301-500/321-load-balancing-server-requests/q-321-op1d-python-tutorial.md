# Load Balancing Requests to Available Servers in Python

#### Problem Statement
[https://codezym.com/question/321-load-balancing-server-requests](https://codezym.com/question/321-load-balancing-server-requests)

Keep **two min-heaps**. One holds the numbers of the free servers. The other holds the busy servers, ordered by the time they finish.

When a request arrives, first move every busy server that has finished by now back into the free heap. Then give the request the smallest free server number, or `-1` if no server is free. Each request costs only a few heap operations, so the whole run is `O((n + m) log n)`.

---

## Approach 1: Scan Every Server for Each Request

Remember for every server the time it becomes free. For each request, walk from server `1` to server `n` and take the first one whose free time is not after the arrival time.

```python
freeAt = [0] * (n + 1)  # every server starts free
for i in range(len(arrival)):
    chosen = -1
    for server in range(1, n + 1):
        if freeAt[server] <= arrival[i]:
            chosen = server
            break
    if chosen != -1:
        freeAt[chosen] = arrival[i] + burstTime[i]
    result.append(chosen)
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

### Why Big Values Are Fine

Arrival and burst time can each be up to `1,000,000,000`, so their sum can reach `2,000,000,000`. Python integers have no size limit, so the sum is stored safely without any extra care.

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

### Python Code

```python
import heapq
from typing import List


class LoadBalancer:

    def __init__(self):
        pass

    def assignRequests(self, n: int, arrival: List[int], burstTime: List[int]) -> List[int]:
        # Free server numbers. A sorted list is already a valid min-heap.
        freeServers = list(range(1, n + 1))

        # Busy servers as (finishTime, serverNumber), earliest finish first
        busyServers = []

        result = []
        for i in range(len(arrival)):
            now = arrival[i]

            # Every server that has finished by now is free again
            while busyServers and busyServers[0][0] <= now:
                heapq.heappush(freeServers, heapq.heappop(busyServers)[1])

            if not freeServers:
                result.append(-1)  # dropped, nothing else changes
                continue

            server = heapq.heappop(freeServers)
            heapq.heappush(busyServers, (now + burstTime[i], server))
            result.append(server)
        return result
```

`heapq` works on plain lists. Tuples compare by their first value, so `busyServers` is ordered by finish time without any extra code.

### Complexity

- **Time:** `O((n + m) log n)`. The free heap starts as a sorted list, which is already a heap, so building it is `O(n)`. Every request pushes and pops at most once from each heap, and each server is released at most once per request it served.
- **Space:** `O(n)` for the two heaps, plus `O(m)` for the answer.
