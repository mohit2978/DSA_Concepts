# Easy Graph Questions (DFS / BFS on graphs and grids)

Ten questions:
1. Number of Provinces
2. Connected Components
3. Flood Fill
4. Number of Islands
5. Number of Enclaves
6. Rotting Oranges
7. Is Graph Bipartite
8. Bus Routes
9. Number of Distinct Islands
10. Surrounded Regions

---

# Q1. Number of Provinces

### Problem description

Given an undirected graph with `V` vertices. Two vertices `u` and `v` belong to a single province if there is a path from `u` to `v` or `v` to `u`. Find the number of **provinces**. The graph is given as an `n x n` matrix `adj`, where `adj[i][j] = 1` if the `i`th city and the `j`th city are directly connected, and `adj[i][j] = 0` otherwise.

A province is a group of directly or indirectly connected cities and no other cities outside of the group.

### Constraints

- `1 <= V <= 300`
- `V == adj.length == adj[i].length`
- `adj[i][j]` is `1` or `0`, `adj[i][i] == 1`, `adj[i][j] == adj[j][i]`

### Examples

- **Example 1:** `adj = [[1,0,0,1],[0,1,1,0],[0,1,1,0],[1,0,0,1]]` → `2`. The provinces are cities `[1,4]` and `[2,3]` (1-indexed).
- **Example 2:** `adj = [[1,0,1],[0,1,0],[1,0,1]]` → `2`. The provinces are `[1,3]` and `[2]`.
- **Example 3:** `adj = [[1,1],[1,1]]` → `1`.

![Number of provinces: what it asks](svgs/q1_ask.svg)

### Java code

```java
class Solution {
    private void dfs(boolean[] vis, int v, List<Integer>[] graph) {
        vis[v] = true;
        for (int nbr : graph[v]) {
            if (!vis[nbr]) {
                dfs(vis, nbr, graph);
            }
        }
    }

    public int numProvinces(List<List<Integer>> adj, int n) {
        List<Integer>[] graph = new List[n];
        for (int i = 0; i < n; i++) graph[i] = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < i; j++) {
                if (adj.get(i).get(j) == 1) {
                    graph[i].add(j);
                    graph[j].add(i);
                }
            }
        }

        boolean[] vis = new boolean[n];
        int cnt = 0;
        for (int i = 0; i < n; i++) {
            if (!vis[i]) {
                dfs(vis, i, graph);
                cnt++;
            }
        }
        return cnt;
    }
}
```

### The logic

- First turn the matrix into an adjacency list.
- The matrix is symmetric and the diagonal is always 1 (a city "connected" to itself is not a real edge). So scan only **one triangle** (`j < i`) and add each edge in both directions.
- Then count connected components: for every unvisited city, run a DFS that marks its whole province, and do `cnt++`.

![The logic: lower triangle to list, count DFS starts](svgs/q1_logic.svg)

### Dry run

![Number of provinces dry run on 7 cities](svgs/q1_dry.svg)

### Time and space complexity

- **Time:** `O(V²)` to read the matrix, plus `O(V + E)` for the DFS. That is `O(V²)` overall, since `E` can be up to `V²`.
- **Space:** `O(V + E)` for the adjacency list, plus `O(V)` for `vis` and the recursion.

![Number of provinces edge cases](svgs/q1edge_cases.svg)

---

# Q2. Connected Components

### Problem description

Given `V` vertices (numbered `0` to `V-1`) and a list of undirected `edges`, find the number of connected components in the graph.

### Constraints

The constraints are not given on the source page. Assume `1 <= V <= 10^4`, `0 <= E <= 10^5`, and `0 <= edges[i][0], edges[i][1] < V`.

### Example

`V = 4`, `edges = [[0,1],[1,2]]` → `2`. The components are `{0,1,2}` and `{3}`.

![Connected components: what it asks](svgs/q2_ask.svg)

### Java code (BFS, with a DFS alternative)

```java
import java.util.*;

class Solution {
    // Function for BFS traversal
    private void bfs(int node, List<Integer>[] adjLs, 
                     boolean[] vis) {
        // Mark the node as visited
        vis[node] = true;

        // Queue required for BFS traversal
        Queue<Integer> q = new LinkedList<>();

        // To start traversal from node
        q.add(node);

        /* Keep on traversing till 
        the queue is not empty */
        while (!q.isEmpty()) {
            // Get the node
            int i = q.poll();

            // Traverse its unvisited neighbours
            for (int adjNodes : adjLs[i]) {
                if (!vis[adjNodes]) {
                    // Mark the node as visited
                    vis[adjNodes] = true;

                    // Add the node to queue
                    q.add(adjNodes);
                }
            }
        }
    }

    // Function for DFS traversal
    private void dfs(int node, List<Integer>[] adjLs, 
                     boolean[] vis) {
        // Mark the node as visited
        vis[node] = true;

        // Traverse its unvisited neighbours
        for (int it : adjLs[node]) {
            if (!vis[it]) {
                // Recursively perform DFS
                dfs(it, adjLs, vis);
            }
        }
    }

    /* Function call to find the number of 
    connected components in the given graph */
    public int findNumberOfComponent(int V, 
                                     List<List<Integer>> edges) {
        int E = edges.size();
        
        // To store adjacency list
        List<Integer>[] adjLs = new ArrayList[V];
        for (int i = 0; i < V; i++) {
            adjLs[i] = new ArrayList<>();
        }

        // Add edges to adjacency list
        for (int i = 0; i < E; i++) {
            adjLs[edges.get(i).get(0)].add(edges.get(i).get(1));
            adjLs[edges.get(i).get(1)].add(edges.get(i).get(0));
        }

        // Visited array
        boolean[] vis = new boolean[V];

        // Variable to store number of components
        int cnt = 0;

        // Start Traversal
        for (int i = 0; i < V; i++) {
            // If the node is not visited
            if (!vis[i]) {
                // Increment counter
                cnt++;

                /* Start traversal from current 
                node using any traversal */
                bfs(i, adjLs, vis);
                // dfs(i, adjLs, vis);
            }
        }

        // Return the count
        return cnt;
    }
}

class Main {
    public static void main(String[] args) {
        int V = 4;
        List<List<Integer>> edges = Arrays.asList(
            Arrays.asList(0, 1),
            Arrays.asList(1, 2)
        );

        /* Creating an instance of 
        Solution class */
        Solution sol = new Solution();

        /* Function call to find the number of 
        connected components in the given graph */
        int ans = sol.findNumberOfComponent(V, edges);

        System.out.println("The number of components in the given graph is: " + ans);
    }
}
```

