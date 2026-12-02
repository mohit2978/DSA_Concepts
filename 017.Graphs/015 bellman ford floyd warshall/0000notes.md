# Advanced Graph Algorithms: Bellman-Ford, Floyd-Warshall, DSU, Network Flow & Spanning Trees

---

# 1. Bellman-Ford (single source, negative weights allowed)

### Why Dijkstra fails with a negative edge

![0a dijkstra fail](svgs/0a_dijkstra_fail.svg)

### Why V - 1 passes?

![0b vminus1](svgs/0b_vminus1.svg)

- Relax every edge: `if (dist[u] != INF && dist[u] + w < dist[v]) dist[v] = dist[u] + w`.
- Do it V - 1 times. One more pass that still relaxes means a negative cycle.

## Q1 GFG: Distance from the Source (Bellman-Ford Algorithm)

### Problem Statement
Given a weighted, directed and connected graph of $V$ vertices and $E$ edges, find the shortest distance of all the vertices from the source vertex $S$. If a vertex is unreachable from $S$, mark its distance as $10^8$. If the graph contains a negative weight cycle, then return an array consisting of only one element `-1`.

### Examples
**Example 1:**
```text
Input:
V = 3, edges = [[0, 1, 5], [1, 0, 3], [1, 2, -1], [2, 0, 1]], S = 2
Output:
1 6 0
Explanation:
For vertex 0: Shortest path 2 -> 0 with distance 1.
For vertex 1: Shortest path 2 -> 0 -> 1 with distance 1 + 5 = 6.
For vertex 2: Distance from source 2 is 0.
```

**Example 2 (Negative Weight Cycle):**
```text
Input:
V = 2, edges = [[0, 1, 9], [1, 0, -10]], S = 0
Output:
-1
Explanation:
0 -> 1 (9) -> 0 (-10) gives cycle weight = -1 < 0. Returns [-1].
```

### Constraints
- $1 \le V \le 500$
- $1 \le E \le V \times (V - 1)$
- $-1000 \le \text{weight}_i \le 1000$
- $0 \le S < V$

---

### Java Implementation
```java
import java.util.*;

class Solution {
    static int[] bellmanFord(int V, int[][] edges, int src) {
        int[] dist = new int[V];
        int INF = 100000000; // 10^8 as defined in problem statement
        Arrays.fill(dist, INF);
        dist[src] = 0;

        // Relax all edges V - 1 times
        for (int i = 0; i < V - 1; i++) {
            for (int[] edge : edges) {
                int u = edge[0];
                int v = edge[1];
                int wt = edge[2];

                if (dist[u] != INF && dist[u] + wt < dist[v]) {
                    dist[v] = dist[u] + wt;
                }
            }
        }

        // V-th iteration to detect negative weight cycle
        for (int[] edge : edges) {
            int u = edge[0];
            int v = edge[1];
            int wt = edge[2];

            if (dist[u] != INF && dist[u] + wt < dist[v]) {
                return new int[]{-1}; // Negative cycle exists
            }
        }

        return dist;
    }
}
```

### C++ Implementation
```cpp
#include <vector>
using namespace std;

class Solution {
public:
    vector<int> bellmanFord(int V, vector<vector<int>>& edges, int src) {
        int INF = 100000000; // 10^8
        vector<int> dist(V, INF);
        dist[src] = 0;

        // Relax all edges V - 1 times
        for (int i = 0; i < V - 1; i++) {
            for (const auto& edge : edges) {
                int u = edge[0];
                int v = edge[1];
                int wt = edge[2];

                if (dist[u] != INF && dist[u] + wt < dist[v]) {
                    dist[v] = dist[u] + wt;
                }
            }
        }

        // V-th pass to detect negative weight cycle
        for (const auto& edge : edges) {
            int u = edge[0];
            int v = edge[1];
            int wt = edge[2];

            if (dist[u] != INF && dist[u] + wt < dist[v]) {
                return {-1}; // Negative cycle detected
            }
        }

        return dist;
    }
};
```

### Dry runs

#### Dry run: 6 nodes, 11 directed edges (some negative), source 0

![1a bf big](svgs/1a_bf_big.svg)

#### Dry run: a negative cycle is found in the V-th pass

![1b bf cycle](svgs/1b_bf_cycle.svg)

### Edge cases

![1edge cases](svgs/1edge_cases.svg)

### Time and space complexity

![1t tc](svgs/1t_tc.svg)

---

## Q2 LeetCode 1627: Graph Connectivity With Threshold

### Problem Statement
We have $n$ cities labeled from $1$ to $n$. Two different cities with labels $x$ and $y$ are directly connected by a bidirectional road if and only if $x$ and $y$ share a common divisor greater than `threshold` ($\gcd(x, y) > \text{threshold}$).

You are given an integer $n$, an integer `threshold`, and an array `queries` where $\text{queries}[i] = [a_i, b_i]$. Return an array `ans` of booleans where $\text{ans}[i]$ is `true` if there is a path between $a_i$ and $b_i$, or `false` otherwise.

