# Most Common Lab Tool Pair in Java

#### Problem Statement
[https://codezym.com/question/379-most-common-lab-tool-pair](https://codezym.com/question/379-most-common-lab-tool-pair)

Count every pair straight from the experiments. For each experiment, remove repeated tools and sort the rest. Then every pair `(tools[i], tools[j])` with `i < j` is already in alphabetical order, so the same two tools always produce the same key. A hash map from pair to count does the rest, and one scan over the map picks the winner.

---

## Approach 1: Check Every Pair of Tools

Collect all distinct tool names. For each pair of names, walk through every experiment and count those containing both.

```java
Set<String> names = new TreeSet<>();
for (List<String> classLog : experimentLogs) {
    for (String experiment : classLog) {
        names.addAll(Arrays.asList(experiment.split(",")));
    }
}
List<String> tools = new ArrayList<>(names);
List<String> best = null;
int bestCount = 0;
for (int i = 0; i < tools.size(); i++) {
    for (int j = i + 1; j < tools.size(); j++) {
        int count = 0;
        for (List<String> classLog : experimentLogs) {
            for (String experiment : classLog) {
                List<String> used = Arrays.asList(experiment.split(","));
                if (used.contains(tools.get(i)) && used.contains(tools.get(j))) {
                    count++;
                }
            }
        }
        // tools is sorted, so the first pair found with a count wins ties
        if (count > bestCount) {
            best = Arrays.asList(tools.get(i), tools.get(j));
            bestCount = count;
        }
    }
}
return best;
```

### What Is the Problem?

With `T` distinct tools and `E` experiments this costs about `T² · E` steps. Most of those pairs never appear together, so nearly all the work is wasted. It is better to start from the experiments and count only pairs that really occur.

---

## Approach 2: Count Pairs Inside Each Experiment

### Cleaning One Experiment

Split the string on commas. A sorted set removes repeats, so `"clamp,clamp,stand,burner"` becomes `burner, clamp, stand`. The rule that a repeated tool counts once is handled here.

### One Key Per Pair

Because the tools are sorted, pairing `tools[i]` with `tools[j]` for `i < j` always puts the smaller name first. So `("beaker", "flask")` and `("flask", "beaker")` land on the same key without any extra work. The key is the two names joined by a comma, which is safe because tool names hold only lowercase letters. A small helper `isSmaller()` splits two keys back into names to break ties.

Each experiment adds `1` to each of its pairs. With at most `50` tools that is at most `1,225` pairs per experiment.

### Picking the Winner

Scan the map and keep the pair with the highest count. On a tie, keep the pair that is smaller by first tool and then by second tool. The problem promises at least one experiment with two different tools, so a winner always exists.

### Dry Run

```
class 1: "clamp,clamp,stand,burner"   ->  burner, clamp, stand
class 2: "stand,burner"               ->  burner, stand
class 3: "clamp,stand"                ->  clamp, stand
```

| Pair | Count |
|:---|:---|
| burner, clamp | 1 |
| burner, stand | 2 |
| clamp, stand | 2 |

Two pairs tie at `2`, and `burner` comes before `clamp`, so the answer is `["burner", "stand"]`.

### Java Code

```java
import java.util.*;

public class MostCommonToolPair {

    public MostCommonToolPair() {
    }

    public List<String> mostCommonToolPair(List<List<String>> experimentLogs) {
        // "first,second" with first < second -> number of experiments using both
        Map<String, Integer> pairCount = new HashMap<>();
        for (List<String> classLog : experimentLogs) {
            for (String experiment : classLog) {
                // TreeSet drops repeated tools and keeps names sorted
                List<String> tools = new ArrayList<>(new TreeSet<>(Arrays.asList(experiment.split(","))));
                for (int i = 0; i < tools.size(); i++) {
                    for (int j = i + 1; j < tools.size(); j++) {
                        pairCount.merge(tools.get(i) + "," + tools.get(j), 1, Integer::sum);
                    }
                }
            }
        }
        String best = null;
        int bestCount = 0;
        for (Map.Entry<String, Integer> entry : pairCount.entrySet()) {
            String pair = entry.getKey();
            int count = entry.getValue();
            if (count > bestCount || (count == bestCount && isSmaller(pair, best))) {
                best = pair;
                bestCount = count;
            }
        }
        return Arrays.asList(best.split(","));
    }

    // Compares by the first tool and then by the second tool
    boolean isSmaller(String pairA, String pairB) {
        String[] a = pairA.split(",");
        String[] b = pairB.split(",");
        int byFirst = a[0].compareTo(b[0]);
        if (byFirst != 0) {
            return byFirst < 0;
        }
        return a[1].compareTo(b[1]) < 0;
    }
}
```

### Complexity

Let `E` be the number of experiments and `m` the tools in one experiment (at most `50`).

- **Time:** `O(E · m²)` to count pairs, plus one scan of the map.
- **Space:** one map entry per distinct pair that appears.
