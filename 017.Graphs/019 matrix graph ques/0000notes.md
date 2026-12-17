# Matrix graph questions (BFS / DFS on a grid)

## BFS and DFS on a matrix

We have done BFS / DFS on trees (BFS = level order; DFS = preorder / inorder / postorder) and on graphs stored as `ArrayList<Edge>[] graph` (both `O(V + E)`; BFS uses a queue, DFS uses recursion).

Questions like Rotten Oranges or Spread of Infection do BFS / DFS on a **matrix**. The matrix *is* a graph: every cell is a vertex, and its edges go to the 4 neighbours (up, down, left, right). No adjacency list is built; the neighbours are computed from the cell's row and column.

* **DFS on a matrix** is the flood-fill algorithm: from a cell, recurse in all 4 directions.
* **BFS on a matrix** uses a queue and spreads out **radially**: first all neighbours, then the neighbours of neighbours, and so on. That is why BFS gives the **shortest distance** (in steps). The pattern is the same as for `ArrayList<Edge>[]` graphs: **remove, mark\*, work, add\***.
* **TC and SC of BFS / DFS on an `N × M` matrix:** `V = N·M` cells and `E ≤ 4·N·M` edges (each cell has at most 4), so `V + E ≤ 5·N·M = O(N·M)`.

![BFS and DFS on a matrix](svgs/mq_bfs_dfs.svg)

### Push vs pull

In the context of algorithms and data flow, **Push** and **Pull** describe who is responsible for moving the information. Think of it like the difference between a **Notification** and a **Google Search**.

---

### 1. The Push Mechanism (BFS Style)
In a **Push** system, the source of the data is in control. It "pushes" its information out to its neighbors as soon as it has something to give.

* **How it works:** "I am a **1**. My distance is **0**. Hey, neighbors! Since I am 0, you all are now **1**."
* **BFS Logic:** When we pop a node from the queue, we **push** the updated distance to its unvisited neighbors.
* **Analogy:** A **Radio Station**. The station broadcasts the signal out to every radio in the area. The radios don't have to do anything but be "on" (unvisited).

---

### 2. The Pull Mechanism (Brute Force Style)
In a **Pull** system, the "target" or "receiver" is in control. It reaches out to its neighbors and asks for information to figure out its own state.

* **How it works:** "I am a **0**. I don't know my distance. Let me ask my neighbor. Hey, do you know the distance? No? Let me ask the next neighbor..."
* **Naive Logic:** Iterating through every `0` and searching for a `1`. You are trying to **pull** the location of the nearest `1` into the current cell.
* **Analogy:** A **Google Search**. The information doesn't come to you; you have to go out and actively look for it.

---

### Comparison Table

| Feature | Push Mechanism (BFS) | Pull Mechanism (Naive) |
| :--- | :--- | :--- |
| **Control** | The **Source** (The 1s) | The **Target** (The 0s) |
| **Effort** | Work is done once per source. | Work is repeated for every target. |
| **Efficiency** | **High ($O(N)$):** Information spreads naturally. | **Low ($O(N^2)$):** Lots of redundant searching. |
| **Direction** | Source $\to$ Target | Target $\leftarrow$ Source |

---

### Why Multi-Source BFS is the Ultimate "Push"
Multi-Source BFS is efficient because it treats every source (every `1` in the grid) as a starting point of a "wave." These waves push outward simultaneously. When two waves meet, they stop because the "empty" space has already been filled by the fastest-moving wave.

This ensures that every node is updated by the **closest possible source** with zero wasted effort.

---

## Q1. Flood Fill (LeetCode 733)

An image is represented by an `m x n` integer grid `image`, where `image[i][j]` is the pixel value. You are also given `sr`, `sc` and `color`. Perform a **flood fill** starting from `image[sr][sc]`: take the starting pixel, every pixel connected **4-directionally** to it with the same colour, every pixel connected to those, and so on, and replace their colour with `color`. Return the modified image.

#### Constraints
- `m == image.length`, `n == image[i].length`
- `1 <= m, n <= 50`
- `0 <= image[i][j], color < 2^16`
- `0 <= sr < m`, `0 <= sc < n`

#### Example
```text
Input:  image = [[1,1,1],[1,1,0],[1,0,1]], sr = 1, sc = 1, color = 2
Output: [[2,2,2],[2,2,0],[2,0,1]]
The bottom-right pixel is not coloured: it touches the region only diagonally.
```

![Flood fill question](svgs/ff_question.svg)

### Simple code

```java
class Solution {
    public void helper(int[][] image, int sr, int sc, int newColor,int colr,boolean [][] vis){
        if(sr<0||sc<0||sr>=image.length||sc>=image[0].length||image[sr][sc]!=colr||vis[sr][sc]==true) return;
        vis[sr][sc]=true;
        image[sr][sc]=newColor;
        helper(image,sr+1,sc,newColor,colr,vis);
        helper(image,sr-1,sc,newColor,colr,vis);
        helper(image,sr,sc+1,newColor,colr,vis);
        helper(image,sr,sc-1,newColor,colr,vis);
    }

    public int[][] floodFill(int[][] image, int sr, int sc, int newColor) {
        int colr=image[sr][sc];
        boolean [][] vis=new boolean [image.length][image[0].length];
        //for (boolean [] row : vis)
          //  Arrays.fill(vis,Boolean.FALSE);
        helper(image,sr,sc,newColor,colr,vis);
        return image;
    }
}
```

> Note from the page: a separate `vis` array is not strictly needed, because a repainted pixel no longer has the old colour. It **is** needed when `color` equals the old colour; without it the recursion would repaint the same pixels forever.

### Direction-array version (the DFS-of-a-matrix template)

```java
class Solution {
    private void dfs(int[][] image, int sr, int sc, int newColor,int colr,int [][]dir,boolean [][] vis){
        image[sr][sc]=newColor;
        vis[sr][sc]=true;
        for(int i=0;i<4;i++){
            int dr=sr+dir[i][0];
            int dc=sc+dir[i][1];
            if(dr>= 0 && dc >= 0 && dr < image.length && dc < image[0].length && image[dr][dc] == colr&&vis[dr][dc]==false){
                dfs(image,dr,dc,newColor,colr,dir,vis);
            }
        }
    }
    public int[][] floodFill(int[][] image, int sr, int sc, int newColor) {
        int colr=image[sr][sc];
        int dir[][]={{0,1},{0,-1},{1,0},{-1,0}};
        boolean [][] vis=new boolean [image.length][image[0].length];
        dfs(image,sr,sc,newColor,colr,dir,vis);
        return image;
    }
}
```

### Dry run (animated)

A 6 × 7 image, start `(2, 3)`, old colour 1, new colour 7. The blue numbers show the order in which `helper` paints the pixels.

![Flood fill dry run](svgs/ff_dry.svg)

**Complexity:** TC `O(N·M)`: each pixel is painted once and makes 4 calls. SC `O(N·M)`: the `vis` array plus up to `N·M` recursion frames. Related questions: Number of Islands, Largest Island, and so on.