### The logic

- Build an adjacency list from the edge list.
- Pick any unvisited vertex, do `cnt++`, and traverse its whole component, marking every vertex in it.
- BFS or DFS both work, because only reachability matters, not the order.

![The logic: one traversal per component](svgs/q2_logic.svg)

### Dry run

![Connected components BFS dry run](svgs/q2_dry.svg)

### Time and space complexity

- **Time:** `O(V + E)`. Building the list is `O(E)`, and every vertex and edge is visited once.
- **Space:** `O(V + E)` for the list, plus `O(V)` for `vis` and the queue or stack.

![Connected components edge cases](svgs/q2edge_cases.svg)

---

# Q3. Flood Fill

### Problem description

An image is represented by a 2-D array of integers, each integer representing the pixel value of the image. Given a coordinate `(sr, sc)` representing the starting pixel (row and column) of the flood fill, and a pixel value `newColor`, "flood fill" the image.

To perform a flood fill, take the starting pixel, every pixel connected 4-directionally to it that has the same colour as the starting pixel, every pixel connected 4-directionally to those pixels (also with the same colour), and so on. Replace the colour of all of these pixels with `newColor`.

### Constraints

- `m == image.length`, `n == image[i].length`
- `1 <= m, n <= 50`
- `0 <= image[i][j], newColor < 2^16`
- `0 <= sr < m`, `0 <= sc < n`

### Examples

- `image = [[1,1,1],[1,1,0],[1,0,1]]`, `sr = 1`, `sc = 1`, `newColor = 2` → `[[2,2,2],[2,2,0],[2,0,1]]`. The bottom-right `1` is not 4-directionally connected to the start, so it stays `1`.
- `image = [[0,1,0],[1,1,0],[0,0,1]]`, `sr = 2`, `sc = 2`, `newColor = 3` → `[[0,1,0],[1,1,0],[0,0,3]]`. Only the start pixel has its colour.

![Flood fill: what it asks](svgs/q3_ask.svg)

### Java code

```java
class Solution {
    boolean canVisit(int[][] grid, boolean[][] vis, int i, int j, int oc) {
        int n = grid.length;
        int m = grid[0].length;
        if (i >= 0 && i < n && j >= 0 && j < m && vis[i][j] == false && grid[i][j] == oc) return true;
        return false;
    }

    void solve(int[][] dir, int[][] grid, boolean[][] vis, int i, int j, int oc, int nc) {
        vis[i][j] = true;
        grid[i][j] = nc;
        for (int k = 0; k < dir.length; k++) {
            int newi = i + dir[k][0];
            int newj = j + dir[k][1];
            if (canVisit(grid, vis, newi, newj, oc) == true) {
                solve(dir, grid, vis, newi, newj, oc, nc);
            }
        }
    }

    public int[][] floodFill(int[][] img, int sr, int sc, int newColor) {
        int[][] dir = {{-1, 0}, {1, 0}, {0, 1}, {0, -1}};
        boolean[][] vis = new boolean[img.length][img[0].length];
        int oc = img[sr][sc];
        solve(dir, img, vis, sr, sc, oc, newColor);
        return img;
    }
}
```

### The logic

- `oc = image[sr][sc]` is the **original** colour. Only neighbours with colour `oc` spread.
- `canVisit`: the cell is inside the grid, not visited, and has colour `oc`.
- The DFS paints a cell, then recurses into every valid neighbour.
- `vis[][]` stops a cell from being processed twice. That matters when `newColor == oc`: without it, a painted cell still looks like `oc` and the recursion would never end.

![The logic: DFS through same-colour neighbours](svgs/q3_logic.svg)

### Dry run

![Flood fill DFS paint order on 5x5](svgs/q3_dry.svg)

### Time and space complexity

- **Time:** `O(n · m)`. Every cell is painted at most once.
- **Space:** `O(n · m)` for `vis`, plus up to `O(n · m)` recursion depth when the whole image is one colour.

![Flood fill edge cases](svgs/q3edge_cases.svg)

---

# Q4. Number of Islands (LeetCode 200)

### Problem description

Given an `m x n` 2D binary grid `grid` which represents a map of `'1'`s (land) and `'0'`s (water), return *the number of islands*.

An **island** is surrounded by water and is formed by connecting adjacent lands horizontally or vertically. You may assume all four edges of the grid are all surrounded by water.

### Constraints

- `m == grid.length`, `n == grid[i].length`
- `1 <= m, n <= 300`
- `grid[i][j]` is `'0'` or `'1'`.

### Examples

- **Example 1:** `grid = [["1","1","1","1","0"],["1","1","0","1","0"],["1","1","0","0","0"],["0","0","0","0","0"]]` → `1`
- **Example 2:** `grid = [["1","1","0","0","0"],["1","1","0","0","0"],["0","0","1","0","0"],["0","0","0","1","1"]]` → `3`

![Number of islands: what it asks](svgs/q4_ask.svg)

### Java code — DFS, sinking visited land

```java
class Solution {
    void helper(int i, int j, char[][] grid) {
        if (i < 0 || j < 0 || i >= grid.length || j >= grid[0].length || grid[i][j] == '0') return;
        grid[i][j] = '0';
        helper(i + 1, j, grid);
        helper(i, j + 1, grid);
        helper(i - 1, j, grid);
        helper(i, j - 1, grid);
    }

    public int numIslands(char[][] grid) {
        int island = 0;
        for (int i = 0; i < grid.length; i++) {
            for (int j = 0; j < grid[0].length; j++) {
                if (grid[i][j] == '1') {
                    helper(i, j, grid);
                    island++;
                }
            }
        }
        return island;
    }
}
```

### Java code — BFS (useful when recursion depth is a concern)

