# DP on grids: paths in a matrix

All questions here walk through a matrix. Different paths reach the same cell again and again, so the recursion repeats the same calls: that is why DP works for "paths in a matrix" questions.

| # | Question | Moves | dp of a cell |
|---|---|---|---|
| 1 | Unique Paths | right, down | above + left |
| 2 | Unique Paths II | right, down, no obstacles | above + left, blocked = 0 |
| 3 | Maze Path | right, down, diagonal | above + left + above-left |
| 4 | Maze Path with jumps | the same, any length | sum of the whole row, column and diagonal behind it |
| 5 | Minimum Path Sum | right, down | min(above, left) + cell |
| 6 | Gold Mine | right, right-up, right-down | max of 3 neighbours + cell |
| 7 | Maximum path sum in matrix | down, down-left, down-right | max of 3 neighbours + cell |
| 8 | Rotate Function | (not a DP question) | |
| 9 | Friends Pairing | (1D DP) and the mod formulas | |

---

## Q1. Unique Paths (LeetCode 62)

There is a robot on an `m x n` grid. The robot is initially located at the **top-left corner** (`grid[0][0]`). The robot tries to move to the **bottom-right corner** (`grid[m - 1][n - 1]`). The robot can only move either **down** or **right** at any point in time.

Given the two integers `m` and `n`, return the number of possible unique paths that the robot can take to reach the bottom-right corner.

The test cases are generated so that the answer will be less than or equal to `2 * 10^9`.

#### Constraints
- `1 <= m, n <= 100`

#### Examples
```text
Input:  m = 3, n = 7      Output: 28

Input:  m = 3, n = 2      Output: 3
Explanation:
1. right -> down -> down
2. down -> right -> down
3. down -> down -> right

Input:  m = 2, n = 4      Output: 4
Explanation:
1. down -> right -> right -> right
2. right -> down -> right -> right
3. right -> right -> down -> right
4. right -> right -> right -> down
```

![Unique paths question](svgs/up_question.svg)

### Approach 1: combinations

In a grid with 4 rows and 3 columns every path has 2 right moves and 3 down moves, so 5 moves in total. Paths differ only in the **order**: out of 5 places choose 3 for "down", $\binom{5}{3} = 10$.

For the 2 × 4 grid: `D R R R`, `R D R R`, `R R D R`, `R R R D`. Out of 4 places select 3 for R: $\binom{4}{3} = \binom{4}{1} = 4$.

In general there are `m - 1` downs and `n - 1` rights, `m + n - 2` moves:

$$\text{paths} = \binom{m+n-2}{m-1}$$

> Don't compute $\binom{m+n-2}{m-1} \times \binom{m+n-2}{n-1}$: it is wrong. Once the places of one direction are chosen, the places of the other one are fixed.

![Choose the places of D](svgs/up_comb.svg)

**Computing nCr without factorials**

$$\binom{n}{r} = \frac{n!}{(n-r)!\,r!} \qquad \binom{n}{0} = 1 \qquad \binom{n}{r} = \frac{n-r+1}{r} \times \binom{n}{r-1}$$

So start with `res = 1` ($\binom{n}{0}$) and loop `i` from 1 to `r`. Example $\binom{5}{2}$: `i = 1`: 1 × 5 / 1 = 5; `i = 2`: 5 × 4 / 2 = 10.

```java
class Solution {
    private long nCr(int n, int r) {
        if (r < 0 || r > n) return 0;
        if (r == 0 || r == n) return 1;
        r = Math.min(r, n - r);
        long res = 1; // nC0
        for (int i = 1; i <= r; i++) {
            res = res * (n - i + 1) / i; // property: nCi = nC(i-1) * (n - i + 1) / i
        }
        return res;
    }

    public int uniquePaths(int m, int n) {
        return (int) nCr(m + n - 2, m - 1);
    }
}
```

> Java version of a solution that existed only in C++.

#### Dry run (animated)

`m = 5`, `n = 6`: C(9, 4) = 126.

![Dry run of nCr](svgs/up_ncr.svg)

### Approach 2: recursion + memoization from (0, 0)

`paths(i, j)` = number of paths from `(i, j)` to the goal = paths after going down + paths after going right. No matrix is needed as input, because every cell can be used.

**Why DP?** The plain recursion calls the same cells again:

![Repeated calls](svgs/up_tree.svg)

```java
class Solution {
    private int paths(int[][] dp, int i, int j, int m, int n) {
        if (i < 0 || i >= m || j < 0 || j >= n) return 0;
        if (i == m - 1 && j == n - 1) return 1;
        if (dp[i][j] != -1) return dp[i][j];
        int ans = 0;
        ans += paths(dp, i + 1, j, m, n);
        ans += paths(dp, i, j + 1, m, n);
        return dp[i][j] = ans;
    }

    public int uniquePaths(int m, int n) {
        int[][] dp = new int[m][n];
        for (int[] d : dp) Arrays.fill(d, -1);
        return paths(dp, 0, 0, m, n);
    }
}
```

> Java version of a solution that existed only in C++.

#### Dry run (animated)

4 × 5 grid: 35 paths.

