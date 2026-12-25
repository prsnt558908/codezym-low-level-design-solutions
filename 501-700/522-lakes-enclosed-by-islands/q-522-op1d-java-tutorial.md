# Lakes Enclosed by Islands in Java

#### Problem Statement
[https://codezym.com/question/522-lakes-enclosed-by-islands](https://codezym.com/question/522-lakes-enclosed-by-islands)

Both parts use the same tool, a flood fill: start at one cell and keep spreading to neighboring cells of the same type. For Part 1, fill the island and count its cells.


For the follow-up, first mark that island. Then fill every group of water cells once and look at its border. The group is a lake of this island if it never touches the edge of the grid and never touches land that belongs to another island.

---

## Part 1: Island Size

Start with a list that holds only the cell `(r, c)`. Go through the list, and for each cell add its land neighbors that are not in the list yet. When the list stops growing, it holds the whole island, and its size is the answer.


To avoid adding a cell twice, change its character in the grid as soon as it is added.


A recursive fill looks shorter, but an island can have `1,000,000` cells. That many nested calls would overflow the call stack.

---

## Follow-up: Counting Lakes

### A First Idea

For every water cell, fill the water around it and check whether it is a lake. But every cell of a lake would then find the same lake again. We would have to remove duplicates, and a large body of water would be filled once for each of its cells. That is up to `(N * M)^2` steps.

### Fill Every Water Group Only Once

Mark water cells while filling them, exactly like we marked the land cells. A marked cell never starts a new fill, so each group is found once, and each cell is visited once.

### When Is a Water Group a Lake of This Island?

Before looking at the water, mark the chosen island with `#`. Every land cell that is still `X` now belongs to another island.


A water group counts if both of these are true:

1. None of its cells is on the edge of the grid.
2. None of its cells has a neighbor `X`.


If it does not touch the edge, there is land all around it. If none of that land is `X`, all of it is `#`, which is our island.


Water with a second, smaller island inside it fails the second check, because it touches the land of two islands.

### Reading the Grid

Each cell is one character followed by a comma. So the cell in column `c` is at index `2 * c` of its row.

### Dry Run

The image from the examples, with the start at `(1, 3)`. After marking the island it looks like this:

```
#,#,#,#,#,#,.,X,.,X
#,.,.,#,.,#,.,X,.,X
#,#,#,#,#,#,.,X,X,X
```

There are 15 cells with `#`, so `islandSize` is `15`. Now look at the water groups:

| Water group | On the edge? | Next to `X`? | Lake? |
|:---|:---|:---|:---|
| (0,6), (1,6), (2,6) | yes | yes | no |
| (0,8), (1,8) | yes | yes | no |
| (1,1), (1,2) | no | no | yes |
| (1,4) | no | no | yes |

So `countLakes` is `2`.

### Java Code

```java
import java.util.*;

public class LakesEnclosedByIslands {
    int[][] moves = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

    public LakesEnclosedByIslands() {
    }

    public int islandSize(List<String> grid, int r, int c) {
        char[][] cells = parse(grid);
        if (cells[r][c] == '.') {
            return 0;
        }
        return fill(cells, r, c, '#').size();
    }

    public int countLakes(List<String> grid, int r, int c) {
        char[][] cells = parse(grid);
        if (cells[r][c] == '.') {
            return 0;
        }
        // Our island becomes '#', so every 'X' that is left belongs to another island
        fill(cells, r, c, '#');
        int lakes = 0;
        for (int row = 0; row < cells.length; row++) {
            for (int col = 0; col < cells[0].length; col++) {
                if (cells[row][col] == '.' && isLake(cells, fill(cells, row, col, '~'))) {
                    lakes++;
                }
            }
        }
        return lakes;
    }

    // Marks the whole group of equal cells around (r, c) and returns its cells
    List<int[]> fill(char[][] cells, int r, int c, char mark) {
        char type = cells[r][c];
        List<int[]> group = new ArrayList<>();
        group.add(new int[] {r, c});
        cells[r][c] = mark;
        // The list grows while we go through it, so it is also our queue
        for (int i = 0; i < group.size(); i++) {
            for (int[] move : moves) {
                int row = group.get(i)[0] + move[0];
                int col = group.get(i)[1] + move[1];
                if (row >= 0 && row < cells.length && col >= 0 && col < cells[0].length
                        && cells[row][col] == type) {
                    cells[row][col] = mark;
                    group.add(new int[] {row, col});
                }
            }
        }
        return group;
    }

    boolean isLake(char[][] cells, List<int[]> water) {
        for (int[] cell : water) {
            for (int[] move : moves) {
                int row = cell[0] + move[0];
                int col = cell[1] + move[1];
                // A neighbor outside the grid means that this cell is on the edge
                if (row < 0 || row == cells.length || col < 0 || col == cells[0].length) {
                    return false;
                }
                if (cells[row][col] == 'X') {
                    return false; // another island
                }
            }
        }
        return true;
    }

    char[][] parse(List<String> grid) {
        // Every cell is one character followed by a comma
        int cols = (grid.get(0).length() + 1) / 2;
        char[][] cells = new char[grid.size()][cols];
        for (int row = 0; row < cells.length; row++) {
            for (int col = 0; col < cols; col++) {
                cells[row][col] = grid.get(row).charAt(2 * col);
            }
        }
        return cells;
    }
}
```

### Complexity

- **Time:** `O(N * M)` for both methods. Every cell is filled at most once, and each one checks four neighbors.
- **Space:** `O(N * M)` for the copy of the grid and the lists of cells.