```java
class Solution {
    public int numIslands(char[][] grid) {
        if (grid.length == 0) {
            return 0;
        }

        int m = grid.length, n = grid[0].length;
        boolean[][] visited = new boolean[m][n];
        Queue<int[]> queue = new LinkedList<>();
        int count = 0;
        int[][] dirs = {{0, 1}, {1, 0}, {0, -1}, {-1, 0}};

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == '1' && !visited[i][j]) {
                    queue.offer(new int[]{i, j});
                    visited[i][j] = true;
                    bfs(grid, queue, visited);
                    count++;
                }
            }
        }
        return count;
    }

    private void bfs(char[][] grid, Queue<int[]> queue, boolean[][] visited) {
        int[][] dirs = {{0, 1}, {1, 0}, {0, -1}, {-1, 0}};
        int m = grid.length, n = grid[0].length;
        while (!queue.isEmpty()) {
            int[] curr = queue.poll();
            for (int[] dir : dirs) {
                int x = curr[0] + dir[0];
                int y = curr[1] + dir[1];
                if (x < 0 || x >= m || y < 0 || y >= n || visited[x][y] || grid[x][y] == '0')
                    continue;
                visited[x][y] = true;
                queue.offer(new int[]{x, y});
            }
        }
    }
}
```

### The logic

- This is the same problem as Q2, but the graph is the grid itself. Each cell is a vertex, and its 4 neighbours are its edges.
- **Sinking:** the DFS changes every land cell it visits from `'1'` to `'0'`. A sunk cell is never treated as land again, so that already marks it visited. No extra `visited` array is needed.
- Every DFS start found by the outer loop is a new island.

![The logic: DFS and sink instead of a visited array](svgs/q4_logic.svg)

### Dry run

![Number of islands dry run on 6x6](svgs/q4_dry.svg)

### Time and space complexity

- **Time:** `O(n · m)`. `V = n·m` cells and `E ≤ 4·n·m` edges, so `O(V + E) = O(n·m)`.
- **Space:**
  - DFS: `O(n · m)` recursion in the worst case (one giant island), with no visited array.
  - BFS: `O(n · m)` for `visited` and the queue.

![Number of islands edge cases](svgs/q4edge_cases.svg)

---

# Q5. Number of Enclaves (LeetCode 1020)

### Problem description

You are given an `m x n` binary matrix `grid`, where `0` represents a sea cell and `1` represents a land cell.

A **move** consists of walking from one land cell to another adjacent (4-directionally) land cell or walking off the boundary of the `grid`.

Return *the number of land cells in* `grid` *for which we cannot walk off the boundary of the grid in any number of moves*.

### Constraints

- `m == grid.length`, `n == grid[i].length`
- `1 <= m, n <= 500`
- `grid[i][j]` is either `0` or `1`.

### Examples

- **Example 1:** `grid = [[0,0,0,0],[1,0,1,0],[0,1,1,0],[0,0,0,0]]` → `3`. Three 1s are enclosed by 0s; the fourth `1` is on the boundary.
- **Example 2:** `grid = [[0,1,1,0],[0,0,1,0],[0,0,1,0],[0,0,0,0]]` → `0`. All 1s are on the boundary or can reach it.

![Number of enclaves: what it asks](svgs/q5_ask.svg)

### Java code — DFS that returns the size or -1

```java
class Solution {
    int helper(int i, int j, int[][] grid, int[][] dir) {
        if (grid[i][j] == 0) return 0;
        if (i == 0 || j == 0 || i == grid.length - 1 || j == grid[0].length - 1) return -1;
        grid[i][j] = 0;
        int res = 1;
        for (int d = 0; d < 4; d++) {
            int newi = i + dir[d][0];
            int newj = j + dir[d][1];
            int tres = helper(newi, newj, grid, dir);
            if (tres == -1) res = -1; // do not change to return as need to visit all other connected to this
            else if (res != -1) res += tres; // do not remove if as then res will be added when res=-1 which we do not want
        }
        return res;
    }

    public int numberOfEnclaves(int[][] grid) {
        int enclaves = 0;
        int[][] dir = {{0, -1}, {0, 1}, {1, 0}, {-1, 0}};
        for (int i = 0; i < grid.length; i++) {
            for (int j = 0; j < grid[0].length; j++) {
                if (grid[i][j] == 1) {
                    int tres = helper(i, j, grid, dir);
                    enclaves += (tres == -1) ? 0 : tres;
                }
            }
        }
        return enclaves;
    }
}
```

### Java code — BFS from the border

```java
import java.util.*;

class Solution {
    private int[] delRow = {-1, 0, 1, 0};
    private int[] delCol = {0, 1, 0, -1};
    
    /* Helper Function to check if a 
    cell is within boundaries */
    private boolean isValid(int i, int j, 
                            int n, int m) {
        
        // Return false if cell is invalid
        if(i < 0 || i >= n) return false;
        if(j < 0 || j >= m) return false;
        
        // Return true if cell is valid
        return true;
    }
    
    // Function to perform BFS traversal 
    private void bfs(int[][] grid,
                     Queue<int[]> q,
                     boolean[][] vis) {
        
        // Getting the dimensions of image
        int n = grid.length;
        int m = grid[0].length; 
        
        // Until the queue is empty
        while(!q.isEmpty()) {
            // Get the cell from queue
            int[] cell = q.poll();
            
            // Get its coordinates
            int row = cell[0];
            int col = cell[1];
            
            // Traverse its 4 neighbors
            for(int i=0; i < 4; i++) {
                
                // Coordinates of new cell
                int nRow = row + delRow[i]; 
                int nCol = col + delCol[i]; 
                
                /* check for valid, unvisited 
                and land cells */
                if(isValid(nRow, nCol, n, m) && 
                   grid[nRow][nCol] == 1 
                   && vis[nRow][nCol] == false) {
                    
                    /* Mark the new cell as visited
                    and add it to the queue */
                    vis[nRow][nCol] = true;
                    q.add(new int[]{nRow, nCol});
                }
            }
        }
    }
    
    // Function to find number of enclaves 
    public int numberOfEnclaves(int[][] grid) {
        
        // Get the dimensions of grid
        int n = grid.length;
        int m = grid[0].length;
        
        // Queue for BFS traversal
        Queue<int[]> q = new LinkedList<>();
        
        // Visited array
        boolean[][] vis = new boolean[n][m];
        
        /* Traverse the grid and add 
        the border land cells to queue */
        for(int i=0; i < n; i++) {
            for(int j=0; j < m; j++) {
                
                /* If the land cell is at
                border, add it to queue */
                if((i == 0 || i == n-1 ||
                    j == 0 || j == m-1) &&
                    grid[i][j] == 1) {
                    
                    vis[i][j] = true;
                    q.add(new int[]{i, j});
                }
            }
        }
       
        /* Perform the bfs traversal 
        from border land cells */
        bfs(grid, q, vis);
        
        // Count to store number of enclaves
        int count = 0;
        
        // Traverse the grid
        for(int i=0; i < n; i++) {
            for(int j=0; j < m; j++){
                
                /* If cell is a land cell and
                 unvisited, update the count */
                if(grid[i][j] == 1 && !vis[i][j])
                    count++;
            }
        }
        
        // Return count as answer
        return count;
    }
    
    public static void main(String[] args) {
        int[][] grid = {
            {0, 0, 0, 1}, 
            {1, 0, 1, 0}, 
            {0, 0, 1, 0}, 
            {0, 0, 0, 0}
        };
        
        /* Creating an instance of 
        Solution class */
        Solution sol = new Solution(); 
        
        // Function call to get number of enclaves
        int ans = sol.numberOfEnclaves(grid);
        
        System.out.println("The number of enclaves in given grid are: " + ans);
    }
}
```

