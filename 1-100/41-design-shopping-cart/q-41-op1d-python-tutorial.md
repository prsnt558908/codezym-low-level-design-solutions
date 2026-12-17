# Design a Shopping Cart in Python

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

```python
def addItem(self, itemId, count):
    found = None
    for row in self.catalog:           # scan the whole catalog
        if row.itemId == itemId:
            found = row
            break
    if found is None:
        return "UNAVAILABLE"
    inCart = None
    for row in self.cart:              # scan the whole cart
        if row.itemId == itemId:
            inCart = row
            break
    already = 0 if inCart is None else inCart.count
    if already + count > found.stock:
        return "OUT OF STOCK"
    if inCart is None:
        self.cart.append(CartRow(itemId, count))
    else:
        inCart.count += count
    return "SUCCESS"
```

### What Is the Problem?

Every `addItem` scans the whole catalog and the whole cart. `checkout` scans the catalog once per cart row, which is `O(cart size · catalog size)`. `viewCart` also sorts the cart on every call. It works for a handful of items, but it does not scale.

---

## Approach 2: Hash Map Catalog and Sorted Cart

### Key Observation

Every operation looks items up by id, so the catalog belongs in a hash map. `viewCart` must return rows sorted by id, so the cart can be kept in a structure that stays sorted, and reading it back needs no extra sort.

- `self.catalog`, a dict from id to `CatalogItem`, gives `O(1)` lookups by id.
- `self.cart`, a dict from id to units. Python has no built-in sorted map, so `viewCart` sorts the ids when it is called. The cart only holds what one user picked, so this stays small.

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

### Python Code

```python
from typing import List


class CatalogItem:
    def __init__(self, price: int, stock: int):
        self.price = price
        self.stock = stock


class ShoppingCart:
    def __init__(self, items: List[str]):
        # itemId -> price and remaining stock
        self.catalog = {}
        # itemId -> units in the cart
        self.cart = {}
        for row in items:
            itemId, price, stock = row.split(",")
            self.catalog[itemId.strip()] = CatalogItem(int(price), int(stock))

    def addItem(self, itemId: str, count: int) -> str:
        item = self.catalog.get(itemId)
        if item is None:
            return "UNAVAILABLE"
        alreadyInCart = self.cart.get(itemId, 0)
        if alreadyInCart + count > item.stock:
            return "OUT OF STOCK"
        self.cart[itemId] = alreadyInCart + count
        return "SUCCESS"

    def viewCart(self) -> List[str]:
        return [f"{itemId},{self.cart[itemId]}" for itemId in sorted(self.cart)]

    def checkout(self) -> int:
        if not self.cart:
            return -1
        total = 0
        for itemId, count in self.cart.items():
            item = self.catalog[itemId]
            total += item.price * count
            item.stock -= count
        self.cart.clear()
        return total
```

### Complexity

- **Constructor:** `O(n)` for `n` catalog rows.
- **addItem:** `O(1)` on average.
- **viewCart:** `O(m log m)` for `m` distinct items in the cart.
- **checkout:** `O(m)`.
- **Space:** `O(n + m)`.