### Examples
**Example 1:**
```text
Input: n = 6, threshold = 2, queries = [[1,4],[2,5],[3,6],[1,2],[3,2]]
Output: [false, false, true, false, false]
Explanation:
Common divisors > 2:
- 3 and 6 have gcd(3, 6) = 3 > 2 -> connected.
- 1, 2, 4, 5 share no gcd > 2.
```

**Example 2:**
```text
Input: n = 6, threshold = 0, queries = [[4,5],[3,4],[3,2],[2,6],[1,3]]
Output: [true, true, true, true, true]
Explanation: Since threshold = 0, any gcd > 0 connects vertices. Since gcd(x, y) >= 1 for all pairs, all vertices 1..6 are connected through 1.
```

### Constraints
- $2 \le n \le 10^4$
- $0 \le \text{threshold} \le n$
- $1 \le \text{queries.length} \le 10^5$
- $\text{queries}[i].\text{length} == 2$
- $1 \le a_i, b_i \le n$, $a_i \neq b_i$

---

### Explanation

#### Why join multiples, not pairs?

![2b why](svgs/2b_why.svg)

### Java Implementation
```java
import java.util.*;

class Solution {
    public static class DSU {
        private int[] parent;
        private int[] rank;

        public DSU(int n) {
            parent = new int[n + 1];
            rank = new int[n + 1];
            for (int i = 0; i <= n; i++) {
                parent[i] = i;
                rank[i] = 0;
            }
        }

        public int find(int u) {
            if (parent[u] == u) return u;
            return parent[u] = find(parent[u]); // Path compression
        }

        public void union(int u, int v) {
            int rootU = find(u);
            int rootV = find(v);
            if (rootU != rootV) {
                // Union by rank
                if (rank[rootU] < rank[rootV]) {
                    parent[rootU] = rootV;
                } else if (rank[rootU] > rank[rootV]) {
                    parent[rootV] = rootU;
                } else {
                    parent[rootV] = rootU;
                    rank[rootU]++;
                }
            }
        }
    }

    public List<Boolean> areConnected(int n, int threshold, int[][] queries) {
        DSU dsu = new DSU(n);

        // Sieve-like union of multiples for all divisors > threshold
        for (int i = threshold + 1; i <= n; i++) {
            for (int m = 2 * i; m <= n; m += i) {
                dsu.union(i, m);
            }
        }

        List<Boolean> ans = new ArrayList<>(queries.length);
        for (int[] q : queries) {
            ans.add(dsu.find(q[0]) == dsu.find(q[1]));
        }
        return ans;
    }
}
```

### C++ Implementation
```cpp
#include <vector>
#include <numeric>
using namespace std;

class DSU {
private:
    vector<int> parent;
    vector<int> rank;

public:
    DSU(int n) : parent(n + 1), rank(n + 1, 0) {
        iota(parent.begin(), parent.end(), 0);
    }

    int find(int u) {
        if (parent[u] == u) return u;
        return parent[u] = find(parent[u]);
    }

    void unite(int u, int v) {
        int rootU = find(u);
        int rootV = find(v);
        if (rootU != rootV) {
            if (rank[rootU] < rank[rootV]) {
                parent[rootU] = rootV;
            } else if (rank[rootU] > rank[rootV]) {
                parent[rootV] = rootU;
            } else {
                parent[rootV] = rootU;
                rank[rootU]++;
            }
        }
    }
};

class Solution {
public:
    vector<bool> areConnected(int n, int threshold, vector<vector<int>>& queries) {
        DSU dsu(n);

        // Connect multiples for each common factor > threshold
        for (int i = threshold + 1; i <= n; i++) {
            for (int m = 2 * i; m <= n; m += i) {
                dsu.unite(i, m);
            }
        }

        vector<bool> result;
        result.reserve(queries.size());
        for (const auto& q : queries) {
            result.push_back(dsu.find(q[0]) == dsu.find(q[1]));
        }
        return result;
    }
};
```

### Dry runs

#### Dry run: n = 12, threshold = 2

![2a dsu](svgs/2a_dsu.svg)

### Edge cases

![2edge cases](svgs/2edge_cases.svg)

### Time and space complexity

![2t tc](svgs/2t_tc.svg)

---

# 2. Floyd-Warshall (all pairs shortest path)

- `dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])` with **k as the outermost loop**.
- Use it when V <= 400.

## Q3 GFG: Floyd Warshall / Shortest Distance

### Problem Statement
The problem is to find the shortest distances between every pair of vertices in a given edge-weighted directed graph. The graph is represented as an adjacency matrix `matrix` of size $n \times n$. `matrix[i][j]` denotes the weight of the edge from $i$ to $j$. If there is no edge from vertex $i$ to vertex $j$, `matrix[i][j]` is `-1`.
Do the changes **in-place**.

### Examples
**Example 1:**
```text
Input: matrix = [
  [0, 25],
  [-1, 0]
]
Output: [
  [0, 25],
  [-1, 0]
]
```