![Flood fill edge cases](svgs/ffedge_cases.svg)

> Tested: both versions match a BFS flood fill on 1500 random images (up to 7 × 7, 3 colours, including `color` equal to the old colour).

---

## Q2. 01 Matrix (LeetCode 542)

Given an `m x n` binary matrix `mat`, return the distance of the nearest `0` for each cell. The distance between two adjacent cells is `1`.

#### Constraints
- `1 <= m, n <= 10^4`, `1 <= m * n <= 10^4`
- `mat[i][j]` is `0` or `1`
- there is at least one `0` in `mat`

#### Examples
```text
Input:  mat = [[0,0,0],[0,1,0],[0,0,0]]   Output: [[0,0,0],[0,1,0],[0,0,0]]
Input:  mat = [[0,0,0],[0,1,0],[1,1,1]]   Output: [[0,0,0],[0,1,0],[1,2,1]]
```

![01 matrix question](svgs/om_question.svg)

### First attempt: DFS (wrong)

DFS looked easier to write, so it was tried first:

```java
class Solution {
    public int traverse(int[][] mat,int i,int j,int[][] vis){
        if(i<0||i>=mat.length||j<0||j>=mat[0].length||vis[i][j]==1) return Integer.MAX_VALUE;
        if(mat[i][j]==0) return 0;
        int res=Integer.MAX_VALUE;
        vis[i][j]=1;
        int r1=traverse(mat,i-1,j,vis);
        int r2=traverse(mat,i+1,j,vis);
        int r3=traverse(mat,i,j-1,vis);
        int r4=traverse(mat,i,j+1,vis);
        res=Math.min(r4,Math.min(r3,Math.min(r2,Math.min(res,r1))));
        vis[i][j]=0;
        return res==Integer.MAX_VALUE?0:res+1;
    }
    public int[][] updateMatrix(int[][] mat) {
        int [][] res=new int [mat.length][mat[0].length];
        int [][] vis=new int [mat.length][mat[0].length];
        for(int i=0;i<mat.length;i++){
            for(int j=0;j<mat[0].length;j++){
                res[i][j]=traverse(mat,i,j,vis);
            }
        }
        return res;

    }
}
```

**This is the first mistake to avoid: whenever a question asks for the *nearest* something, use BFS, not DFS.** Adding DP on top of this DFS does not help either; the answers are still wrong.

![Why the DFS attempt fails](svgs/om_dfs_wrong.svg)

> Bug (code kept as it was): a cell whose neighbours are all outside or already on the current path returns `res == MAX ? 0 : res + 1 = 0`, a fake "distance 0". Example: `[[1,1],[1,1],[1,1],[1,1],[0,0]]` gives `[[3,3],…]` instead of `[[4,4],…]`. In random tests it was wrong on 89 of 1095 small grids, and trying every path is exponential anyway.

### BFS from all the 0s

Put every `0` in the queue first (its answer is already known: 0), then BFS outwards: remove, mark\*, work (`dist = rem.dist`), add\* the unvisited neighbours with `dist + 1`.

```java
class Solution {
    private class trip{
        int i,j,dist;
        trip(int i,int j,int dist){
            this.i=i;
            this.j=j;
            this.dist=dist;
        }
    }
    public int[][] updateMatrix(int[][] mat) {
        int[][] dist=new int [mat.length][mat[0].length];
         boolean [][] vis=new boolean [mat.length][mat[0].length];
        int[][] dir={{0,1},{0,-1},{1,0},{-1,0}};

        LinkedList<trip>q=new LinkedList<>();
        for(int i=0;i<mat.length;i++){
            for(int j=0;j<mat[0].length;j++){
                if(mat[i][j]==0){
                    q.addLast(new trip(i,j,0));
                }
            }
        }

        while(q.size()>0){
            trip rem=q.removeFirst();
            if(vis[rem.i][rem.j]==true) continue;
            vis[rem.i][rem.j]=true;
            dist[rem.i][rem.j]=rem.dist;
            for(int i=0;i<4;i++){
                int dr=rem.i+dir[i][0];
                int dc=rem.j+dir[i][1];
                if(dr>=0 && dr<mat.length && dc>=0 && dc<mat[0].length && vis[dr][dc]==false){
                    q.addLast(new trip(dr,dc,rem.dist+1));
                }
            }

        }
        return dist;
    }
}
```

### Dry run (animated)

The 4 × 4 grid from the notes, with cells named `a` to `p`. Only `a` and `h` are 0, so the queue starts as `a0, h0`. A cell can be added twice (for example `f2` from `b` and from `e`); the second copy is skipped by the visited check.

![01 matrix BFS dry run](svgs/om_dry.svg)

### One more check: do not add the 0 cells again

If there are 0s next to each other, the first 0 removed adds the other 0 again (with distance 1), and that copy has to be skipped later. Adding `&& mat[dr][dc] != 0` stops that: the submission went from 54 ms / 93.5 MB to 19 ms / 46.1 MB.

```java
class Solution {
    private class trip{
        int i,j,dist;
        trip(int i,int j,int dist){
            this.i=i;
            this.j=j;
            this.dist=dist;
        }
    }
    public int[][] updateMatrix(int[][] mat) {
        int[][] dist=new int [mat.length][mat[0].length];
         boolean [][] vis=new boolean [mat.length][mat[0].length];
        int[][] dir={{0,1},{0,-1},{1,0},{-1,0}};

        LinkedList<trip>q=new LinkedList<>();
        for(int i=0;i<mat.length;i++){
            for(int j=0;j<mat[0].length;j++){
                if(mat[i][j]==0){
                    q.addLast(new trip(i,j,0));
                }
            }
        }

        while(q.size()>0){
            trip rem=q.removeFirst();
            if(vis[rem.i][rem.j]==true) continue;
            vis[rem.i][rem.j]=true;
            dist[rem.i][rem.j]=rem.dist;
            for(int i=0;i<4;i++){
                int dr=rem.i+dir[i][0];
                int dc=rem.j+dir[i][1];
                if(dr>=0 && dr<mat.length && dc>=0 && dc<mat[0].length && vis[dr][dc]==false&&mat[dr][dc]!=0){
                    q.addLast(new trip(dr,dc,rem.dist+1));
                }
            }

        }
        return dist;
    }
}
```

> Use a `dist` array for the answer: it always gives shorter code.

**Complexity:** TC `O(N·M)`, SC `O(N·M)` (queue, `vis`, `dist`).

![01 matrix edge cases](svgs/omedge_cases.svg)

> Tested: both BFS versions match a brute-force BFS distance on 1500 random grids.

---

## Q3. Distance of nearest cell having 1 (GFG)

**Medium**

Given a binary grid of size `n x m`. Find the distance of the nearest cell having **1** in the grid for each cell.

The distance is calculated as $|i_1 - i_2| + |j_1 - j_2|$, where $(i_1, j_1)$ are the row and column number of the current cell, and $(i_2, j_2)$ are the row and column number of the nearest cell having value **1**.

**Note:** There should be at least one cell with value **1** in the grid.

