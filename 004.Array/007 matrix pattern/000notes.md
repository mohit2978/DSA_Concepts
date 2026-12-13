# Matrix Patterns

Three questions:
1. LC 54 Spiral Matrix
2. LC 498 Diagonal Traverse
3. LC 48 Rotate Image by 90 degrees

| Question | Main idea |
|---|---|
| Spiral | four borders that move inward |
| Diagonal | walk until a wall, move to the next diagonal, turn around |
| Rotate | transpose, then reverse each row |

---

# Q1. LC 54 — Spiral Matrix (Medium)

### Problem description

Given an `m x n` matrix, return all elements of the matrix in **clockwise spiral order**.

### Constraints

- `m == matrix.length`
- `n == matrix[i].length`
- `1 <= m, n <= 100`
- `-100 <= matrix[i][j] <= 100`

### Examples

- **Example 1:** `matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]` → `[1, 2, 3, 6, 9, 8, 7, 4, 5]`. The order is 1, 2, 3 → 6, 9 → 8, 7 → 4, 5.
- **Example 2:** `matrix = [[1, 2, 3, 4], [5, 6, 7, 8]]` → `[1, 2, 3, 4, 8, 7, 6, 5]`. The order is 1, 2, 3, 4 → 8, 7, 6, 5.
- **Example 3:** `matrix = [[1, 2], [3, 4], [5, 6], [7, 8]]` → `[1, 2, 4, 6, 8, 7, 5, 3]`.

![Spiral matrix: what it asks](svgs/sp_ask.svg)

### Java code

```java
class Solution {
    public List<Integer> spiralOrder(int[][] matrix) {
        int str = 0, stc = 0;                 // start row, start column
        int enr = matrix.length - 1;          // end row
        int enc = matrix[0].length - 1;       // end column
        List<Integer> res = new ArrayList<>();

        while (str <= enr && stc <= enc) {
            // top row, left to right
            for (int j = stc; j <= enc; j++) res.add(matrix[str][j]);
            str++;

            // right column, top to bottom
            for (int i = str; i <= enr; i++) res.add(matrix[i][enc]);
            enc--;

            // bottom row, right to left
            if (str <= enr) {
                for (int j = enc; j >= stc; j--) res.add(matrix[enr][j]);
                enr--;
            }

            // left column, bottom to top
            if (stc <= enc) {
                for (int i = enr; i >= str; i--) res.add(matrix[i][stc]);
                stc++;
            }
        }

        return res;
    }
}
```

### The logic

Four borders mark the part that is not visited yet: `str` and `enr` are the first and last row, `stc` and `enc` are the first and last column. In each round:
1. Top row, left to right, then `str++`.
2. Right column, top to bottom, then `enc--`.
3. Bottom row, right to left, then `enr--`.
4. Left column, bottom to top, then `stc++`.

Repeat until the borders cross.

![The logic: four borders that move inward](svgs/sp_logic.svg)

**Why the two `if` checks are needed.** Steps 1 and 2 move `str` and `enc`. After that, maybe no row or no column is left. Without the checks, the same row or column is visited twice:
- `[[1, 2, 3]]` without `if (str <= enr)` gives `1, 2, 3, 2, 1`.
- `[[1], [2], [3]]` without `if (stc <= enc)` gives `1, 2, 3, 2`.

![Why the two if checks are needed](svgs/sp_checks.svg)

### Dry run — Example 1

![Spiral dry run on a 3 x 3 matrix](svgs/sp_dry1.svg)

### Dry run — Example 3

![Spiral dry run on a 4 x 2 matrix](svgs/sp_dry2.svg)

### Time and space complexity

- **Time:** `O(m * n)`, every element is visited once.
- **Space:** `O(1)` extra, without the output list.

![Spiral matrix edge cases](svgs/spedge_cases.svg)

---

# Q2. LC 498 — Diagonal Traverse (Medium)

### Problem description

Given an `m x n` matrix `mat`, return an array of all the elements of the matrix in **diagonal order**. The direction changes after every diagonal: up, down, up, and so on.

### Constraints

- `m == mat.length`
- `n == mat[i].length`
- `1 <= m, n <= 10^4`
- `1 <= m * n <= 10^4`
- `-10^5 <= mat[i][j] <= 10^5`

### Examples

- **Example 1:** `mat = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]` → `[1, 2, 4, 7, 5, 3, 6, 8, 9]`
- **Example 2:** `mat = [[1, 2], [3, 4]]` → `[1, 2, 3, 4]`

![Diagonal traverse: what it asks](svgs/dg_ask.svg)