**Example 2:**
```text
Input: matrix = [
  [0, 1, 43],
  [1, 0, 6],
  [-1, -1, 0]
]
Output: [
  [0, 1, 7],
  [1, 0, 6],
  [-1, -1, 0]
]
```

### Constraints
- $1 \le n \le 100$
- $-1 \le \text{matrix}[i][j] \le 1000$

---

### Explanation

#### Why k must be the OUTER loop

![3b korder](svgs/3b_korder.svg)

### Java Implementation
```java
class Solution {
    public void shortest_distance(int[][] matrix) {
        int n = matrix.length;
        int INF = (int) 1e9;

        // Step 1: Pre-process - convert -1 (no edge) to INF, except diagonal
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (matrix[i][j] == -1) {
                    matrix[i][j] = INF;
                }
            }
        }

        // Step 2: Floyd-Warshall 3-nested loops with k as intermediate vertex
        for (int k = 0; k < n; k++) {
            for (int i = 0; i < n; i++) {
                for (int j = 0; j < n; j++) {
                    if (matrix[i][k] != INF && matrix[k][j] != INF) {
                        matrix[i][j] = Math.min(matrix[i][j], matrix[i][k] + matrix[k][j]);
                    }
                }
            }
        }

        // Step 3: Post-process - convert INF back to -1
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (matrix[i][j] == INF) {
                    matrix[i][j] = -1;
                }
            }
        }
    }
}
```

### C++ Implementation
```cpp
#include <vector>
#include <algorithm>
using namespace std;

class Solution {
public:
    void shortest_distance(vector<vector<int>>& matrix) {
        int n = matrix.size();
        int INF = 1e9;

        // Pre-process: replace -1 with INF
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (matrix[i][j] == -1) {
                    matrix[i][j] = INF;
                }
            }
        }

        // Floyd-Warshall DP
        for (int k = 0; k < n; k++) {
            for (int i = 0; i < n; i++) {
                for (int j = 0; j < n; j++) {
                    if (matrix[i][k] != INF && matrix[k][j] != INF) {
                        matrix[i][j] = min(matrix[i][j], matrix[i][k] + matrix[k][j]);
                    }
                }
            }
        }

        // Post-process: replace INF with -1
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (matrix[i][j] == INF) {
                    matrix[i][j] = -1;
                }
            }
        }
    }
};
```

### Dry runs

#### Dry run: 5 nodes, directed (the k-loop)

![3a fw](svgs/3a_fw.svg)

### Edge cases

![3edge cases](svgs/3edge_cases.svg)

### Time and space complexity

![3t tc](svgs/3t_tc.svg)

---

# 3. Network Flow: Ford-Fulkerson (Edmonds-Karp)

### Core Concepts Explained in Simple Plain English

Imagine a city's water pipe network where water flows from a **Water Tank (Source $S$)** to a **City Tap (Sink $T$)**.

---

#### 1. Flow Network (The Pipes and Capacities)
- **Source ($S$)**: The starting vertex that generates the flow (water reservoir).
- **Sink ($T$)**: The destination vertex where all the flow collects (city drain/tap).
- **Capacity $c(u, v)$**: The maximum amount of water that pipe $(u, v)$ can physically carry per second.
- **Current Flow $f(u, v)$**: The actual amount of water currently flowing through that pipe.
- **Two Golden Rules**:
  1. **Capacity Limit**: You can never pump more water than the pipe's capacity ($0 \le f(u, v) \le c(u, v)$).
  2. **Flow Conservation**: For every intermediate junction (any node other than Source and Sink), the **total water entering = total water leaving**. No water can leak or magically appear in between.

---

#### 2. Residual Graph (`rGraph` — The "Remaining Opportunities" Map)
As we push water through pipes, we need a scratchpad to know **what more can be done**. This scratchpad is called the **Residual Graph**:
1. **Forward Capacity (`rGraph[u][v] = Capacity - Current Flow`)**:
   - *Plain English*: **"How much MORE water can I still push forward through this pipe?"**
   - *Example*: If a pipe has a capacity of $10$ and currently carries $6$ units of water, you can still push $10 - 6 = 4$ more units forward.
2. **Backward / Reverse Capacity (`rGraph[v][u] = Current Flow`)**:
   - *Plain English*: **"How much water did I send that I can CANCEL or REDIRECT backwards if I change my mind later?"**
   - *Example*: Because we sent $6$ units from $u \to v$, we now have the option to cancel up to $6$ units and divert them elsewhere.

---

#### 3. Augmenting Path (Finding an Open Route)
- An **Augmenting Path** is simply any path from Source $S$ to Sink $T$ in the residual graph where every pipe on the path has **unused capacity** (`rGraph[u][v] > 0`).
- If you can still find an augmenting path from $S$ to $T$, it means you can push more water through the network!

---

#### 4. Bottleneck Capacity ($\Delta$ — The Weakest Link)
- If a route consists of 3 pipes in a row with remaining capacities $10$, $3$, and $8$, how much water can you actually send down this route?
- Only $3$ units! The narrowest pipe determines the limit for the entire path:
  $$\Delta = \min(\text{remaining capacities along the path})$$

