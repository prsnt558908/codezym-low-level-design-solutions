# Minimum Extra Plays for Radio Bingo in Python

#### Problem Statement
[https://codezym.com/question/515-radio-bingo-extra-plays](https://codezym.com/question/515-radio-bingo-extra-plays)

One extra play can fix only one song of the card. So the answer is the card size minus the most card songs we can keep from the playlist in the right order.


All songs on the card are different, so every play has only one possible place on the card. Replace each play by its position on the card, and "songs heard in card order" becomes "numbers that keep going up". The question is now to find the longest increasing subsequence of these positions, and binary search finds it in `O(n log n)`.

---

## Count What We Can Keep

Take the card `[18, 4, 12, 7]` and the playlist `[18, 12, 7, 4]`. We can keep `18, 12, 7`, since they already play in card order. Song `4` needs one extra play between `18` and `12`.


This always works. Every card song that we could not keep needs one extra play, and we can insert it exactly in the gap where it belongs. So:

`extra plays = card size - most card songs kept in order`

---

## Approach 1: Compare the Two Lists With a Table

Let `keep[i][j]` be the most songs we can keep using only the first `i` songs of the card and the first `j` plays.

```python
m, n = len(songCard), len(playlist)
keep = [[0] * (n + 1) for _ in range(m + 1)]
for i in range(1, m + 1):
    for j in range(1, n + 1):
        if songCard[i - 1] == playlist[j - 1]:
            keep[i][j] = keep[i - 1][j - 1] + 1
        else:
            keep[i][j] = max(keep[i - 1][j], keep[i][j - 1])
return m - keep[m][n]
```

### What Is the Problem?

This is the usual way to find a longest common subsequence, and it works for any two lists. But with `100,000` songs in both lists the table has `10^10` cells. That is too slow and needs far too much memory.


It also ignores a useful fact: no song appears twice on the card.

---

## Approach 2: Longest Increasing Subsequence

### Turn Plays Into Card Positions

Store the position of every card song in a dictionary. Then replace each play by its card position, and skip plays that are not on the card.


For the card `[13, 8, 25]` and the playlist `[13, 25, 8, 6, 25]` the positions are `0, 2, 1, 2`.


Songs are heard in card order when their positions go strictly up. Strictly, because hearing the same card song twice does not help.

### Keep the Smallest Ending for Every Length

Read the positions from left to right and build chains, where each position in a chain is bigger than the one before it.


For every chain length, remember only the smallest position that a chain of this length can end with. A smaller ending is always better, because more positions can still follow it.


Call this list `smallestEnd`, where `smallestEnd[k]` belongs to chains of length `k + 1`. It is always sorted: cut the last position off a chain, and you get a shorter chain with a smaller ending.


For each new position `p`, binary search the first ending that is `>= p`. In Python, `bisect_left` does exactly this.

- **Found one:** put `p` there. We now have a chain of the same length with an ending that is at least as good.
- **Every ending is smaller:** `p` can follow the longest chain, so the longest chain grows by one.

### Dry Run

Card `[13, 8, 25]`, playlist `[13, 25, 8, 6, 25]`.

| Play | Card position | What happens | smallestEnd |
|:---|:---|:---|:---|
| 13 | 0 | longest chain grows | 0 |
| 25 | 2 | longest chain grows | 0, 2 |
| 8 | 1 | replaces 2 | 0, 1 |
| 6 | not on the card | skipped | 0, 1 |
| 25 | 2 | longest chain grows | 0, 1, 2 |

The longest chain has length `3`, so the answer is `3 - 3 = 0`.


Replacing `2` by `1` is what made room for the second play of song `25`.

### Python Code

```python
from bisect import bisect_left


class MinimumExtraPlaysForRadioBingo:

    def __init__(self):
        pass

    def minExtraPlays(self, songCard: list[int], playlist: list[int]) -> int:
        # Song ID -> its position on the card
        cardPosition = {song: i for i, song in enumerate(songCard)}
        # smallestEnd[k]: smallest card position that can end a chain of k + 1 songs
        smallestEnd = []
        for song in playlist:
            if song not in cardPosition:
                continue  # not on the card, it just plays in between
            position = cardPosition[song]
            # First ending that is >= position
            k = bisect_left(smallestEnd, position)
            if k == len(smallestEnd):
                # Every ending is smaller, so this song extends the longest chain
                smallestEnd.append(position)
            else:
                smallestEnd[k] = position
        # Every card song outside the longest chain needs one extra play
        return len(songCard) - len(smallestEnd)
```

### Complexity

Let `m` be the card size and `n` the playlist size.

- **Time:** `O(m + n log m)`. The dictionary is built once, and every play does one binary search over at most `m` endings.
- **Space:** `O(m)` for the dictionary and the endings.
