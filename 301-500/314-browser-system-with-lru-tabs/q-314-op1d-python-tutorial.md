# Design Browser System With LRU Tabs in Python

#### Problem Statement
[https://codezym.com/question/314-browser-system-with-lru-tabs](https://codezym.com/question/314-browser-system-with-lru-tabs)

This problem is a classic **LRU (least recently used) cache**. The items in the cache are browser tabs.

Think of the open tabs as people standing in a line. The least recently used tab stands at the front and the most recently used tab stands at the back. Opening or using a tab sends it to the back of the line. When the browser is full and a new tab arrives, the tab at the front is closed. `getOpenTabs` simply reads the line from front to back.

So two jobs must be fast: **finding** a tab by its id, and **moving** a tab from anywhere in the line to the back. A dict is great at the first job and a doubly linked list is great at the second. Together they make `openTab` and `useTab` run in `O(1)` time.

We will start with a simple list, see why it gets slow, and then improve it step by step.

---

## Approach 1: Keep the Tabs in a List

Keep the open tabs in a list. Index `0` holds the least recently used tab and the last index holds the most recently used tab, just like the line.

- **Using a tab:** remove it from its current position and add it again at the end.
- **Opening a tab that is already open:** this is exactly the same as using it. No copy is created and no tab is closed.
- **Opening a new tab:** if the browser is full, remove the tab at index `0` and remember it. Then add the new tab at the end and return the removed tab, or `""` if nothing was removed.
- **Getting the open tabs:** return a copy of the list. It is already in the required order.

```python
# index 0 is the least recently used tab, the last index is the most recently used
self.tabs = []

def openTab(self, tabId: str) -> str:
    # already open: no copy is created, opening it works like using it
    if self.useTab(tabId):
        return ""

    closed_tab = ""
    # the browser is full: close the least recently used tab first
    if len(self.tabs) == self.max_tabs:
        closed_tab = self.tabs.pop(0)
    self.tabs.append(tabId)
    return closed_tab

def useTab(self, tabId: str) -> bool:
    if tabId not in self.tabs:
        return False
    self.tabs.remove(tabId)
    self.tabs.append(tabId)  # the end of the list is the most recently used position
    return True
```

`getOpenTabs` just returns `list(self.tabs)`.

### What Is the Problem?

`tabId in self.tabs` and `self.tabs.remove(tabId)` check the tabs one by one until they find a match. Removing a tab from the front or the middle of a list also shifts every tab after it one place to the left.

- **Time:** `O(N)` per call, where `N` is the number of open tabs.
- **Space:** `O(N)` for the list.

With at most 100 tabs, this is still fast enough here. But the work grows with the number of tabs. A cache that keeps 100,000 items would need up to 100,000 steps for a single call.

Can we make `openTab` and `useTab` take `O(1)` time, however many tabs are open?

---

## Approach 2: Dict + Doubly Linked List

The order we kept in Approach 1 is exactly right. Only two steps are slow: finding a tab, and taking it out of the list. We fix each one with a better data structure.

### Fix 1: Find a Tab Without Scanning

Keep a dict from `tabId` to that tab's place in the line. Now checking whether a tab is open, and finding it, takes `O(1)`.

But the dict cannot store an index. Every time a tab leaves the list, the index of every tab after it changes, and we would have to fix all of them in the dict. So instead, the dict points to the tab's **node** in a linked list. When other tabs move, this node stays the same, so the dict never needs fixing.

### Fix 2: Take a Tab Out Without Shifting

In a doubly linked list, every node knows the node before it (`prev`) and the node after it (`next`).

To take a node out, we link its two neighbors to each other. That is two pointer changes, with no scanning and no shifting. Adding a node at the end is just as cheap.

Why doubly linked? Taking a node out also changes the node before it. With `prev` we reach that node at once. In a singly linked list we would have to walk from the start to find it.

Python's `deque` is fast at both of its ends, but `deque.remove(tabId)` still scans from the start to find the tab. That is why we write a tiny `TabNode` class ourselves.

### Dummy Head and Tail

We keep two dummy nodes, `head` and `tail`, at the two ends of the list. They are never real tabs.

```text
head <-> news <-> mail <-> music <-> tail
```

`head.next` is always the least recently used tab (here `news`), the one we close when the browser is full. `tail.prev` is always the most recently used tab (here `music`).

Every real node always has a node on both sides, so adding and removing never need a `None` check, not even when only one tab is open.

### How Each Method Works

All list changes go through three small helpers:

- `removeNode(node)` links the node's two neighbors to each other.
- `addToEnd(node)` puts the node just before `tail`, the most recently used position.
- `moveToEnd(node)` calls both, which marks an open tab as the most recently used one.

**`openTab(tabId)`**

1. Call `useTab(tabId)`. If it returns `True`, the tab was already open and is now the most recently used tab. Return `""`, because reopening a tab never closes anything.
2. If the browser is full, close the least recently used tab: take `head.next` out of the list and the dict, and remember its id.
3. Create a node for the new tab, put it in the dict and add it to the end.
4. Return the closed tab's id, or `""` if no tab was closed.

Step 2 runs before step 3, so the browser never holds more than `maxTabs` tabs.

Step 2 is also why every node stores its own `tab_id`. After we take `head.next` out of the list, its `tab_id` tells us which dict entry to delete and what to return.

**`useTab(tabId)`**: look up the tab in the dict. If it is not there, return `False` and change nothing. Otherwise move its node to the end and return `True`.

**`getOpenTabs()`**: walk from `head.next` up to `tail` and collect the ids. They come out from least recently used to most recently used.

### Dry Run

Example 1, with `maxTabs = 3`. The list is shown from least recently used to most recently used, without the dummy nodes.

| Call | List after the call | Output |
|---|---|---|
| `openTab("news")` | `news` | `""` |
| `openTab("mail")` | `news, mail` | `""` |
| `openTab("music")` | `news, mail, music` | `""` |
| `useTab("news")` | `mail, music, news` | `True` |
| `openTab("sports")` | `music, news, sports` | `"mail"` |
| `getOpenTabs()` | `music, news, sports` | `["music", "news", "sports"]` |

When `sports` arrives the browser is full, so `head.next`, which is `mail`, is closed.

Example 2 works the same way. Reopening `store` does not create a copy, it only moves `store` to the end. So `search` becomes the least recently used tab and is closed when `video` opens. After that, `useTab("search")` returns `False` and nothing changes.

### Python Code

```python
from typing import List


class TabNode:
    """One open tab, stored as a node of a doubly linked list."""

    def __init__(self, tab_id: str):
        self.tab_id = tab_id
        self.prev = None
        self.next = None


class BrowserSystem:
    """
    Open tabs live in a doubly linked list, from the least recently used tab
    (right after head) to the most recently used tab (right before tail).
    A dict finds the node of any open tab in O(1).
    """

    def __init__(self, maxTabs: int):
        self.max_tabs = maxTabs
        # tabId -> node of that open tab
        self.nodes = {}
        # dummy nodes at both ends of the list, they are never real tabs
        self.head = TabNode("")
        self.tail = TabNode("")
        self.head.next = self.tail
        self.tail.prev = self.head

    def openTab(self, tabId: str) -> str:
        # already open: no copy is created, opening it works like using it
        if self.useTab(tabId):
            return ""

        closed_tab = ""
        # the browser is full: close the least recently used tab first
        if len(self.nodes) == self.max_tabs:
            least_recent = self.head.next
            self.removeNode(least_recent)
            del self.nodes[least_recent.tab_id]
            closed_tab = least_recent.tab_id

        node = TabNode(tabId)
        self.nodes[tabId] = node
        self.addToEnd(node)
        return closed_tab

    def useTab(self, tabId: str) -> bool:
        node = self.nodes.get(tabId)
        # the tab is not open, so nothing changes
        if node is None:
            return False
        self.moveToEnd(node)
        return True

    def getOpenTabs(self) -> List[str]:
        result = []
        # from the least recently used tab to the most recently used tab
        node = self.head.next
        while node is not self.tail:
            result.append(node.tab_id)
            node = node.next
        return result

    def moveToEnd(self, node: TabNode) -> None:
        """Marks an open tab as the most recently used one."""
        self.removeNode(node)
        self.addToEnd(node)

    def removeNode(self, node: TabNode) -> None:
        """Takes a node out of the list by linking its two neighbors to each other."""
        node.prev.next = node.next
        node.next.prev = node.prev

    def addToEnd(self, node: TabNode) -> None:
        """Puts a node just before tail, the most recently used position."""
        last = self.tail.prev
        last.next = node
        node.prev = last
        node.next = self.tail
        self.tail.prev = node
```

### Complexity

| Method | Time |
|---|---|
| `openTab` | `O(1)` |
| `useTab` | `O(1)` |
| `getOpenTabs` | `O(N)` |

`N` is the number of open tabs, at most `maxTabs`. Dict operations take `O(1)` on average, and every list change is a fixed number of pointer updates. `getOpenTabs` has to return all `N` ids, so it cannot do better than `O(N)`.

**Space:** `O(maxTabs)`. The dict and the list each hold at most `maxTabs` tabs, plus the two dummy nodes.

---

## Approach 3: Shorter Code with OrderedDict

Python already has a class that combines a hash table with a doubly linked list: `OrderedDict` from the `collections` module. It is a dict that also remembers the order of its keys.

We store every open tab as a key and ignore the values. Two of its methods do exactly what we need:

- `move_to_end(tabId)` moves an existing key to the end, the most recently used position, in `O(1)`.
- `popitem(last=False)` removes and returns the first key, the least recently used tab, in `O(1)`.

One detail matters: assigning a value to a key that is already there does not move it. That is why `useTab` calls `move_to_end` instead of adding the tab again.

```python
from collections import OrderedDict
from typing import List


class BrowserSystem:
    """
    The OrderedDict keeps the open tabs in order. The first key is the
    least recently used tab and the last key is the most recently used tab.
    """

    def __init__(self, maxTabs: int):
        self.max_tabs = maxTabs
        # open tabs, from least recently used to most recently used
        # only the keys matter, every value is None
        self.tabs = OrderedDict()

    def openTab(self, tabId: str) -> str:
        # already open: no copy is created, opening it works like using it
        if self.useTab(tabId):
            return ""

        closed_tab = ""
        # the browser is full: close the least recently used tab first
        if len(self.tabs) == self.max_tabs:
            closed_tab, _ = self.tabs.popitem(last=False)
        self.tabs[tabId] = None
        return closed_tab

    def useTab(self, tabId: str) -> bool:
        # the tab is not open, so nothing changes
        if tabId not in self.tabs:
            return False
        # the end of the OrderedDict is the most recently used position
        self.tabs.move_to_end(tabId)
        return True

    def getOpenTabs(self) -> List[str]:
        # the keys are already in the required order
        return list(self.tabs)
```

The time and space complexity are the same as in Approach 2. In an interview you may be asked to build the linked list yourself, so make sure you understand Approach 2 as well.
