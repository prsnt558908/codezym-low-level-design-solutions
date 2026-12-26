# Reach the Target Layout of Robots in a Narrow Corridor in Python

#### Problem Statement
[https://codezym.com/question/513-reach-target-robot-layout](https://codezym.com/question/513-reach-target-robot-layout)

Robots never pass each other, so once we ignore the empty cells, the robots must appear in exactly the same order in both layouts. That pairs every robot of `current` with one robot of `target`: the first with the first, the second with the second, and so on. An `'L'` can only end up at the same index or further left, and an `'R'` at the same index or further right. These checks are also enough, because whenever they hold, the robots can always be moved into place. Two pointers that jump from robot to robot check everything in one pass, in `O(n)` time and `O(1)` space.

---

## Approach 1: Search All Layouts

Treat each layout as a state and run a BFS. From a layout, every robot that can step into an empty cell gives a new layout. Return `True` if `target` is ever reached.

```python
seen = {current}
queue = deque([current])
while queue:
    layout = queue.popleft()
    if layout == target:
        return True
    for i, robot in enumerate(layout):
        nxt = i - 1 if robot == 'L' else i + 1
        if robot == '.' or nxt < 0 or nxt >= len(layout) or layout[nxt] != '.':
            continue
        cells = list(layout)
        cells[nxt], cells[i] = robot, '.'
        moved = "".join(cells)
        if moved not in seen:
            seen.add(moved)
            queue.append(moved)
return False
```

### What Is the Problem?

The number of layouts explodes. Twenty `'R'` robots at the start of a 40-cell corridor can already reach `C(40, 20)`, about `1.4 * 10^11`, different layouts, and the corridor can be `100,000` cells long.

---

## Approach 2: Match Robots With Two Pointers

### Three Rules

Line up the robots of both layouts in order, skipping the empty cells. Take robot number `k` in `current` at index `i`, and robot number `k` in `target` at index `j`.

1. Both layouts must have the same robots in the same order: the same count, and the same letter for every `k`.
2. An `'L'` can only move left, so it needs `j <= i`.
3. An `'R'` can only move right, so it needs `j >= i`.

### Why the Rules Are Enough

If the rules hold, here is one way to reach the target.

- **First move the `'L'` robots**, starting with the leftmost one, each straight to its target cell. `'L'` robots on its left have already moved even further left. And an `'R'` standing in its path comes before this `'L'` in the order, so its target is to the left of this `'L'`'s target, which is to the left of where that `'R'` stands now. That `'R'` would have to move left, which rule 3 forbids. So the path is clear.
- **Then move the `'R'` robots**, starting with the rightmost one. The same argument, mirrored, shows nothing blocks them.

### Two Pointers

Use `i` for `current` and `j` for `target`.

1. Move each pointer past the empty cells to its next robot.
2. If only one layout ran out of robots, the counts differ, return `False`. If both ran out, return `True`.
3. Check the two robots with the three rules, then step both pointers forward.

### Dry Run

Example 1: `current = "R.L..R."`, `target = ".RL...R"`.

| Robot | Index in current | Index in target | Check |
|:---|:---|:---|:---|
| R | 0 | 1 | `1 >= 0`, fine |
| L | 2 | 2 | `2 <= 2`, fine |
| R | 5 | 6 | `6 >= 5`, fine |

Both layouts run out of robots together, so the answer is `True`.


Example 4: `current = "..R.L"`, `target = ".R..L"`. The first robot is an `'R'` at index `2` in `current` but at index `1` in `target`. It would have to move left, so the answer is `False`.

### Python Code

```python
class ReachTargetLayout:

    def __init__(self):
        pass

    def canReachLayout(self, current: str, target: str) -> bool:
        n = len(current)
        i = 0  # position in current
        j = 0  # position in target
        while i < n or j < n:
            # Skip empty cells to reach the next robot in each layout
            while i < n and current[i] == '.':
                i += 1
            while j < n and target[j] == '.':
                j += 1
            if i == n or j == n:
                # Both layouts must run out of robots together
                return i == n and j == n
            robot = current[i]
            if robot != target[j]:
                return False  # the order of robots would change
            if robot == 'L' and j > i:
                return False  # an 'L' robot cannot move right
            if robot == 'R' and j < i:
                return False  # an 'R' robot cannot move left
            i += 1
            j += 1
        return True
```

### Complexity

- **Time:** `O(n)`. Each pointer only moves forward, at most `n` times.
- **Space:** `O(1)`.
