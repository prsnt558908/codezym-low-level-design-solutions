# Most Frequent Tags Across LinkedIn Connections in Python

#### Problem Statement
[https://codezym.com/question/383-most-frequent-tags-across-connections](https://codezym.com/question/383-most-frequent-tags-across-connections)

This is a two step job. First find who counts: the members one or two connections away, gathered in a set so nobody is counted twice, with the starting member removed. Then count tags only in posts written by those members, sort by frequency and name, and keep the first `topCount`.

---

## Approach 1: Scan the Connection List for Every Lookup

Without an adjacency map, finding a member's friends means scanning every connection string. Doing that once for the start and once more for each direct friend looks like this.

```python
# Friends of one person, found by scanning every connection
def friendsOf(self, person, connections):
    result = []
    for connection in connections:
        a, b = connection.split(",")
        if a == person:
            result.append(b)
        elif b == person:
            result.append(a)
    return result

# Called once for member, then once per direct friend
inRange = set()
for direct in self.friendsOf(member, connections):
    inRange.add(direct)
    inRange.update(self.friendsOf(direct, connections))
inRange.discard(member)
```

### What Is the Problem?

With `100,000` connections and a member who has many direct friends, scanning the whole list again for each friend costs `O(friends · connections)`. Building the friend lists once removes the repeated scans.

---

## Approach 2: Adjacency Map, Range Set, Tag Counter

### Step 1: Friend Lists

Split each `"a,b"` once and add `b` to `a`'s list and `a` to `b`'s list. Connections are mutual, so both directions are needed.

### Step 2: Members in Range

For each direct friend of `member`, add the friend and every friend of that friend to a set. A set gives the rule "each qualifying member is processed only once" for free, even when several paths reach the same person. Paths can lead back to `member`, so remove `member` at the end.

### Step 3: Count Tags

Split each post. If its author is in the set, add `1` for every tag after the author. Posts by anyone else, including `member`, are skipped.

### Step 4: Rank

Sort tags by higher count first, then alphabetically, and return at most `topCount` of them. An empty counter gives an empty list.

### Dry Run

`member = "maya"`, connections `maya-noah`, `maya-olivia`, `noah-liam`, `olivia-emma`, `liam-sophia`.

- Direct friends: `noah`, `olivia`.
- Their friends: `maya`, `liam` (via noah), `maya`, `emma` (via olivia).
- Set after removing maya: `noah, olivia, liam, emma`. Sophia is three steps away.

| Tag | Counted from | Count |
|:---|:---|:---|
| cloud | noah, olivia, emma | 3 |
| java | noah, noah, liam | 3 |
| design | olivia, emma | 2 |
| backend | liam | 1 |

With `topCount = 3`, the answer is `["cloud", "java", "design"]`.

### Python Code

```python
from typing import List


class MostFrequentTagsAcrossConnections:

    def __init__(self):
        pass

    def findTopFrequentTags(self, member: str, connections: List[str],
                            postTags: List[str], topCount: int) -> List[str]:
        friends = {}
        for connection in connections:
            a, b = connection.split(",")
            friends.setdefault(a, []).append(b)
            friends.setdefault(b, []).append(a)

        # Members at distance 1 or 2. A set keeps each member once.
        inRange = set()
        for direct in friends.get(member, []):
            inRange.add(direct)
            for second in friends.get(direct, []):
                inRange.add(second)
        inRange.discard(member)

        tagCount = {}
        for post in postTags:
            parts = post.split(",")
            if parts[0] not in inRange:
                continue
            for tag in parts[1:]:
                tagCount[tag] = tagCount.get(tag, 0) + 1

        tags = sorted(tagCount, key=lambda tag: (-tagCount[tag], tag))
        return tags[:topCount]
```

### Complexity

Let `C` be the connections, `P` the total length of all posts and `D` the distinct tags.

- **Time:** `O(C + P + D log D)`. Walking two levels touches each friend list of a direct friend once.
- **Space:** `O(C + D)`.
