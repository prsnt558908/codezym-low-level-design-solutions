# Design Browser System With LRU Tabs in Java

#### Problem Statement
[https://codezym.com/question/314-browser-system-with-lru-tabs](https://codezym.com/question/314-browser-system-with-lru-tabs)

This problem is a classic **LRU (least recently used) cache**. The items in the cache are browser tabs.

Think of the open tabs as people standing in a line. The least recently used tab stands at the front and the most recently used tab stands at the back. Opening or using a tab sends it to the back of the line. When the browser is full and a new tab arrives, the tab at the front is closed. `getOpenTabs` simply reads the line from front to back.

So two jobs must be fast: **finding** a tab by its id, and **moving** a tab from anywhere in the line to the back. A hash map is great at the first job and a doubly linked list is great at the second. Together they make `openTab` and `useTab` run in `O(1)` time.

We will start with a simple list, see why it gets slow, and then improve it step by step.

---

## Approach 1: Keep the Tabs in a List

Keep the open tabs in an `ArrayList`. Index `0` holds the least recently used tab and the last index holds the most recently used tab, just like the line.

- **Using a tab:** remove it from its current position and add it again at the end.
- **Opening a tab that is already open:** this is exactly the same as using it. No copy is created and no tab is closed.
- **Opening a new tab:** if the browser is full, remove the tab at index `0` and remember it. Then add the new tab at the end and return the removed tab, or `""` if nothing was removed.
- **Getting the open tabs:** return a copy of the list. It is already in the required order.

```java
// index 0 is the least recently used tab, the last index is the most recently used
List<String> tabs = new ArrayList<>();

public String openTab(String tabId) {
    // already open: no copy is created, opening it works like using it
    if (useTab(tabId)) {
        return "";
    }

    String closedTab = "";
    // the browser is full: close the least recently used tab first
    if (tabs.size() == maxTabs) {
        closedTab = tabs.remove(0); // remove(int) removes by index
    }
    tabs.add(tabId);
    return closedTab;
}

public boolean useTab(String tabId) {
    // remove(Object) returns false when the tab is not in the list
    if (!tabs.remove(tabId)) {
        return false;
    }
    tabs.add(tabId); // the end of the list is the most recently used position
    return true;
}
```

`getOpenTabs` just returns `new ArrayList<>(tabs)`.

### What Is the Problem?

`tabs.remove(tabId)` checks the tabs one by one until it finds a match. Removing a tab from the front or the middle of an `ArrayList` also shifts every tab after it one place to the left.

- **Time:** `O(N)` per call, where `N` is the number of open tabs.
- **Space:** `O(N)` for the list.

With at most 100 tabs, this is still fast enough here. But the work grows with the number of tabs. A cache that keeps 100,000 items would need up to 100,000 steps for a single call.

Can we make `openTab` and `useTab` take `O(1)` time, however many tabs are open?

---

## Approach 2: HashMap + Doubly Linked List

The order we kept in Approach 1 is exactly right. Only two steps are slow: finding a tab, and taking it out of the list. We fix each one with a better data structure.

### Fix 1: Find a Tab Without Scanning

Keep a map from `tabId` to that tab's place in the list. Now checking whether a tab is open, and finding it, takes `O(1)`.

But the map cannot store an index. Every time a tab leaves the list, the index of every tab after it changes, and we would have to fix all of them in the map. So instead, the map points to the tab's **node** in a linked list. When other tabs move, this node stays the same, so the map never needs fixing.

### Fix 2: Take a Tab Out Without Shifting

In a doubly linked list, every node knows the node before it (`prev`) and the node after it (`next`).

To take a node out, we link its two neighbors to each other. That is two pointer changes, with no scanning and no shifting. Adding a node at the end is just as cheap.

Why doubly linked? Taking a node out also changes the node before it. With `prev` we reach that node at once. In a singly linked list we would have to walk from the start to find it.

Java's own `LinkedList` hides its nodes from us, so its `remove(tabId)` would still scan. That is why we write a tiny `TabNode` class ourselves.

### Dummy Head and Tail

We keep two dummy nodes, `head` and `tail`, at the two ends of the list. They are never real tabs.

```text
head <-> news <-> mail <-> music <-> tail
```

`head.next` is always the least recently used tab (here `news`), the one we close when the browser is full. `tail.prev` is always the most recently used tab (here `music`).

Every real node always has a node on both sides, so adding and removing never need a `null` check, not even when only one tab is open.

### How Each Method Works

All list changes go through three small helpers:

- `removeNode(node)` links the node's two neighbors to each other.
- `addToEnd(node)` puts the node just before `tail`, the most recently used position.
- `moveToEnd(node)` calls both, which marks an open tab as the most recently used one.

**`openTab(tabId)`**

1. Call `useTab(tabId)`. If it returns `true`, the tab was already open and is now the most recently used tab. Return `""`, because reopening a tab never closes anything.
2. If the browser is full, close the least recently used tab: take `head.next` out of the list and the map, and remember its id.
3. Create a node for the new tab, put it in the map and add it to the end.
4. Return the closed tab's id, or `""` if no tab was closed.

Step 2 runs before step 3, so the browser never holds more than `maxTabs` tabs.

Step 2 is also why every node stores its own `tabId`. After we take `head.next` out of the list, its `tabId` tells us which map entry to delete and what to return.

**`useTab(tabId)`**: look up the tab in the map. If it is not there, return `false` and change nothing. Otherwise move its node to the end and return `true`.

**`getOpenTabs()`**: walk from `head.next` up to `tail` and collect the ids. They come out from least recently used to most recently used.

### Dry Run

Example 1, with `maxTabs = 3`. The list is shown from least recently used to most recently used, without the dummy nodes.

| Call | List after the call | Output |
|---|---|---|
| `openTab("news")` | `news` | `""` |
| `openTab("mail")` | `news, mail` | `""` |
| `openTab("music")` | `news, mail, music` | `""` |
| `useTab("news")` | `mail, music, news` | `true` |
| `openTab("sports")` | `music, news, sports` | `"mail"` |
| `getOpenTabs()` | `music, news, sports` | `["music", "news", "sports"]` |

When `sports` arrives the browser is full, so `head.next`, which is `mail`, is closed.

Example 2 works the same way. Reopening `store` does not create a copy, it only moves `store` to the end. So `search` becomes the least recently used tab and is closed when `video` opens. After that, `useTab("search")` returns `false` and nothing changes.

### Java Code

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

/**
 * One open tab, stored as a node of a doubly linked list.
 */
class TabNode {
    String tabId;
    TabNode prev;
    TabNode next;

    TabNode(String tabId) {
        this.tabId = tabId;
    }
}

/**
 * Open tabs live in a doubly linked list, from the least recently used tab
 * (right after head) to the most recently used tab (right before tail).
 * A hash map finds the node of any open tab in O(1).
 */
public class BrowserSystem {

    int maxTabs;

    // tabId -> node of that open tab
    Map<String, TabNode> nodes = new HashMap<>();

    // dummy nodes at both ends of the list, they are never real tabs
    TabNode head = new TabNode("");
    TabNode tail = new TabNode("");

    public BrowserSystem(int maxTabs) {
        this.maxTabs = maxTabs;
        head.next = tail;
        tail.prev = head;
    }

    public String openTab(String tabId) {
        // already open: no copy is created, opening it works like using it
        if (useTab(tabId)) {
            return "";
        }

        String closedTab = "";
        // the browser is full: close the least recently used tab first
        if (nodes.size() == maxTabs) {
            TabNode leastRecent = head.next;
            removeNode(leastRecent);
            nodes.remove(leastRecent.tabId);
            closedTab = leastRecent.tabId;
        }

        TabNode node = new TabNode(tabId);
        nodes.put(tabId, node);
        addToEnd(node);
        return closedTab;
    }

    public boolean useTab(String tabId) {
        TabNode node = nodes.get(tabId);
        // the tab is not open, so nothing changes
        if (node == null) {
            return false;
        }
        moveToEnd(node);
        return true;
    }

    public List<String> getOpenTabs() {
        List<String> result = new ArrayList<>();
        // from the least recently used tab to the most recently used tab
        for (TabNode node = head.next; node != tail; node = node.next) {
            result.add(node.tabId);
        }
        return result;
    }

    // marks an open tab as the most recently used one
    void moveToEnd(TabNode node) {
        removeNode(node);
        addToEnd(node);
    }

    // takes a node out of the list by linking its two neighbors to each other
    void removeNode(TabNode node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    // puts a node just before tail, the most recently used position
    void addToEnd(TabNode node) {
        TabNode last = tail.prev;
        last.next = node;
        node.prev = last;
        node.next = tail;
        tail.prev = node;
    }
}
```

### Complexity

| Method | Time |
|---|---|
| `openTab` | `O(1)` |
| `useTab` | `O(1)` |
| `getOpenTabs` | `O(N)` |

`N` is the number of open tabs, at most `maxTabs`. Map operations take `O(1)` on average, and every list change is a fixed number of pointer updates. `getOpenTabs` has to return all `N` ids, so it cannot do better than `O(N)`.

**Space:** `O(maxTabs)`. The map and the list each hold at most `maxTabs` tabs, plus the two dummy nodes.

---

## Approach 3: Shorter Code with LinkedHashSet

Java already has a class that combines a hash table with a doubly linked list: `LinkedHashSet`. It is a hash set that also remembers the order in which items were added.

So we can reuse the code of Approach 1 with a `LinkedHashSet` in place of the `ArrayList`:

- `tabs.remove(tabId)` is now an `O(1)` hash lookup, not a scan.
- A set has no index `0`. The least recently used tab is the first item, so we read it with `tabs.iterator().next()` and then remove it.

One detail matters: adding an item that is already in the set does not move it. That is why `useTab` first removes the tab and then adds it again, which puts it at the end.

```java
import java.util.ArrayList;
import java.util.LinkedHashSet;
import java.util.List;

/**
 * The LinkedHashSet keeps the open tabs in the order they were added.
 * The first item is the least recently used tab and the last item is
 * the most recently used tab.
 */
public class BrowserSystem {

    int maxTabs;

    // open tabs, from least recently used to most recently used
    LinkedHashSet<String> tabs = new LinkedHashSet<>();

    public BrowserSystem(int maxTabs) {
        this.maxTabs = maxTabs;
    }

    public String openTab(String tabId) {
        // already open: no copy is created, opening it works like using it
        if (useTab(tabId)) {
            return "";
        }

        String closedTab = "";
        // the browser is full: close the least recently used tab first
        if (tabs.size() == maxTabs) {
            closedTab = tabs.iterator().next();
            tabs.remove(closedTab);
        }
        tabs.add(tabId);
        return closedTab;
    }

    public boolean useTab(String tabId) {
        // the tab is not open, so nothing changes
        if (!tabs.remove(tabId)) {
            return false;
        }
        // adding again puts the tab at the end, the most recently used position
        tabs.add(tabId);
        return true;
    }

    public List<String> getOpenTabs() {
        // the set already keeps the tabs in the required order
        return new ArrayList<>(tabs);
    }
}
```

The time and space complexity are the same as in Approach 2. In an interview you may be asked to build the linked list yourself, so make sure you understand Approach 2 as well.