![Dry run, memoization from (0,0)](svgs/up_memo.svg)

### Approach 3: memoization from (m−1, n−1)

Same idea in the other direction: start at the goal and go up or left until `(0, 0)`. Multiplying every direction by −1 reverses it: `(1, 0)` → `(-1, 0)`, `(0, 1)` → `(0, -1)`. For this question (and the next one) the direction makes no difference to the answer.

```java
class Solution {
    public int solve(int[][] dir, int m, int n, int[][] dp) {
        if (m == 0 && n == 0) return 1;
        if (dp[m][n] != 0) return dp[m][n];
        int count = 0;
        for (int i = 0; i < dir.length; i++) {
            int r = m + dir[i][0];
            int c = n + dir[i][1];
            if (r >= 0 && c >= 0 && r <= m && c <= n) {
                count += solve(dir, r, c, dp);
            }
        }

        return dp[m][n] = count;
    }

    public int uniquePaths(int m, int n) {
        int[][] dir = {{-1, 0}, {0, -1}};
        int[][] dp = new int[m][n];
        return solve(dir, m - 1, n - 1, dp);
    }
}
```

#### Dry run (animated)

3 × 7 grid: 28 paths.

![Dry run, memoization from the goal](svgs/up_memo_back.svg)

**Observation.** Printing the dp array helps to see the pattern (and to find bugs):

```java
for (int[] arr : dp) {
    for (int el : arr) {
        System.out.print(el + " ");
    }
    System.out.println();
}
```

For 3 × 7 it prints

```text
0 1 1 1 1 1 1
1 2 3 4 5 6 7
1 3 6 10 15 21 28
```

Every value is the value above plus the value to the left. (`dp[0][0]` is 0 because the base case returns 1 without storing it. `return dp[m][n] = 1;` would also be fine.) So for tabulation loop from top to bottom and left to right.

### Approach 4: tabulation

```java
class Solution {
    public int uniquePaths(int M, int N) {
        int[][] dir = {{-1, 0}, {0, -1}};
        int[][] dp = new int[M][N];
        for (int m = 0; m < M; m++) {
            for (int n = 0; n < N; n++) {
                if (m == 0 && n == 0) {
                    dp[m][n] = 1;
                    continue;
                }

                int count = 0;
                for (int i = 0; i < dir.length; i++) {
                    int r = m + dir[i][0];
                    int c = n + dir[i][1];
                    if (r >= 0 && c >= 0 && r <= m && c <= n) {
                        count += dp[r][c];
                    }
                }
                dp[m][n] = count;
            }
        }
        return dp[M - 1][N - 1];
    }
}
```

#### Dry run (animated)

![Dry run, tabulation](svgs/up_tabu.svg)

### Complexity

| Approach | Time | Space |
|---|---|---|
| Combinations | O(min(m, n)) | O(1) |
| Memoization (both directions) | O(m·n) | O(m·n) dp + O(m + n) stack |
| Tabulation | O(m·n) | O(m·n) |

### Edge cases

![Edge cases](svgs/upedge_cases.svg)

---

## Q2. Unique Paths II (LeetCode 63)

You are given an `m x n` integer array `grid`. There is a robot initially located at the **top-left corner** (`grid[0][0]`). The robot tries to move to the **bottom-right corner** (`grid[m-1][n-1]`). The robot can only move either **down** or **right** at any point in time.

An obstacle and space are marked as `1` or `0` respectively in `grid`. A path that the robot takes cannot include **any** square that is an obstacle.

Return the number of possible unique paths that the robot can take to reach the bottom-right corner. The test cases are generated so that the answer will be less than or equal to `2 * 10^9`.

#### Constraints
- `m == obstacleGrid.length`
- `n == obstacleGrid[i].length`
- `1 <= m, n <= 100`
- `obstacleGrid[i][j]` is `0` or `1`.

#### Examples
```text
Input:  obstacleGrid = [[0,0,0],[0,1,0],[0,0,0]]      Output: 2
Explanation: there is one obstacle in the middle of the 3x3 grid.
1. right -> right -> down -> down
2. down -> down -> right -> right

Input:  obstacleGrid = [[0,1],[0,0]]                  Output: 1

Input:  obstacleGrid = [[0,0,0],[0,0,1],[0,1,0]]      Output: 0
Explanation: there is no way to reach the bottom-right cell.
```

![Unique paths II question](svgs/uo_question.svg)

### Explanation

Very similar to Unique Paths: we can move only onto cells containing 0, so one more condition is added. Two special cases must be handled:
- an obstacle on `(0, 0)`: no path;
- an obstacle on `(M-1, N-1)`: no path.

**Why dp is filled with −1.** Here 0 is a possible answer (the goal may be unreachable). Never use a possible answer as the default value of dp: with default 0, a cell whose answer is 0 looks as if it had not been computed, and its whole subtree is explored again. −1 can never be an answer, so a stored 0 means "we already know: no path from here". This makes a big difference in running time. (If −1 were a possible answer too, choose some other impossible value.)

![Why dp starts with -1](svgs/uo_default.svg)

### Approach 1: memoization