#### Constraints
* `1 <= n, m <= 500`
* `grid[i][j]` is either `0` or `1`
* there is at least one `1` in the grid

#### Examples
```text
Input:  grid = [[0,1,1,0],[1,1,0,0],[0,0,1,1]]
Output: [[1,0,0,1],[0,0,1,1],[1,1,0,0]]

Input:  grid = [[1,0,1],[1,1,0],[1,0,0]]
Output: [[0,1,0],[0,0,1],[0,1,2]]
```

![Nearest 1 question](svgs/n1_question.svg)

This is a classic graph problem best solved with **multi-source BFS** (the same idea as Q2, with the 1s as sources).

### Why Standard BFS Fails (Time Limit Exceeded)
A naive approach would be:
1. Iterate through every cell containing 0.
2. Start a fresh BFS from that cell until you find the closest 1.
3. **Complexity:** $O((N \times M)^2)$. For a $500 \times 500$ grid, this results in up to $6.25 \times 10^{10}$ operations, which is way too slow for most platforms.

---

### The Optimal Approach: Multi-Source BFS
Instead of searching from every 0 to find a 1, we think in reverse: **Flood fill from all 1s simultaneously.**

#### 1. Initialization:
* Create a `dist` matrix of the same size, initialized to `-1` (to represent "unvisited").
* Create a queue for BFS.
* **Scan the Grid:** If a cell is **1**, push it into the queue and set its `dist` to **0**. These are our "starting sources."

#### 2. The BFS:
* While the queue is not empty, pop a cell $(r, c)$.
* Check its 4 neighbors (Up, Down, Left, Right).
* **If a neighbor has not been visited yet (`dist == -1`):**
    * It means we reached this 0 for the first time from the nearest available 1.
    * Set `neighbor_dist = current_dist + 1`.
    * Push that neighbor to the queue.

---

### Why this works:
BFS guarantees that we explore level-by-level. The very first time we touch a cell containing 0, it **must** be via the shortest possible path from one of the starting sources (the 1s).

### Code

> Java version of a solution that existed only in C++.

```java
class Solution {
    // Function to find distance of nearest 1 in the grid for each cell.
    public int[][] nearest(int[][] grid) {
        int n = grid.length;
        int m = grid[0].length;

        // Queue stores {row, col}
        ArrayDeque<int[]> q = new ArrayDeque<>();

        // Output matrix initialized to -1 (acts as visited array too)
        int[][] dist = new int[n][m];
        for (int[] row : dist) Arrays.fill(row, -1);

        // 1. Collect all sources (cells with 1)
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 1) {
                    q.add(new int[]{i, j});
                    dist[i][j] = 0; // Distance to itself is 0
                }
            }
        }

        // Direction vectors for moving Up, Right, Down, Left
        int[] dRow = {-1, 0, 1, 0};
        int[] dCol = {0, 1, 0, -1};

        // 2. Multi-Source BFS
        while (!q.isEmpty()) {
            int[] cur = q.poll();
            int r = cur[0];
            int c = cur[1];

            // Check all 4 neighbors
            for (int i = 0; i < 4; i++) {
                int nr = r + dRow[i];
                int nc = c + dCol[i];

                // Check bounds and if unvisited
                if (nr >= 0 && nr < n && nc >= 0 && nc < m && dist[nr][nc] == -1) {
                    dist[nr][nc] = dist[r][c] + 1;
                    q.add(new int[]{nr, nc});
                }
            }
        }

        return dist;
    }
}
```

### Dry run (animated)

A 6 × 7 grid with four 1s. Each wave is one step further from the nearest 1.

![Nearest 1 BFS waves](svgs/n1_dry.svg)

### Complexity Analysis

* **Time Complexity: $O(N \times M)$**
    * We visit every cell in the grid exactly once. 
    * Each cell is pushed into and popped from the queue exactly once.
    * The constant work done for each cell (checking 4 neighbors) does not change the linear complexity relative to the number of cells.

* **Space Complexity: $O(N \times M)$**
    * **Distance Matrix:** We need an $N \times M$ matrix to store the result.
    * **Queue:** In the worst case (e.g., a grid full of 1s), the queue might hold nearly all $N \times M$ nodes at once.
    * **Visited Array:** If you use a separate `visited` matrix instead of checking `dist == -1`, that also takes $O(N \times M)$ space.

---

This is the most optimal complexity possible for this problem, as you must at least visit every cell to produce the output. 

### Similar Problem Note
If the problem was "01 Matrix" (LeetCode 542) where you need distance to the nearest 0, you simply swap the logic: put all 0s in the queue initially and search for 1s. The algorithm remains exactly the same.

### Why not put the 0s in the queue instead?

The idea that was asked about:

```java
for (int i = 0; i < n; i++) {
    for (int j = 0; j < m; j++) {
        if (grid[i][j] == 1) {
            dist[i][j] = 0; // Distance to itself is 0
        } else q.add(new int[]{i, j});
    }
}
// ... and then, when a cell is popped from q, try to fill dist[r][c]
```

That approach will fail because of a logical **"Deadlock."**

When you use BFS, you must start with the nodes that have **Known Answers** (the 1s) and spread that answer to the nodes with **Unknown Answers** (the 0s). If you put the 0s in the queue first, here is exactly what goes wrong:

---

### 1. The Deadlock Scenario
Imagine this simple row of cells:
`[Cell A: 0]` — `[Cell B: 0]` — `[Cell C: 1]`

**Your Proposed Logic:**
1.  **Setup:**
    * Cell **C** is 1 $\to$ `dist[C] = 0`.
    * Cells **A** and **B** are 0 $\to$ **Push A and B into Queue.**
2.  **Process Queue:**
    * **Pop A:** You try to calculate A's distance. You look at its neighbor **B**.
    * **The Problem:** B is also a 0. We haven't solved B yet! 
    * **Result:** You are asking an "unknown" node for help. A cannot calculate its distance because B doesn't know its distance yet.

---

### 2. The "Empty Bucket" Analogy
* The **1s** are buckets full of water (Distance = 0).
* The **0s** are empty buckets (Distance = Unknown).
* **BFS** is the process of pouring water from full buckets to empty neighbors.

**Your approach:** You line up all the empty buckets (0s) first.
1.  You pick up the first empty bucket (**A**).
2.  You try to pour water into it from its neighbor (**B**).
3.  But **B** is also empty!
4.  **Result:** Nothing happens. The distance remains undefined.

---

### 3. The Correct Flow
To solve this, you must start where the "water" is:
1.  **Start at C (1):** It has water. Put it in Queue.
2.  **Pop C:** Pour water into neighbor **B**. 
3.  Now **B** becomes "1 step away". Push B into Queue.
4.  **Pop B:** Pour water into neighbor **A**. 
5.  Now **A** becomes "2 steps away".

---

### Summary Rule
In Multi-Source BFS, always fill the Queue with the **Fixed Values** (the Source of the signal).

* If measuring distance **TO 1s** $\to$ Push **1s**.
* If measuring distance **TO 0s** $\to$ Push **0s**.

**You cannot start BFS from the "Unknowns."**

