
## Q1. Get Connected Components of an Undirected Graph

A connected component is a maximal group of vertices in which every vertex can be reached from every other vertex. Return a list of components, with each component containing its vertices.

**Example**
- Input: `V = 9`, edges `0-1, 0-2, 1-2, 3-4, 5-6, 5-7, 6-7, 7-8`
- Output: `[[0, 1, 2], [3, 4], [5, 6, 7, 8]]` (3 components)

**Constraints (typical):** `1 ≤ V ≤ 10^5`, `0 ≤ E ≤ 10^5`, undirected graph given as an adjacency list.

![Connected components: what it asks](svgs/d1_ask.svg)

### Java DFS

```java
static void visit(List<List<Integer>> graph, int v, boolean[] vis,List<Integer> component) {
        if (vis[v]) return;
        vis[v] = true;
        component.add(v);
        for (int nbr : graph.get(v)) {
            visit(graph, nbr, vis, component);
        }
    }

    static List<List<Integer>> componentsDfs(List<List<Integer>> graph) {
        boolean[] vis = new boolean[graph.size()];
        List<List<Integer>> result = new ArrayList<>();
        for (int v = 0; v < graph.size(); v++) {
            if (!vis[v]) {
                List<Integer> component = new ArrayList<>();
                visit(graph, v, vis, component);
                result.add(component);
            }
        }
        return result;
    }
```

![Q1 DFS dry run](svgs/d1_dry.svg)

      
 

 ## BFS way

```java
static List<List<Integer>> components(List<List<Integer>> graph) {
    boolean[] visited = new boolean[graph.size()];
    List<List<Integer>> answer = new ArrayList<>();

    for (int start = 0; start < graph.size(); start++) {
        if (visited[start]) continue;

        List<Integer> component = new ArrayList<>();
        Queue<Integer> queue = new ArrayDeque<>();
        visited[start] = true;
        queue.offer(start);

        while (!queue.isEmpty()) {
            int u = queue.poll();
            component.add(u);
            for (int v : graph.get(u)) {
                if (!visited[v]) {
                    visited[v] = true;
                    queue.offer(v);
                }
            }
        }
        answer.add(component);
    }
    return answer;
}
```

![Q1 BFS dry run](svgs/d1_bfs.svg)

- Number of components: `answer.size()`
- Time: $O(V+E)$
- Space: $O(V)$ excluding the returned output

![Q1 edge cases](svgs/d1edge_cases.svg)



#  Q2. Count Islands in a Binary Grid



A cell containing `1` is land and `0` is water. Connected land cells form one island.

```text
1 1 0 0 0
0 1 0 0 1
1 0 0 1 1
0 0 0 0 0
```

**Output:** `3` with 4-direction adjacency, `2` with 8-direction adjacency (the lecture code below uses 8).

**Constraints (typical):** `1 ≤ R, C ≤ 500`, `grid[i][j]` is `0` or `1`.

![Count islands: 4 vs 8 directions](svgs/d2_ask.svg)

The key conversion is:

- land cell → graph vertex
- allowed move → graph edge
- island → connected component

Now the familiar connected-components pattern applies: scan every cell; whenever an unvisited land cell is found, increment the answer and traverse its complete component.

## Approach 1 — DFS

The lecture implementation explores all eight surrounding positions. If a problem specifies only horizontal/vertical adjacency, replace the direction arrays with the four cardinal moves.

```java
static final int[] DR = {-1,-1,-1, 0,0, 1,1,1};
static final int[] DC = {-1, 0, 1,-1,1,-1,0,1};

static int countIslands(int[][] grid) {
    int rows = grid.length;
    int cols = grid[0].length;
    boolean[][] visited = new boolean[rows][cols];
    int islands = 0;

    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            if (grid[r][c] == 1 && !visited[r][c]) {
                islands++;
                dfs(grid, r, c, visited);
            }
        }
    }
    return islands;
}

static void dfs(int[][] grid, int r, int c, boolean[][] visited) {
    visited[r][c] = true;

    for (int k = 0; k < DR.length; k++) {
        int nr = r + DR[k];
        int nc = c + DC[k];
        if (inside(grid, nr, nc)
                && grid[nr][nc] == 1
                && !visited[nr][nc]) {
            dfs(grid, nr, nc, visited);
        }
    }
}

static boolean inside(int[][] grid, int r, int c) {
    return r >= 0 && r < grid.length && c >= 0 && c < grid[0].length;
}
```

![Q2 DFS dry run on a 6 × 7 grid](svgs/d2_dry.svg)

## Approach 2 — BFS

Use a queue instead of recursion. This has the same asymptotic complexity and avoids a stack overflow on a very large island.

- Time: $O(RC)$
- Space: $O(RC)$ in the worst case

## Important modelling decision

Always read the adjacency rule:

- 4-direction: up, down, left, right
- 8-direction: also includes diagonals

The same matrix can have a different island count under these two definitions.

![Q2 edge cases](svgs/d2edge_cases.svg)

---

 
  # Q3. Is the Graph Connected?

An undirected graph is connected when every vertex is reachable from every other vertex. Use the same component traversal and return `true` exactly when the number of components is one.

Alternatively, run DFS from one vertex and check whether every vertex was visited. If using the outer-loop approach, finding a second unvisited starting vertex is enough to return `false`: it starts a second component. This refers to a second **outer-loop DFS start**, not to the recursive calls within the first traversal. Here an empty graph returns `false`.

**Example**
- edges `0-1, 0-2, 1-2, 2-3, 3-4` → `true`
- edges `0-1, 0-2, 1-2, 3-4` → `false`

