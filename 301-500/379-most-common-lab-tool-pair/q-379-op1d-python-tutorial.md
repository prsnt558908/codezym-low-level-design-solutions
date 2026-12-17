# Most Common Lab Tool Pair in Python

#### Problem Statement
[https://codezym.com/question/379-most-common-lab-tool-pair](https://codezym.com/question/379-most-common-lab-tool-pair)

Count every pair straight from the experiments. For each experiment, remove repeated tools and sort the rest. Then every pair `(tools[i], tools[j])` with `i < j` is already in alphabetical order, so the same two tools always produce the same key. A hash map from pair to count does the rest, and one scan over the map picks the winner.

---

## Approach 1: Check Every Pair of Tools

Collect all distinct tool names. For each pair of names, walk through every experiment and count those containing both.

```python
tools = sorted({tool for classLog in experimentLogs
                for experiment in classLog
                for tool in experiment.split(",")})
best = None
bestCount = 0
for i in range(len(tools)):
    for j in range(i + 1, len(tools)):
        count = 0
        for classLog in experimentLogs:
            for experiment in classLog:
                used = experiment.split(",")
                if tools[i] in used and tools[j] in used:
                    count += 1
        # tools is sorted, so the first pair found with a count wins ties
        if count > bestCount:
            best = [tools[i], tools[j]]
            bestCount = count
return best
```

### What Is the Problem?

With `T` distinct tools and `E` experiments this costs about `T² · E` steps. Most of those pairs never appear together, so nearly all the work is wasted. It is better to start from the experiments and count only pairs that really occur.

---

## Approach 2: Count Pairs Inside Each Experiment

### Cleaning One Experiment

Split the string on commas. A sorted set removes repeats, so `"clamp,clamp,stand,burner"` becomes `burner, clamp, stand`. The rule that a repeated tool counts once is handled here.

### One Key Per Pair

Because the tools are sorted, pairing `tools[i]` with `tools[j]` for `i < j` always puts the smaller name first. So `("beaker", "flask")` and `("flask", "beaker")` land on the same key without any extra work. The key is a tuple of the two names. Tuples compare by the first item and then by the second, which is exactly the tie rule.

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

### Python Code

```python
from typing import List


class MostCommonToolPair:

    def __init__(self):
        pass

    def mostCommonToolPair(self, experimentLogs: List[List[str]]) -> List[str]:
        # (first, second) with first < second -> number of experiments using both
        pairCount = {}
        for classLog in experimentLogs:
            for experiment in classLog:
                # set drops repeated tools, sorted puts each pair in order
                tools = sorted(set(experiment.split(",")))
                for i in range(len(tools)):
                    for j in range(i + 1, len(tools)):
                        pair = (tools[i], tools[j])
                        pairCount[pair] = pairCount.get(pair, 0) + 1
        best = None
        bestCount = 0
        for pair, count in pairCount.items():
            # Tuples compare by the first tool and then by the second tool
            if count > bestCount or (count == bestCount and pair < best):
                best = pair
                bestCount = count
        return list(best)
```

### Complexity

Let `E` be the number of experiments and `m` the tools in one experiment (at most `50`).

- **Time:** `O(E · m²)` to count pairs, plus one scan of the map.
- **Space:** one map entry per distinct pair that appears.