```java
class Solution {
    private int paths(int[][] mat, int[][] dp, int i, int j, int m, int n) {
        if (i < 0 || i >= m || j < 0 || j >= n || mat[i][j] == 1) return 0;
        if (i == m - 1 && j == n - 1 && mat[i][j] == 0) return 1;
        if (dp[i][j] != -1) return dp[i][j];
        int ans = 0;
        ans += paths(mat, dp, i + 1, j, m, n);
        ans += paths(mat, dp, i, j + 1, m, n);
        return dp[i][j] = ans;
    }

    public int uniquePathsWithObstacles(int[][] mat) {
        int m = mat.length;
        int n = mat[0].length;
        int[][] dp = new int[m][n];
        for (int[] d : dp) Arrays.fill(d, -1);
        return paths(mat, dp, 0, 0, m, n);
    }
}
```

> Java version of a solution that existed only in C++.

#### Dry run (animated)

`[[0,0,0,0,0],[0,1,0,0,0],[0,0,0,1,0],[1,0,0,0,0]]` → 6 paths.

![Dry run, memoization with obstacles](svgs/uo_memo.svg)

### Approach 2: tabulation

```java
class Solution {
    public int uniquePathsWithObstacles(int[][] obstacleGrid) {
        int M = obstacleGrid.length;
        int N = obstacleGrid[0].length;
        if (obstacleGrid[0][0] == 1 || obstacleGrid[M - 1][N - 1] == 1) return 0;
        int[][] dir = {{-1, 0}, {0, -1}};
        int[][] dp = new int[M][N];
        for (int m = 0; m < M; m++) {
            for (int n = 0; n < N; n++) {
                if (m == 0 && n == 0) {
                    dp[m][n] = 1;
                    continue;
                }

                int count = 0;
                for (int i = 0; i < dir.length; i++) {
                    int r = m + dir[i][0];
                    int c = n + dir[i][1];
                    if (r >= 0 && c >= 0 && r <= m && c <= n && obstacleGrid[r][c] != 1) {
                        count += dp[r][c];
                    }
                }
                dp[m][n] = count;
            }
        }
        return dp[M - 1][N - 1];
    }
}
```

#### Dry run (animated)

![Dry run, tabulation with obstacles](svgs/uo_tabu.svg)

> **Tip:** when a DP gives a wrong result, first print the dp array and look for the first wrong cell. Only if that does not show the bug, do a dry run.

**Complexity:** both O(m·n) time and O(m·n) space.

### Edge cases

![Edge cases](svgs/uoedge_cases.svg)

---

## Q3. Maze Path (three directions)

Given an `n x m` grid, count all paths from the source `(0, 0)` to the destination `(n-1, m-1)`. From a cell `(r, c)` you can move in **3 directions**:
- right: `(r, c + 1)`
- down: `(r + 1, c)`
- diagonal: `(r + 1, c + 1)`

#### Example
```text
Input:  n = 3, m = 3      Output: 13
```

![Maze path question](svgs/mz_question.svg)

### Explanation

Go in all three directions; when the destination is reached return 1; at the end return `x + y + z`, the sum of the three calls. The cell `(1, 1)` is called from `(0, 0)`, `(0, 1)` and `(1, 0)`: repeated calls, so DP applies.

![Recursion tree with dp](svgs/mz_tree.svg)

The code goes from `(n-1, m-1)` to `(0, 0)`, so the directions are reversed by multiplying with −1:

`(-1) · [(1,0), (1,1), (0,1)] = [(-1,0), (-1,-1), (0,-1)]`

![Reversing the directions](svgs/mz_dirs.svg)

### Memoization

```java
public static int mazePath_memo(int er, int ec, int[][] dp, int[][] dir) {
    if (er == 0 && ec == 0) {
        return dp[er][ec] = 1;
    }

    if (dp[er][ec] != 0)
        return dp[er][ec];

    int count = 0;
    for (int d = 0; d < dir.length; d++) {
        int r = er + dir[d][0];
        int c = ec + dir[d][1];
        if (r >= 0 && c >= 0 && r < dp.length && c < dp.length) {
            count += mazePath_memo(r, c, dp, dir);
        }
    }

    return dp[er][ec] = count;
}
```

Calling it:

```java
int n = 3, m = 3;
int er = n - 1, ec = m - 1;
int[][] dp = new int[n][m];
int[][] dir = { { -1, 0 }, { 0, -1 }, { -1, -1 } };
System.out.println(mazePath_memo(er, ec, dp, dir));   // 13
```

![Dry run, maze path memoization](svgs/mz_memo.svg)

**Observation.** The dp array is

```text
1 1 1
1 3 5
1 5 13
```

The base case is `(0, 0)` and every cell is the sum of the cell above, the cell to the left and the diagonal cell. All three are ready if we fill from left to right and top to bottom.

### Tabulation

```java
public static int mazePath_tabu(int ER, int EC, int[][] dp, int[][] dir) {
    for (int er = 0; er <= ER; er++) {
        for (int ec = 0; ec <= EC; ec++) {
            if (er == 0 && ec == 0) {
                dp[er][ec] = 1;
                continue;
            }

            int count = 0;
            for (int d = 0; d < dir.length; d++) {
                int r = er + dir[d][0];
                int c = ec + dir[d][1];
                if (r >= 0 && c >= 0 && r < dp.length && c < dp.length) {
                    count += dp[r][c];
                }
            }
            dp[er][ec] = count;
        }
    }

    return dp[ER][EC];
}
```