### The Golden Rule of Multi-Source BFS

In any distance problem, whatever you want to measure distance **TO** goes in the Queue first.

| Problem Goal | What goes in Queue first? | Why? |
| :--- | :--- | :--- |
| **Find distance to nearest 1** | Put all **1s** | Because 1s are the "Source" of the distance (Dist=0). |
| **Find distance to nearest 0** | Put all **0s** | Because 0s are the "Source" of the distance (Dist=0). |
| **Find distance to nearest Fire** | Put all **Fire** | Because Fire is the source of the heat. |
| **Rotting Oranges** | Put all **Rotten Oranges** | Because rot is what "spreads" (Source). |

---

### Why this is non-negotiable
If you put the "targets" (the 0s) in the queue first, they are just waiting for information. BFS is a **push** mechanism, not a **pull** mechanism. You need a source to "push" the distance values outward to the rest of the graph.

> This is also why the rotten oranges go in the queue first in Rotting Oranges.

![Push vs pull](svgs/n1_pushpull.svg)

![Nearest 1 edge cases](svgs/n1edge_cases.svg)

> Tested: the Java version matches a brute-force BFS on 1500 random grids and gives both example outputs.

---

## Q4. Island Perimeter (LeetCode 463)

You are given a `row x col` grid where `grid[i][j] = 1` is land and `grid[i][j] = 0` is water. Cells connect horizontally / vertically (not diagonally). The grid is surrounded by water and has **exactly one island**, with no lakes inside it. Each cell is a square with side 1. Return the perimeter of the island.

#### Constraints
- `row == grid.length`, `col == grid[i].length`
- `1 <= row, col <= 100`
- `grid[i][j]` is `0` or `1`
- there is exactly one island in `grid`

#### Examples
```text
Input:  grid = [[0,1,0,0],[1,1,1,0],[0,1,0,0],[1,1,0,0]]   Output: 16
Input:  grid = [[1]]                                       Output: 4
Input:  grid = [[1,0]]                                     Output: 4
```

![Island perimeter question](svgs/ip_question.svg)

### DFS approach

There is only one island, so find the first `1` and start a DFS from it. Mark the cell visited, then look in all 4 directions: if the neighbour is outside the grid or water, that side is part of the perimeter (`peri++`); if it is unvisited land, add whatever the DFS from it returns.

```java
class Solution {
    public int dfs(int [][]grid,int[][] dir,boolean[][] vis,int i,int j){
        int peri=0;
         vis[i][j]=true;
        for(int diri=0;diri<4;diri++){
            int newi=i+dir[diri][0];
            int newj=j+dir[diri][1];
            if(newi<0||newj<0||newi>=grid.length||newj>=grid[0].length||grid[newi][newj]==0)
            {
                peri++;
                continue;
            }
            if(vis[newi][newj]==false&&grid[newi][newj]==1){

                peri+=dfs(grid,dir,vis,newi,newj);
            }

        }
        return peri;
    }
    public int islandPerimeter(int[][] grid) {
        int [][] dir={{0,1},{0,-1},{-1,0},{1,0}};
        boolean [][] vis=new boolean[grid.length][grid[0].length];
        for(int i=0;i<grid.length;i++){
            for(int j=0;j<grid[0].length;j++){
                if(grid[i][j]==1){
                    return dfs(grid,dir,vis,i,j);
                }
            }
        }
        return 0;
    }
}
```

#### Dry run (animated)

![Island perimeter DFS dry run](svgs/ip_dfs_dry.svg)

### Approach 1

```java
class Solution {
    public int islandPerimeter(int[][] grid) {
        int perimeter = 0;
        int rows = grid.length;
        int cols = grid[0].length;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 1) {
                    // 1. Start with 4 sides
                    perimeter += 4;

                    // 2. Check UP
                    // If there is land above, I lose my top side (-1)
                    if (r > 0 && grid[r - 1][c] == 1) {
                        perimeter -= 1;
                    }

                    // 3. Check DOWN
                    // If there is land below, I lose my bottom side (-1)
                    if (r + 1 < rows && grid[r + 1][c] == 1) {
                        perimeter -= 1;
                    }

                    // 4. Check LEFT
                    // If there is land to the left, I lose my left side (-1)
                    if (c > 0 && grid[r][c - 1] == 1) {
                        perimeter -= 1;
                    }

                    // 5. Check RIGHT
                    // If there is land to the right, I lose my right side (-1)
                    if (c + 1 < cols && grid[r][c + 1] == 1) {
                        perimeter -= 1;
                    }
                }
            }
        }
        return perimeter;
    }
}
```

### Approach 2 (a bit optimized)

```java
class Solution {
    public int islandPerimeter(int[][] grid) {
        int perimeter = 0;
        int rows = grid.length;
        int cols = grid[0].length;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 1) {
                    // Start by assuming this block adds 4 sides
                    perimeter += 4;

                    // Check Down neighbor
                    // If there is land below, they share an edge -> remove 2
                    if (r + 1 < rows && grid[r + 1][c] == 1) {
                        perimeter -= 2;
                    }

                    // Check Right neighbor
                    // If there is land to the right, they share an edge -> remove 2
                    if (c + 1 < cols && grid[r][c + 1] == 1) {
                        perimeter -= 2;
                    }
                }
            }
        }
        return perimeter;
    }
}
 
```

![Approach 1 vs approach 2](svgs/ip_logic.svg)

This approach works by counting shared walls exactly once to avoid double counting. If you checked `r-1` (Up) and `c-1` (Left) as well as Down/Right, you would subtract the same wall twice, resulting in a wrong answer. 

Here is the breakdown of why this logic relies on **Traversal Order**:

---

### 1. The Traversal Order (Top-Left to Bottom-Right)
Your loops run from `r = 0` to `rows` and `c = 0` to `cols`. This means you visit cells in this order:
* **First Row:** (0,0) $\to$ (0,1) $\to$ (0,2)...
* **Second Row:** (1,0) $\to$ (1,1)...

Because of this specific order, you only need to look **"Forward"** (Right and Down) to catch every connection.

---

### 2. Why we don't look "Back" (Up and Left)
Let's analyze a connection between two cells: **Cell A (0,0)** and **Cell B (0,1)**.

1.  **Loop is at Cell A (0,0):**
    * The code looks **Right** (`c+1`).
    * It sees Cell B.
    * It knows they share a wall.
    >* **Action:** It subtracts **2** from the perimeter immediately (1 side lost from A, 1 side lost from B).
    * The wall between A and B is now fully accounted for.
2.  **Loop moves to Cell B (0,1):**
    * The code looks Right and Down.
    * It does **NOT** look Left.
    * **Why?** Because the wall to the left (between B and A) was already removed when we processed Cell A.
    * If you looked Left here and subtracted 2 again, you would be removing the same wall twice.

---

### 3. The "Handshake" Analogy
Imagine the cells are people standing in a grid, and a "shared wall" is a handshake. We want to count total handshakes.

