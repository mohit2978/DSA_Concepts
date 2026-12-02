## Q1. Maximum Points Covered



Given **N** points on a 2D plane. Find the maximum number of points which can be covered by a rectangle with length x and breadth y.

A point is said to be covered by a rectangle if it lies on the sides or inside the rectangle.

**Example 1:**

```
Input:
N = 5
Points = {(1,1), (2,3), (3,4), (2,4), (5,5)}
x = 2, y = 2

Output:
3
```

**Your Task:** You don't need to read input or print anything. Your task is to complete the function `maximumpoints()` which takes N, arr (2D list of points), x and y as input parameters and returns an integer denoting maximum number of points that can be covered by rectangle of size x*y.

**Constraints:**

```
1 <= N <= 10^5
1 <= arr[i][0], arr[i][1] <= 1000
1 <= x, y <= 1000
```

## Explanation

### What does the question ask?

![1a question](svgs/1a_question.svg)

### Brute force or prefix sum?

![1b brute](svgs/1b_brute.svg)

### Why x + 1 and y + 1?

![1c plus1](svgs/1c_plus1.svg)

### Why min(col, x + 1) and min(row, y + 1)?

![1d min](svgs/1d_min.svg)

### C++ Solution

```cpp
int maximumpoints(vector<vector<int>> arr, int n, int x, int y) {
    // code here
    int row = 0, col = 0;

    /*
    The row/col loop just finds the largest y-coordinate (row) and x-coordinate (col) actually present among the given points. That sizes the frequency/prefix-sum matrix mat to exactly (row+1) x (col+1) — big enough to hold every point, without wastefully allocating the full 1000 x 1000 grid when the points are clustered in a small region.
    */
    for (int i = 0; i < n; i++) {
        if (arr[i][1] > row) row = arr[i][1];
        if (arr[i][0] > col) col = arr[i][0];
    }
    // Setting row & col size of Matrix as per the array elements
    vector<vector<int>> mat(row + 1, vector<int>(col + 1, 0));
    for (int i = 0; i < n; i++) {
        mat[arr[i][1]][arr[i][0]] += 1;
    }
    for (int i = 1; i <= row; i++) {
        for (int j = 1; j <= col; j++)
            mat[i][j] += mat[i][j-1] + mat[i-1][j] - mat[i-1][j-1];
    }
   
    int windowLength = min(col, x + 1), windowWidth = min(row, y + 1), res = 0;
    for (int i = windowWidth; i <= row; i++) {
        for (int j = windowLength; j <= col; j++) {
            int subMatSum = mat[i][j] - mat[i - windowWidth][j] - mat[i][j - windowLength] + mat[i - windowWidth][j - windowLength];
            res = max(res, subMatSum);
        }
    }
    return res;
}

int main() {
    // your code goes here
    int n; cin >> n;
    vector<vector<int>> arr(n, vector<int>(2, 0));   // (n)(2) ke Array banaye
    for (int i = 0; i < n; i++) cin >> arr[i][0] >> arr[i][1];
    int x, y; cin >> x >> y;                          // (x,y) window size
    cout << maximumpoints(arr, n, x, y);
    return 0;
}
```

## Detailed Dry Runs

### Dry Run 1, part 1: count matrix → prefix sum

![1e dry1 build](svgs/1e_dry1_build.svg)

### Dry Run 1, part 2: slide the 3 x 3 window

![1f dry1 window](svgs/1f_dry1_window.svg)

## Edge Cases

![1edge cases](svgs/1edge_cases.svg)

## Time and Space Complexity

![1t complexity](svgs/1t_complexity.svg)

---

## Q2. 304. Range Sum Query 2D - Immutable

Given a 2D matrix `matrix`, handle multiple queries of the following type:

- Calculate the **sum** of the elements of `matrix` inside the rectangle defined by its **upper left corner** `(row1, col1)` and **lower right corner** `(row2, col2)`.

Implement the `NumMatrix` class:

- `NumMatrix(int[][] matrix)` Initializes the object with the integer matrix `matrix`.
- `int sumRegion(int row1, int col1, int row2, int col2)` Returns the sum of the elements of `matrix` inside the rectangle defined by its **upper left corner** `(row1, col1)` and **lower right corner** `(row2, col2)`.

You must design an algorithm where `sumRegion` works on `O(1)` time complexity.

**Example (matrix used throughout):**



