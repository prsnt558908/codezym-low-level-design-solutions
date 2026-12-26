# Maximum Number of Nested Frames in Python

#### Problem Statement
[https://codezym.com/question/516-max-nested-frames](https://codezym.com/question/516-max-nested-frames)

Sort the frames by width, and nesting becomes a question about heights only: what is the longest list of heights that keeps going up? Frames with equal widths must not be nested, and putting the taller one first takes care of that. Binary search then finds the longest chain in `O(n log n)`.


When rotation is allowed, turn every frame so that its shorter side is the width, and run the same method again.

---

## Approach 1: Compare Every Pair of Frames

Sort the frames by width. A frame can now only fit inside frames that come later in the list.


Let `best[i]` be the longest chain whose biggest frame is frame `i`. To fill it, look at every earlier frame `j` that fits inside frame `i`, and extend the longest of their chains by one.


Here `sizes` holds every frame as `(width, height)`.

```python
sizes.sort()
best = [1] * len(sizes)
for i, (width, height) in enumerate(sizes):
    for j in range(i):
        if sizes[j][0] < width and sizes[j][1] < height:
            best[i] = max(best[i], best[j] + 1)
return max(best)
```

### What Is the Problem?

Every frame scans all the frames before it, so this takes `O(n^2)` steps. For `2,000` frames that is about 2 million pairs, which is still fast. For `100,000` frames it would be 5 billion.


We can replace the inner loop with a binary search.

---

## Approach 2: Sort Once, Then Look Only at Heights

### Why the Taller Frame Goes First

Sort by width, smallest first. Then read the heights from left to right and pick some that keep going up. The widths of the picked frames never go down, so they are nested correctly, except when two of them have the same width.


Take the frames `3,7` and `3,9`. In the order `7, 9` the heights go up, but these two frames cannot be nested.


So when widths are equal, put the taller frame first. The heights are now `9, 7`, and a list that goes up can never contain both of them. The width check is no longer needed at all.

### Smallest Outer Height for Every Chain Length

Now we need the longest list of heights that goes strictly up.


For every chain length, remember the smallest height its outermost frame can have. A smaller outer frame is always better, because more frames can still go around it.


Call this list `smallestOuter`, where `smallestOuter[k]` belongs to chains of `k + 1` frames. It is always sorted, so for each new height `h` we can binary search the first entry that is `>= h`. In Python, `bisect_left` does exactly this.

- **Found one:** replace it by `h`. A chain of the same length now ends with an outer frame that is at least as small.
- **Every entry is smaller:** `h` goes around the longest chain, so the longest chain grows by one.

### Follow-up: Rotation

Suppose frame A fits inside frame B in some position. Then the shorter side of A is smaller than the shorter side of B, and the longer side of A is smaller than the longer side of B.


So we lose nothing if we turn every frame the same way: shorter side as width, longer side as height. After that, no more turning is needed, and the first method solves the rest.

### Dry Run

`frames = ["4,8", "2,5", "6,3"]`


**Without rotation**, the sorted order is `2x5, 4x8, 6x3`.

| Frame | Height | What happens | smallestOuter |
|:---|:---|:---|:---|
| 2x5 | 5 | longest chain grows | 5 |
| 4x8 | 8 | longest chain grows | 5, 8 |
| 6x3 | 3 | replaces 5 | 3, 8 |

The answer is `2`. Note that `3, 8` is not a real chain. Each entry is only the best outer height for its own length, but the number of entries is still correct.


**With rotation**, `6x3` becomes `3x6`, and the sorted order is `2x5, 3x6, 4x8`. The heights `5, 6, 8` all go up, so the answer is `3`.

### Python Code

```python
from bisect import bisect_left
from typing import List


class MaximumNumberOfNestedFrames:

    def __init__(self):
        pass

    def maxNestedFrames(self, frames: List[str]) -> int:
        return self.longestChain(self.parse(frames))

    def maxNestedFramesWithRotation(self, frames: List[str]) -> int:
        # Turn every frame so that its shorter side is the width
        sizes = [(min(size), max(size)) for size in self.parse(frames)]
        return self.longestChain(sizes)

    # Each frame becomes (width, height)
    def parse(self, frames: List[str]) -> list:
        return [tuple(map(int, frame.split(","))) for frame in frames]

    def longestChain(self, sizes: list) -> int:
        # Smaller width first. For equal widths the taller frame first, so they never form a chain
        sizes.sort(key=lambda size: (size[0], -size[1]))
        # smallestOuter[k]: smallest outermost height of any chain with k + 1 frames
        smallestOuter = []
        for width, height in sizes:
            # First entry that is >= height
            k = bisect_left(smallestOuter, height)
            if k == len(smallestOuter):
                # Every entry is smaller, so this frame goes around the longest chain
                smallestOuter.append(height)
            else:
                smallestOuter[k] = height
        return len(smallestOuter)
```

### Complexity

Let `n` be the number of frames.

- **Time:** `O(n log n)` for both methods. Sorting takes `O(n log n)`, and each frame does one binary search.
- **Space:** `O(n)` for the parsed frames and the heights.
