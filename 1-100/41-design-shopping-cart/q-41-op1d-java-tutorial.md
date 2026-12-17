# Design a Shopping Cart in Java

#### Problem Statement
[https://codezym.com/question/41-design-shopping-cart](https://codezym.com/question/41-design-shopping-cart)

A shopping cart is two lookup tables. The catalog maps each item id to its price and remaining stock. The cart maps each item id to the units picked so far. Every method is a few lookups into these two tables, so a hash map for the catalog and a sorted map for the cart give fast and simple code.

---

## Do We Need a Design Pattern?

The name "design a shopping cart" makes some patterns sound tempting.

- **Strategy pattern** for the stock checks, so validation rules can be swapped. There is exactly one rule here (the item must exist and have enough stock), so a strategy interface only adds classes with nothing to swap.
- **Repository pattern** to hide how the catalog is stored. The catalog lives in one in-memory map and never moves, so the extra layer buys nothing.

Neither is optimal for this problem. Two small classes, the cart and a catalog entry, are shorter and just as easy to test. The real decision is picking data structures so that every lookup is fast.

---

## The Rules That Matter

- `addItem` checks the catalog first. An unknown id returns `UNAVAILABLE`.
- Stock is compared against **what is already in the cart plus the new count**. If the catalog has 12 cans and the cart already holds 10, adding 3 more returns `OUT OF STOCK`.
- `checkout` charges `price * count` for every cart row, takes those units out of stock for good, and empties the cart.
- An empty cart returns `-1` at checkout.

---

## Approach 1: Plain Lists

Keep the catalog and the cart as lists, and find an item by scanning.

```java
public String addItem(String itemId, int count) {
    CatalogRow found = null;
    for (CatalogRow row : catalog) {          // scan the whole catalog
        if (row.itemId.equals(itemId)) {
            found = row;
            break;
        }
    }
    if (found == null) {
        return "UNAVAILABLE";
    }
    CartRow inCart = null;
    for (CartRow row : cart) {                // scan the whole cart
        if (row.itemId.equals(itemId)) {
            inCart = row;
            break;
        }
    }
    int already = inCart == null ? 0 : inCart.count;
    if (already + count > found.stock) {
        return "OUT OF STOCK";
    }
    if (inCart == null) {
        cart.add(new CartRow(itemId, count));
    } else {
        inCart.count += count;
    }
    return "SUCCESS";
}
```

### What Is the Problem?

Every `addItem` scans the whole catalog and the whole cart. `checkout` scans the catalog once per cart row, which is `O(cart size · catalog size)`. `viewCart` also sorts the cart on every call. It works for a handful of items, but it does not scale.

---

## Approach 2: Hash Map Catalog and Sorted Cart

### Key Observation

Every operation looks items up by id, so the catalog belongs in a hash map. `viewCart` must return rows sorted by id, so the cart can be kept in a structure that stays sorted, and reading it back needs no extra sort.

- `HashMap<String, CatalogItem> catalog` gives `O(1)` lookups by id.
- `TreeMap<String, Integer> cart` keeps the picked items sorted by id, so `viewCart` just walks it in order.

### Walking Through the Methods

- **Constructor:** split each row on commas and store a `CatalogItem` with its price and stock.
- **addItem:** look the id up. If it is missing return `UNAVAILABLE`. Otherwise add the units already in the cart to `count`. If that is more than the stock, return `OUT OF STOCK`, else store the new cart count and return `SUCCESS`.
- **viewCart:** read the cart in id order and format each row as `itemId,count`.
- **checkout:** if the cart is empty return `-1`. Otherwise add `price * count` for each row, lower that item's stock by `count`, clear the cart and return the total.

### Dry Run

Catalog `coca-cola-pack,8,12` and `juice-box,5,10`.

| Call | Cart after the call | Result |
|:---|:---|:---|
| `addItem("coca-cola-pack", 2)` | coca-cola-pack 2 | `SUCCESS` |
| `addItem("juice-box", 3)` | coca-cola-pack 2, juice-box 3 | `SUCCESS` |
| `addItem("juice-box", 8)` | unchanged, 3 + 8 is more than 10 | `OUT OF STOCK` |
| `checkout()` | empty | `2 · 8 + 3 · 5 = 31` |

After checkout, coca-cola-pack has 10 units left and juice-box has 7.

### Java Code

```java
import java.util.*;

public class ShoppingCart {
    // itemId -> price and remaining stock
    Map<String, CatalogItem> catalog = new HashMap<>();
    // itemId -> units in the cart, kept sorted by itemId
    TreeMap<String, Integer> cart = new TreeMap<>();

    public ShoppingCart(List<String> items) {
        for (String row : items) {
            String[] parts = row.split(",");
            String itemId = parts[0].trim();
            int price = Integer.parseInt(parts[1].trim());
            int stock = Integer.parseInt(parts[2].trim());
            catalog.put(itemId, new CatalogItem(price, stock));
        }
    }

    public String addItem(String itemId, int count) {
        CatalogItem item = catalog.get(itemId);
        if (item == null) {
            return "UNAVAILABLE";
        }
        int alreadyInCart = cart.getOrDefault(itemId, 0);
        if (alreadyInCart + count > item.stock) {
            return "OUT OF STOCK";
        }
        cart.put(itemId, alreadyInCart + count);
        return "SUCCESS";
    }

    public List<String> viewCart() {
        List<String> rows = new ArrayList<>();
        for (Map.Entry<String, Integer> entry : cart.entrySet()) {
            rows.add(entry.getKey() + "," + entry.getValue());
        }
        return rows;
    }

    public int checkout() {
        if (cart.isEmpty()) {
            return -1;
        }
        int total = 0;
        for (Map.Entry<String, Integer> entry : cart.entrySet()) {
            CatalogItem item = catalog.get(entry.getKey());
            int count = entry.getValue();
            total += item.price * count;
            item.stock -= count;
        }
        cart.clear();
        return total;
    }
}

class CatalogItem {
    int price;
    int stock;

    CatalogItem(int price, int stock) {
        this.price = price;
        this.stock = stock;
    }
}
```

### Complexity

- **Constructor:** `O(n)` for `n` catalog rows.
- **addItem:** `O(log m)` for `m` distinct items in the cart, because of the `TreeMap`.
- **viewCart and checkout:** `O(m)`.
- **Space:** `O(n + m)`.