---

#### 5. Flow Update (Adjusting the Remaining Capacities)
Once an augmenting path with bottleneck $\Delta$ is found:
- **Forward edges on path**: `rGraph[u][v] = rGraph[u][v] - Δ` (we used up $\Delta$ units of forward room).
- **Reverse edges on path**: `rGraph[v][u] = rGraph[v][v] + Δ` (we created an option to cancel $\Delta$ units in the future).
- **Total Flow**: `maxFlow += Δ`.

---

#### 6. Why Reverse Edges Are Essential (The "Undo / Regret" Mechanism)

> [!TIP]
> **Why do we need reverse edges?**  
> Because the algorithm makes greedy choices. If it makes a "bad" initial choice that hogs a pipe, **reverse edges give it the ability to UNDO that choice** and reroute the flow to find the true global maximum!

---

## Q4 GFG: Find Maximum Flow / Ford-Fulkerson

### Problem Statement
Given a graph with $N$ vertices numbered $1$ to $N$ and $M$ edges. The source vertex is $1$ and the sink vertex is $N$. Find the maximum flow from the source to the sink.

### Examples
**Example 1:**
```text
Input:
N = 5, M = 4
Edges = [[1, 2, 1], [3, 2, 2], [4, 2, 3], [2, 5, 5]]
Output: 1
Explanation: 
Path 1 -> 2 -> 5 has bottleneck min(1, 5) = 1.
Total Max Flow = 1.
```

### Constraints
- $1 \le N \le 100$
- $1 \le M \le 1000$
- $1 \le u, v \le N$
- $1 \le \text{capacity} \le 1000$

---

### Explanation

#### Flow network vs residual graph (one pipe)

![4a residual](svgs/4a_residual.svg)

#### Why reverse (undo) edges are needed

![4b bridge](svgs/4b_bridge.svg)

#### The algorithm in 4 lines

![4d steps](svgs/4d_steps.svg)

### Java Implementation (Edmonds-Karp using BFS)
```java
import java.util.*;

class Solution {
    private boolean bfs(int[][] rGraph, int s, int t, int[] parent, int n) {
        boolean[] visited = new boolean[n + 1];
        Queue<Integer> queue = new LinkedList<>();
        queue.add(s);
        visited[s] = true;
        parent[s] = -1;

        while (!queue.isEmpty()) {
            int u = queue.poll();

            for (int v = 1; v <= n; v++) {
                if (!visited[v] && rGraph[u][v] > 0) {
                    parent[v] = u;
                    visited[v] = true;
                    if (v == t) return true;
                    queue.add(v);
                }
            }
        }
        return false;
    }

    public int findMaxFlow(int N, int M, ArrayList<ArrayList<Integer>> Edges) {
        int[][] rGraph = new int[N + 1][N + 1];

        // Build residual graph with parallel edges handling
        for (ArrayList<Integer> edge : Edges) {
            int u = edge.get(0);
            int v = edge.get(1);
            int cap = edge.get(2);
            rGraph[u][v] += cap;
            rGraph[v][u] += cap; // Bidirectional capacity in undirected/multi graph
        }

        int s = 1;
        int t = N;
        int[] parent = new int[N + 1];
        int maxFlow = 0;

        // While an augmenting path exists from source to sink
        while (bfs(rGraph, s, t, parent, N)) {
            // Find bottleneck capacity along the BFS path
            int pathFlow = Integer.MAX_VALUE;
            for (int v = t; v != s; v = parent[v]) {
                int u = parent[v];
                pathFlow = Math.min(pathFlow, rGraph[u][v]);
            }

            // Update residual capacities of edges and reverse edges
            for (int v = t; v != s; v = parent[v]) {
                int u = parent[v];
                rGraph[u][v] -= pathFlow;
                rGraph[v][u] += pathFlow;
            }

            maxFlow += pathFlow;
        }

        return maxFlow;
    }
}
```

### C++ Implementation
```cpp
#include <vector>
#include <queue>
#include <algorithm>
#include <climits>
using namespace std;

class Solution {
private:
    bool bfs(const vector<vector<int>>& rGraph, int s, int t, vector<int>& parent, int n) {
        vector<bool> visited(n + 1, false);
        queue<int> q;
        q.push(s);
        visited[s] = true;
        parent[s] = -1;

        while (!q.empty()) {
            int u = q.front();
            q.pop();

            for (int v = 1; v <= n; v++) {
                if (!visited[v] && rGraph[u][v] > 0) {
                    parent[v] = u;
                    visited[v] = true;
                    if (v == t) return true;
                    q.push(v);
                }
            }
        }
        return false;
    }

public:
    int findMaxFlow(int N, int M, vector<vector<int>>& Edges) {
        vector<vector<int>> rGraph(N + 1, vector<int>(N + 1, 0));

        for (const auto& edge : Edges) {
            int u = edge[0];
            int v = edge[1];
            int cap = edge[2];
            rGraph[u][v] += cap;
            rGraph[v][u] += cap;
        }

        int s = 1, t = N;
        vector<int> parent(N + 1);
        int maxFlow = 0;

        while (bfs(rGraph, s, t, parent, N)) {
            int pathFlow = INT_MAX;
            for (int v = t; v != s; v = parent[v]) {
                int u = parent[v];
                pathFlow = min(pathFlow, rGraph[u][v]);
            }

            for (int v = t; v != s; v = parent[v]) {
                int u = parent[v];
                rGraph[u][v] -= pathFlow;
                rGraph[v][u] += pathFlow;
            }

            maxFlow += pathFlow;
        }

        return maxFlow;
    }
};
```