```
Input
["NumMatrix", "sumRegion", "sumRegion", "sumRegion"]
[[[3,0,1,4,2],[5,6,3,2,1],[1,2,0,1,5],[4,1,0,1,7],[1,0,3,0,5]], [2,1,4,3], [1,1,2,2], [1,2,2,4]]
Output
[null, 8, 11, 12]

Explanation
NumMatrix numMatrix = new NumMatrix([[3,0,1,4,2],[5,6,3,2,1],[1,2,0,1,5],[4,1,0,1,7],[1,0,3,0,5]]);
numMatrix.sumRegion(2, 1, 4, 3); // return 8  (i.e sum of the red rectangle)
numMatrix.sumRegion(1, 1, 2, 2); // return 11 (i.e sum of the green rectangle)
numMatrix.sumRegion(1, 2, 2, 4); // return 12 (i.e sum of the blue rectangle)
```

**Constraints:**

```
m == matrix.length
n == matrix[i].length
1 <= m, n <= 200
-10^4 <= matrix[i][j] <= 10^4
0 <= row1 <= row2 < m
0 <= col1 <= col2 < n
At most 10^4 calls will be made to sumRegion.
```

## Explanation

### Building one prefix cell (inclusion-exclusion)

![2a build idea](svgs/2a_build_idea.svg)

### Sum of any rectangle with 4 lookups

![2b query idea](svgs/2b_query_idea.svg)

### Java Solution

```java
class NumMatrix {
    private int[][] presum;
    public NumMatrix(int[][] mat) {
        presum = new int[mat.length][mat[0].length];
        for (int i = 0; i < mat.length; i++) {
            for (int j = 0; j < mat[0].length; j++) {
                int pre = mat[i][j];
                if (i - 1 >= 0) pre += presum[i-1][j];
                if (j - 1 >= 0) pre += presum[i][j-1];
                if (i - 1 >= 0 && j - 1 >= 0) pre -= presum[i-1][j-1];
                presum[i][j] = pre;
            }
        }
    }

    public int sumRegion(int row1, int col1, int row2, int col2) {
        int res = presum[row2][col2];
        if (row1 - 1 >= 0) res -= presum[row1-1][col2];
        if (col1 - 1 >= 0) res -= presum[row2][col1-1];
        if (row1 - 1 >= 0 && col1 - 1 >= 0) res += presum[row1-1][col1-1];
        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run, part 1: the constructor builds presum

![2c dry build](svgs/2c_dry_build.svg)

### Dry Run, part 2: sumRegion(2, 1, 4, 3)

![2d dry q1](svgs/2d_dry_q1.svg)

### Dry Run, part 3: sumRegion(1, 1, 2, 2)

![2d dry q2](svgs/2d_dry_q2.svg)

### Dry Run, part 4: sumRegion(1, 2, 2, 4)

![2d dry q3](svgs/2d_dry_q3.svg)

## Edge Cases

![2edge cases](svgs/2edge_cases.svg)

## Time and Space Complexity

![2t complexity](svgs/2t_complexity.svg)

---

## Q3. 3212. Count Submatrices With Equal Frequency of X and Y

Link--> https://leetcode.com/problems/count-submatrices-with-equal-frequency-of-x-and-y/description/

**Difficulty:** Medium
**Topics:** Array, Matrix, Prefix Sum

---

### Problem Description

You are given a 2D character matrix `grid` where each cell `grid[i][j]` contains one of three possible values: `'X'`, `'Y'`, or `'.'`.

Your task is to count how many submatrices satisfy **ALL** of the following conditions:

1. The submatrix must include the top-left corner of the grid (position `grid[0][0]`).
2. The submatrix must contain an equal number of `'X'` and `'Y'` characters.
3. The submatrix must contain at least one `'X'` character.

---

### Examples

**Example 1:**

**Input:** `grid = [["X","Y","."],["Y",".","."]]`
**Output:** `3`
**Explanation:**
- The submatrix ending at `(0, 1)` contains one 'X' and one 'Y'.
- The submatrix ending at `(1, 0)` contains one 'X' and one 'Y'.
- The submatrix ending at `(1, 1)` contains one 'X' and one 'Y'.
All these submatrices include `grid[0][0]`, have equal 'X' and 'Y' counts, and at least one 'X'.

**Example 2:**

**Input:** `grid = [["X","X"],["X","Y"]]`
**Output:** `0`
**Explanation:** No submatrix starting at `(0, 0)` has the same number of 'X' and 'Y' characters.

**Example 3:**

**Input:** `grid = [[".","."],[".","."]]`
**Output:** `0`
**Explanation:** No submatrix starting at `(0, 0)` has at least one 'X' character.

---

### Constraints

- `1 <= grid.length, grid[i].length <= 1000`
- `grid[i][j]` is `'X'`, `'Y'`, or `'.'`.

## Explanation

### The idea

![3b idea](svgs/3b_idea.svg)

### Solution

```cpp
class Solution {
public:
    int numberOfSubmatrices(vector<vector<char>>& grid) {
        int n=grid.size();
        int m=grid[0].size();
        vector<vector<pair<int,int>>> freqcnt(n,vector<pair<int,int>>(m,{0,0}));
        int ans=0;
        for(int i=0;i<n;i++){
            for(int j=0;j<m;j++){
                if(i-1>=0){
                    freqcnt[i][j].first+=freqcnt[i-1][j].first;
                    freqcnt[i][j].second+=freqcnt[i-1][j].second;
                }
                if(j-1>=0){
                    freqcnt[i][j].first+=freqcnt[i][j-1].first;
                    freqcnt[i][j].second+=freqcnt[i][j-1].second;
                }
                 if(i-1>=0 && j-1>=0){
                    freqcnt[i][j].first-=freqcnt[i-1][j-1].first;
                    freqcnt[i][j].second-=freqcnt[i-1][j-1].second;
                }
                if(grid[i][j]=='X'){
                    freqcnt[i][j].first++;
                }else if(grid[i][j]=='Y'){
                    freqcnt[i][j].second++;
                }

                if(freqcnt[i][j].first>0 && freqcnt[i][j].first==freqcnt[i][j].second) ans++;
            }
        }
        return ans;
    }
};