* **Your Code's Rule:** "Everyone, look only to your Right and Down. If there is a person there, shake hands."
* If A looks Right and shakes B's hand... that handshake is done.
* When the loop later reaches B, B does not need to look Left to shake A's hand again. It's the same handshake.

---

### Summary

| Strategy | Action per Cell | Subtract Value | Efficiency |
| :--- | :--- | :--- | :--- |
| **4 Directions** | Check Up, Down, Left, Right | Subtract **1** per neighbor | 4 checks (Standard) |
| **2 Directions** | Check Down and Right only | Subtract **2** per neighbor | **2 checks (Optimized)** |

**Note:** The 2-direction optimization only works if you are iterating through the grid in a linear fashion (like nested for-loops).

### DFS that returns 1 for every water / border side

> Java version of a solution that existed only in C++ (the caller at the bottom was added so it can run).

```java
class Solution {
    int getPerimeter(int[][] grid, int r, int c) {
        // If we go out of bounds or hit water, that's 1 unit of perimeter
        if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] == 0) {
            return 1;
        }

        // If we hit already visited land, don't count it again
        if (grid[r][c] == -1) return 0;

        // Mark as visited (using -1 to save space)
        grid[r][c] = -1;

        int count = 0;
        count += getPerimeter(grid, r + 1, c); // Down
        count += getPerimeter(grid, r - 1, c); // Up
        count += getPerimeter(grid, r, c + 1); // Right
        count += getPerimeter(grid, r, c - 1); // Left

        return count;
    }

    // (added) caller: start the DFS from the first land cell
    public int islandPerimeter(int[][] grid) {
        for (int i = 0; i < grid.length; i++)
            for (int j = 0; j < grid[0].length; j++)
                if (grid[i][j] == 1) return getPerimeter(grid, i, j);
        return 0;
    }
}
```

**Complexity:** all versions are TC `O(R·C)`. Approaches 1 and 2 use `O(1)` extra space; the DFS versions use `O(R·C)` for `vis` / the recursion stack.

![Island perimeter edge cases](svgs/ipedge_cases.svg)

> Tested: all four versions match a brute-force side count on 1500 random single-island grids.

---

## Q5. Max Area of Island (LeetCode 695)

You are given an `m x n` binary matrix `grid`. An island is a group of `1`s connected 4-directionally; all four edges of the grid are surrounded by water. The **area** of an island is the number of cells in it. Return the maximum area of an island, or `0` if there is none.

#### Constraints
- `1 <= m, n <= 50`
- `grid[i][j]` is `0` or `1`

#### Examples
```text
Input:  grid = [[0,0,1,0,0,0,0,1,0,0,0,0,0],[0,0,0,0,0,0,0,1,1,1,0,0,0],[0,1,1,0,1,0,0,0,0,0,0,0,0],
                [0,1,0,0,1,1,0,0,1,0,1,0,0],[0,1,0,0,1,1,0,0,1,1,1,0,0],[0,0,0,0,0,0,0,0,0,0,1,0,0],
                [0,0,0,0,0,0,0,1,1,1,0,0,0],[0,0,0,0,0,0,0,1,1,0,0,0,0]]
Output: 6   (not 11: the island must be connected 4-directionally)

Input:  grid = [[0,0,0,0,0,0,0,0]]
Output: 0
```

Very similar to the previous question: `dfs` returns how many new cells it reached, and `+1` counts the starting cell.

```java
class Solution {
    public int dfs(int [][]grid,int[][] dir,boolean[][] vis,int i,int j){
        int area=0;
         vis[i][j]=true;
        for(int diri=0;diri<4;diri++){
            int newi=i+dir[diri][0];
            int newj=j+dir[diri][1];
            if(newi>=0 && newj>=0 && newi<grid.length && newj<grid[0].length && vis[newi][newj]==false && grid[newi][newj]==1){
                
                area+=(dfs(grid,dir,vis,newi,newj)+1);
            }
            
        }
        return area;
    }
    public int maxAreaOfIsland(int[][] grid) {
        int [][] dir={{0,1},{0,-1},{-1,0},{1,0}};
        boolean [][] vis=new boolean[grid.length][grid[0].length];
        int maxarea=0;
        int area=0;
        for(int i=0;i<grid.length;i++){
            for(int j=0;j<grid[0].length;j++){
                if(grid[i][j]==1 && vis[i][j]==false){
                    area=dfs(grid,dir,vis,i,j)+1;
                    maxarea=Math.max(area,maxarea);
                }
            }
        }
        return maxarea;
    }
}
 
```

### Dry run (animated)

![Max area dry run](svgs/ma_dry.svg)

**Complexity:** TC `O(M·N)` (each cell visited once), SC `O(M·N)` (`vis` + recursion).

![Max area edge cases](svgs/maedge_cases.svg)

> Tested: matches a BFS component count on 1500 random grids up to 9 × 9.

---

## Q6. As Far from Land as Possible (LeetCode 1162)

Given an `n x n` grid containing only `0` (water) and `1` (land), find a water cell whose distance to the nearest land cell is **maximized**, and return that distance. If there is no land or no water, return `-1`. The distance is the Manhattan distance `|x0 − x1| + |y0 − y1|`, which just means moving left, right, up and down.

#### Constraints
- `n == grid.length == grid[i].length`
- `1 <= n <= 100`
- `grid[i][j]` is `0` or `1`

#### Examples
```text
Input:  grid = [[1,0,1],[0,0,0],[1,0,1]]   Output: 2   (cell (1,1))
Input:  grid = [[1,0,0],[0,0,0],[0,0,0]]   Output: 4   (cell (2,2))
```

![As far from land question](svgs/fl_question.svg)

Find the water cell that is farthest from its nearest land:
* "nearest land" → BFS, starting from **all** the land cells;
* "maximized" → take the maximum of all the distances the BFS finds.

It is the 01 Matrix code with a small change to track `maxdist`. Special case: if there is no water or no land, return `-1`. If there is no land the loop never runs, and if there is no water `maxdist` is never updated, so in both cases `maxdist == 0` → return `-1`.

```java
class Solution {
    private class trip{
        int i,j,dist;
        trip(int i,int j,int dist){
            this.i=i;
            this.j=j;
            this.dist=dist;
        }
    }
    public int maxDistance(int[][] mat) {

         boolean [][] vis=new boolean [mat.length][mat[0].length];
        int[][] dir={{0,1},{0,-1},{1,0},{-1,0}};

        LinkedList<trip>q=new LinkedList<>();
        for(int i=0;i<mat.length;i++){
            for(int j=0;j<mat[0].length;j++){
                if(mat[i][j]==1){
                    q.addLast(new trip(i,j,0));
                }
            }
        }
        int maxdist=0;
        while(q.size()>0){
            trip rem=q.removeFirst();
            if(vis[rem.i][rem.j]==true) continue;
            vis[rem.i][rem.j]=true;
            maxdist=Math.max(maxdist,rem.dist);
            for(int i=0;i<4;i++){
                int dr=rem.i+dir[i][0];
                int dc=rem.j+dir[i][1];
                if(dr>=0 && dr<mat.length && dc>=0 && dc<mat[0].length && vis[dr][dc]==false&&mat[dr][dc]==0){
                    q.addLast(new trip(dr,dc,rem.dist+1));
                }
            }

        }
        return maxdist==0?-1:maxdist;
    }
}
```