**Constraints (typical):** `0 ≤ V ≤ 10^5`, `0 ≤ E ≤ 10^5`.

![Is the graph connected?](svgs/d3_ask.svg)

### Java

```java
static boolean isConnected(List<List<Integer>> graph) {
        return componentsDfs(graph).size() == 1;
    }
```

It uses the DFS component function from Q1.

![Q3 edge cases](svgs/d3edge_cases.svg)

# Q4. Perfect Friends: Pairs from Different Components

There are `n` students with IDs `0` through `n - 1`. The next `k` pairs describe students belonging to the same club. Build an undirected graph by adding each pair in both directions. Students connected directly or indirectly belong to the same group. Count unordered pairs of students from different groups.

The input uses `n` on the first line, `k` on the second, then `k` lines containing two student IDs. The code only needs neighbours; no edge weight is required.

You need to find how many ways we can form a pair of students from different clubs.

```text
7
5
0 1
2 3
4 5
5 6
4 6
```

Output:

```text
16
```

The components are `[[0,1],[2,3],[4,5,6]]`, with sizes `2,2,3`.

**Constraints (typical):** `1 ≤ n ≤ 10^5`, `0 ≤ k ≤ 10^5`, `0 ≤ id < n`. The answer can exceed `int`, so use `long`.

![Perfect friends: what it asks](svgs/d4_ask.svg)


No of pairs of students from different components = 2 * 2 + 2 * 3 + 2 * 3 = 4 + 6 + 6 = 16


Students `0` and `1` can each pair with `2,3,4,5,6`, giving `10` pairs. Students `2` and `3` can each pair with `4,5,6`, giving another `6`. Reversing a pair does not create a new pair.

### Approach 1: Multiply the sizes of each pair of components

If component sizes are `s0, s1, ..., s(c-1)`, then:

`answer = Σ si × sj` over every `i < j` `= 2×2 + 2×3 + 2×3 = 16`.

First collect all components using DFS. For every component index `i`, loop through `j = i + 1` onward and add the product of their sizes. The `j > i` condition prevents counting the same unordered pair twice.

For five components, there are `5 choose 2 = 10` component pairs: `C1C2, C1C3, C1C4, C1C5, C2C3, C2C4, C2C5, C3C4, C3C5, C4C5`. For the drawn component sizes `3,2,4,5,3`, `C1C2` contributes `3*2 = 6`, while `C1C3` contributes `3*4 = 12`. Each product counts student pairs, not just the choice of clubs.

The pair-counting phase takes `O(c²)` time, where `c` is the number of components. Including graph traversal, total time is `O(V + E + c²)`.

### Java

```java
static long pairsByComponents(List<List<Integer>> components) {
        long pairs = 0;
        for (int i = 0; i < components.size(); i++) {
            for (int j = i + 1; j < components.size(); j++) {
                pairs += (long) components.get(i).size() * components.get(j).size();
            }
        }
        return pairs;
    }
```

Pass the components returned by the DFS component function to these methods.

### Approach 2: Count each component against all remaining students

Track the number of vertices in previously processed components. For each new component:

- `current` = size of the component just visited
- `remaining = n - previous - current`
- `pairs += current * remaining`
- `previous += current`

The handwritten counter-based implementation increments a shared `visited` count during DFS and resets that count to zero after each component. Returning the component size from DFS expresses the same counting logic without a shared counter. Use `long` in Java and `long long` in C++ for the pair total and products.

For `{0,1}`, `{2,3}`, `{4,5,6}` with `n = 7`: `2×5 + 2×3 + 3×0 = 16`.

![Approach 2 dry run: current × remaining](svgs/d4_count.svg)

For components `{0,1,2,3}`, `{5,6}`, and `{7,8,9}`, only these nine vertices are included: `4*5 + 2*3 = 26`. Between the first two groups, the eight pairs are `(0,5), (0,6), (1,5), (1,6), (2,5), (2,6), (3,5), (3,6)`. If the graph instead declares vertices `0..9`, vertex `4` must also be represented, even if isolated.

For a ten-vertex graph with component sizes `4,3,3`: `4×6 + 3×3 + 3×0 = 33`. This method takes `O(V + E)` time and `O(V)` auxiliary space.

### Q4.1. Follow-up: Print all valid pairs

For each component, take every student in it and pair that student with every student in each later component. The `printPairs` methods below follow this order, matching the four nested loops: component, student, later component, later student. Printing takes `O(V + E + P)` time including component discovery, where `P` is the number of output pairs; `P` can be quadratic.

### Java

```java
static void printPairs(List<List<Integer>> components) {
        for (int i = 0; i < components.size(); i++) {
            for (int u : components.get(i)) {
                for (int j = i + 1; j < components.size(); j++) {
                    for (int v : components.get(j)) {
                        System.out.println(u + " " + v);
                    }
                }
            }
        }
    }
```

![Q4 edge cases](svgs/d4edge_cases.svg)

# Q5. Number of Islands: Zero Is Land, Four Directions

In this version, `0` represents land and `1` represents water. Each cell is connected only to its north, east, west, and south neighbours. Count the groups of connected zeroes. This convention is separate from the earlier `1`-as-land, eight-direction examples.

The grid is an **implicit (virtual) graph**: each land cell is a vertex and each allowed move is an edge. There is no need to build adjacency lists. Although stored as a two-dimensional array, this is a grid representation, not a graph adjacency matrix.

### Input and output

Read the row count, column count, and then the grid rows:

```text
8
8
0 0 1 1 1 1 1 1
0 0 1 1 1 1 1 1
1 1 1 1 1 1 1 0
1 1 0 0 0 1 1 0
1 1 1 1 0 1 1 0
1 1 1 1 0 1 1 0
1 1 1 1 1 1 1 0
1 1 1 1 1 1 1 0
```

