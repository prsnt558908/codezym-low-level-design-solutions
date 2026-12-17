# Maximum Stock Profit: At Most K Transactions in Java

#### Problem Statement
[https://codezym.com/question/297-max-stock-profit-k-transactions](https://codezym.com/question/297-max-stock-profit-k-transactions)

Track two numbers for every transaction count `t`: the best cash while **holding** a stock bought in the `t`-th transaction, and the best cash while holding **nothing** after `t` completed transactions. Each new price can turn a holding state into a free one (sell) or a free state into the next holding state (buy). Sweeping all prices once with these `2 · (k + 1)` numbers gives the answer in `O(n · k)`.

---

## Approach 1: Try Every Buy and Sell

Recursively decide, day by day, whether to buy, sell or wait, while counting transactions.

```java
// day, transactions started so far, holding a stock or not
int best(int day, int used, boolean holding) {
    if (day == prices.size()) {
        return 0;
    }
    int wait = best(day + 1, used, holding);
    if (holding) {
        return Math.max(wait, prices.get(day) + best(day + 1, used, false));
    }
    if (used == k) {
        return wait;
    }
    return Math.max(wait, -prices.get(day) + best(day + 1, used + 1, true));
}
```

### What Is the Problem?

Every day branches into two choices, so this is `O(2^n)`. With 1,000 days it never finishes. But the only things that matter at a day are **how many transactions were started** and **whether we hold a stock**. That is a small state, so many branches are repeating the same work.

---

## Approach 2: Dynamic Programming on (Transactions, Holding)

### The State

- `free[t]`: the most cash we can have after finishing exactly `t` transactions and holding nothing.
- `holding[t]`: the most cash we can have while holding the stock bought in the `t`-th transaction.

Cash starts at 0, buying subtracts the price and selling adds it. `free[0] = 0`, and every `holding[t]` starts very negative because we hold nothing yet.

### Transitions for Each Price

```
free[t]    = max(free[t],    holding[t] + price)    // sell today
holding[t] = max(holding[t], free[t - 1] - price)   // buy today, starting transaction t
```

We loop `t` from `k` down to `1`, so `free[t - 1]` still holds the value from before today. Selling and then buying on the same day would only add a zero-profit step, so it never changes the best answer.

The answer is the biggest `free[t]`, which is at least `0` because `free[0] = 0` covers "never trade".

### Dry Run

`k = 2`, `prices = [1, 5, 2, 8]`.

| Price | holding[1] | free[1] | holding[2] | free[2] |
|:---|:---|:---|:---|:---|
| 1 | -1 | 0 | -1 | 0 |
| 5 | -1 | 4 | -1 | 4 |
| 2 | -1 | 4 | 2 | 4 |
| 8 | -1 | 7 | 2 | 10 |

`holding[2] = 2` on day 3 means: earn 4 on the first trade, then buy at 2. Selling at 8 gives `free[2] = 10`.

### Java Code

```java
import java.util.*;

public class MaxProfitAtMostK {

    public MaxProfitAtMostK() {
    }

    public int maxProfit(int k, List<Integer> prices) {
        // holding[t] = best cash while holding a stock bought in the t-th transaction
        // free[t] = best cash after completing t transactions and holding nothing
        int[] holding = new int[k + 1];
        int[] free = new int[k + 1];
        Arrays.fill(holding, Integer.MIN_VALUE / 2);
        for (int price : prices) {
            for (int t = k; t >= 1; t--) {
                free[t] = Math.max(free[t], holding[t] + price);
                holding[t] = Math.max(holding[t], free[t - 1] - price);
            }
        }
        int best = 0;
        for (int t = 0; t <= k; t++) {
            best = Math.max(best, free[t]);
        }
        return best;
    }
}
```

### Complexity

- **Time:** `O(n · k)`, at most 100,000 updates.
- **Space:** `O(k)`.
