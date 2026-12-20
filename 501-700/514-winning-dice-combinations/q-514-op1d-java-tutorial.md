# Winning Dice Combinations in Java

#### Problem Statement
[https://codezym.com/question/514-winning-dice-combinations](https://codezym.com/question/514-winning-dice-combinations)

Counting wins does not need comparing every pair of faces. Sort die B once, and a binary search tells, for any face of A, how many faces of B are smaller than it, so `countWins` takes `O(K log K)` instead of `O(K^2)`. For the follow-up, a die's wins against all the other dice are its wins against one big pile holding every face of every die, minus its wins against its own faces. Sort the pile once, and the same counting gives every die's total in `O(N log N)`, where `N` is the total number of faces.

---

## Approach 1: Compare Every Pair of Faces

```java
long wins = 0;
for (int a : dieA) {
    for (int b : dieB) {
        if (a > b) {
            wins++;
        }
    }
}
```

### What Is the Problem?

`K` can be `100,000`, so this is `10^10` comparisons.


Also note that the answer itself can be `10^10`, which does not fit in an `int`. The count must be a `long`.

---

## Approach 2: Sort Die B and Binary Search

### Counting Smaller Faces

Sort die B. A face `a` of die A beats exactly the faces of B that are smaller than `a`, and in a sorted list those faces form a prefix.


A binary search finds where that prefix ends, and its length is the number of wins for `a`. Adding this up over all faces of A gives `countWins`.


Equal faces are not wins, so the search counts values that are **strictly** smaller: it looks for the first position whose value is `>= a`.

### Dry Run

`dieA = [4, -1, 4]`, `dieB = [0, 4, -2]`. Sorted B is `[-2, 0, 4]`.

| Face of A | Faces of B smaller than it | Wins |
|:---|:---|:---|
| 4 | -2, 0 | 2 |
| -1 | -2 | 1 |
| 4 | -2, 0 | 2 |

The total is `5`.

---

## Follow-up: The Best of Many Dice

### Brute Force Again

Call `countWins` for every ordered pair of different dice and add up the results. With `m` dice that is `m * (m - 1)` calls.


With `16,384` dice of 2 faces each, that is about `2.7 * 10^8` calls, each one sorting a die. Too slow.

### One Pile for Everyone

Put every face of every die into one list, the pile, and sort it once.


Count a die's wins against the whole pile. That counts its wins against every other die, which we want, plus its wins against its own faces, which we don't. So:

`wins(die) = wins of its faces against the pile - wins of its faces against its own faces`


The second part only needs the die's own faces, sorted. Both parts use the same binary search counting as before.


Keep the die with the biggest total. Replacing the best only on a strictly bigger total keeps the smallest index when there is a tie. A total can reach `100,000 * 100,000 = 10^10`, so it is a `long` too.

### Dry Run

Example 2: `dice = ["1,6", "2,3", "4,5"]`. The sorted pile is `[1, 2, 3, 4, 5, 6]`.

| Die | Faces | Smaller faces in the pile | Smaller faces in its own die | Wins |
|:---|:---|:---|:---|:---|
| 0 | 1, 6 | 0 + 5 = 5 | 0 + 1 = 1 | 4 |
| 1 | 2, 3 | 1 + 2 = 3 | 0 + 1 = 1 | 2 |
| 2 | 4, 5 | 3 + 4 = 7 | 0 + 1 = 1 | 6 |

Die `2` has the most wins, so the answer is `2`.

### Java Code

```java
import java.util.*;

public class WinningDiceCombinations {

    public WinningDiceCombinations() {
    }

    public long countWins(List<Integer> dieA, List<Integer> dieB) {
        List<Integer> sortedB = new ArrayList<>(dieB);
        Collections.sort(sortedB);
        return winsAgainst(dieA, sortedB);
    }

    public int findBestDie(List<String> dice) {
        List<List<Integer>> allDice = new ArrayList<>();
        // Every face of every die in one sorted list
        List<Integer> pile = new ArrayList<>();
        for (String die : dice) {
            List<Integer> faces = new ArrayList<>();
            for (String value : die.split(",")) {
                faces.add(Integer.parseInt(value));
            }
            allDice.add(faces);
            pile.addAll(faces);
        }
        Collections.sort(pile);
        int bestDie = 0;
        long bestWins = -1;
        for (int i = 0; i < allDice.size(); i++) {
            List<Integer> faces = allDice.get(i);
            List<Integer> ownFaces = new ArrayList<>(faces);
            Collections.sort(ownFaces);
            // Wins against the whole pile, minus the wins against its own faces
            long wins = winsAgainst(faces, pile) - winsAgainst(faces, ownFaces);
            // Only a strictly bigger total replaces the best, so ties keep the smaller index
            if (wins > bestWins) {
                bestWins = wins;
                bestDie = i;
            }
        }
        return bestDie;
    }

    // Counts pairs (face, other) with face > other. sortedFaces must be sorted.
    long winsAgainst(List<Integer> faces, List<Integer> sortedFaces) {
        long wins = 0;
        for (int face : faces) {
            wins += countSmaller(sortedFaces, face);
        }
        return wins;
    }

    // Binary search: how many values in the sorted list are smaller than value
    int countSmaller(List<Integer> sorted, int value) {
        int low = 0;
        int high = sorted.size();
        while (low < high) {
            int mid = (low + high) / 2;
            if (sorted.get(mid) < value) {
                low = mid + 1;
            } else {
                high = mid;
            }
        }
        return low;
    }
}
```

### Complexity

Let `K` be the faces on one die, `m` the number of dice, and `N = m * K` the total number of faces.

- **`countWins`:** `O(K log K)` for sorting die B and `K` binary searches.
- **`findBestDie`:** `O(N log N)` for sorting the pile, plus sorting each die and two binary searches per face.
- **Space:** `O(K)` for `countWins` and `O(N)` for `findBestDie`.
