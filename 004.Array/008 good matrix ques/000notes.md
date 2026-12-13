# Good Matrix Questions

# Q1. LC 1975 — Maximum Matrix Sum (Medium)

Link: https://leetcode.com/problems/maximum-matrix-sum/

### Problem description

You are given an `n x n` integer `matrix`. You can do the following operation **any** number of times:

- Choose any two **adjacent** elements of `matrix` and **multiply** each of them by `-1`.

Two elements are **adjacent** if they share a **border**.

**Maximize** the sum of the matrix's elements and return this maximum sum.

### Constraints

- `n == matrix.length == matrix[i].length`
- `2 <= n <= 250`
- `-10^5 <= matrix[i][j] <= 10^5`

### Examples

**Example 1:** `matrix = [[1,-1],[-1,1]]` → `4`
1. Multiply the 2 elements in the first row by -1: `[[-1,1],[-1,1]]`
2. Multiply the 2 elements in the first column by -1: `[[1,1],[1,1]]`

**Example 2:** `matrix = [[1,2,3],[-1,-2,-3],[1,2,3]]` → `16`
1. Multiply the last 2 elements in the second row by -1: `[[1,2,3],[-1,2,3],[1,2,3]]`
2. One minus sign is left, on a 1. The sum is `18 - 2 = 16`, and it cannot be larger.

![Maximum matrix sum: what it asks](svgs/mm_ask.svg)

---

## Solution — count the negatives

### Java code

```java
class Solution {
    public long maxMatrixSum(int[][] matrix) {
        int minEl = (int) 1e5 + 1;            // the smallest absolute value
        int negativeElements = 0;
        long sum = 0;                         // the sum of the absolute values
        for (int[] v : matrix) {
            for (int el : v) {
                sum += Math.abs(el);
                if (el < 0) negativeElements++;
                minEl = Math.min(minEl, Math.abs(el));
            }
        }
        if (negativeElements % 2 == 0) return sum;

        return sum - 2 * minEl;
    }
}
```

### The logic

**Key fact 1: even stays even, odd stays odd.** One operation changes the number of minus signs by -2, 0 or +2:

| The two chosen elements | After the operation | Minus signs |
|---|---|---|
| both negative | both positive | 2 fewer |
| one negative | the minus sign moves to the other one | the same |
| both positive | both negative | 2 more |

![Key fact 1: even stays even, odd stays odd](svgs/mm_parity.svg)

**Key fact 2: a minus sign can walk to any cell.** One operation moves it by one step, and the number of operations is not limited. So the word "adjacent" does not limit us, and two minus signs can always meet and disappear together.

![Key fact 2: a minus sign can walk anywhere](svgs/mm_move.svg)

**The answer:**
- **Even** number of negatives: all minus signs disappear in pairs. Return the sum of the absolute values.
- **Odd** number of negatives: exactly one minus sign is left. Put it on the element with the **smallest absolute value**, because there it costs the least. Return `sum - 2 * minEl`.

![The logic: even or odd number of negatives](svgs/mm_logic.svg)

**Why 2 times?** `sum` already counts this element as `+minEl`. Subtract it once to remove the plus, and once more to count it as `-minEl`.

![Why 2 times minEl](svgs/mm_twice.svg)

**A 0 in the matrix** needs no special code: `minEl` is 0, so `sum - 2 * 0 = sum`.

**Why `sum` is a `long`:** the largest sum is `250 * 250 * 10^5 = 6.25 * 10^9`, which does not fit in an `int`.

### Dry run — Example 1 (even)

![Dry run on Example 1](svgs/mm_dry1.svg)

### Dry run — Example 2 (odd)

![Dry run on Example 2](svgs/mm_dry2.svg)

### Time and space complexity

- **Time:** `O(n^2)`, every element is read once.
- **Space:** `O(1)`

![Maximum matrix sum edge cases](svgs/mmedge_cases.svg)

---

## First attempt — DFS over all paths (correct, but too slow)

### Java code

```java
class Solution {
    boolean[][] vis;
    long gsum = (long) -1e18;
    int visNo = 0;
    int[][] dir = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

    boolean isSafeToVisit(int i, int j) {
        if (i < 0 || i >= vis.length || j < 0 || j >= vis[0].length || vis[i][j]) return false;
        return true;
    }

    void dfs(int[][] mat, long sum, int i, int j) {
        if (!isSafeToVisit(i, j)) return;
        int n = mat.length;
        int m = mat[0].length;
        visNo++;
        if (visNo == n * m) {                 // the last cell of the path
            gsum = Math.max(gsum, sum + mat[i][j]);
            visNo--;
            return;
        }
        vis[i][j] = true;

        for (int k = 0; k < 4; k++) {
            int newi = i + dir[k][0];
            int newj = j + dir[k][1];
            if (!isSafeToVisit(newi, newj)) continue;

            // choice 1: flip this cell and the next one
            mat[i][j] *= -1;
            mat[newi][newj] *= -1;
            dfs(mat, sum + mat[i][j], newi, newj);
            mat[newi][newj] *= -1;            // undo
            mat[i][j] *= -1;

            // choice 2: do not flip
            dfs(mat, sum + mat[i][j], newi, newj);
        }
        visNo--;
        vis[i][j] = false;
    }

    public long maxMatrixSum(int[][] matrix) {
        int n = matrix.length;
        int m = matrix[0].length;
        vis = new boolean[n][m];
        long sum = 0;
        dfs(matrix, sum, 0, 0);
        return gsum;
    }
}
```

### The logic

- Start at `(0, 0)` and walk through the matrix so that every cell is visited exactly once.
- Before each step there are two choices: flip this cell and the next one, or do not flip.
- When all cells are visited (`visNo == n * m`), compare the sum with `gsum`.
- Undo the flip and the visit (backtracking), and try the other choices.

![First attempt: try every path and every flip](svgs/mm_dfs_logic.svg)

### Dry run — the best path of Example 1

![Dry run of the first attempt](svgs/mm_dfs_dry.svg)

### Why it is too slow

- A path has `K = n * n` cells. In each step there are at most 3 new directions and 2 choices (flip or not), so at most 6 branches.
- For `n = 250`, `K = 62500`. The flip choice alone gives `2^62499` results for **one** path, a number with more than 18000 digits.
- Already a 5 x 5 matrix needs more than 116 thousand million calls.

![Why the first attempt is too slow](svgs/mm_dfs_slow.svg)

### Time and space complexity

- **Time:** exponential, at most `O(6^K)` with `K = n * n`.
- **Space:** `O(K)` for the `vis` matrix and the recursion.