### Java code — flood fill from the border, then count

This is the same "outside in" trick as Q10 (Surrounded Regions).

```java
class Solution {
    int[][] dir = {{0, -1}, {0, 1}, {1, 0}, {-1, 0}};

    boolean isValid(int i, int j, int n, int m) {
        return i >= 0 && i < n && j >= 0 && j < m;
    }

    // Mark boundary-connected 1s as 2
    void dfs(int i, int j, int[][] grid, int n, int m) {
        grid[i][j] = 2;

        for (int k = 0; k < 4; k++) {
            int newi = i + dir[k][0];
            int newj = j + dir[k][1];

            if (isValid(newi, newj, n, m) && grid[newi][newj] == 1) {
                dfs(newi, newj, grid, n, m);
            }
        }
    }

    public int numberOfEnclaves(int[][] grid) {
        int n = grid.length;
        int m = grid[0].length;

        // Step 1: Flood fill from boundaries
        // Convert all 1s connected to the edge into 2s
        for (int i = 0; i < n; i++) {
            if (grid[i][0] == 1) dfs(i, 0, grid, n, m);         // Left
            if (grid[i][m - 1] == 1) dfs(i, m - 1, grid, n, m); // Right
        }

        for (int j = 0; j < m; j++) {
            if (grid[0][j] == 1) dfs(0, j, grid, n, m);         // Top
            if (grid[n - 1][j] == 1) dfs(n - 1, j, grid, n, m); // Bottom
        }

        // Step 2: Count the remaining 1s
        // These are the enclave cells that could not reach the boundary
        int enclaveCells = 0;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 1) {
                    enclaveCells++;
                }
            }
        }

        return enclaveCells;
    }
}
```

### The logic

- An island counts only if **none** of its cells touches the border. There are two ways to check that.
- **Way 1:** the DFS returns the island's size, but returns `-1` as soon as any cell is on the border.
  - Keep visiting the rest of the island even after a `-1`. That is what `res = -1` instead of `return` does.
  - This way the rest of the island is sunk and never counted later.
- **Way 2:** first mark every land cell reachable from a **border** land cell, with BFS or flood fill. The land that is left over is the enclaves.

![The logic: islands that touch the border do not count](svgs/q5_logic.svg)

### Dry run (BFS from the border)

![Number of enclaves BFS from the border dry run](svgs/q5_dry.svg)

### Time and space complexity

- **Time:** `O(n · m)`. Every cell is visited a constant number of times.
- **Space:** `O(n · m)` for the recursion stack (DFS) or for `vis` and the queue (BFS).

![Number of enclaves edge cases](svgs/q5edge_cases.svg)

---

# Q6. Rotting Oranges (LeetCode 994)

### Problem description

You are given an `m x n` `grid` where each cell can have one of three values:
- `0` representing an empty cell,
- `1` representing a fresh orange, or
- `2` representing a rotten orange.

Every minute, any fresh orange that is 4-directionally adjacent to a rotten orange becomes rotten.

Return *the minimum number of minutes that must elapse until no cell has a fresh orange*. If *this is impossible, return* `-1`.

### Constraints

- `m == grid.length`, `n == grid[i].length`
- `1 <= m, n <= 10`
- `grid[i][j]` is `0`, `1`, or `2`.

### Examples

- **Example 1:** `grid = [[2,1,1],[1,1,0],[0,1,1]]` → `4`
- **Example 2:** `grid = [[2,1,1],[0,1,1],[1,0,1]]` → `-1`. The orange in the bottom-left corner is never reached.
- **Example 3:** `grid = [[0,2]]` → `0`. There are no fresh oranges at minute 0.

![Rotting oranges: what it asks](svgs/q6_ask.svg)

### Java code (mark on push)

```java
class Solution {
    private boolean isPossibleToadd(int i, int j, int[][] grid, boolean[][] vis, int n, int m) {
        if (i < 0 || i >= n || j < 0 || j >= m) return false;
        if (grid[i][j] != 1 || vis[i][j] == true) return false;
        return true;
    }

    public int orangesRotting(int[][] grid) {
        int n = grid.length;
        int m = grid[0].length;

        boolean[][] vis = new boolean[n][m];
        Queue<int[]> q = new LinkedList<>();
        int fresh = 0;

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 2) {
                    q.offer(new int[]{0, i, j});
                    vis[i][j] = true;
                } else if (grid[i][j] == 1) {
                    fresh++;
                }
            }
        }

        int[][] dir = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        int t = 0;

        while (!q.isEmpty()) {
            int[] rem = q.poll();
            int tm = rem[0], i = rem[1], j = rem[2];
            t = Math.max(t, tm);

            for (int k = 0; k < 4; k++) {
                int newi = i + dir[k][0];
                int newj = j + dir[k][1];
                if (isPossibleToadd(newi, newj, grid, vis, n, m)) {
                    vis[newi][newj] = true;
                    fresh--;
                    q.offer(new int[]{tm + 1, newi, newj});
                }
            }
        }

        return fresh == 0 ? t : -1;
    }
}
```