#### Dry run (animated)

4 × 4 grid: 63 paths.

![Dry run, maze path tabulation](svgs/mz_tabu.svg)

> **Bug for non-square grids (Q3 and Q4).** The check `c < dp.length` compares the column with the number of **rows**. It should be `c < dp[0].length`. For n = m there is no difference, but for n = 3, m = 7 the code returns 0 instead of 85 (with jumps: 0 instead of 990). With `c < dp[0].length` all four functions are correct.

**Complexity:** O(n·m) time and space.

### Edge cases

![Edge cases](svgs/mzedge_cases.svg)

---

## Q4. Maze Path with jumps

The same three directions, but now a move may be a **jump of any length**: from `(r, c)` you can go 1, 2, 3, … cells to the right, down, or diagonally. Count all paths from `(0, 0)` to `(n-1, m-1)`.

#### Example
```text
Input:  n = 3, m = 3      Output: 22
Input:  n = 4, m = 4      Output: 188
```

![Maze path with jumps question](svgs/mj_question.svg)

### Explanation

In plain recursion this can be done with a `radius` loop (radius = length of the jump). A simpler way: replace the `if` by a `while` loop and keep updating `r` and `c`.

At `(3, 4)` with direction `(-1, -1)`:
- `(3, 4) + (-1, -1) = (2, 3)`: call it, then add the direction again;
- `(2, 3) + (-1, -1) = (1, 2)`: call it, then add the direction again;
- `(1, 2) + (-1, -1) = (0, 1)`: call it; the next cell is outside, so stop.

This does exactly the work of the radius loop.

![if becomes while](svgs/mj_logic.svg)

### Memoization

```java
public static int mazePathJump_memo(int er, int ec, int[][] dp, int[][] dir) {
    if (er == 0 && ec == 0) {
        return dp[er][ec] = 1;
    }

    if (dp[er][ec] != 0)
        return dp[er][ec];

    int count = 0;
    for (int d = 0; d < dir.length; d++) {
        int r = er + dir[d][0];
        int c = ec + dir[d][1];
        while (r >= 0 && c >= 0 && r < dp.length && c < dp.length) {
            count += mazePathJump_memo(r, c, dp, dir);
            r += dir[d][0];
            c += dir[d][1];
        }
    }

    return dp[er][ec] = count;
}
```

#### Dry run (animated)

![Dry run, jumps memoization](svgs/mj_memo.svg)

### Tabulation

```java
public static int mazePathJump_tabu(int ER, int EC, int[][] dp, int[][] dir) {
    for (int er = 0; er <= ER; er++) {
        for (int ec = 0; ec <= EC; ec++) {
            if (er == 0 && ec == 0) {
                dp[er][ec] = 1;
                continue;
            }

            int count = 0;
            for (int d = 0; d < dir.length; d++) {
                int r = er + dir[d][0];
                int c = ec + dir[d][1];
                while (r >= 0 && c >= 0 && r < dp.length && c < dp.length) {
                    count += mazePathJump_memo(r, c, dp, dir);
                    r += dir[d][0];
                    c += dir[d][1];
                }
            }
            dp[er][ec] = count;
        }
    }

    return dp[ER][EC];
}
```

Every cell needed here is already filled, so `mazePathJump_memo(r, c, dp, dir)` only returns `dp[r][c]`. Writing `count += dp[r][c];` directly is the same.

#### Dry run (animated)

![Dry run, jumps tabulation](svgs/mj_tabu.svg)

**Complexity:** O(n·m·(n + m)) time, because each cell looks at its whole row, column and diagonal; O(n·m) space.

### Edge cases

![Edge cases](svgs/mjedge_cases.svg)

---

## Q5. Minimum Path Sum (LeetCode 64)

Given an `m x n` `grid` filled with non-negative numbers, find a path from top left to bottom right, which **minimizes the sum** of all numbers along its path.

**Note:** you can only move either down or right at any point in time.

#### Constraints
- `m == grid.length`
- `n == grid[i].length`
- `1 <= m, n <= 200`
- `0 <= grid[i][j] <= 100`

#### Examples
```text
Input:  grid = [[1,3,1],[1,5,1],[4,2,1]]      Output: 7
Explanation: the path 1 -> 3 -> 1 -> 1 -> 1 minimizes the sum.

Input:  grid = [[1,2,3],[4,5,6]]              Output: 12
```

![Minimum path sum question](svgs/mp_question.svg)

### Explanation

For `[[1,3,1],[1,5,1],[4,2,1]]` the dp array is

```text
1 4 5
2 7 6
6 8 7
```

Example: `dp[0][1] = 1 + 3 = 4`, and `dp[1][1] = min(4, 2) + 5 = 7`. So

`dp[n][m] = min(dp[n-1][m], dp[n][m-1]) + grid[n][m]`

