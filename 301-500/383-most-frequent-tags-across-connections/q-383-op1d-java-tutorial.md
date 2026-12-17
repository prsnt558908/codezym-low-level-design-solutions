# Most Frequent Tags Across LinkedIn Connections in Java

#### Problem Statement
[https://codezym.com/question/383-most-frequent-tags-across-connections](https://codezym.com/question/383-most-frequent-tags-across-connections)

This is a two step job. First find who counts: the members one or two connections away, gathered in a set so nobody is counted twice, with the starting member removed. Then count tags only in posts written by those members, sort by frequency and name, and keep the first `topCount`.

---

## Approach 1: Scan the Connection List for Every Lookup

Without an adjacency map, finding a member's friends means scanning every connection string. Doing that once for the start and once more for each direct friend looks like this.

```java
// Friends of one person, found by scanning every connection
List<String> friendsOf(String person, List<String> connections) {
    List<String> result = new ArrayList<>();
    for (String connection : connections) {
        String[] pair = connection.split(",");
        if (pair[0].equals(person)) {
            result.add(pair[1]);
        } else if (pair[1].equals(person)) {
            result.add(pair[0]);
        }
    }
    return result;
}

// Called once for member, then once per direct friend
Set<String> inRange = new HashSet<>();
for (String direct : friendsOf(member, connections)) {
    inRange.add(direct);
    inRange.addAll(friendsOf(direct, connections));
}
inRange.remove(member);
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

### Java Code

```java
import java.util.*;

public class MostFrequentTagsAcrossConnections {

    public MostFrequentTagsAcrossConnections() {
    }

    public List<String> findTopFrequentTags(String member, List<String> connections,
                                            List<String> postTags, int topCount) {
        Map<String, List<String>> friends = new HashMap<>();
        for (String connection : connections) {
            String[] pair = connection.split(",");
            friends.computeIfAbsent(pair[0], x -> new ArrayList<>()).add(pair[1]);
            friends.computeIfAbsent(pair[1], x -> new ArrayList<>()).add(pair[0]);
        }

        // Members at distance 1 or 2. A set keeps each member once.
        Set<String> inRange = new HashSet<>();
        for (String direct : friends.getOrDefault(member, new ArrayList<>())) {
            inRange.add(direct);
            for (String second : friends.getOrDefault(direct, new ArrayList<>())) {
                inRange.add(second);
            }
        }
        inRange.remove(member);

        Map<String, Integer> tagCount = new HashMap<>();
        for (String post : postTags) {
            String[] parts = post.split(",");
            if (!inRange.contains(parts[0])) {
                continue;
            }
            for (int i = 1; i < parts.length; i++) {
                tagCount.merge(parts[i], 1, Integer::sum);
            }
        }

        List<String> tags = new ArrayList<>(tagCount.keySet());
        tags.sort((a, b) -> tagCount.get(a).equals(tagCount.get(b))
                ? a.compareTo(b)
                : tagCount.get(b) - tagCount.get(a));
        return new ArrayList<>(tags.subList(0, Math.min(topCount, tags.size())));
    }
}
```

### Complexity

Let `C` be the connections, `P` the total length of all posts and `D` the distinct tags.

- **Time:** `O(C + P + D log D)`. Walking two levels touches each friend list of a direct friend once.
- **Space:** `O(C + D)`.