### Java code

```java
class Solution {
    public int[] findDiagonalOrder(int[][] arr) {
        int m = arr.length;
        int n = arr[0].length;
        int[] res = new int[m * n];
        int i = 0;
        int row = 0;
        int col = 0;
        boolean up = true;

        while (row < m && col < n) {
            if (up) {
                while (row > 0 && col < n - 1) {
                    res[i++] = arr[row][col];
                    row--;
                    col++;
                }
                res[i++] = arr[row][col];     // the last element of this diagonal
                if (col == n - 1) row++;
                else col++;
            } else {
                while (col > 0 && row < m - 1) {
                    res[i++] = arr[row][col];
                    row++;
                    col--;
                }
                res[i++] = arr[row][col];     // the last element of this diagonal
                if (row == m - 1) col++;
                else row++;
            }
            up = !up;
        }

        return res;
    }
}
```

### The logic

- **Going up:** `row--`, `col++`, until the top wall or the right wall.
- **Going down:** `row++`, `col--`, until the bottom wall or the left wall.
- At the wall, store the last element, move to the start of the next diagonal, and change the direction:

| Direction | Wall | Next start |
|---|---|---|
| up | right (`col == n - 1`) | `row++` |
| up | top | `col++` |
| down | bottom (`row == m - 1`) | `col++` |
| down | left | `row++` |

![The logic: walk, hit a wall, turn around](svgs/dg_logic.svg)

**The order of the wall tests matters.** A corner touches two walls. In the top right corner, `col++` would leave the matrix, so the **right** wall must be tested before the top wall. In the bottom left corner, the **bottom** wall must be tested before the left wall.

![The corners: which wall is tested first](svgs/dg_corner.svg)

### Dry run — Example 1

The yellow cell is the start of the next diagonal.

![Diagonal traverse dry run on a 3 x 3 matrix](svgs/dg_dry1.svg)

### Dry run — Example 2

![Diagonal traverse dry run on a 2 x 2 matrix](svgs/dg_dry2.svg)

### Time and space complexity

- **Time:** `O(m * n)`, every element is visited once.
- **Space:** `O(1)` extra, without the output array.

![Diagonal traverse edge cases](svgs/dgedge_cases.svg)

---

# Q3. LC 48 — Rotate Image: rotate a matrix by 90 degrees (Medium)

### Problem description

Given an `n x n` 2D matrix representing an image, rotate the image by **90 degrees (clockwise)** in-place. Do not use a second matrix.

### Constraints

- `n == matrix.length == matrix[i].length`
- `1 <= n <= 20`
- `-1000 <= matrix[i][j] <= 1000`

### Examples

- **Example 1:** `matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]` → `[[7, 4, 1], [8, 5, 2], [9, 6, 3]]`

![Rotate image: what it asks](svgs/rt_ask.svg)

### Java code

On LeetCode the method is named `rotate`.

```java
class Solution {
    public void rotateMatrix(int[][] matrix) {
        int n = matrix.length;

        // Transpose the matrix
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < i; j++) {
                int temp = matrix[i][j];
                matrix[i][j] = matrix[j][i];
                matrix[j][i] = temp;
            }
        }

        // Reverse each row of the matrix
        for (int i = 0; i < n; i++) {
            int l = 0, r = n - 1;
            while (l < r) {
                int temp = matrix[i][l];
                matrix[i][l] = matrix[i][r];
                matrix[i][r] = temp;
                l++;
                r--;
            }
        }
    }
}
```

### The logic

Row 0 must become the **last** column, row 1 the column before it, and so on.
1. **Transpose:** swap `(i, j)` with `(j, i)`. Rows become columns, but row 0 is now the **first** column.
2. **Reverse each row:** `1, 2, 3, 4` becomes `4, 3, 2, 1`. The first column becomes the last column.

With indexes: `(i, j)` → `(j, i)` → `(j, n - 1 - i)`.

![The logic: transpose, then reverse each row](svgs/rt_logic.svg)

**Why the loop stops at `j < i`.** It visits only the part below the diagonal, so each pair is swapped once. With `j < n`, each pair is swapped twice and the matrix does not change.

![Why the loop stops at j < i](svgs/rt_half.svg)

### Dry run — Example 1

![Rotate image dry run on a 3 x 3 matrix](svgs/rt_dry.svg)

### Time and space complexity

- **Time:** `O(n^2)`
- **Space:** `O(1)`, the matrix is changed in place.

![Rotate image edge cases](svgs/rtedge_cases.svg)