![Why min(above, left) + cell](svgs/mp_logic.svg)

The recursion from `(3, 3)` in a 4 × 4 grid repeats many cells, for example `(2, 2)` and `(0, 2)`, so DP applies:

![Repeated cells](svgs/mp_tree.svg)

### Memoization

```java
class Solution {
    public int solve(int[][] grid, int[][] dp, int[][] dir, int n, int m) {
        if (n == 0 && m == 0) {
            return dp[n][m] = grid[n][m];
        }
        if (dp[n][m] != 0) return dp[n][m];
        int res = (int) 1e8;
        for (int i = 0; i < dir.length; i++) {
            int r = n + dir[i][0];
            int c = m + dir[i][1];
            if (r >= 0 && r < grid.length && c >= 0 && c < grid[0].length) {
                int temp = solve(grid, dp, dir, r, c);
                if (temp < res) {
                    res = temp;
                }
            }
        }
        return dp[n][m] = res + grid[n][m];
    }

    public int minPathSum(int[][] grid) {
        int N = grid.length;
        int M = grid[0].length;
        int dir[][] = {{-1, 0}, {0, -1}};
        int dp[][] = new int[N][M];
        return solve(grid, dp, dir, N - 1, M - 1);
    }
}
```

> Here dp uses the default 0, but 0 can be an answer (a path of zeros). The result is still correct, but such cells are computed again and again: for a 12 × 12 grid of zeros this makes 2,704,155 calls instead of a few hundred. Filling dp with −1 and checking `!= -1` avoids it (see the note in Q2).

#### Dry run (animated)

`[[3,1,4,2,8],[2,7,1,3,1],[5,2,9,1,6],[1,3,2,4,2]]` → 19.

![Dry run, minimum path sum memoization](svgs/mp_memo.svg)

### Tabulation

```java
class Solution {
    public int minPathSum(int[][] grid) {
        int N = grid.length;
        int M = grid[0].length;
        int dir[][] = {{-1, 0}, {0, -1}};
        int dp[][] = new int[N][M];
        for (int n = 0; n < N; n++) {
            for (int m = 0; m < M; m++) {
                if (n == 0 && m == 0) {
                    dp[n][m] = grid[n][m];
                    continue;
                }

                int res = (int) 1e8;
                for (int i = 0; i < dir.length; i++) {
                    int r = n + dir[i][0];
                    int c = m + dir[i][1];
                    if (r >= 0 && r < grid.length && c >= 0 && c < grid[0].length) {
                        int temp = dp[r][c];
                        if (temp < res) {
                            res = temp;
                        }
                    }
                }
                dp[n][m] = res + grid[n][m];
            }
        }
        return dp[N - 1][M - 1];
    }
}
```

#### Dry run (animated)

![Dry run, minimum path sum tabulation](svgs/mp_tabu.svg)

The same tabulation, written shorter with `Math.min`:

```java
class Solution {
    public int minPathSum(int[][] grid) {
        int n = grid.length, m = grid[0].length, ER = n - 1, EC = m - 1;
        int[][] dp = new int[n][m];
        int[][] dir = { { -1, 0 }, { 0, -1 } };
        for (int er = 0; er <= ER; er++) {
            for (int ec = 0; ec <= EC; ec++) {
                if (er == 0 && ec == 0) {
                    dp[er][ec] = grid[er][ec];
                    continue;
                }

                int min = (int) 1e9;
                for (int d = 0; d < dir.length; d++) {
                    int r = er + dir[d][0];
                    int c = ec + dir[d][1];
                    if (r >= 0 && c >= 0 && r < n && c < m) {
                        min = Math.min(min, dp[r][c]);
                    }
                }
                dp[er][ec] = min + grid[er][ec];
            }
        }

        return dp[ER][EC];
    }
}
```

**Complexity:** O(m·n) time and space for the tabulation (and for the memoization with default −1).

### Edge cases

![Edge cases](svgs/mpedge_cases.svg)

---

## Q6. Gold Mine Problem (GeeksforGeeks)

Given a gold mine called `M` of `n x m` dimensions. Each field in this mine contains a positive integer which is the amount of gold in tons. Initially the miner can start from **any row in the first column**. From a given cell, the miner can move
1. to the cell diagonally up towards the right,
2. to the right,
3. to the cell diagonally down towards the right.

Find out the maximum amount of gold which he can collect.

#### Constraints
- `1 ≤ n, m ≤ 50`
- `1 ≤ M[i][j] ≤ 100`
- Expected time complexity O(n·m), expected auxiliary space O(n·m)

#### Examples
```text
Input:  n = 3, m = 3, M = {{1,3,3},{2,1,4},{0,6,4}}                     Output: 12
Explanation: the path is (1,0) -> (2,1) -> (2,2).

Input:  n = 4, m = 4, M = {{1,3,1,5},{2,2,4,1},{5,0,2,3},{0,6,1,2}}     Output: 16
Explanation: the path is (2,0) -> (3,1) -> (2,2) -> (2,3)
             or (2,0) -> (1,1) -> (1,2) -> (0,3).
```

![Gold mine question](svgs/gm_question.svg)

### First attempt (wrong, did not pass)