### Dry runs

#### Dry run of findMaxFlow: 6 cities, 10 pipes, source 1, sink 6

![4c flow big](svgs/4c_flow_big.svg)

### Edge cases

![4edge cases](svgs/4edge_cases.svg)

### Time and space complexity

![4t tc](svgs/4t_tc.svg)

---

## Q5 LeetCode 1334: Find the City With the Smallest Number of Neighbors at a Threshold Distance

### Problem Statement
There are $n$ cities numbered from $0$ to $n-1$. Given the array `edges` where $\text{edges}[i] = [from_i, to_i, weight_i]$ represents a bidirectional and weighted edge between cities $from_i$ and $to_i$, and given the integer `distanceThreshold`.

Return the city with the smallest number of cities that are reachable through some path and whose distance is **at most** `distanceThreshold`. If there are multiple such cities, return the city with the greatest number (largest index).

### Examples
**Example 1:**
```text
Input: n = 4, edges = [[0,1,3],[1,2,1],[1,3,4],[2,3,1]], distanceThreshold = 4
Output: 3
Explanation:
Distance matrix gives reachable cities within threshold 4:
City 0 -> [City 1, City 2] (count = 2)
City 1 -> [City 0, City 2, City 3] (count = 3)
City 2 -> [City 0, City 1, City 3] (count = 3)
City 3 -> [City 1, City 2] (count = 2)
Both City 0 and 3 have 2 reachable cities. We choose City 3 as it has the greatest number.
```

**Example 2:**
```text
Input: n = 5, edges = [[0,1,2],[0,4,8],[1,2,3],[1,4,2],[2,3,1],[3,4,1]], distanceThreshold = 2
Output: 0
Explanation:
City 0 has 1 reachable city [City 1] at distance <= 2.
City 1 -> 2 reachable cities
City 2 -> 2 reachable cities
City 3 -> 2 reachable cities
City 4 -> 3 reachable cities
City 0 has the smallest count.
```

### Constraints
- $2 \le n \le 100$
- $1 \le \text{edges.length} \le \frac{n \times (n - 1)}{2}$
- $\text{edges}[i].\text{length} == 3$
- $0 \le from_i < to_i < n$
- $1 \le weight_i, distanceThreshold \le 10^4$
- All pairs $(from_i, to_i)$ are distinct.

### Java Implementation
```java
import java.util.Arrays;

class Solution {
    public int findTheCity(int n, int[][] edges, int distanceThreshold) {
        int[][] dp = new int[n][n];
        int INF = (int) 1e9;

        for (int[] row : dp) {
            Arrays.fill(row, INF);
        }
        for (int i = 0; i < n; i++) {
            dp[i][i] = 0;
        }

        for (int[] edge : edges) {
            int u = edge[0];
            int v = edge[1];
            int wt = edge[2];
            dp[u][v] = wt;
            dp[v][u] = wt;
        }

        // Floyd-Warshall APSP
        for (int v = 0; v < n; v++) {
            for (int i = 0; i < n; i++) {
                for (int j = 0; j < n; j++) {
                    if (dp[i][v] == INF || dp[v][j] == INF || i == j || i == v || j == v) {
                        continue;
                    }
                    dp[i][j] = Math.min(dp[i][j], dp[i][v] + dp[v][j]);
                }
            }
        }

        int res = -1;
        int minCities = Integer.MAX_VALUE;

        for (int i = 0; i < n; i++) {
            int count = 0;
            for (int j = 0; j < n; j++) {
                if (i != j && dp[i][j] <= distanceThreshold) {
                    count++;
                }
            }
            // <= picks the largest city index on tie
            if (count <= minCities) {
                minCities = count;
                res = i;
            }
        }

        return res;
    }
}
```

### C++ Implementation
```cpp
#include <vector>
#include <algorithm>
#include <climits>
using namespace std;

class Solution {
public:
    int findTheCity(int n, vector<vector<int>>& edges, int distanceThreshold) {
        int INF = 1e9;
        vector<vector<int>> dp(n, vector<int>(n, INF));

        for (int i = 0; i < n; i++) {
            dp[i][i] = 0;
        }

        for (const auto& edge : edges) {
            int u = edge[0];
            int v = edge[1];
            int wt = edge[2];
            dp[u][v] = wt;
            dp[v][u] = wt;
        }

        // Floyd-Warshall APSP
        for (int k = 0; k < n; k++) {
            for (int i = 0; i < n; i++) {
                for (int j = 0; j < n; j++) {
                    if (dp[i][k] != INF && dp[k][j] != INF) {
                        dp[i][j] = min(dp[i][j], dp[i][k] + dp[k][j]);
                    }
                }
            }
        }

        int res = -1;
        int minCities = INT_MAX;

        for (int i = 0; i < n; i++) {
            int count = 0;
            for (int j = 0; j < n; j++) {
                if (i != j && dp[i][j] <= distanceThreshold) {
                    count++;
                }
            }
            if (count <= minCities) {
                minCities = count;
                res = i;
            }
        }

        return res;
    }
};
```