```text
3
```

**Constraints (typical):** `1 ≤ m, n ≤ 500`, each cell is `0` or `1`.

![Zero is land, four directions: what it asks](svgs/d5_ask.svg)


### Java program

```java


public class ZeroLandIslands {
   
    static void visitChecked(int[][] grid, boolean[][] vis, int i, int j) {
        vis[i][j] = true;
        int[] dr = {1, -1, 0, 0};
        int[] dc = {0, 0, 1, -1};
        for (int k = 0; k < 4; k++) {
            int r = i + dr[k], c = j + dc[k];
            if (r >= 0 && r < grid.length && c >= 0 && c < grid[0].length
                    && grid[r][c] == 0 && !vis[r][c]) {
                visitChecked(grid, vis, r, c);
            }
        }
    }

     static void visit(int[][] grid, boolean[][] vis, int i, int j) {
        if (i < 0 || i >= grid.length || j < 0 || j >= grid[0].length) return;
        if (grid[i][j] == 1 || vis[i][j]) return;
        vis[i][j] = true;
        visit(grid, vis, i + 1, j);
        visit(grid, vis, i - 1, j);
        visit(grid, vis, i, j + 1);
        visit(grid, vis, i, j - 1);
    }


    static int countIslands(int[][] grid) {
        if (grid.length == 0 || grid[0].length == 0) return 0;
        boolean[][] vis = new boolean[grid.length][grid[0].length];
        int count = 0;
        for (int i = 0; i < grid.length; i++) {
            for (int j = 0; j < grid[0].length; j++) {
                if (grid[i][j] == 0 && !vis[i][j]) {
                    count++;
                    visit(grid, vis, i, j);
                }
            }
        }
        return count;
    }

    static void visitInPlace(int[][] grid, int i, int j) {
        if (i < 0 || i >= grid.length || j < 0 || j >= grid[0].length) return;
        if (grid[i][j] == 1) return;
        grid[i][j] = 1;
        visitInPlace(grid, i + 1, j);
        visitInPlace(grid, i - 1, j);
        visitInPlace(grid, i, j + 1);
        visitInPlace(grid, i, j - 1);
    }

    static int countIslandsInPlace(int[][] grid) {
        if (grid.length == 0 || grid[0].length == 0) return 0;
        int count = 0;
        for (int i = 0; i < grid.length; i++) {
            for (int j = 0; j < grid[0].length; j++) {
                if (grid[i][j] == 0) {
                    count++;
                    visitInPlace(grid, i, j);
                }
            }
        }
        return count;
    }

    public static void main(String[] args) throws Exception {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int m = Integer.parseInt(br.readLine().trim());
        int n = Integer.parseInt(br.readLine().trim());
        int[][] grid = new int[m][n];
        for (int i = 0; i < m; i++) {
            StringTokenizer tokens = new StringTokenizer(br.readLine());
            for (int j = 0; j < n; j++) grid[i][j] = Integer.parseInt(tokens.nextToken());
        }
        System.out.println(countIslands(grid));
    }
}
```

> **Note (tested):** this program uses `BufferedReader`, `InputStreamReader` and `StringTokenizer` but has no imports, so it needs `import java.io.*; import java.util.*;` at the top to compile. With them, `countIslands` and `countIslandsInPlace` passed all tests, and so did `visitChecked`, the variant that checks neighbours before calling.

![Q5 visit() dry run](svgs/d5_dry.svg)

![Q5 edge cases](svgs/d5edge_cases.svg)

# Q6. Number of Islands: One Is Land, Eight Directions

Given a `char` grid where `'1'` is land and `'0'` is water, count the islands when **all eight neighbours** (including diagonals) are adjacent.

**Example**
```text
1 1 1 0 1
1 0 0 0 0
1 1 1 0 1
0 0 0 1 1
```
**Output:** `2`. The left block reaches the bottom-right group through the diagonal `(2,2)–(3,3)`; with 4 directions it would be 3.

**Constraints (typical):** `1 ≤ n, m ≤ 500`, `grid[i][j]` is `'0'` or `'1'`.

![Islands with 8 directions: what it asks](svgs/d6_ask.svg)

### DFS solution (C++)




```cpp

#include <bits/stdc++.h>
using namespace std;

class Solution{
    bool canVisit( vector<vector<char>> &grid,vector<vector<bool>> &vis,int i ,int j){
        int n=grid.size();
        int m=grid[0].size();
        if(i>=0 && i<n && j>=0 && j<m && vis[i][j]==false && grid[i][j]=='1') return true;
        return false;
    }
    void solve (vector<vector<int>> &dir, vector<vector<char>> &grid,vector<vector<bool>> &vis,int i ,int j){
        vis[i][j]=true;
        for(int k=0;k<dir.size();k++){
            int newi=i+dir[k][0];
            int newj=j+dir[k][1];
            if(canVisit(grid,vis,newi,newj)==true){
               solve(dir,grid,vis,newi,newj);
            }
        }
    }
public:
    int numIslands(vector<vector<char>> &grid){
        vector<vector<int>>dir={{-1,0},{1,0},{0,1},{0,-1},{-1,1},{1,-1},{1,1},{-1,-1}};
        vector<vector<bool>> vis(grid.size(),vector<bool>(grid[0].size(),false));
        int cnt=0;
        for(int i=0;i<grid.size();i++){
            for(int j=0;j<grid[0].size();j++){
                if(canVisit(grid,vis,i,j)==true){
                    solve(dir,grid,vis,i,j);
                    cnt++;
                }
            }
        }
        return cnt;
    }
};



```
### Java BFS solution