The directions are `(-1, 1)`, `(0, 1)`, `(1, 1)`. Moving from the last column to the first one reverses them: `(1, -1)`, `(0, -1)`, `(-1, -1)`.

```java
class Solution {
    static int solve(int[][] dir, int m, int n, int[][] dp, int[][] M) {
        if (m == 0) return dp[m][n] = M[m][n];
        if (dp[m][n] != 0) return dp[m][n];
        int max_val = 0;
        for (int i = 0; i < dir.length; i++) {
            int r = m + dir[i][0];
            int c = n + dir[i][1];
            if (r >= 0 && c >= 0 && r <= m && c <= n) {
                int temp = solve(dir, r, c, dp, M);
                if (temp > max_val) max_val = temp;
            }
        }

        return dp[m][n] = max_val + M[m][n];
    }

    static int maxGold(int m, int n, int M[][]) {
        int[][] dir = {{1, -1}, {0, -1}, {-1, -1}};
        int[][] dp = new int[m][n];
        solve(dir, m - 1, n - 1, dp, M);
        int res = dp[0][n - 1];
        for (int i = 1; i < dp.length; i++) {
            if (dp[i][n - 1] > res) res = dp[i][n - 1];
        }
        return res;
    }
}
```

**What is wrong:**
1. The base case must be the first **column**: `n == 0`, not `m == 0`.
2. `r <= m && c <= n` forbids the move to the row below. The correct check is `r < dp.length && c < dp[0].length`.
3. Only the last row is started; the path may end in **any** row, so every row of the last column must be called.

(Also, dp must start with −1, because a cell may contain 0.)

![What was wrong](svgs/gm_wrong.svg)

### Solution 1: from the first column to the right

`dp[r][c]` = most gold from `(r, c)` to the last column. In the last column we cannot move any further, so the value is the cell itself. The answer is the maximum of the first column.

```java
class Solution {
    public static int goldmine_memo(int sr, int sc, int er, int ec, int[][] arr, int[][] dp, int[][] dir) {
        if (sc == ec) {
            return dp[sr][sc] = arr[sr][sc];
        }

        if (dp[sr][sc] != -1)
            return dp[sr][sc];

        int maxCoin = 0;
        for (int d = 0; d < dir.length; d++) {
            int r = sr + dir[d][0], c = sc + dir[d][1];
            if (r >= 0 && c >= 0 && r < dp.length && c < dp[0].length) {
                maxCoin = Math.max(maxCoin, goldmine_memo(r, c, er, ec, arr, dp, dir) + arr[sr][sc]);
            }
        }

        return dp[sr][sc] = maxCoin;
    }

    public static int maxGold(int n, int m, int[][] arr) {
        int[][] dir = { { 0, 1 }, { 1, 1 }, { -1, 1 } };
        int[][] dp = new int[n][m];
        for (int[] d : dp)
            Arrays.fill(d, -1);
        int maxCoin = 0;
        for (int r = 0; r < arr.length; r++) {
            maxCoin = Math.max(maxCoin, goldmine_memo(r, 0, n - 1, m - 1, arr, dp, dir));
        }

        return maxCoin;
    }
}
```

#### Dry run (animated)

`{{10,33,13,15},{22,21,4,1},{5,0,2,3},{0,6,14,2}}` → 83.

![Dry run, from the first column](svgs/gm_memo.svg)

### Solution 2: the corrected first attempt, from the last column to the left

`dp[r][c]` = most gold from the first column to `(r, c)`. The answer is the maximum of the last column.

```java
class Solution {
    static int solve(int[][] dir, int m, int n, int[][] dp, int[][] M) {

        if (n == 0) return dp[m][n] = M[m][n];
        if (dp[m][n] != -1) return dp[m][n];

        int max_val = 0;
        for (int i = 0; i < dir.length; i++) {
            int r = m + dir[i][0];
            int c = n + dir[i][1];
            if (r >= 0 && c >= 0 && r < dp.length && c < dp[0].length) {
                int res = solve(dir, r, c, dp, M);
                max_val = Math.max(max_val, res);
            }
        }
        int val = max_val + M[m][n];

        return dp[m][n] = max_val + M[m][n];
    }

    static int maxGold(int m, int n, int M[][]) {
        int[][] dir = {{1, -1}, {0, -1}, {-1, -1}};
        int[][] dp = new int[m][n];
        for (int[] d : dp)
            Arrays.fill(d, -1);

        for (int i = 0; i < dp.length; i++) {
            solve(dir, i, n - 1, dp, M);
        }
        int res = dp[0][n - 1];
        for (int i = 1; i < dp.length; i++) {
            res = Math.max(res, dp[i][n - 1]);
        }

        return res;
    }
}
```

#### Dry run (animated)

![Dry run, from the last column](svgs/gm_back.svg)

**Complexity:** both solutions O(n·m) time and space.

### Edge cases

![Edge cases](svgs/gmedge_cases.svg)

---

## Q7. Maximum path sum in matrix (GeeksforGeeks)

Given an `N x N` matrix of positive integers. There are only three possible moves from a cell `Matrix[r][c]`:
1. `Matrix[r+1][c]`
2. `Matrix[r+1][c-1]`
3. `Matrix[r+1][c+1]`