```

## Detailed Dry Runs

### Dry Run: [["X","Y","."],["Y",".","."]]

![3a dry1](svgs/3a_dry1.svg)

## Edge Cases

![3edge cases](svgs/3edge_cases.svg)

## Time and Space Complexity

![3t complexity](svgs/3t_complexity.svg)

---

## Q4--> 3070. Count Submatrices with Top-Left Element and Sum Less Than k

You are given a **0-indexed** integer matrix `grid` and an integer `k`.

Return the number of submatrices that contain the top-left element of the grid, and have a sum less than or equal to `k`.

### Example 1:

**Input:** `grid = [[7,6,3],[6,6,1]], k = 18`
**Output:** `4`
**Explanation:** There are only 4 submatrices, shown in the image above, that contain the top-left element of grid, and have a sum less than or equal to 18.

### Example 2:

**Input:** `grid = [[7,2,9],[1,5,0],[2,6,6]], k = 20`
**Output:** `6`
**Explanation:** There are only 6 submatrices, shown in the image above, that contain the top-left element of grid, and have a sum less than or equal to 20.

### Constraints:

* `m == grid.length`
* `n == grid[i].length`
* `1 <= n, m <= 1000`
* `0 <= grid[i][j] <= 1000`
* `1 <= k <= 10^9`

## Explanation

### Why is the break safe?

![4c break](svgs/4c_break.svg)

### Code

```java
class Solution {
     private int[][] presum;
      public int cntNumMatrix(int[][] mat,int k) {
        int cnt=0;
        presum=new int[mat.length][mat[0].length];
        for(int i=0;i<mat.length;i++){
            for(int j=0;j<mat[0].length;j++){
                int pre=mat[i][j];
                if(i-1>=0) pre+=presum[i-1][j];
                if(j-1>=0) pre+=presum[i][j-1];
                if(i-1>=0 && j-1>=0) pre-=presum[i-1][j-1];
                presum[i][j]=pre;
                if(presum[i][j]<=k) cnt++;
            }
        }
        return cnt;
    }
    
    public int countSubmatrices(int[][] grid, int k) {
        return cntNumMatrix(grid,k);
    }
}
```

### Refactored code (in-place + early break)

```java
class Solution {
    public int countSubmatrices(int[][] grid, int k) {
        int cnt = 0;
        int m = grid.length;
        int n = grid[0].length;
        
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                
                // Calculate 2D Prefix Sum IN-PLACE
                if (i > 0) grid[i][j] += grid[i - 1][j];
                if (j > 0) grid[i][j] += grid[i][j - 1];
                if (i > 0 && j > 0) grid[i][j] -= grid[i - 1][j - 1];
                
                // Check condition
                if (grid[i][j] <= k) {
                    cnt++;
                } else {
                    // The sum exceeded k. 
                    // Since there are no negative numbers, moving right will only increase the sum.
                    // Stop checking the rest of this row immediately!
                    break;
                }
            }
        }
        return cnt;
    }
}
```

## Detailed Dry Runs

### Dry Run 1 (first code): k = 18

![4a dry1](svgs/4a_dry1.svg)

### Dry Run 2 (first code): k = 20

![4a dry2](svgs/4a_dry2.svg)

### Dry Run 3 (refactored code, in-place + break): k = 18

![4b dry inplace](svgs/4b_dry_inplace.svg)

## Edge Cases

![4edge cases](svgs/4edge_cases.svg)

## Time and Space Complexity

![4t complexity](svgs/4t_complexity.svg)