This uses the same eight-direction rule, scanning the whole 3 × 3 block around each cell, and marks cells before enqueueing. The sample returns two islands.

```java
import java.util.ArrayDeque;
import java.util.Queue;

public class IslandsBfs {
    static boolean isValid(int i, int j, int n, int m) {
        if (i < 0 || i >= n) return false;
        if (j < 0 || j >= m) return false;
        return true;
    }

    static void bfs(int i, int j, boolean[][] vis, char[][] grid) {
        vis[i][j] = true;
        Queue<int[]> q = new ArrayDeque<>();
        q.offer(new int[]{i, j});
        int n = grid.length;
        int m = grid[0].length;
        while (!q.isEmpty()) {
            int[] cell = q.poll();
            int row = cell[0];
            int col = cell[1];
            for (int delRow = -1; delRow <= 1; delRow++) {
                for (int delCol = -1; delCol <= 1; delCol++) {
                    int newRow = row + delRow;
                    int newCol = col + delCol;
                    if (isValid(newRow, newCol, n, m)
                            && grid[newRow][newCol] == '1' && !vis[newRow][newCol]) {
                        vis[newRow][newCol] = true;
                        q.offer(new int[]{newRow, newCol});
                    }
                }
            }
        }
    }

    static int numIslands(char[][] grid) {
        int n = grid.length;
        int m = grid[0].length;
        boolean[][] vis = new boolean[n][m];
        int count = 0;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (!vis[i][j] && grid[i][j] == '1') {
                    count++;
                    bfs(i, j, vis, grid);
                }
            }
        }
        return count;
    }

    public static void main(String[] args) {
        char[][] grid = {
            {'1', '1', '1', '0', '1'},
            {'1', '0', '0', '0', '0'},
            {'1', '1', '1', '0', '1'},
            {'0', '0', '0', '1', '1'}
        };
        System.out.println("The total islands in given grids are: " + numIslands(grid));
    }
}
```

![Q6 BFS dry run](svgs/d6_dry.svg)

![Q6 edge cases](svgs/d6edge_cases.svg)

## BFS and DFS

`dfsOfGraph` returns the DFS order and `bfsOfGraph` the BFS order of **all** vertices, starting a new traversal from every unvisited vertex (so disconnected graphs are covered).

**Example:** edges `0-1, 0-2, 2-3, 2-4, 3-5, 4-5, 5-6` → DFS `[0, 1, 2, 3, 5, 4, 6]`, BFS `[0, 1, 2, 3, 4, 5, 6]`.

> `int vis[V] = {0};` is a variable-length array. GCC accepts it as an extension (it compiled and passed my tests), but it is not standard C++; `vector<int> vis(V, 0)` is the portable form.

### Cpp
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:

	void bfs(int node, vector<int> adj[], int vis[],
	         vector<int> &ans) {

		queue<int> q;

		q.push(node);

		while(!q.empty()) {

			int node = q.front();
			q.pop();

			ans.push_back(node);

			for(auto it : adj[node]) {

				if(!vis[it]) {
					vis[it] = 1;
					q.push(it);
				}
			}
		}

		return;
	}

	void dfs(int node, vector<int> adj[], int vis[],
	         vector<int> &ans) {

		vis[node] = 1;

		ans.push_back(node);

		for(auto it : adj[node]) {

			if(!vis[it]) {

				dfs(it, adj, vis, ans);
			}
		}
	}

public:

	vector<int> dfsOfGraph(int V, vector<int> adj[]) {

		int vis[V] = {0};

		vector<int> ans;

		for(int i=0; i < V; i++) {

			if(vis[i] == 0) {

				dfs(i, adj, vis, ans);
			}
		}

		return ans;
	}

	vector<int> bfsOfGraph(int V, vector<int> adj[]) {

		int vis[V] = {0};

		vector<int> ans;

		for(int i=0; i < V; i++) {

			if(vis[i] == 0) {

                vis[i] = 1;

				bfs(i, adj, vis, ans);
			}
		}

		return ans;
	}
};