### Dry run (animated)

The 5 × 4 grid from the notes, with land at `(0, 0)` and `(1, 3)`: the waves spread from both land cells at once.

![As far from land dry run](svgs/fl_dry.svg)

### The same idea with a `dist` array

> Java version of a solution that existed only in C++. It is the nearest-1 code from Q3, plus the all-1s / all-0s checks.

```java
class Solution {
    int[][] dist;

    int nearest(int[][] grid) {
        int n = grid.length;
        int m = grid[0].length;

        // Queue stores {row, col}
        ArrayDeque<int[]> q = new ArrayDeque<>();

        // Output matrix initialized to -1 (acts as visited array too)
        dist = new int[n][m];
        for (int[] row : dist) Arrays.fill(row, -1);

        // 1. Collect all sources (cells with 1)
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 1) {
                    q.add(new int[]{i, j});
                    dist[i][j] = 0; // Distance to itself is 0
                }
            }
        }

        if (q.size() == 0 || q.size() == n * m) return -1;
        // Direction vectors for moving Up, Right, Down, Left
        int[] dRow = {-1, 0, 1, 0};
        int[] dCol = {0, 1, 0, -1};

        // 2. Multi-Source BFS
        while (!q.isEmpty()) {
            int[] cur = q.poll();
            int r = cur[0];
            int c = cur[1];

            // Check all 4 neighbors
            for (int i = 0; i < 4; i++) {
                int nr = r + dRow[i];
                int nc = c + dCol[i];

                // Check bounds and if unvisited
                if (nr >= 0 && nr < n && nc >= 0 && nc < m && dist[nr][nc] == -1) {
                    dist[nr][nc] = dist[r][c] + 1;
                    q.add(new int[]{nr, nc});
                }
            }
        }

        return 1;
    }

    public int maxDistance(int[][] grid) {
        if (nearest(grid) == -1) return -1;
        int mx = 0;
        for (int i = 0; i < dist.length; i++) {
            for (int j = 0; j < dist[0].length; j++) {
                mx = Math.max(mx, dist[i][j]);
            }
        }
        return mx;
    }
}
```

**Complexity:** TC `O(R·C)`, SC `O(R·C)`: plain BFS.

![As far from land edge cases](svgs/fledge_cases.svg)

> Tested: both versions match a brute force on 1500 random grids, including all-land and all-water grids.

---

## Q7. Walls and Gates (Coding Ninjas)

You are given a matrix with `N` rows and `M` columns. Each cell holds one of three values:
* `-1`: a wall or obstacle
* `0`: a gate
* `2^31 − 1 = 2147483647` (INF): an empty room

Fill each empty room with the distance to its **nearest gate**. If no gate can be reached from a room, it keeps the value INF. The distance between `(x1, y1)` and `(x2, y2)` is `|x2 − x1| + |y2 − y1|`, which just means moving left, right, up and down.

#### Constraints
- `1 <= T <= 50`
- `1 <= N, M <= 10^4`, `1 <= N·M <= 10^4`
- time limit: 1 sec

#### Example
```text
[[0,-1],[0,2147483647]]  →  [[0,-1],[0,1]]

Sample input 2 (4 x 4):
2147483647 -1 0 2147483647
2147483647 2147483647 2147483647 -1
2147483647 -1 2147483647 -1
0 -1 2147483647 2147483647
Output:
3 -1 0 1
2 2 1 -1
1 -1 2 -1
0 -1 3 4
```

![Walls and gates question](svgs/wg_question.svg)

A room needs the distance to the nearest `0`, but a `-1` blocks the way; INF cells can only be travelled through other INF cells. It looks like we should start from the INF rooms, but distance from start to end equals distance from end to start, and there are fewer gates. Starting from the **0s**, one BFS fills every reachable room. So the main problem was where to start from. Gates and walls keep their values (0 and −1).

```java
import java.util.* ;
import java.io.*;
public class Solution {
    private static class trip{
        int i,j,dist;
        trip(int i,int j,int dist){
            this.i=i;
            this.j=j;
            this.dist=dist;
        }
    }
    public static int[][] wallsAndGates(int[][] mat, int n, int m) {
        int[][] dist=new int [mat.length][mat[0].length];
        boolean [][] vis=new boolean [mat.length][mat[0].length];
        int[][] dir={{0,1},{0,-1},{1,0},{-1,0}};

        LinkedList<trip>q=new LinkedList<>();
        for(int i=0;i<mat.length;i++){
            for(int j=0;j<mat[0].length;j++){
                if(mat[i][j]==0){
                    q.addLast(new trip(i,j,0));
                    dist[i][j]=0;
                }
                else if(mat[i][j]==-1){
                    dist[i][j]=-1;
                }
                else dist[i][j]=Integer.MAX_VALUE;
            }
        }

        while(q.size()>0){
            trip rem=q.removeFirst();
            if(vis[rem.i][rem.j]==true) continue;
            vis[rem.i][rem.j]=true;
            dist[rem.i][rem.j]=rem.dist;
            for(int i=0;i<4;i++){
                int dr=rem.i+dir[i][0];
                int dc=rem.j+dir[i][1];
                if(dr>=0 && dr<mat.length && dc>=0 && dc<mat[0].length && vis[dr][dc]==false&&
                   mat[dr][dc]!=-1&&mat[dr][dc]==Integer.MAX_VALUE){
                    q.addLast(new trip(dr,dc,rem.dist+1));
                }
            }

        }
        return dist;
    }
}
```

### Dry run (animated)

![Walls and gates dry run](svgs/wg_dry.svg)

**Complexity:** TC `O(N·M)`, SC `O(N·M)`. Why `N·M`? BFS / DFS cost `O(V + E)`; here `V = N·M` and `E ≤ 4·N·M` (each cell has at most 4 edges), so `V + E ≤ 5·N·M = O(N·M)`.

![Walls and gates edge cases](svgs/wgedge_cases.svg)

> Tested: matches a brute-force BFS on 1500 random grids and gives the sample output above.

---

## Dijkstra vs BFS

Dijkstra is BFS with the queue replaced by a **priority queue**: the same remove, mark\*, work, add\*, but the priority queue always gives back the item with the **minimum weight**.

1. **Dijkstra:** the shortest path in terms of **weight**.
2. **BFS:** the shortest path in terms of **edges**.

(Prim's algorithm, which builds the minimum spanning tree, and how it differs from Dijkstra are covered in the Hamiltonian / Prim's folder (`023 hamiltonian prims`), with animated dry runs on the same 7-vertex graph that was drawn in these notes.)

---

## Q8. Swim in Rising Water (LeetCode 778)

You are given an `n x n` integer matrix `grid` where `grid[i][j]` is the elevation at `(i, j)`. Rain starts to fall: at time `t` the depth of the water everywhere is `t`. You can swim from a square to a 4-directionally adjacent square if and only if the elevation of both squares is at most `t`. You can swim infinite distances in zero time, but must stay inside the grid. Return the least time until you can reach `(n − 1, n − 1)` starting from `(0, 0)`.