### Java code — first version (mark on pop)

```java
class Solution {
    boolean isPossibleToadd(int i, int j, int[][] grid, boolean[][] vis, int n, int m) {
        if (i < 0 || i >= n || j < 0 || j >= m || grid[i][j] == 0 || vis[i][j] == true) return false;
        return true;
    }

    public int orangesRotting(int[][] grid) {
        int n = grid.length;
        int m = grid[0].length;
        boolean[][] vis = new boolean[n][m];
        Queue<int[]> q = new LinkedList<>();   // {time, i, j}
        int fresh = 0;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 2) q.add(new int[]{0, i, j});
                else if (grid[i][j] == 1) fresh++;
            }
        }
        int[][] dir = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
        int t = 0;
        while (q.size() > 0) {
            int[] rem = q.poll();
            int tm = rem[0];
            int i = rem[1];
            int j = rem[2];
            if (vis[i][j] == true) continue;   // mark on POP: duplicates are skipped here
            vis[i][j] = true;
            t = Math.max(t, tm);
            if (grid[i][j] == 1) fresh--;
            for (int k = 0; k < 4; k++) {
                int newi = i + dir[k][0];
                int newj = j + dir[k][1];
                if (isPossibleToadd(newi, newj, grid, vis, n, m)) {
                    q.add(new int[]{tm + 1, newi, newj});
                }
            }
        }
        return fresh == 0 ? t : -1;
    }
}
```

### The logic

- **Multi-source BFS:** all rotten oranges go into the queue at time 0. Each BFS level is one minute, and BFS gives the earliest minute each orange rots.
- `fresh` counts fresh oranges and goes down by 1 for every orange that rots. At the end, return the max time if `fresh == 0`, otherwise `-1`.
- **Rule of thumb:** for time or shortest-distance questions use BFS; when only reachability matters, DFS is usually simpler.

![The logic: multi-source BFS, one level per minute](svgs/q6_logic.svg)

### Mark on pop vs mark on push

- **Mark on pop** (the first version): a cell can be pushed by two neighbours before it is popped.
  - The duplicate is skipped later by `if(vis[i][j]) continue`, so the answer is still correct (tested 800/800).
  - It just does extra work: on a 60×60 grid that is 7081 pushes vs 3600, about 2×, not an exponential blow-up.
- **Mark on push:** set `vis` and do `fresh--` the moment a cell is pushed. Each cell then enters the queue exactly once.
  - Mark the starting rotten oranges as visited too.
  - The helper only accepts fresh cells (`grid == 1`).

![Mark on pop vs mark on push](svgs/q6_dup.svg)

### Dry run

![Rotting oranges dry run on 5x5](svgs/q6_dry.svg)

### Time and space complexity

- **Time:** `O(n · m)`. One pass to find the rotten and fresh oranges, then every cell enters the queue at most once and checks 4 neighbours.
- **Space:** `O(n · m)` for the queue and `vis`. Changing the grid in place (1 → 2) removes `vis`, but the queue is still `O(n · m)`.

![Rotting oranges edge cases](svgs/q6edge_cases.svg)

---

# Q7. Is Graph Bipartite? (LeetCode 785)

### Problem description

There is an **undirected** graph with `n` nodes, where each node is numbered between `0` and `n - 1`. You are given a 2D array `graph`, where `graph[u]` is an array of nodes that node `u` is adjacent to. More formally, for each `v` in `graph[u]`, there is an undirected edge between node `u` and node `v`. The graph has the following properties:
- There are no self-edges (`graph[u]` does not contain `u`).
- There are no parallel edges (`graph[u]` does not contain duplicate values).
- If `v` is in `graph[u]`, then `u` is in `graph[v]` (the graph is undirected).
- The graph may not be connected, meaning there may be two nodes `u` and `v` such that there is no path between them.

A graph is **bipartite** if the nodes can be partitioned into two independent sets `A` and `B` such that **every** edge in the graph connects a node in set `A` and a node in set `B`.

Return `true` *if and only if it is bipartite*.

### Constraints

- `graph.length == n`, `1 <= n <= 100`
- `0 <= graph[u].length < n`, `0 <= graph[u][i] <= n - 1`
- No self-edges and no parallel edges; the graph is undirected.

### Examples

- **Example 1:** `graph = [[1,2,3],[0,2],[0,1,3],[0,2]]` → `false`
- **Example 2:** `graph = [[1,3],[0,2],[1,3],[0,2]]` → `true`. The sets are `{0, 2}` and `{1, 3}`.

![Is graph bipartite: what it asks](svgs/q7_ask.svg)

### Java code — BFS 2-colouring

```java
class Solution {
    public class pair {
        int v, color;
        pair(int v, int color) {
            this.v = v;
            this.color = color;
        }
    }

    public boolean isBipartite(int[][] graph) {
        int[] vis = new int[graph.length];
        for (int v = 0; v < graph.length; v++) {
            if (vis[v] == 0) {
                boolean isbipartite = traverse(graph, vis, v);
                if (isbipartite == false)
                    return false;
            }
        }
        return true;
    }

    public boolean traverse(int[][] graph, int[] vis, int v) {
        LinkedList<pair> q = new LinkedList<>();
        q.addLast(new pair(v, 1));
        while (q.size() > 0) {
            pair p = q.removeFirst();
            if (vis[p.v] != 0) {
                int old_color = vis[p.v];
                int new_color = p.color;
                if (old_color == new_color) continue;
                else return false;
            }
            vis[p.v] = p.color;
            for (int i = 0; i < graph[p.v].length; i++) {
                if (vis[graph[p.v][i]] == 0)
                    q.addLast(new pair(graph[p.v][i], -1 * p.color));
            }
        }
        return true;
    }
}
```

### Java code — DFS 2-colouring