```

![DFS vs BFS visiting order](svgs/dt_order.svg)

# Time Complexity: $O(V + E)$ Explained

The complexity $O(V + E)$ is common for both **Breadth-First Search (BFS)** and **Depth-First Search (DFS)** when using an **Adjacency List**.

### 1. The "V" (Vertices)
Every single node in the graph must be visited at least once to determine if it has neighbors or to process its data. 
* In **BFS**, each node is enqueued and dequeued exactly once.
* In **DFS**, each node is visited via one recursive call or stack push.
* **Work done:** $O(V)$.

### 2. The "E" (Edges)
Once you are "at" a node, you look at all its neighbors. In an adjacency list, this means iterating through the list of edges connected to that node.
* For every node you visit, you iterate over its specific edges.
* Over the entire course of the algorithm, **every edge is looked at exactly twice** (once from each end) in an undirected graph, or **exactly once** in a directed graph.
* **Work done:** $O(E)$.

---

### 3. Putting it Together
The total time is the sum of visiting all vertices and traversing all their edges:
$$Total\ Time = O(V) + O(E) = O(V + E)$$

---

### 4. Comparison: Adjacency List vs. Adjacency Matrix
The $O(V + E)$ complexity only holds if you use an **Adjacency List**. If you use an **Adjacency Matrix**, the complexity changes:

| Structure | Time Complexity | Why? |
| :--- | :--- | :--- |
| **Adjacency List** | $O(V + E)$ | You only visit actual existing connections. |
| **Adjacency Matrix** | $O(V^2)$ | For every node ($V$), you must scan an entire row of length $V$ to find neighbors, regardless of how many edges actually exist. |



---

### 5. Simple Analogy: The House Party
Imagine a party where **Vertices ($V$)** are people and **Edges ($E$)** are the handshakes between them.
1. To meet everyone (**BFS/DFS**), you must walk up to every person (**$V$**).
2. To know who everyone knows, you must observe every handshake (**$E$**).
3. If you do both, your "effort" is proportional to the number of people plus the number of handshakes.

---

### Summary for Interviews
> "The complexity is $O(V + E)$ because we visit every vertex exactly once and, for each vertex, we iterate over all its outgoing edges. Summing these up across the entire graph gives us total work proportional to the number of vertices plus the number of edges."

## Iterative DFS with an explicit stack


# Stack Limit in DFS Context

**Stack limit** refers to the maximum depth of the **call stack** that a program can use before it crashes with a `StackOverflowError` (Java) or similar error.

## Why This Matters for DFS

When you use **recursive DFS**, each recursive call:
- Pushes a new frame onto the call stack (storing local variables, return address, etc.)
- That frame stays on the stack until the recursion returns

If your grid is very large (e.g., 10⁴ x 10⁴) and the island is huge and winding, your recursion could go **thousands of levels deep** — one call per cell visited before backtracking.

## The Problem

- Most languages have a **default stack size** (e.g., Java's default thread stack is often ~512KB–1MB)
- Each recursive call consumes some stack space
- Too many nested calls → stack space exhausted → **StackOverflowError**

This is independent of your **heap memory** (where the grid/arrays live) — it's specifically about how deep your function call chain can go.

---



```java
static List<Integer> dfsIterative(int start, List<List<Integer>> graph) {
    boolean[] visited = new boolean[graph.size()];
    Deque<Integer> stack = new ArrayDeque<>();
    List<Integer> order = new ArrayList<>();
    stack.push(start);

    while (!stack.isEmpty()) {
        int u = stack.pop();
        if (visited[u]) continue;

        visited[u] = true;
        order.add(u);

        List<Integer> neighbours = graph.get(u);
        for (int i = neighbours.size() - 1; i >= 0; i--) {
            int v = neighbours.get(i);
            if (!visited[v]) stack.push(v);
        }
    }
    return order;
}
```

![Iterative DFS with an explicit stack](svgs/ds_stack.svg)
# Estimating Stack Usage

 if `m*n` can be up to **10^5**, your recursion could go **10^5 levels deep** in the worst case (e.g., a snake-like island covering the whole grid).

## How to Estimate Stack Frame Size

Each recursive call reserves stack space for:
- Function parameters (e.g., `row`, `col`, `grid` reference, `k`, etc.)
- Local variables declared inside that call
- Return address + saved registers (JVM overhead)

A typical simple recursive method in Java might use roughly **50–200 bytes per frame**, depending on how many parameters/locals you have.

## Rough Math

If one frame ≈ 100 bytes:
`100 bytes × 100,000 calls = 10,000,000 bytes ≈ 9.5 MB`

Java's default thread stack size is often **512 KB to 1 MB** (platform-dependent). So 10^5 recursive calls could **easily exceed** that default limit.

For both approaches:

- Time: $O(V+E)$
- Visited array: $O(V)$
- Recursion/stack: up to $O(V)$

Use iterative DFS when recursion depth could overflow Java's call stack.


#  Q7. Capture Regions Surrounded by `X`


Change an `O` to `X` only if its entire `O` component is surrounded by `X`.

![Capture surrounded regions: what it asks](svgs/d7_ask.svg)

**Example:** `[["X","X","X","X"],["X","O","O","X"],["X","X","O","X"],["X","O","X","X"]]` → `[["X","X","X","X"],["X","X","X","X"],["X","X","X","X"],["X","O","X","X"]]`. The `O` at `(3,1)` touches the border, so it survives.

**Constraints (LeetCode 130):** `1 ≤ m, n ≤ 200`, `board[i][j]` is `'X'` or `'O'`.

Only `O` surrounded by `X` needs to be chnaged to `X`

## Approach 1 — Explore every `O` component separately

For each component, collect all cells and remember whether any touches the border. Flip the collected cells only if none touches the border.

- Correct, but requires repeated bookkeeping for every component.
- Time: $O(RC)$
- Space: $O(RC)$

## Approach 2 — Reverse the question

Instead of proving which cells are surrounded, find the cells that **cannot** be surrounded:

1. Start DFS/BFS from every boundary `O`.
2. Mark every `O` reachable from them as safe.
3. Scan the board:
   - unmarked `O` → `X`
   - marked safe cell → `O`

```java
static void capture(char[][] board) {
    int rows = board.length;
    int cols = board[0].length;

    for (int r = 0; r < rows; r++) {
        markSafe(board, r, 0);
        markSafe(board, r, cols - 1);
    }
    for (int c = 0; c < cols; c++) {
        markSafe(board, 0, c);
        markSafe(board, rows - 1, c);
    }

    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            if (board[r][c] == 'O') board[r][c] = 'X';
            else if (board[r][c] == '#') board[r][c] = 'O';
        }
    }
}

