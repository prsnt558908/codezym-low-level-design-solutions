# Maximum Added Edges in a Network With Special Employees in Java

#### Problem Statement
[https://codezym.com/question/339-max-added-edges-with-special-employees](https://codezym.com/question/339-max-added-edges-with-special-employees)

Find the connected components with a union find. Each component holds at most one special employee. Sort the special components from biggest to smallest and join them in chunks of `maxConnections`. Every employee in a component without a special employee joins the **first** chunk, which is the biggest one. Each chunk can then become a complete graph, so the answer is the sum of `size * (size - 1) / 2` over all chunks, minus the connections that already exist.

It runs in `O(N + E α(N) + S log S)` time, where `N` is the number of employees, `E` the number of existing connections and `S` the number of special employees.

---

## Turning It Into a Grouping Problem

Two facts let us stop thinking about single connections.

**Fact 1: inside an ending component, every pair can be connected.** Adding a connection between two employees that are already in the same component never changes which employees are connected. So once we decide which employees end up together, we should connect every pair of them. An ending component with `size` employees then has `size * (size - 1) / 2` connections.

**Fact 2: existing components never split.** Connections cannot be removed. So every ending component is a union of some of the starting components.

So the task becomes: **group the starting components** so that each group has at most `maxConnections` special employees, and make the total of `size * (size - 1) / 2` as large as possible. The connections that already exist are all inside some group, so we subtract them at the end:

```
answer = sum over groups of size * (size - 1) / 2  -  existing connections
```

The problem promises that no two special employees start in the same component. So every starting component is either a **special component** with exactly one special employee, or a **free component** with none.

---

## Approach 1: Try Every Grouping

Give every starting component a group label in every possible way, skip groupings that break the limit, and keep the best total.

```java
// sizes[c] = size of component c, hasSpecial[c] = true if it holds a special
// labels[c] = group of component c, tried in every possible way
long best = 0;
for (int[] labels : allLabelings(componentCount)) {
    long[] groupSize = new long[componentCount];
    int[] groupSpecials = new int[componentCount];
    for (int c = 0; c < componentCount; c++) {
        groupSize[labels[c]] += sizes[c];
        groupSpecials[labels[c]] += hasSpecial[c] ? 1 : 0;
    }
    long pairs = 0;
    boolean valid = true;
    for (int g = 0; g < componentCount; g++) {
        valid &= groupSpecials[g] <= maxConnections;
        pairs += groupSize[g] * (groupSize[g] - 1) / 2;
    }
    if (valid) {
        best = Math.max(best, pairs);
    }
}
return best - employeeFrom.size();
```

### What Is the Problem?

With `c` components there are up to `c^c` labelings. Even 15 components is far too many, and we can have 200,000.

---

## Approach 2: Greedy Grouping

Three simple observations tell us exactly how to group.

### Observation 1: Joining Groups Never Hurts the Total

Joining a group of size `a` with a group of size `b` adds `a * b` new pairs, which is always positive. So we want **as few groups as possible**. Every group should hold exactly `maxConnections` special components, except possibly the last one.

### Observation 2: Free Employees Go to the Biggest Group

Free components have no special employee, so they can join any group without breaking the limit. Adding `f` free employees to a group of size `s` adds `f * s` new pairs. That is largest when `s` is largest. So all free employees go into the biggest group.

### Observation 3: Big Components Belong Together

Take two groups with sizes `A ≥ B`. Suppose group A holds a component of size `x`, and group B holds a bigger component of size `y`, with `y - x = d > 0`. Swap the two components. The new sizes are `A + d` and `B - d`. The total of squares changes by:

```
(A + d)² + (B - d)² - A² - B² = 2d(A - B) + 2d² > 0
```

Since pairs equal `(size² - size) / 2`, and the total number of employees does not change, a bigger total of squares means more pairs. So the swap is always an improvement. That means the bigger group should hold the bigger components.

### Putting It Together

1. Sort the special component sizes from biggest to smallest.
2. Cut them into chunks of `maxConnections`: indices `0 .. m-1`, then `m .. 2m-1`, and so on.
3. Add all free employees to the first chunk.
4. Add `size * (size - 1) / 2` for every chunk and subtract the existing connections.

### A Tempting Wrong Idea

It might seem fair to spread the big components across the groups, so each group gets a mix of big and small ones. That is the opposite of what we want. Observation 3 shows that the more **uneven** the group sizes are, the more pairs we get.

### Finding the Components

A union find (disjoint set union) with path compression and union by size handles 200,000 connections almost in linear time. After all unions, `size[find(special)]` is the size of the component around each special employee. The free employees are everyone else:

```
freeEmployees = employeeNodes - sum of special component sizes
```

### Dry Run

Example 2: `employeeNodes = 7`, connections `1-2`, `3-4`, `5-6`, special employees `1, 3, 5`, `maxConnections = 2`.

- Special component sizes: `[2, 2, 2]`. Employee 7 is free, so `freeEmployees = 1`.
- Sorted: `[2, 2, 2]`.

| Chunk | Special components | Free employees | Size | Pairs |
|:---|:---|:---|:---|:---|
| 1 | 2, 2 | 1 | 5 | 10 |
| 2 | 2 | 0 | 2 | 1 |

Total pairs `11`, minus `3` existing connections, gives `8`.

### Will It Overflow?

One group can hold all 200,000 employees, which is about `2 * 10^10` pairs. That does not fit in an `int`, so sizes and totals are `long`.

### Java Code

```java
import java.util.*;

public class EmployeeNetwork {
    int[] parent;
    int[] size;

    public EmployeeNetwork() {
    }

    public long getMaximumEdges(int employeeNodes, List<Integer> employeeFrom,
                                List<Integer> employeeTo, List<Integer> specialEmployees,
                                int maxConnections) {
        parent = new int[employeeNodes + 1];
        size = new int[employeeNodes + 1];
        for (int i = 1; i <= employeeNodes; i++) {
            parent[i] = i;
            size[i] = 1;
        }
        for (int i = 0; i < employeeFrom.size(); i++) {
            union(employeeFrom.get(i), employeeTo.get(i));
        }

        // size of the component around each special employee
        List<Long> specialSizes = new ArrayList<>();
        long employeesWithSpecial = 0;
        for (int special : specialEmployees) {
            long componentSize = size[find(special)];
            specialSizes.add(componentSize);
            employeesWithSpecial += componentSize;
        }
        long freeEmployees = employeeNodes - employeesWithSpecial;

        // biggest special components first
        specialSizes.sort(Collections.reverseOrder());

        long totalPairs = 0;
        for (int start = 0; start < specialSizes.size(); start += maxConnections) {
            long groupSize = 0;
            int end = Math.min(start + maxConnections, specialSizes.size());
            for (int i = start; i < end; i++) {
                groupSize += specialSizes.get(i);
            }
            if (start == 0) {
                // every employee without a special joins the biggest group
                groupSize += freeEmployees;
            }
            totalPairs += groupSize * (groupSize - 1) / 2;
        }
        return totalPairs - employeeFrom.size();
    }

    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }

    void union(int a, int b) {
        int rootA = find(a), rootB = find(b);
        if (rootA == rootB) {
            return;
        }
        if (size[rootA] < size[rootB]) {
            int temp = rootA;
            rootA = rootB;
            rootB = temp;
        }
        parent[rootB] = rootA;
        size[rootA] += size[rootB];
    }
}
```

### Complexity

- **Time:** `O(N + E α(N))` for the union find, plus `O(S log S)` to sort the special component sizes.
- **Space:** `O(N)` for the union find arrays and `O(S)` for the sizes.