### Dry runs

#### Dry run: 6 cities, distanceThreshold = 4

![5a city](svgs/5a_city.svg)

### Edge cases

![5edge cases](svgs/5edge_cases.svg)

### Time and space complexity

![5t tc](svgs/5t_tc.svg)

---

## Q6 LeetCode 1489: Find Critical and Pseudo-Critical Edges in Minimum Spanning Tree

### Problem Statement
Given a weighted undirected connected graph with $n$ vertices numbered from $0$ to $n-1$, and an array `edges` where $\text{edges}[i] = [a_i, b_i, weight_i]$ represents a bidirectional edge between nodes $a_i$ and $b_i$. A Minimum Spanning Tree (MST) is a subset of the graph's edges that connects all vertices without cycles and with the minimum possible total edge weight.

- An MST edge whose deletion from the graph causes the MST weight to increase (or disconnects the graph) is called a **critical edge**.
- A **pseudo-critical edge** is an edge that can appear in some MSTs but not all MSTs.

Find all the critical and pseudo-critical edges in the given graph. Return a list of two lists containing indices of critical and pseudo-critical edges respectively.

### Examples
**Example 1:**
```text
Input: n = 5, edges = [[0,1,1],[1,2,1],[2,3,2],[0,3,2],[0,4,3],[3,4,3],[1,4,6]]
Output: [[0,1],[2,3,4,5]]
Explanation:
- Base MST weight = 7.
- Edges 0 and 1 appear in every possible MST -> Critical.
- Edges 2, 3, 4, 5 appear in at least one MST -> Pseudo-Critical.
- Edge 6 (wt: 6) never appears in any MST -> Redundant.
```

### Constraints
- $2 \le n \le 100$
- $1 \le \text{edges.length} \le \min(200, \frac{n \times (n - 1)}{2})$
- $\text{edges}[i].\text{length} == 3$
- $0 \le a_i < b_i < n$
- $1 \le weight_i \le 1000$
- All pairs $(a_i, b_i)$ are distinct.

### Java Implementation
```java
import java.util.*;

class Solution {
    public static class DSU {
        private int[] par;
        private int[] rank;
        private int components;

        public DSU(int v) {
            par = new int[v];
            rank = new int[v];
            components = v;
            for (int i = 0; i < v; i++) {
                par[i] = i;
                rank[i] = 0;
            }
        }

        public int find(int v) {
            if (par[v] == v) return v;
            return par[v] = find(par[v]);
        }

        public boolean union(int v1, int v2) {
            int p1 = find(v1);
            int p2 = find(v2);
            if (p1 != p2) {
                if (rank[p1] < rank[p2]) {
                    par[p1] = p2;
                } else if (rank[p1] > rank[p2]) {
                    par[p2] = p1;
                } else {
                    par[p2] = p1;
                    rank[p1]++;
                }
                components--;
                return true;
            }
            return false;
        }

        public int getComponents() {
            return components;
        }
    }

    private int kruskalMST(int n, int[][] edges, int skipEdge, int forceEdge) {
        DSU dsu = new DSU(n);
        int wt = 0;

        // Force include edge if specified
        if (forceEdge != -1) {
            dsu.union(edges[forceEdge][0], edges[forceEdge][1]);
            wt += edges[forceEdge][2];
        }

        // Sort edges by weight
        List<int[]> edgeList = new ArrayList<>();
        for (int i = 0; i < edges.length; i++) {
            if (i == skipEdge || i == forceEdge) continue;
            edgeList.add(new int[]{edges[i][0], edges[i][1], edges[i][2], i});
        }
        edgeList.sort(Comparator.comparingInt(a -> a[2]));

        for (int[] e : edgeList) {
            if (dsu.union(e[0], e[1])) {
                wt += e[2];
            }
        }

        return dsu.getComponents() == 1 ? wt : Integer.MAX_VALUE;
    }

    public List<List<Integer>> findCriticalAndPseudoCriticalEdges(int n, int[][] edges) {
        int baseMST = kruskalMST(n, edges, -1, -1);

        List<Integer> critical = new ArrayList<>();
        List<Integer> pseudoCritical = new ArrayList<>();

        for (int i = 0; i < edges.length; i++) {
            // Check Critical: exclude edge i
            int wtWithout = kruskalMST(n, edges, i, -1);
            if (wtWithout > baseMST) {
                critical.add(i);
            } else {
                // Check Pseudo-Critical: force include edge i
                int wtWith = kruskalMST(n, edges, -1, i);
                if (wtWith == baseMST) {
                    pseudoCritical.add(i);
                }
            }
        }

        List<List<Integer>> res = new ArrayList<>();
        res.add(critical);
        res.add(pseudoCritical);
        return res;
    }
}
```