static void markSafe(char[][] board, int r, int c) {
    if (r < 0 || r == board.length || c < 0 || c == board[0].length
            || board[r][c] != 'O') {
        return;
    }
    board[r][c] = '#';
    markSafe(board, r - 1, c);
    markSafe(board, r + 1, c);
    markSafe(board, r, c - 1);
    markSafe(board, r, c + 1);
}
```

![Q7 dry run: mark from the border, then flip](svgs/d7_dry.svg)

- Time: $O(RC)$
- Recursion/queue space: $O(RC)$ worst case

The logic works because a region is uncapturable **if and only if** it is connected to a boundary `O`.

![Q7 edge cases](svgs/d7edge_cases.svg)


#  Q8. How Can We Tell Whether an Undirected Graph Is a Tree?



An undirected graph is a tree exactly when it is:

1. connected, and
2. acyclic.

Equivalent tests for a graph with $V$ vertices include:

$$
\text{connected and }E=V-1.
$$

## Approach 1 — DFS connectivity plus cycle detection

Run DFS from one vertex, reject a back edge to a non-parent, then ensure every vertex was visited.

## Approach 2 — Edge count plus connectivity

If $E\ne V-1$, immediately return false. Then one BFS/DFS is enough to test connectivity.

**Example:** `V = 5`, edges `0-2, 1-2, 2-3, 3-4` → `true`; edges `0-1, 0-2, 1-2, 3-4` (also 4 edges) → `false`, because it is not connected.

**Constraints (typical):** `0 ≤ V ≤ 10^5`, `0 ≤ E ≤ 10^5`.

![Is an undirected graph a tree?](svgs/d8_ask.svg)

```java
static boolean isTree(List<List<Integer>> graph, int undirectedEdges) {
    int n = graph.size();
    if (n == 0 || undirectedEdges != n - 1) return false;

    boolean[] visited = new boolean[n];
    Queue<Integer> queue = new ArrayDeque<>();
    visited[0] = true;
    queue.offer(0);
    int seen = 0;

    while (!queue.isEmpty()) {
        int u = queue.poll();
        seen++;
        for (int v : graph.get(u)) {
            if (!visited[v]) {
                visited[v] = true;
                queue.offer(v);
            }
        }
    }
    return seen == n;
}
```

First check `edges == n - 1`, then check that the BFS sees all `n` vertices.

- Time: $O(V+E)$
- Space: $O(V)$

![Q8 edge cases](svgs/d8edge_cases.svg)

#  Q9. How Do We Detect a Cycle in an Undirected Graph?



In an undirected graph, every edge is stored twice. While DFS goes from `u` to `v`, the adjacency list of `v` naturally contains `u`. That immediate return edge is not a cycle, so DFS remembers the parent.

![Undirected cycle: why the parent is special](svgs/d9_ask.svg)

- DFS path `0 → 1 → 2`. At `2`, neighbour `0` is visited and is not the parent `1`, so there is a cycle.
- "Parent" means the **immediate** parent; any other already-visited neighbour means a cycle.

**Example:** edges `0-1, 1-2, 2-3, 2-4, 3-5, 5-6, 6-7, 7-5` → `true` (cycle `5-6-7`). A tree → `false`.

**Constraints (typical):** `1 ≤ V ≤ 10^5`, `0 ≤ E ≤ 10^5`, no parallel edges.

```java
static boolean hasUndirectedCycle(List<List<Integer>> graph) {
    boolean[] visited = new boolean[graph.size()];
    for (int u = 0; u < graph.size(); u++) {
        if (!visited[u] && dfsCycle(u, -1, graph, visited)) {
            return true;
        }
    }
    return false;
}

static boolean dfsCycle(
        int u, int parent,
        List<List<Integer>> graph,
        boolean[] visited) {

    visited[u] = true;
    for (int v : graph.get(u)) {
        if (!visited[v]) {
            if (dfsCycle(v, u, graph, visited)) return true;
        } else if (v != parent) {
            return true;
        }
    }
    return false;
}
```

![Q9 dfsCycle dry run](svgs/d9_dry.svg)

- Time: $O(V+E)$
- Space: $O(V)$

## Why this test is different for directed graphs

In a directed graph, an edge to any previously visited vertex is not automatically a cycle. Directed DFS needs three states—or a recursion-stack flag—to distinguish an ancestor from a vertex whose exploration has already finished.

### Three-state DFS

- `0`: unvisited.
- `1`: currently active in the recursion stack.
- `2`: finished; all outgoing edges have been explored.

An edge to a state-`1` vertex closes a directed cycle. An edge to a state-`2` vertex does not indicate a cycle. Mark a vertex finished only after exploring all its outgoing edges. Start DFS from every unvisited vertex so that disconnected parts are checked too.

- `state[v] = 0` → vertex `v` has never been visited
- `state[v] = 1` → vertex `v` is currently in the active DFS path
- `state[v] = 2` → DFS of vertex `v` has completely finished

The adjacency list stores only outgoing edges: for `u → v`, add `v` to `graph[u]`. Do not add the reverse edge unless it exists in the directed graph.

### Java

```java
import java.util.List;

class DirectedCycleDetection {
    private boolean dfs(int u, List<List<Integer>> graph, int[] state) {
        state[u] = 1;

        for (int v : graph.get(u)) {
            if (state[v] == 1) return true;
            if (state[v] == 0 && dfs(v, graph, state)) return true;
        }

        state[u] = 2;
        return false;
    }