```java
class Solution {
    public boolean isBipartite(int[][] graph) {
        int[] vis = new int[graph.length];
        for (int v = 0; v < graph.length; v++) {
            if (vis[v] == 0) {
                boolean isbipartite = traverseDFS(graph, vis, v, 1);
                if (isbipartite == false)
                    return false;
            }
        }
        return true;
    }

    public boolean traverseDFS(int[][] graph, int[] vis, int v, int color) {
        vis[v] = color;
        for (var nbr : graph[v]) {
            if (vis[nbr] == 0) {
                boolean isbip = traverseDFS(graph, vis, nbr, -1 * color);
                if (isbip == false) return false;
            } else {
                int oldcolor = vis[nbr];
                int newcolor = -1 * color;
                if (oldcolor != newcolor) return false;
            }
        }
        return true;
    }
}
```

### The logic

- **2-colouring:**
  - start an uncoloured node with `+1`;
  - every uncoloured neighbour gets `-1 × colour`;
  - an already-coloured node must have the colour the queue says, otherwise the graph is not bipartite.
- Using `+1` and `-1` leaves `0` free to mean "not coloured yet".
- Odd cycles (a triangle, a 5-cycle, …) can never be 2-coloured.
- The graph may be disconnected, so the outer loop starts a new colouring from every uncoloured node.

![The logic: BFS 2-colouring](svgs/q7_logic.svg)

### Dry run

![Is graph bipartite dry run on 8 nodes](svgs/q7_dry.svg)

### Time and space complexity

- **Time:** `O(V + E)`. Each node and edge is processed a constant number of times.
- **Space:** `O(V)` for `vis`, plus `O(V)` for the queue or the recursion.

![Is graph bipartite edge cases](svgs/q7edge_cases.svg)

---

# Q8. Bus Routes (LeetCode 815)

### Problem description

You are given an array `routes` representing bus routes, where `routes[i]` is a bus route that the `i`th bus repeats forever. For example, if `routes[0] = [1, 5, 7]`, the `0`th bus travels in the sequence `1 -> 5 -> 7 -> 1 -> 5 -> 7 -> 1 -> ...` forever.

You will start at the bus stop `source` (you are not on any bus initially), and you want to go to the bus stop `target`. You can travel between bus stops by buses only.

Return *the least number of buses you must take to travel from* `source` *to* `target`. Return `-1` if it is not possible.

### Constraints

- `1 <= routes.length <= 500`
- `1 <= routes[i].length <= 10^5`, and all the values of `routes[i]` are unique.
- `sum(routes[i].length) <= 10^5`
- `0 <= routes[i][j] < 10^6`
- `0 <= source, target < 10^6`

### Examples

- **Example 1:** `routes = [[1,2,7],[3,6,7]]`, `source = 1`, `target = 6` → `2`. Take bus 0 to stop 7, then bus 1 to stop 6.
- **Example 2:** `routes = [[7,12],[4,5,15],[6],[15,19],[9,12,13]]`, `source = 15`, `target = 12` → `-1`

![Bus routes: what it asks](svgs/q8_ask.svg)

### Java code

```java
class Solution {
    public int numBusesToDestination(int[][] routes, int source, int target) {
        if (source == target) return 0;

        int n = routes.length;
        Map<Integer, List<Integer>> stopToBuses = new HashMap<>();
        for (int bus = 0; bus < n; bus++) {
            for (int stop : routes[bus]) {
                stopToBuses.computeIfAbsent(stop, k -> new ArrayList<>()).add(bus);
            }
        }

        boolean[] visitedBus = new boolean[n];
        Queue<Integer> q = new LinkedList<>();

        // Start with every bus that visits `source`
        for (int bus : stopToBuses.getOrDefault(source, new ArrayList<>())) {
            visitedBus[bus] = true;
            q.offer(bus);
        }

        int buses = 1;
        while (!q.isEmpty()) {
            int size = q.size();
            for (int k = 0; k < size; k++) {
                int bus = q.poll();
                for (int stop : routes[bus]) {
                    if (stop == target) return buses;
                    for (int nextBus : stopToBuses.getOrDefault(stop, new ArrayList<>())) {
                        if (!visitedBus[nextBus]) {
                            visitedBus[nextBus] = true;
                            q.offer(nextBus);
                        }
                    }
                }
            }
            buses++;
        }
        return -1;
    }
}
```

### The logic

- Make each **bus** a node, not each stop. Two buses are connected if they share a stop, because you can change buses there.
- `stopToBuses` maps each stop to the buses that visit it.
- **BFS over buses:**
  - level 1 is every bus that passes `source`;
  - each further level is one more bus;
  - the answer is the level of the first bus whose route contains `target`.
- `source == target` needs 0 buses.

![The logic: BFS on buses, not on stops](svgs/q8_logic.svg)

### Dry run

![Bus routes dry run on 6 buses](svgs/q8_dry.svg)

### Time and space complexity

- **Time:** `O(N · M)` to build the map, where `N` is the number of routes and `M` the average route length.
  - Each bus is dequeued once and scans its stops, and each stop's bus list is scanned once per visit.
  - That is `O(N² · M)` in the worst case.
- **Space:** `O(N · M)` for `stopToBuses`, plus `O(N)` for `visitedBus` and the queue.

![Bus routes edge cases](svgs/q8edge_cases.svg)

---

# Q9. Number of Distinct Islands (GFG)

### Problem description

Given a boolean 2D matrix `grid` of size `n * m`, find the number of distinct islands, where a group of connected 1s (horizontally or vertically) forms an island. Two islands are considered to be the same if and only if one island is equal to the other (not rotated or reflected).

### Constraints

- `1 <= n, m <= 500`
- `grid[i][j] == 0` or `grid[i][j] == 1`
- Expected time `O(n · m)`, expected space `O(n · m)`.

### Examples

- **Example 1:** `{{1,1,0,0,0},{1,1,0,0,0},{0,0,0,1,1},{0,0,0,1,1}}` → `1`. The two 2×2 squares are the same shape.
- **Example 2:** `{{1,1,0,1,1},{1,0,0,0,0},{0,0,0,0,1},{1,1,0,1,1}}` → `3`. The bottom-left `1,1` is the same as the top-right `1,1`.

![Number of distinct islands: what it asks](svgs/q9_ask.svg)

### Java code — relative coordinates