Starting from any column in row 0, return the largest sum of any of the paths up to row `N-1`.

#### Constraints
- `1 ≤ N ≤ 500`
- `1 ≤ Matrix[i][j] ≤ 1000`
- Expected time complexity O(N·N), expected auxiliary space O(N·N)

#### Examples
```text
Input:  N = 2, Matrix = {{348, 391}, {618, 193}}      Output: 1009
Explanation: the best path is 391 -> 618. It gives the sum 1009.

Input:  N = 2, Matrix = {{2, 2}, {2, 2}}              Output: 4
Explanation: no matter which path is chosen, the output is 4.
```

![Maximum path sum question](svgs/ms_question.svg)

### Explanation

The same as Gold Mine (solution 1), only the moves go to the next **row**: start from every column of row 0, the base case is the last row, and the answer is the maximum over all starting columns. This "start from every cell of the first line" structure is the easiest one for such questions.

```java
class Solution {
    static int maxpath_memo(int sr, int sc, int er, int ec, int[][] arr, int[][] dp, int[][] dir) {
        if (sr == er) {
            return dp[sr][sc] = arr[sr][sc];
        }

        if (dp[sr][sc] != -1)
            return dp[sr][sc];

        int maxpath = 0;
        for (int d = 0; d < dir.length; d++) {
            int r = sr + dir[d][0], c = sc + dir[d][1];
            if (r >= 0 && c >= 0 && r < dp.length && c < dp[0].length) {
                maxpath = Math.max(maxpath, maxpath_memo(r, c, er, ec, arr, dp, dir) + arr[sr][sc]);
            }
        }

        return dp[sr][sc] = maxpath;
    }

    static int maximumPath(int size, int grid[][]) {
        int N = grid.length;
        int M = grid[0].length;
        int dir[][] = {{1, 0}, {1, 1}, {1, -1}};
        int dp[][] = new int[N][M];
        for (int[] d : dp)
            Arrays.fill(d, -1);
        int maxpath = 0;
        for (int c = 0; c < grid[0].length; c++) {
            maxpath = Math.max(maxpath, maxpath_memo(0, c, N - 1, M - 1, grid, dp, dir));
        }

        return maxpath;
    }
}
```

#### Dry run (animated)

`{{4,9,2,7},{8,1,6,3},{5,7,2,9},{3,6,8,1}}` → 32.

![Dry run, maximum path sum](svgs/ms_memo.svg)

**Complexity:** O(N²) time and space.

### Edge cases

![Edge cases](svgs/msedge_cases.svg)

---

## Q8. Rotate Function (LeetCode 396)

You are given an integer array `nums` of length `n`.

Assume `arr_k` to be an array obtained by rotating `nums` by `k` positions clock-wise. We define the **rotation function** `F` on `nums` as follows:

`F(k) = 0 * arr_k[0] + 1 * arr_k[1] + ... + (n - 1) * arr_k[n - 1]`

Return the maximum value of `F(0), F(1), ..., F(n-1)`. The test cases are generated so that the answer fits in a **32-bit** integer.

#### Constraints
- `n == nums.length`
- `1 <= n <= 10^5`
- `-100 <= nums[i] <= 100`

#### Examples
```text
Input:  nums = [4,3,2,6]      Output: 26
Explanation:
F(0) = (0 * 4) + (1 * 3) + (2 * 2) + (3 * 6) = 0 + 3 + 4 + 18 = 25
F(1) = (0 * 6) + (1 * 4) + (2 * 3) + (3 * 2) = 0 + 4 + 6 + 6 = 16
F(2) = (0 * 2) + (1 * 6) + (2 * 4) + (3 * 3) = 0 + 6 + 8 + 9 = 23
F(3) = (0 * 3) + (1 * 2) + (2 * 6) + (3 * 4) = 0 + 2 + 12 + 12 = 26
The maximum value of F(0), F(1), F(2), F(3) is F(3) = 26.

Input:  nums = [100]          Output: 0
```

![Rotate function question](svgs/rf_question.svg)

This is **not** a DP problem: we have to look at all rotations and take the maximum.

### Approach 1: brute force (time limit exceeded)

Rotate the array n times and evaluate the sum each time: O(n²).

```java
class Solution {
    public int evaluate_function(int[] arr) {
        if (arr.length == 0 || arr.length == 1) return 0;
        int res = 0;
        for (int i = 0; i < arr.length; i++) {
            res += (i * arr[i]);
        }
        return res;
    }

    public void rotate(int[] arr) {
        int temp = arr[arr.length - 1];
        for (int j = arr.length - 1; j > 0; j--) {
            arr[j] = arr[j - 1];
        }
        arr[0] = temp;
        return;
    }

    public int maxRotateFunction(int[] nums) {
        int max_value = Integer.MIN_VALUE;
        for (int i = 0; i < nums.length; i++) {
            int temp = evaluate_function(nums);
            if (temp > max_value) {
                max_value = temp;
            }
            rotate(nums);
        }
        return max_value;
    }
}
```