### C++ Implementation
```cpp
#include <vector>
#include <numeric>
#include <algorithm>
#include <climits>
using namespace std;

class DSU {
private:
    vector<int> par;
    vector<int> rank;
    int components;

public:
    DSU(int n) : par(n), rank(n, 0), components(n) {
        iota(par.begin(), par.end(), 0);
    }

    int find(int u) {
        if (par[u] == u) return u;
        return par[u] = find(par[u]);
    }

    bool unite(int u, int v) {
        int rootU = find(u);
        int rootV = find(v);
        if (rootU != rootV) {
            if (rank[rootU] < rank[rootV]) {
                par[rootU] = rootV;
            } else if (rank[rootU] > rank[rootV]) {
                par[rootV] = rootU;
            } else {
                par[rootV] = rootU;
                rank[rootU]++;
            }
            components--;
            return true;
        }
        return false;
    }

    int getComponents() const {
        return components;
    }
};

class Solution {
private:
    int kruskalMST(int n, const vector<vector<int>>& edges, int skipEdge, int forceEdge) {
        DSU dsu(n);
        int totalWeight = 0;

        if (forceEdge != -1) {
            dsu.unite(edges[forceEdge][0], edges[forceEdge][1]);
            totalWeight += edges[forceEdge][2];
        }

        vector<vector<int>> sortedEdges;
        for (int i = 0; i < (int)edges.size(); i++) {
            if (i == skipEdge || i == forceEdge) continue;
            sortedEdges.push_back({edges[i][0], edges[i][1], edges[i][2], i});
        }
        sort(sortedEdges.begin(), sortedEdges.end(), [](const auto& a, const auto& b) {
            return a[2] < b[2];
        });

        for (const auto& e : sortedEdges) {
            if (dsu.unite(e[0], e[1])) {
                totalWeight += e[2];
            }
        }

        return dsu.getComponents() == 1 ? totalWeight : INT_MAX;
    }

public:
    vector<vector<int>> findCriticalAndPseudoCriticalEdges(int n, vector<vector<int>>& edges) {
        int baseMST = kruskalMST(n, edges, -1, -1);

        vector<int> critical;
        vector<int> pseudoCritical;

        for (int i = 0; i < (int)edges.size(); i++) {
            int wtWithout = kruskalMST(n, edges, i, -1);
            if (wtWithout > baseMST) {
                critical.push_back(i);
            } else {
                int wtWith = kruskalMST(n, edges, -1, i);
                if (wtWith == baseMST) {
                    pseudoCritical.push_back(i);
                }
            }
        }

        return {critical, pseudoCritical};
    }
};
```

### Dry runs

#### Dry run: example 1 (5 nodes, 7 edges)

![6a critical](svgs/6a_critical.svg)

### Edge cases

![6edge cases](svgs/6edge_cases.svg)

### Time and space complexity

![6t tc](svgs/6t_tc.svg)

---

## Q7 LeetCode 841: Keys and Rooms

### Problem Statement
There are $n$ rooms labeled from $0$ to $n - 1$ and all the rooms are locked except for room $0$. Your goal is to visit all the rooms. However, you cannot enter a locked room without having its key.

When you visit a room, you may find a set of **distinct keys** in it. Each key has a number on it, denoting which room it unlocks, and you can take all of them with you to unlock the other rooms.

Given an array `rooms` where `rooms[i]` is the set of keys that you can obtain if you visited room $i$, return `true` if you can visit **all** the rooms, or `false` otherwise.

### Examples
**Example 1:**
```text
Input: rooms = [[1],[2],[3],[]]
Output: true
Explanation: 
Visit room 0 -> get key 1.
Visit room 1 -> get key 2.
Visit room 2 -> get key 3.
Visit room 3. All rooms visited -> true.
```

**Example 2:**
```text
Input: rooms = [[1,3],[3,0,1],[2],[0]]
Output: false
Explanation: We cannot enter room number 2 since the only key that unlocks it is inside room 2 itself.
```

### Constraints
- $n == \text{rooms.length}$
- $2 \le n \le 1000$
- $0 \le \text{rooms}[i].\text{length} \le 1000$
- $1 \le \sum \text{rooms}[i].\text{length} \le 3000$
- $0 \le \text{rooms}[i][j] < n$
- All values of `rooms[i]` are unique.

### Java Implementation
```java
import java.util.*;

class Solution {
    private void dfs(int v, boolean[] vis, List<List<Integer>> rooms) {
        vis[v] = true;
        for (int nbr : rooms.get(v)) {
            if (!vis[nbr]) {
                dfs(nbr, vis, rooms);
            }
        }
    }

    public boolean canVisitAllRooms(List<List<Integer>> rooms) {
        int n = rooms.size();
        boolean[] vis = new boolean[n];

        dfs(0, vis, rooms);

        for (boolean v : vis) {
            if (!v) return false;
        }
        return true;
    }
}
```