#### Constraints
- `n == grid.length == grid[i].length`
- `1 <= n <= 50`
- `0 <= grid[i][j] < n²`
- each value `grid[i][j]` is unique

#### Examples
```text
Input:  grid = [[0,2],[1,3]]
Output: 3   (you cannot leave (0,0) until t = 3, then the whole grid is open)

Input:  grid = [[0,1,2,3,4],[24,23,22,21,5],[12,13,14,15,16],[11,17,18,19,20],[10,9,8,7,6]]
Output: 16  (wait until t = 16 so that (0,0) and (4,4) are connected)
```

![Swim in rising water question](svgs/sw_question.svg)

Neither a graph nor Dijkstra is mentioned, but think of the height of a cell as the weight of the edge into it. We want the path whose **largest** height is as small as possible. With a priority queue we always expand the **lowest** cell on the border of the area reached so far, and `res = max(res, height)` records the highest cell we were forced to step on. This sits between BFS and Dijkstra: the only change from BFS is the priority queue. The cell's `i, j` are stored in the `trip` because it has to be marked visited.

### First attempt (wrong answer)

The first submission checked the target as `dr == mat.length && dc == mat[0].length`, which is never true inside the grid, so it never returned early and gave **24** instead of 16 on example 2:

```java
class Solution {
    class trip implements Comparable<trip>{
        int i;
        int j;
        int cost;
        trip(int i,int j,int cost){
            this.i=i;
            this.j=j;
            this.cost=cost;
        }
        public int compareTo(trip o){
            return this.cost-o.cost;
        }

    }
    public int swimInWater(int[][] mat) {
         int res=0;
         boolean [][] vis=new boolean [mat.length][mat[0].length];
        int[][] dir={{0,1},{0,-1},{1,0},{-1,0}};

        PriorityQueue<trip>pq=new PriorityQueue<>();
        pq.add(new trip(0,0,mat[0][0]));
        res=mat[0][0];

        while(pq.size()>0){
            trip rem=pq.remove();
            if(vis[rem.i][rem.j]==true) continue;

            vis[rem.i][rem.j]=true;
            if(res<rem.cost){
                res=rem.cost;
            }

            for(int i=0;i<4;i++){
                int dr=rem.i+dir[i][0];
                int dc=rem.j+dir[i][1];
                if(dr>=0 && dr<mat.length && dc>=0 && dc<mat[0].length && vis[dr][dc]==false){
                    if(dr==mat.length &&dc==mat[0].length){
                        res=Math.max(res,mat[dr][dc]);
                        return res;
                    }
                    pq.add(new trip(dr,dc,mat[dr][dc]));
                }
            }

        }
        return res;
    }
}
```

![The first (wrong) version](svgs/sw_bug.svg)

### Correct code

The fix is `dr == mat.length - 1 && dc == mat[0].length - 1`; otherwise the loop runs until `pq.size() > 0` fails.

```java
class Solution {
    class trip implements Comparable<trip>{
        int i;
        int j;
        int cost;
        trip(int i,int j,int cost){
            this.i=i;
            this.j=j;
            this.cost=cost;
        }
        public int compareTo(trip o){
            return this.cost-o.cost;
        }
        
    }
    public int swimInWater(int[][] mat) {
         int res=0;
         boolean [][] vis=new boolean [mat.length][mat[0].length];
        int[][] dir={{0,1},{0,-1},{1,0},{-1,0}};
        
        PriorityQueue<trip>pq=new PriorityQueue<>();
        pq.add(new trip(0,0,mat[0][0]));
        res=mat[0][0];
        
        while(pq.size()>0){
            trip rem=pq.remove();
            if(vis[rem.i][rem.j]==true) continue;
          
            vis[rem.i][rem.j]=true;
            if(res<rem.cost){
                res=rem.cost;
            }
           
            for(int i=0;i<4;i++){
                int dr=rem.i+dir[i][0];
                int dc=rem.j+dir[i][1];
                if(dr>=0 && dr<mat.length && dc>=0 && dc<mat[0].length && vis[dr][dc]==false){
                    if(dr==mat.length-1 &&dc==mat[0].length-1){
                        res=Math.max(res,mat[dr][dc]);
                        return res;
                    }
                    pq.add(new trip(dr,dc,mat[dr][dc]));
                }
            }
            
        }
        return res;
        
    }
}
```

### Dry run (animated)

![Swim in rising water dry run](svgs/sw_dry.svg)

### Java using a lambda comparator

```java
import java.util.PriorityQueue;

class Solution {
    class trip {
        int i;
        int j;
        int cost;
        trip(int i, int j, int cost) {
            this.i = i;
            this.j = j;
            this.cost = cost;
        }
    }

    public int swimInWater(int[][] mat) {
        int n = mat.length;
        boolean[][] vis = new boolean[n][n];
        int[][] dir = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};

        PriorityQueue<trip> pq = new PriorityQueue<>((a, b) -> a.cost - b.cost);
        pq.add(new trip(0, 0, mat[0][0]));
        int res = 0;

        while (pq.size() > 0) {
            trip rem = pq.remove();
            
            if (vis[rem.i][rem.j]) continue;
            vis[rem.i][rem.j] = true;
            
            res = Math.max(res, rem.cost);
            
            if (rem.i == n - 1 && rem.j == n - 1) {
                return res;
            }

            for (int i = 0; i < 4; i++) {
                int dr = rem.i + dir[i][0];
                int dc = rem.j + dir[i][1];
                
                if (dr >= 0 && dr < n && dc >= 0 && dc < n && !vis[dr][dc]) {
                    pq.add(new trip(dr, dc, mat[dr][dc]));
                }
            }
        }
        return res;
    }
}
```

### Index compression

Store one `int` index instead of `(i, j)`:

```java
import java.util.PriorityQueue;

class Solution {
    class trip {
        int index;
        int cost;
        trip(int index, int cost) {
            this.index = index;
            this.cost = cost;
        }
    }

    public int swimInWater(int[][] mat) {
        int n = mat.length;
        boolean[][] vis = new boolean[n][n];
        int[][] dir = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};

        PriorityQueue<trip> pq = new PriorityQueue<>((a, b) -> a.cost - b.cost);
        pq.add(new trip(0, mat[0][0]));
        int res = 0;

        while (pq.size() > 0) {
            trip rem = pq.remove();
            int r = rem.index / n;
            int c = rem.index % n;

            if (vis[r][c]) continue;
            vis[r][c] = true;

            res = Math.max(res, rem.cost);

            if (r == n - 1 && c == n - 1) {
                return res;
            }

            for (int i = 0; i < 4; i++) {
                int dr = r + dir[i][0];
                int dc = c + dir[i][1];

                if (dr >= 0 && dr < n && dc >= 0 && dc < n && !vis[dr][dc]) {
                    pq.add(new trip(dr * n + dc, mat[dr][dc]));
                }
            }
        }
        return res;
    }
}
```

