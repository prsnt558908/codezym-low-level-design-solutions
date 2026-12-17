# Count Ticket Purchase Plans in Java

#### Problem Statement
[https://codezym.com/question/375-count-ticket-purchase-plans](https://codezym.com/question/375-count-ticket-purchase-plans)

A plan is decided by how many bundles the customer buys, because the rest of the tickets are then bought one by one. The number of bundles can be anything from `0` up to the most that fit, `ticketCount / bundleSize`. So the answer is `ticketCount / bundleSize + 1`.

---

## Approach 1: Count Bundles One by One

Try `0, 1, 2, ...` bundles while they still fit, counting each one.

```java
int plans = 0;
for (long bundles = 0; bundles * bundleSize <= ticketCount; bundles++) {
    plans++;
}
return plans;
```

### What Is the Problem?

With `ticketCount = 10^9` and `bundleSize = 1`, the loop runs a billion times. The count can be written down directly instead.

---

## Approach 2: Count With One Division

### What Makes Two Plans Different

The problem says two plans differ when they use different numbers of bundles. Once the number of bundles `b` is fixed, the single tickets are `ticketCount - b · bundleSize`, so there is nothing else to choose.

### Which Bundle Counts Are Valid

A bundle count `b` is valid when the bundles do not go over the total: `b · bundleSize <= ticketCount`. That allows every `b` from `0` to `floor(ticketCount / bundleSize)`, which is `floor(ticketCount / bundleSize) + 1` values. Integer division gives that floor directly. When a bundle is bigger than the total, the division gives `0` and the only plan is to buy every ticket on its own.

### Dry Run

| ticketCount | bundleSize | ticketCount / bundleSize | Plans |
|:---|:---|:---|:---|
| 17 | 6 | 2 | 3 |
| 20 | 5 | 4 | 5 |
| 9 | 14 | 0 | 1 |
| 6 | 1 | 6 | 7 |

### Java Code

```java
public class CountTicketPurchasePlans {

    public CountTicketPurchasePlans() {
    }

    public int countTicketPlans(int ticketCount, int bundleSize) {
        // Any bundle count from 0 up to ticketCount / bundleSize works, and each one is a different plan
        return ticketCount / bundleSize + 1;
    }
}
```

### Complexity

- **Time:** `O(1)`.
- **Space:** `O(1)`.