```java
class Solution {
    private final int[] delRow = {-1, 0, 1, 0};
    private final int[] delCol = {0, -1, 0, 1};

    private boolean isValid(int i, int j, int n, int m) {
        return i >= 0 && j >= 0 && i < n && j < m;
    }

    private void dfs(int row, int col, int[][] grid, int baseRow, int baseCol, StringBuilder shape) {
        int n = grid.length, m = grid[0].length;

        grid[row][col] = 0;

        shape.append(row - baseRow).append(",").append(col - baseCol).append(" ");

        for (int d = 0; d < 4; d++) {
            int nRow = row + delRow[d];
            int nCol = col + delCol[d];
            if (isValid(nRow, nCol, n, m) && grid[nRow][nCol] == 1) {
                dfs(nRow, nCol, grid, baseRow, baseCol, shape);
            }
        }
    }

    public int countDistinctIslands(int[][] grid) {
        int n = grid.length;
        int m = grid[0].length;
        Set<String> shapes = new HashSet<>();

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 1) {
                    StringBuilder shape = new StringBuilder();
                    dfs(i, j, grid, i, j, shape);
                    shapes.add(shape.toString());
                }
            }
        }
        return shapes.size();
    }
}
```

### The logic (relative coordinates)

- The first cell found of each island (the row-by-row scan finds its top-left part first) is the **base**.
- Store every cell as `(row − baseRow, col − baseCol)` in a string. Two identical shapes in different places give the same string, so the set keeps it once. The answer is the set size.
- The DFS direction order is fixed, so equal shapes produce equal strings.
- No backtrack marker is needed, because the coordinates already pin down the shape.

![The logic: relative coordinates from a base cell](svgs/q9_logic.svg)

### Other versions

**My code — full path string to every cell:**

```java
class Solution {
    int[][] dir = {{0, -1}, {0, 1}, {1, 0}, {-1, 0}};
    char[] dirc = {'L', 'R', 'D', 'U'};
    Set<String> set = new HashSet<>();

    String dfs(int i, int j, int[][] grid, String path) {
        if (i < 0 || i >= grid.length || j < 0 || j >= grid[0].length || grid[i][j] == 0) return path;
        grid[i][j] = 0;
        String stringPath = "";
        for (int k = 0; k < 4; k++) {
            int newi = i + dir[k][0];
            int newj = j + dir[k][1];
            String newpath = path + dirc[k];
            stringPath += dfs(newi, newj, grid, newpath);
        }
        return stringPath;
    }

    public int countDistinctIslands(int[][] grid) {
        int n = grid.length;
        int m = grid[0].length;
        String path = "";
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 1) {
                    set.add(dfs(i, j, grid, path));
                }
            }
        }
        return set.size();
    }
}
```

It is correct (tested 1200/1200). Each returned piece is the whole direction path from the start to a cell, so different shapes give different strings. It builds long strings, though.

**Path signature with a backtrack marker:**

```java
class Solution {
    // Directions: Left, Right, Down, Up
    int[][] dir = {{0, -1}, {0, 1}, {1, 0}, {-1, 0}};
    char[] dirc = {'L', 'R', 'D', 'U'};

    // builds the signature in place (StringBuilder, no copying)
    void dfs(int i, int j, int[][] grid, StringBuilder s) {
        grid[i][j] = 0; // Mark as visited (sink the land)

        for (int k = 0; k < 4; k++) {
            int newi = i + dir[k][0];
            int newj = j + dir[k][1];

            // Check if Valid Move (Within bounds AND is Land)
            if (newi >= 0 && newi < grid.length && newj >= 0 && newj < grid[0].length && grid[newi][newj] == 1) {

                // 1. Add direction to signature (e.g., "R")
                s.append(dirc[k]);

                // 2. Go deeper
                dfs(newi, newj, grid, s);

                // 3. Add Backtracking marker (Crucial for distinct shapes)
                s.append('b');
            }
        }
    }

    public int countDistinctIslands(int[][] grid) {
        int n = grid.length;
        int m = grid[0].length;
        Set<String> distinctIslands = new HashSet<>();

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 1) {
                    StringBuilder signature = new StringBuilder();
                    dfs(i, j, grid, signature);
                    distinctIslands.add(signature.toString());
                }
            }
        }

        return distinctIslands.size();
    }
}
```

- When only the direction letters are recorded, a backtrack marker `'b'` is needed after each return.
- **Example:**
  - island A (start → right → down from the right cell) and island B (start → right, back, then down from the start) both give `"RD"`;
  - with `'b'`, A gives `"RDbb"` and B gives `"RbDb"`.
- `'b'` closes a branch, so it separates a **child** (inside the R branch) from a **sibling** (a new branch after R).

![Path signatures need a backtrack marker](svgs/q9_marker.svg)

**Relative coordinates stored as a list of `(row, col)` pairs in a `Set`** (no string building):

```java
class Solution {
    // Directions: Up, Right, Down, Left
    private final int[] dRow = {-1, 0, 1, 0};
    private final int[] dCol = {0, 1, 0, -1};

    private void dfs(int row, int col, int[][] grid, boolean[][] vis,
                     List<List<Integer>> currentIsland, int baseRow, int baseCol) {

        int n = grid.length;
        int m = grid[0].length;

        vis[row][col] = true;

        // Store relative coordinates directly
        // {row - baseRow, col - baseCol} normalizes the shape to (0,0)
        currentIsland.add(Arrays.asList(row - baseRow, col - baseCol));

        for (int i = 0; i < 4; i++) {
            int nRow = row + dRow[i];
            int nCol = col + dCol[i];

            // Boundary checks and visited checks
            if (nRow >= 0 && nRow < n && nCol >= 0 && nCol < m &&
                grid[nRow][nCol] == 1 && !vis[nRow][nCol]) {

                dfs(nRow, nCol, grid, vis, currentIsland, baseRow, baseCol);
            }
        }
    }

    public int countDistinctIslands(int[][] grid) {
        int n = grid.length;
        int m = grid[0].length;
        boolean[][] vis = new boolean[n][m];

        // A Set of lists of pairs: List.equals/hashCode compare element by element,
        // like C++ set<vector<pair<int,int>>>
        Set<List<List<Integer>>> distinctIslands = new HashSet<>();

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 1 && !vis[i][j]) {
                    List<List<Integer>> island = new ArrayList<>();

                    // Start DFS treating (i, j) as the (0,0) base
                    dfs(i, j, grid, vis, island, i, j);

                    // If this exact sequence of pairs exists, it's discarded (duplicate)
                    distinctIslands.add(island);
                }
            }
        }

        return distinctIslands.size();
    }
}
```