This approach works by treating the 2D grid as a single long 1D line (like flattening a list of lists). For a matrix with **$N$ Rows** and **$M$ Columns**:

---

### 1. The Formulas

**To Compress (2D $\to$ 1D):**
$$Index = (r \times M) + c$$
*(The multiplier is always the number of Columns)*

**To Extract (1D $\to$ 2D):**
$$r = Index / M$$
$$c = Index \% M$$

---

### 2. Why it uses M (Columns), not N
Think of the matrix row by row:
* **Row 0** takes up indices $0$ to $M-1$.
* **Row 1** starts only after all $M$ items of Row 0 are finished.
* Therefore, to get to **Row $r$**, you must skip $r$ full rows, and each row has $M$ items.

**Total items skipped = $r \times M$.**

---

### 3. Visual Example (2 Rows, 3 Columns)
Matrix Dimensions: $N=2, M=3$.

| (r, c) | (0, 0) | (0, 1) | (0, 2) |
| :--- | :--- | :--- | :--- |
| **1D Index** | 0 | 1 | 2 |

| (r, c) | (1, 0) | (1, 1) | (1, 2) |
| :--- | :--- | :--- | :--- |
| **1D Index** | 3 | 4 | 5 |

**Test: Cell (1, 2)**
* **Compress:** $1 \times 3 + 2 = 5$. (Correct)
* **Extract:** $5 / 3 = 1$ (Row), $5 \% 3 = 2$ (Col). (Correct)

---

### Summary Rule
* **Divide (`/`) by Columns** $\to$ Gives the **Row**.
* **Modulo (`%`) by Columns** $\to$ Gives the **Column**.

![Index compression](svgs/ic_index.svg)

### A question about the trace

> Q: for the matrix `[[1,5,10,3],[6,2,11,9],[12,19,20,7],[30,4,8,12]]`: start with 1 and add its neighbours 5 and 6. The minimum 5 comes out and adds 10 and 2. Then 2 comes out and adds 11 and 19. Then 6 comes out and adds 12, so the pq holds 10, 11, 19, 12. Is the minimum 11, so we move from 6 to 11?

**No: the minimum is 10.** The algorithm always takes the smallest value in the whole priority queue, so the "water level" rises as slowly as possible. We do not step from 6 to 11; we jump back to **10** at `(0, 2)`.

### 2. Concept: "The Expanding Lake"
Don't think of it as a single person walking a path (who must step to an adjacent cell). **Think of it as a flooding lake.**

The water is currently contained by the "walls" of 10, 11, 12, and 19. To expand, the water spills over the **lowest wall**, which is 10. It doesn't matter that 10 is far away from 6; it is part of the same connected "lake" we have already explored.

---

The animation below continues the trace to the end. From 10 the area spreads to 3, 9, 7, 12 (the target is added from 7), so the answer is **12**.

![The 4 x 4 question traced to the end](svgs/sw_qa.svg)

### Why this is the "Magic" of Dijkstra
By always picking the smallest available height across the *entire boundary*, the algorithm ensures that we never take a "steep climb" if a "gentler path" exists somewhere else on the map.

**Complexity:** TC `O(n² log n)`: each of the `n²` cells is pushed at most 4 times and every push/pop costs `O(log n²)`. SC `O(n²)` for `vis` and the priority queue.

![Swim in rising water edge cases](svgs/swedge_cases.svg)

> Tested: the Comparable version, the lambda version and the index-compression version all match a brute force (the smallest `t` for which a BFS reaches the target) on 1500 random grids up to 7 × 7. The first attempt is right on only 407 of them.

> The C++ versions of the lambda solution and the index-compression solution were removed: the Java versions above use the same logic. The C++-only solutions (Q3 nearest 1, Q4 perimeter DFS, Q6 `maxDistance`) were translated to Java and tested.

---

## Old handwritten pages

These are the original note pages this file was written from; all their text and code is included above. Check them and delete them when you are happy.


![page 3](<002matrix graph ques_240423_191737(3).jpg>)
![page 4](<002matrix graph ques_240423_191737(4).jpg>)
![page 5](<002matrix graph ques_240423_191737(5).jpg>)
![page 6](<002matrix graph ques_240423_191737(6).jpg>)
![page 7](<002matrix graph ques_240423_191737(7).jpg>)
![page 8](<002matrix graph ques_240423_191737(8).jpg>)
![page 9](<002matrix graph ques_240423_191737(9).jpg>)
![page 10](<002matrix graph ques_240423_191737(10).jpg>)
![page 11](<002matrix graph ques_240423_191737(11).jpg>)
![page 12](<002matrix graph ques_240423_191737(12).jpg>)
![page 13](<002matrix graph ques_240423_191737(13).jpg>)
![page 14](<002matrix graph ques_240423_191737(14).jpg>)
![page 15](<002matrix graph ques_240423_191737(15).jpg>)
![page 16](<002matrix graph ques_240423_191737(16).jpg>)
![page 17](<002matrix graph ques_240423_191737(17).jpg>)
![page 18](<002matrix graph ques_240423_191737(18).jpg>)
![page 19](<002matrix graph ques_240423_191737(19).jpg>)
![page 20](<002matrix graph ques_240423_191737(20).jpg>)
![page 21](<002matrix graph ques_240423_191737(21).jpg>)
![page 22](<002matrix graph ques_240423_191737(22).jpg>)
![page 23](<002matrix graph ques_240423_191737(23).jpg>)
![page 24](<002matrix graph ques_240423_191737(24).jpg>)
![page 25](<002matrix graph ques_240423_191737(25).jpg>)
![page 26](<002matrix graph ques_240423_191737(26).jpg>)
![page 27](<002matrix graph ques_240423_191737(27).jpg>)
![page 28](<002matrix graph ques_240423_191737(28).jpg>)
![page 29](<002matrix graph ques_240423_191737(29).jpg>)
![page 30](<002matrix graph ques_240423_191737(30).jpg>)
![page 31](<002matrix graph ques_240423_191737(31).jpg>)
![page 32](<002matrix graph ques_240423_191737(32).jpg>)
![page 33](<002matrix graph ques_240423_191737(33).jpg>)
![page 34](<002matrix graph ques_240423_191737(34).jpg>)
![page 35](<002matrix graph ques_240423_191737(35).jpg>)
![page 36](<002matrix graph ques_240423_191737(36).jpg>)
![page 37](<002matrix graph ques_240423_191737(37).jpg>)
![page 38](<002matrix graph ques_240423_191737(38).jpg>)
![page 39](<002matrix graph ques_240423_191737(39).jpg>)
![page 40](<002matrix graph ques_240423_191737(40).jpg>)
![page 41](<002matrix graph ques_240423_191737(41).jpg>)
![page 42](<002matrix graph ques_240423_191737(42).jpg>)
![page 43](<002matrix graph ques_240423_191737(43).jpg>)
![page 44](<002matrix graph ques_240423_191737(44).jpg>)
![page 45](<002matrix graph ques_240423_191737(45).jpg>)