The SVG above is the dry run of this approach on `[4,3,2,6]`.

### Approach 2: update the sum in O(1)

Write all rotations of `a, b, c, d, e`:

```text
a,b,c,d,e  ->  0·a + 1·b + 2·c + 3·d + 4·e     (1)
e,a,b,c,d  ->  0·e + 1·a + 2·b + 3·c + 4·d     (2)
d,e,a,b,c  ->  0·d + 1·e + 2·a + 3·b + 4·c     (3)
c,d,e,a,b  ->  0·c + 1·d + 2·e + 3·a + 4·b     (4)
b,c,d,e,a  ->  0·b + 1·c + 2·d + 3·e + 4·a     (5)
```

- (1) − (a + b + c + d + e) = **−a** + 0·b + 1·c + 2·d + 3·e. This is the same as (5), except that we need 4a instead of −a. So just add **5a**.
- (5) − (a + b + c + d + e) = **−b** + 0·c + 1·d + 2·e + 3·a. The same as (4) after adding **5b**.

5 is the size of the array. So each time subtract the sum of the array and add `size * arr[i]`, for `0 <= i < size`.

![From one rotation to the next](svgs/rf_logic.svg)

```java
class Solution {
    public int maxRotateFunction(int[] nums) {

        int k = nums.length;
        int sum = 0;
        int sop = 0;                       // sum of products
        for (int i = 0; i < nums.length; i++) {
            sum += nums[i];
            sop += (i * nums[i]);
        }
        int max_value = sop;
        for (int i = 0; i < nums.length; i++) {
            sop -= sum;
            sop += (k * nums[i]);
            if (sop > max_value) max_value = sop;
        }
        return max_value;
    }
}
```

The second loop starts with `i = 0`, because `a` (the first element) is the first one that has to be moved.

**Clockwise or anticlockwise?** The formula above rotates anticlockwise, the question says clockwise. The set of all rotations is the same, only in another order, so the maximum is the same:

![Clockwise and anticlockwise](svgs/rf_dirs.svg)

Clockwise by `k` is anticlockwise by `n - k`. With negative numbers for anticlockwise, add `n`: for n = 3, `-2 + 3 = 1`, so 2 steps anticlockwise are 1 step clockwise; `-1 + 3 = 2`, so `[2,3,1]` (1 step anticlockwise) is 2 steps clockwise.

#### Dry run (animated)

`[4,3,2,6,5,1,7,3]` → 120.

![Dry run, rotate function](svgs/rf_dry.svg)

| Approach | Time | Space |
|---|---|---|
| Brute force | O(n²) | O(1) |
| Update the sum | O(n) | O(1) |

### Edge cases

![Edge cases](svgs/rfedge_cases.svg)

---

## Q9. Friends Pairing (GeeksforGeeks) and the mod formulas

Given `N` friends, each one can remain single or can be paired up with some other friend. Each friend can be paired only once. Find out the total number of ways in which friends can remain single or can be paired up. The answer can be very large, so return it modulo `10^9 + 7`.

#### Constraints
- `1 ≤ N ≤ 10^4`

#### Examples
```text
Input:  N = 3      Output: 4
Explanation: {1}, {2}, {3}   {1}, {2,3}   {1,2}, {3}   {1,3}, {2}

Input:  N = 2      Output: 2
Explanation: {1}, {2}   {1,2}
```

![Friends pairing question](svgs/fp_question.svg)

### Explanation

Look at friend `n`:
- he or she stays single: `f(n-1)` ways for the others;
- he or she is paired with one of the other `n-1` friends: `(n-1) · f(n-2)` ways.

`f(n) = f(n-1) + (n-1) · f(n-2)`, with `f(0) = f(1) = 1`.

![Single or paired](svgs/fp_logic.svg)

**Mod formulas**

```text
(a + b) % c = (a % c + b % c) % c
(a - b) % c = (a % c - b % c + c) % c
(a * b) % c = (a % c * b % c) % c
```

Mod keeps the numbers in range and prevents overflow; `1e9 + 7` is a large prime number. A shorter version may also pass, but it is safer to apply mod exactly as in the formulas.

```java
class Solution {
    public long friendsPairing_tabu(int N, long[] dp) {
        long mod = (long) 1e9 + 7;
        for (int n = 0; n <= N; n++) {
            if (n <= 1) {
                dp[n] = 1;
                continue;
            }
            dp[n] = (dp[n - 1] % mod + (dp[n - 2] % mod * (n - 1)) % mod) % mod;
        }

        return dp[N];
    }

    public long countFriendsPairings(int n) {
        long[] dp = new long[n + 1];
        long ans = friendsPairing_tabu(n, dp);
        return ans;
    }
}
```

#### Dry run (animated)

![Dry run, friends pairing](svgs/fp_dry.svg)

**Complexity:** O(N) time, O(N) space.

### Edge cases

![Edge cases](svgs/fpedge_cases.svg)

---

> Tested: every solution matches a brute force on 1500 random inputs, except the ones marked as wrong above: the first Gold Mine attempt (correct on 320 of 1500) and the maze functions on non-square grids (tested on square grids as written, and on all grids with the corrected check).
