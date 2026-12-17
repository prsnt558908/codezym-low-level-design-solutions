# Create Maximum Number of Alloys Within Budget in Java

#### Problem Statement
[https://codezym.com/question/345-max-alloys-within-budget](https://codezym.com/question/345-max-alloys-within-budget)

Handle each machine on its own, because all alloys must come from one machine. For one machine, the cost of making `x` alloys only grows as `x` grows. So we can **binary search** the largest `x` whose cost fits in the budget. The answer is the best `x` over all machines.

It runs in `O(k · n · log(S + B))` time, where `S` is the largest stock and `B` the budget.

---

## The Cost of Making x Alloys

With one machine, metal `j` needs `x * composition[j]` units. We already have `stock[j]`, so we only buy the part that is missing:

```
missing(j) = max(0, x * composition[j] - stock[j])
cost(x)    = sum over j of missing(j) * cost[j]
```

Making `x` alloys is possible exactly when `cost(x) <= budget`.

---

## Approach 1: Count Up One Alloy at a Time

For each machine, start at `x = 0` and keep adding one alloy while the next one is still affordable.

```java
int best = 0;
for (String machine : composition) {
    int[] need = parse(machine, n);
    int count = 0;
    while (canMake(count + 1, need, stock, cost, budget)) {
        count++;
    }
    best = Math.max(best, count);
}
return best;
```

### What Is the Problem?

A machine that needs one unit of each metal, with `100,000,000` units of stock and a budget of `100,000,000`, can make about 200 million alloys. Counting up one at a time, with `n` metals checked each step, is far too slow.

---

## Approach 2: Binary Search on the Count

### Key Observation

`cost(x)` never goes down as `x` goes up. Every `missing(j)` either stays `0` or grows. So the counts split cleanly into two parts:

```
x = 0 1 2 ... best | best+1 best+2 ...
    affordable     | too expensive
```

That is exactly the shape binary search needs. Each check `cost(x) <= budget` costs `O(n)`.

### Search Range

- **Low:** `0`, which is always affordable because nothing needs to be bought.
- **High:** look at `fromStock`, the most alloys the stock alone can cover, which is the smallest `stock[j] / composition[j]`. Every alloy beyond that needs at least one bought unit, and each unit costs at least one coin. So at most `budget` more alloys are possible. We use `fromStock + budget` as the upper end.

We search for the **last** affordable count. With `low` always affordable, we try `mid = (low + high + 1) / 2`. If it is affordable, `low = mid`, otherwise `high = mid - 1`. Rounding `mid` up stops the loop from getting stuck when `high = low + 1`.

### Stopping Early

While adding up the cost, we stop as soon as the total passes the budget. The answer is already "too expensive", and this keeps the running total small.

### Why Not Pick the Cheapest Machine First?

It is tempting to pick the machine with the cheapest price per alloy and only search that one. That fails because stock changes the picture. Take `stock = [30, 0]`, `cost = [1, 1]` and `budget = 10`. Machine `"1,2"` costs 3 coins per alloy when buying everything, and machine `"3,1"` costs 4. But the stock covers the first metal, so only the second metal is bought. Machine `"1,2"` makes 5 alloys and machine `"3,1"` makes 10. The safe choice is to search every machine. With at most 100 machines that is cheap.

### Dry Run

Example 2: `budget = 12`, `stock = [3, 10, 2]`, `cost = [2, 1, 4]`, second machine `"1,3,1"`.

| x | Needs | Missing | Cost | Fits? |
|:---|:---|:---|:---|:---|
| 4 | 4, 12, 4 | 1, 2, 2 | 2 + 2 + 8 = 12 | yes |
| 5 | 5, 15, 5 | 2, 5, 3 | 4 + 5 + 12 = 21 | no |

So this machine makes `4` alloys. The first machine `"2,1,1"` makes only `3` (cost at 3 is `6 + 0 + 4 = 10`, at 4 it is `10 + 0 + 8 = 18`). The answer is `4`.

### Will It Overflow?

`x` can reach about `200,000,000`. Then `x * composition[j]` can reach `2 * 10^10`, and times `cost[j]` it reaches `2 * 10^12`. That does not fit in an `int`, so `count`, `missing` and `spent` are all `long`. The early stop also keeps `spent` from growing far past the budget.

### Java Code

```java
import java.util.*;

public class AlloyFactory {

    public AlloyFactory() {
    }

    public int maxNumberOfAlloys(int n, int k, int budget, List<String> composition,
                                 List<Integer> stock, List<Integer> cost) {
        int best = 0;
        for (String machine : composition) {
            int[] need = parse(machine, n);

            // binary search the largest count this machine can afford
            long low = 0;
            long high = upperBound(need, stock, budget);
            while (low < high) {
                long mid = low + (high - low + 1) / 2;
                if (canMake(mid, need, stock, cost, budget)) {
                    low = mid;
                } else {
                    high = mid - 1;
                }
            }
            best = Math.max(best, (int) low);
        }
        return best;
    }

    // true when making count alloys costs at most budget coins
    boolean canMake(long count, int[] need, List<Integer> stock,
                    List<Integer> cost, int budget) {
        long spent = 0;
        for (int j = 0; j < need.length; j++) {
            long missing = count * need[j] - stock.get(j);
            if (missing > 0) {
                spent += missing * cost.get(j);
                if (spent > budget) {
                    return false;
                }
            }
        }
        return true;
    }

    // no machine can make more than this many alloys
    long upperBound(int[] need, List<Integer> stock, int budget) {
        long fromStock = Long.MAX_VALUE;
        for (int j = 0; j < need.length; j++) {
            fromStock = Math.min(fromStock, stock.get(j) / need[j]);
        }
        // every alloy past fromStock costs at least one coin
        return fromStock + budget;
    }

    int[] parse(String machine, int n) {
        String[] parts = machine.split(",");
        int[] need = new int[n];
        for (int j = 0; j < n; j++) {
            need[j] = Integer.parseInt(parts[j].trim());
        }
        return need;
    }
}
```

### Complexity

- **Time:** `O(k · n · log(S + B))`. Each machine runs about 28 binary search steps, and each step checks `n` metals.
- **Space:** `O(n)` for one machine's parsed composition.