    public boolean hasDirectedCycle(List<List<Integer>> graph) {
        int[] state = new int[graph.size()];

        for (int u = 0; u < graph.size(); u++) {
            if (state[u] == 0 && dfs(u, graph, state)) return true;
        }

        return false;
    }
}
```

![Directed cycle: three-state DFS](svgs/d9_dir.svg)

| Directed edges | Result | Reason |
| --- | --- | --- |
| `0 → 1`, `1 → 2`, `2 → 0` | `true` | From `2`, vertex `0` is still active. |
| `0 → 1`, `0 → 2`, `2 → 1` | `false` | If `1` is explored first, it is already finished when reached from `2`. |
| `0 → 0` | `true` | A self-loop reaches the currently active vertex. |
| `0 → 1`, `2 → 3`, `3 → 2` | `true` | The outer loop finds the cycle in the separate component. |

- Time: `O(V + E)`.
- Auxiliary space: `O(V)` for the state array and recursion stack.

## Common mistakes

- Check every component, not only vertex `0`.
- Pass the current vertex as the child's parent.
- Do not apply the parent-only rule to directed graphs.
- Parallel edges require care: two edges between the same vertices form a length-two cycle in a multigraph.

![Q9 edge cases](svgs/d9edge_cases.svg)



# Q10. Largest Island: Number of Land Cells

Given a binary matrix where `1` is land, return the number of cells in the **largest** island (4-direction adjacency).

**Example:** `[[1,0,0,1,0],[1,0,1,0,0],[0,0,1,0,1],[1,0,1,1,1],[1,0,1,1,0]]` → `8`.

**Constraints (typical):** `1 ≤ R, C ≤ 500`, cells are `0` or `1`.

DFS returns `1` for the current land cell plus the sizes returned by unvisited land neighbours. The outer scan keeps the largest component size. The code assumes a nonempty rectangular matrix. Time is `O(RC)` and auxiliary space is `O(RC)` for visited marks and the recursion stack.

### Java

```java
public class LargestIsland {
    static int dfs(int[][] matrix, boolean[][] visited, int i, int j, int m, int n) {
        visited[i][j] = true;
        int cs = 1;
        int[] dx = {1, -1, 0, 0};
        int[] dy = {0, 0, 1, -1};
        for (int k = 0; k < 4; k++) {
            int nx = i + dx[k];
            int ny = j + dy[k];
            if (nx >= 0 && nx < m && ny >= 0 && ny < n
                    && matrix[nx][ny] == 1 && !visited[nx][ny]) {
                int subcomponent = dfs(matrix, visited, nx, ny, m, n);
                cs += subcomponent;
            }
        }
        return cs;
    }

    static int largest_island(int[][] matrix) {
        int m = matrix.length;
        int n = matrix[0].length;
        boolean[][] visited = new boolean[m][n];
        int largest = 0;
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (!visited[i][j] && matrix[i][j] == 1) {
                    int size = dfs(matrix, visited, i, j, m, n);
                    if (size > largest) largest = size;
                }
            }
        }
        return largest;
    }

    public static void main(String[] args) {
        int[][] grid = {
            {1, 0, 0, 1, 0},
            {1, 0, 1, 0, 0},
            {0, 0, 1, 0, 1},
            {1, 0, 1, 1, 1},
            {1, 0, 1, 1, 0}
        };
        System.out.println(largest_island(grid));
    }
}
```

![Q10 dry run: DFS returns the island size](svgs/d10_dry.svg)

![Q10 edge cases](svgs/d10edge_cases.svg)

# Q11. Longest Increasing Path Sequence in a Matrix

Move up, down, left, or right only to a strictly larger value. The code marks cells visited and stores the maximum number of further **moves** from each cell in `cache`. A cell with no larger neighbour has cache value zero. The final `+1` converts the best number of moves to the number of cells in the sequence.

For `[[9,9,4],[6,6,8],[2,1,1]]`, one longest sequence is `1 → 2 → 6 → 9`, so the answer is `4`. Strictly increasing moves cannot form a cycle. A neighbour already visited through another completed branch has a reusable cached result.

**Constraints (LeetCode 329):** `1 ≤ m, n ≤ 200`, `0 ≤ matrix[i][j] ≤ 2^31 − 1`.

The visited/cache traversal computes each cell once, so it takes `O(RC)` time and `O(RC)` auxiliary space. The code assumes a nonempty rectangular matrix.

![Longest increasing path: example](svgs/d11_ask.svg)

### Java

```java
public class LongestPathSequence {
    static void dfs(int[][] matrix, boolean[][] visited, int[][] cache,
                    int i, int j, int m, int n) {
        visited[i][j] = true;
        int[] dx = {-1, 1, 0, 0};
        int[] dy = {0, 0, 1, -1};
        int cnt = 0;
        for (int k = 0; k < 4; k++) {
            int nx = i + dx[k];
            int ny = j + dy[k];
            if (nx >= 0 && ny >= 0 && nx < m && ny < n
                    && matrix[nx][ny] > matrix[i][j]) {
                int subProblemCnt = 0;
                if (visited[nx][ny]) {
                    cnt = Math.max(cnt, 1 + cache[nx][ny]);
                } else {
                    dfs(matrix, visited, cache, nx, ny, m, n);
                    cnt = Math.max(cnt, 1 + cache[nx][ny]);
                }
            }
        }
        cache[i][j] = cnt;
        return;
    }