### Dry run

![Number of distinct islands dry run on 6x6](svgs/q9_dry.svg)

### Time and space complexity

- **Time:** `O(n · m)` to visit every cell. Building the signatures adds `O(n · m · log(n·m))` for the hash or set, because of the string or vector length.
- **Space:** `O(n · m)` for the stored signatures and the recursion.

![Number of distinct islands edge cases](svgs/q9edge_cases.svg)

---

# Q10. Surrounded Regions (LeetCode 130)

### Problem description

You are given an `m x n` matrix `board` containing letters `'X'` and `'O'`. Capture the regions that are surrounded:

* **Connect:** A cell is connected to adjacent cells horizontally or vertically.
* **Region:** To form a region, connect every `'O'` cell.
* **Surround:** The region is surrounded with `'X'` cells if you can connect the region with `'X'` cells and none of the region cells are on the edge of the board.

To **capture** a surrounded region, replace all its `'O'`s with `'X'`s. The code below uses the GfG form, `fill(grid)`, which returns the new grid.

### Constraints

- `m == board.length`, `n == board[i].length`
- `1 <= m, n <= 200`
- `board[i][j]` is `'X'` or `'O'`.

### Examples

- **Example 1:** `board = [["X","X","X","X"],["X","O","O","X"],["X","X","O","X"],["X","O","X","X"]]` → `[["X","X","X","X"],["X","X","X","X"],["X","X","X","X"],["X","O","X","X"]]`. The bottom `O` is on the edge, so it is not captured.
- **Example 2:** `board = [["X"]]` → `[["X"]]`

![Surrounded regions: what it asks](svgs/q10_ask.svg)

### Java code — boundary DFS

```java
class Solution {
    int[][] dir = {{0, -1}, {0, 1}, {1, 0}, {-1, 0}};

    boolean isValid(int i, int j, int n, int m) {
        return i >= 0 && i < n && j >= 0 && j < m;
    }

    // Standard DFS just to mark connected 'O's as '#'
    void dfs(int i, int j, char[][] grid, int n, int m) {
        grid[i][j] = '#'; // Mark as "Safe" (connected to boundary)

        for (int k = 0; k < 4; k++) {
            int newi = i + dir[k][0];
            int newj = j + dir[k][1];

            if (isValid(newi, newj, n, m) && grid[newi][newj] == 'O') {
                dfs(newi, newj, grid, n, m);
            }
        }
    }

    public char[][] fill(char[][] grid) {
        int n = grid.length;
        if (n == 0) return grid;
        int m = grid[0].length;

        // Step 1: Check boundaries (Rows)
        for (int i = 0; i < n; i++) {
            if (grid[i][0] == 'O') dfs(i, 0, grid, n, m);         // Left border
            if (grid[i][m - 1] == 'O') dfs(i, m - 1, grid, n, m); // Right border
        }

        // Step 1: Check boundaries (Cols)
        for (int j = 0; j < m; j++) {
            if (grid[0][j] == 'O') dfs(0, j, grid, n, m);         // Top border
            if (grid[n - 1][j] == 'O') dfs(n - 1, j, grid, n, m); // Bottom border
        }

        // Step 2: Post-process the grid
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 'O') {
                    grid[i][j] = 'X'; // Captured! (Was not reached by boundary DFS)
                } else if (grid[i][j] == '#') {
                    grid[i][j] = 'O'; // Restore Safe ones
                }
            }
        }

        return grid;
    }
}
```

### My first (wrong) code

```java
class Solution {
    int[][] dir = {{0, -1}, {0, 1}, {1, 0}, {-1, 0}};
    boolean isValid(int i, int j, int n, int m) {
        if (i >= 0 && i < n && j >= 0 && j < m) return true;
        return false;
    }
    boolean dfs(int i, int j, char[][] grid, boolean[][] vis, int n, int m) {
        if (i == 0 || i == n - 1 || j == 0 || j == m - 1) return false;
        vis[i][j] = true;
        boolean val = true;
        for (int k = 0; k < 4; k++) {
            int newi = i + dir[k][0];
            int newj = j + dir[k][1];

            if (isValid(newi, newj, n, m) == true && vis[newi][newj] == false && grid[newi][newj] == 'O') {

                val = val & dfs(newi, newj, grid, vis, n, m);
            }

        }
        if (val == true) grid[i][j] = 'X';
        return val;
    }
    public char[][] fill(char[][] grid) {
        int n = grid.length;
        int m = grid[0].length;
        boolean[][] vis = new boolean[n][m];

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] == 'O' && !vis[i][j]) {
                    dfs(i, j, grid, vis, n, m);
                }
            }
        }
        return grid;
    }
}
```

- **Partial flipping:**
  - each cell flips to `X` as soon as its **own** DFS branch looks closed (`if (val == true) grid[i][j] = 'X'`);
  - in a "Y"-shaped region, the closed branch B flips before branch C reaches the edge;
  - then A sees `false` and stays `O`, but B has already been wrongly flipped.
- **The rule:** if any cell of a region touches the edge, the **whole** region stays `O`.
- Tested: wrong on 175 of 1200 random boards.

![Why the first attempt was wrong](svgs/q10_wrong.svg)

### The logic (outside in)

1. Start a DFS from every `O` on the **border** (left and right columns, top and bottom rows).
2. That DFS marks every `O` it reaches as `'#'` (safe). Any `O` reachable from the border is not surrounded.
3. **Final sweep:** each remaining `O` becomes `X` (captured), and each `'#'` goes back to `O`.

Because the safe cells are found first, nothing is flipped by mistake. The same idea solves Q5 (Number of Enclaves).

![The logic: boundary DFS then a final sweep](svgs/q10_logic.svg)

### Dry run

![Surrounded regions boundary DFS dry run on 6x6](svgs/q10_dry.svg)

### Time and space complexity

- **Time:** `O(n · m)`. Every cell is visited at most once by the boundary DFS, and once more in the final sweep.
- **Space:** `O(n · m)` recursion stack in the worst case (a board of all `O`).

![Surrounded regions edge cases](svgs/q10edge_cases.svg)