### C++ Implementation
```cpp
#include <vector>
using namespace std;

class Solution {
private:
    void dfs(int u, vector<bool>& vis, const vector<vector<int>>& rooms) {
        vis[u] = true;
        for (int nbr : rooms[u]) {
            if (!vis[nbr]) {
                dfs(nbr, vis, rooms);
            }
        }
    }

public:
    bool canVisitAllRooms(vector<vector<int>>& rooms) {
        int n = rooms.size();
        vector<bool> vis(n, false);

        dfs(0, vis, rooms);

        for (bool visited : vis) {
            if (!visited) return false;
        }
        return true;
    }
};
```

### Dry runs

#### Dry run 1: rooms = [[1,3],[2,4],[5],[],[2],[]]

![7a rooms true](svgs/7a_rooms_true.svg)

#### Dry run 2: rooms = [[1,3],[3,0,1],[2],[0]]

![7b rooms false](svgs/7b_rooms_false.svg)

### Edge cases

![7edge cases](svgs/7edge_cases.svg)

### Time and space complexity

![7t tc](svgs/7t_tc.svg)

---

## Q8 LeetCode 1791: Find Center of Star Graph

### Problem Statement
There is an undirected star graph consisting of $n$ nodes labeled from $1$ to $n$. A star graph is a graph where there is one center node and exactly $n - 1$ edges that connect the center node with every other node.

You are given a 2D integer array `edges` where each $\text{edges}[i] = [u_i, v_i]$ indicates that there is an edge between the nodes $u_i$ and $v_i$. Return the center of the given star graph.

### Examples
**Example 1:**
```text
Input: edges = [[1,2],[2,3],[4,2]]
Output: 2
Explanation: Node 2 is connected to nodes 1, 3, and 4. Node 2 is the center.
```

**Example 2:**
```text
Input: edges = [[1,2],[5,1],[1,3],[1,4]]
Output: 1
```

### Constraints
- $3 \le n \le 10^5$
- $\text{edges.length} == n - 1$
- $\text{edges}[i].\text{length} == 2$
- $1 \le u_i, v_i \le n$, $u_i \ne v_i$
- The given `edges` represent a valid star graph.

### Java Implementation
```java
class Solution {
    public int findCenter(int[][] edges) {
        if (edges[0][0] == edges[1][0] || edges[0][0] == edges[1][1]) {
            return edges[0][0];
        }
        return edges[0][1];
    }
}
```

### C++ Implementation
```cpp
#include <vector>
using namespace std;

class Solution {
public:
    int findCenter(vector<vector<int>>& edges) {
        if (edges[0][0] == edges[1][0] || edges[0][0] == edges[1][1]) {
            return edges[0][0];
        }
        return edges[0][1];
    }
};
```

### Dry runs

#### Dry run: find the center from the first two edges

![8a star](svgs/8a_star.svg)

### Edge cases

![8edge cases](svgs/8edge_cases.svg)

### Time and space complexity

![8t tc](svgs/8t_tc.svg)

---

## Summary & Complexity Cheatsheet

| Algorithm / Problem | Purpose | Time Complexity | Space Complexity | Key Concept / Condition |
| :--- | :--- | :--- | :--- | :--- |
| **Bellman-Ford (SSSP)** | Single source shortest path with negative edge weights | $O(V \times E)$ | $O(V)$ | Relax $(V-1)$ times; $V$-th pass detects negative cycles |
| **LC 1627: Graph Connectivity** | Multiples connectivity with gcd threshold | $O(N \log N + Q \cdot \alpha(N))$ | $O(N)$ | Sieve-like DSU union of multiples ($2i, 3i, \dots \le N$) |
| **Floyd-Warshall (APSP)** | All-pairs shortest path dynamic programming | $O(V^3)$ | $O(V^2)$ / $O(1)$ aux | $k$ (intermediate node) is outermost loop; $V \le 400$ |
| **Network Flow (Edmonds-Karp)**| Maximum flow from Source to Sink | $O(V \times E^2)$ | $O(V^2)$ | Residual graph + BFS augmenting path + reverse edge cancellation |
| **LC 1334: City with Smallest Neighbors** | City with minimum reachable neighbors at distance threshold | $O(N^3)$ | $O(N^2)$ | Floyd-Warshall APSP + threshold count with highest index tie-breaker |
| **LC 1489: Critical/Pseudo Edges** | Classify MST edge criticality | $O(E^2 \cdot \alpha(V))$ | $O(V + E)$ | Exclude $\to$ Critical if weight increases; Force Include $\to$ Pseudo-Critical |
| **LC 841: Keys and Rooms** | Visit all rooms reachability | $O(V + E)$ | $O(V)$ | Standard DFS / BFS from room 0 |
| **LC 1791: Center of Star Graph** | Find central node in star graph | $O(1)$ | $O(1)$ | Common vertex in first two edges `edges[0]` & `edges[1]` |