    static int longestPathSequence(int[][] matrix) {
        int m = matrix.length;
        int n = matrix[0].length;
        boolean[][] visited = new boolean[m + 1][n + 1];
        int[][] cache = new int[m + 1][n + 1];
        int ans = 0;
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                dfs(matrix, visited, cache, i, j, m, n);
                ans = Math.max(ans, cache[i][j]);
            }
        }
        return ans + 1;
    }

    public static void main(String[] args) {
        int[][] matrix = {{9, 9, 4}, {6, 6, 8}, {2, 1, 1}};
        System.out.println(longestPathSequence(matrix));
    }
}
```

![Q11 dry run on a 4 × 4 matrix](svgs/d11_dry.svg)

![Q11 edge cases](svgs/d11edge_cases.svg)

# Q12. Number of Closed Islands

**LeetCode:** [1254. Number of Closed Islands](https://leetcode.com/problems/number-of-closed-islands/)

### Problem Description

Given a 2D `grid` consists of `0`s (land) and `1`s (water). An **island** is a maximal 4-directionally connected group of `0`s and a **closed island** is an island totally (all left, top, right, bottom) surrounded by `1`s.

Return the *number of closed islands*.

---

### Examples

#### Example 1:

![Example 1](https://assets.leetcode.com/uploads/2019/10/31/sample_3_1610.png)

```text
Input: grid = [[1,1,1,1,1,1,1,0],[1,0,0,0,0,1,1,0],[1,0,1,0,1,1,1,0],[1,0,0,0,0,1,0,1],[1,1,1,1,1,1,1,0]]
Output: 2
Explanation: 
Islands in gray are closed because they are completely surrounded by water (group of 1s).
```

#### Example 2:

![Example 2](https://assets.leetcode.com/uploads/2019/10/31/sample_4_1610.png)

```text
Input: grid = [[0,0,1,0,0],[0,1,0,1,0],[0,1,1,1,0]]
Output: 1
Explanation: 
No islands in gray are closed because they are not completely surrounded by water.
```

#### Example 3:


```text
Input: grid = [[1,1,1,1,1,1,1],
               [1,0,0,0,0,0,1],
               [1,0,1,1,1,0,1],
               [1,0,1,0,1,0,1],
               [1,0,1,1,1,0,1],
               [1,0,0,0,0,0,1],
               [1,1,1,1,1,1,1]]
Output: 2
```

---

### Constraints

- `1 <= grid.length, grid[0].length <= 100`
- `0 <= grid[i][j] <= 1`

---

### Solution (Java)

```java
class Solution {
    private void dfs1(int[][] grid, int i, int j) {
        if (i < 0 || i >= grid.length || j < 0 || j >= grid[0].length || grid[i][j] == 1 || grid[i][j] == 2)
            return;

        grid[i][j] = 2;
        dfs1(grid, i + 1, j);
        dfs1(grid, i, j + 1);
        dfs1(grid, i - 1, j);
        dfs1(grid, i, j - 1);

    }

    public int closedIsland(int[][] grid) {
        int n = grid.length;
        int m = grid[0].length;
        for (int i = 0; i < n; i++) {
            if (grid[i][0] == 0)
                dfs1(grid, i, 0);

            if (grid[i][m - 1] == 0)
                dfs1(grid, i, m - 1);

        }

        for (int i = 0; i < m; i++) {
            if (grid[0][i] == 0)
                dfs1(grid, 0, i);
            if (grid[n - 1][i] == 0)
                dfs1(grid, n - 1, i);
        }

        int ans = 0;

        for (int i = 1; i < n - 1; i++) {
            for (int j = 1; j < m - 1; j++) {
                if(grid[i][j]==0){
                    dfs1(grid,i,j);
                    ans++;
                }
            }
        }
        return ans;
    }
}
```

![Q12 closed islands dry run](svgs/d12_dry.svg)

![Q12 edge cases](svgs/d12edge_cases.svg)


# Q13. Count Islands With Total Value Divisible by K

**LeetCode:** [3619. Count Islands With Total Value Divisible by K](https://leetcode.com/problems/count-islands-with-total-value-divisible-by-k/)

### Problem Description

You are given an `m x n` matrix `grid` and a positive integer `k`. An **island** is a group of **positive** integers (representing land) that are **4-directionally** connected (horizontally or vertically).

The **total value** of an island is the sum of the values of all cells in the island.

Return the number of islands with a total value **divisible by** `k`.

---

### Examples

#### Example 1:

![Example 1](https://assets.leetcode.com/uploads/2025/03/06/example1griddrawio-1.png)

```text
Input: grid = [[0,2,1,0,0],[0,5,0,0,5],[0,0,1,0,0],[0,1,4,7,0],[0,2,0,0,8]], k = 5
Output: 2
Explanation: 
The grid contains four islands. The islands highlighted in blue have a total value that is divisible by 5, while the islands highlighted in red do not.
```

#### Example 2:

![Example 2](https://assets.leetcode.com/uploads/2025/03/06/example2griddrawio.png)

```text
Input: grid = [[3,0,3,0], [0,3,0,3], [3,0,3,0]], k = 3
Output: 6
Explanation: 
The grid contains six islands, each with a total value that is divisible by 3.
```

---

### Constraints

- `m == grid.length`
- `n == grid[i].length`
- `1 <= m, n <= 1000`
- `1 <= m * n <= 10^5`
- `0 <= grid[i][j] <= 10^6`
- `1 <= k <= 10^6`

---


```java
class Solution {
    private long dfs1(int[][] grid, int i, int j) {
        if (i < 0 || i >= grid.length || j < 0 || j >= grid[0].length || grid[i][j] == 0 || grid[i][j] == -2)
            return 0;

   
        long ans = grid[i][j];
             grid[i][j] = -2;
        ans += dfs1(grid, i + 1, j);
        ans += dfs1(grid, i, j + 1);
        ans += dfs1(grid, i - 1, j);
        ans += dfs1(grid, i, j - 1);
        return ans;
    }

    public int countIslands(int[][] grid, int k) {
        int n = grid.length;
        int m = grid[0].length;
        int ans=0;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (grid[i][j] != 0 && grid[i][j]!=-2) {
                    if (dfs1(grid, i, j) % k == 0)
                        ans++;
                }
            }
        }
        return ans;
    }
}
```

![Q13 dry run on Example 1](svgs/d13_dry.svg)

![Q13 edge cases](svgs/d13edge_cases.svg)
