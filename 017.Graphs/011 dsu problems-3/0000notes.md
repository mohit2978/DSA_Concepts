# DSU Problems — 3

Three questions: **LC 721 Accounts Merge**, **Number of Islands II (online queries)** and **LC 827 Making a Large Island**.

---

# Q1. LC 721 — Accounts Merge (Medium)

### Problem description

You are given a list of accounts where each element `accounts[i] = [name, email1, email2, ...]` represents an account belonging to `name`.

Two accounts belong to the **same person** if they share **at least one common email address**. Merge all accounts belonging to the same person and return the merged accounts.

- All accounts of the same person have the same name.
- Different people may have the same name.
- The emails of each returned account must be sorted lexicographically, with the name first.
- The order of the returned accounts does not matter.

### Constraints

- `1 <= accounts.length <= 1000`
- `2 <= accounts[i].length <= 10`
- `1 <= accounts[i][j].length <= 30`
- `accounts[i][0]` consists of English letters.
- `accounts[i][j]` (for `j > 0`) is a valid email.
- All emails within a single account are unique, and there are at most 10,000 emails in total.

### Examples

**Example 1:**

```text
accounts = [["John","johnsmith@mail.com","john_newyork@mail.com"],
            ["John","johnsmith@mail.com","john00@mail.com"],
            ["Mary","mary@mail.com"],
            ["John","johnnybravo@mail.com"]]
output   = [["John","john00@mail.com","john_newyork@mail.com","johnsmith@mail.com"],
            ["Mary","mary@mail.com"],
            ["John","johnnybravo@mail.com"]]
```

The first two accounts share `johnsmith@mail.com`, so they are merged.

**Example 2:** five accounts (Gabe, Kevin, Ethan, Hanzo, Fern) with no shared emails. Nothing is merged; each account just gets its emails sorted.

![Accounts merge: what it asks](svgs/am_ask.svg)

### Java code

This Java version follows the same logic as the C++ code below. I tested it against a brute force.

```java
class Solution {
    class DisjointSet {
        int[] parent, size;
        DisjointSet(int n) {
            parent = new int[n + 1];
            size = new int[n + 1];
            for (int i = 0; i <= n; i++) {
                parent[i] = i;
                size[i] = 1;
            }
        }
        int findUPar(int node) {
            if (node == parent[node]) return node;
            return parent[node] = findUPar(parent[node]);
        }
        void unionBySize(int u, int v) {
            int pu = findUPar(u), pv = findUPar(v);
            if (pu == pv) return;
            if (size[pu] < size[pv]) {
                parent[pu] = pv;
                size[pv] += size[pu];
            } else {
                parent[pv] = pu;
                size[pu] += size[pv];
            }
        }
    }

    public List<List<String>> accountsMerge(List<List<String>> accounts) {
        int n = accounts.size();
        DisjointSet ds = new DisjointSet(n);
        Map<String, Integer> mapMailNode = new HashMap<>();   // email -> first account that had it

        for (int i = 0; i < n; i++) {
            for (int j = 1; j < accounts.get(i).size(); j++) {
                String mail = accounts.get(i).get(j);
                if (!mapMailNode.containsKey(mail)) mapMailNode.put(mail, i);
                else ds.unionBySize(i, mapMailNode.get(mail));   // shared email -> same person
            }
        }

        List<String>[] mergedMail = new ArrayList[n];
        for (int i = 0; i < n; i++) mergedMail[i] = new ArrayList<>();
        for (Map.Entry<String, Integer> it : mapMailNode.entrySet()) {
            int node = ds.findUPar(it.getValue());           // root account of that email
            mergedMail[node].add(it.getKey());
        }

        List<List<String>> ans = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            if (mergedMail[i].isEmpty()) continue;
            Collections.sort(mergedMail[i]);
            List<String> temp = new ArrayList<>();
            temp.add(accounts.get(i).get(0));                // name
            temp.addAll(mergedMail[i]);
            ans.add(temp);
        }
        return ans;
    }
}
```

### C++ code

```cpp
class DisjointSet {
   public:
    vector<int> rank, parent, size;

    // Constructor
    DisjointSet(int n) {
        rank.resize(n + 1, 0);
        parent.resize(n + 1);
        size.resize(n + 1);
        for (int i = 0; i <= n; i++) {
            parent[i] = i;
            size[i] = 1;
        }
    }

    // Function to find ultimate parent
    int findUPar(int node) {
        if (node == parent[node]) return node;
        return parent[node] = findUPar(parent[node]);
    }

    // Function to implement union by rank
    void unionByRank(int u, int v) {
        int ulp_u = findUPar(u);
        int ulp_v = findUPar(v);
        if (ulp_u == ulp_v) return;
        if (rank[ulp_u] < rank[ulp_v]) {
            parent[ulp_u] = ulp_v;
        } else if (rank[ulp_v] < rank[ulp_u]) {
            parent[ulp_v] = ulp_u;
        } else {
            parent[ulp_v] = ulp_u;
            rank[ulp_u]++;
        }
    }

    // Function to implement union by size
    void unionBySize(int u, int v) {
        int ulp_u = findUPar(u);
        int ulp_v = findUPar(v);
        if (ulp_u == ulp_v) return;
        if (size[ulp_u] < size[ulp_v]) {
            parent[ulp_u] = ulp_v;
            size[ulp_v] += size[ulp_u];
        } else {
            parent[ulp_v] = ulp_u;
            size[ulp_u] += size[ulp_v];
        }
    }
};

class Solution {
   public:
    vector<vector<string>> accountsMerge(vector<vector<string>> accounts) {
        int n = accounts.size();
        DisjointSet ds(n);
        unordered_map<string, int> mapMailNode;
        for (int i = 0; i < n; i++) {
            for (int j = 1; j < accounts[i].size(); j++) {
                string mail = accounts[i][j];

                if (mapMailNode.find(mail) == mapMailNode.end()) {
                    mapMailNode[mail] = i;
                }

                else {
                    ds.unionBySize(i, mapMailNode[mail]);
                }
            }
        }
        vector<string> mergedMail[n];
        for (auto it : mapMailNode) {
            string mail = it.first;
            int node = ds.findUPar(it.second);
            mergedMail[node].push_back(mail);
        }
        vector<vector<string>> ans;
        for (int i = 0; i < n; i++) {
            if (mergedMail[i].size() == 0) continue;
            sort(mergedMail[i].begin(), mergedMail[i].end());
            vector<string> temp;
            temp.push_back(accounts[i][0]);
            for (auto it : mergedMail[i]) {
                temp.push_back(it);
            }
            ans.push_back(temp);
        }
        sort(ans.begin(), ans.end());
        return ans;
    }
};
```

### The logic

- Each **account index** is a DSU node.
- **Step 1:** `mapMailNode` stores the first account that owned each email. If an email is seen again, `unionBySize(i, mapMailNode[mail])`, because both accounts belong to the same person.
- **Step 2:** every email goes to `mergedMail[findUPar(mapMailNode[mail])]`.
  - The map says which account first claimed the email.
  - The DSU says which root that account's group has. For example, an email stored as account 1 can end up under root 0.
- **Step 3:** for every non-empty group, sort the emails and put the root account's name in front.
- Merging is transitive. If account 0 shares an email with 1, and 1 shares a different email with 3, then 0, 1 and 3 are all one person.

![The logic: accounts are nodes, a shared email is an edge](svgs/am_logic.svg)

### Dry run

![Accounts merge dry run](svgs/am_dry.svg)

### Time and space complexity

`E` = total emails, `L` = email length.

| Step | Cost |
|---|---|
| Build `mapMailNode` + unions | `O(E · L + E · α(n))` |
| Group emails by root | `O(E · L)` |
| Sort each group | `O(E log E · L)` (dominant) |
| **Total** | **`O(E log E · L)`**, i.e. `O(E log E)` if `L` is treated as a constant |

- **Space:** `O(n + E · L)` for the DSU, the map and the groups.

![Accounts merge edge cases](svgs/amedge_cases.svg)

---

# Q2. Number of Islands II — Online Queries (Hard)

### Problem description

You are given an `n × m` grid, initially filled entirely with **water**, and `q` operations. Each operation `[row, col]` turns that cell into **land**. After **each** operation, return the **number of islands** in the grid.

An island is a group of land cells connected **horizontally or vertically** (4-directional). Diagonal connections do not count.

- **Input:** `n` (rows), `m` (columns), and `A`, a list of `q` operations `[row, col]`.
- **Output:** a list of `q` integers, where `answer[i]` is the number of islands after the `(i+1)`th operation.

### Constraints

- `1 <= n, m <= 100`
- `1 <= q <= n * m`
- `0 <= row < n`, `0 <= col < m`
- The same cell may appear multiple times in `A`.

### Examples

- `n = 3, m = 3, A = [[0,0],[0,1],[1,1],[1,0],[0,2]]` → `[1, 1, 1, 1, 1]`
- `n = 3, m = 3, A = [[0,0],[2,2],[0,1],[2,1]]` → `[1, 2, 2, 2]`. `(2,2)` starts a second island, and `(2,1)` joins it.

![Number of islands II: what it asks](svgs/ni_ask.svg)

### Java code

This Java version follows the same logic as the final C++ code below. I tested it against a brute force.

```java
class Solution {
    class DisjointSet {
        int[] rank, parent;
        int comp = 0;                                   // number of islands
        DisjointSet(int n) {
            rank = new int[n + 1];
            parent = new int[n + 1];
            Arrays.fill(parent, -1);                    // -1 = still water
        }
        void makeSet(int node) {
            if (parent[node] != -1) return;             // same cell added again
            parent[node] = node;
            comp++;
        }
        int findUPar(int node) {
            if (node == parent[node]) return node;
            return parent[node] = findUPar(parent[node]);
        }
        void unionByRank(int u, int v) {
            int pu = findUPar(u), pv = findUPar(v);
            if (pu == pv) return;
            if (rank[pu] < rank[pv]) parent[pu] = pv;
            else if (rank[pv] < rank[pu]) parent[pv] = pu;
            else {
                parent[pv] = pu;
                rank[pu]++;
            }
            comp--;                                     // two islands became one
        }
    }

    public List<Integer> numOfIslands(int n, int m, int[][] A) {
        DisjointSet dsu = new DisjointSet(n * m);
        List<Integer> res = new ArrayList<>();
        boolean[] vis = new boolean[n * m];
        int[][] dir = {{-1, 0}, {1, 0}, {0, 1}, {0, -1}};
        for (int[] op : A) {
            int u = op[0], v = op[1];
            int node = u * m + v;
            dsu.makeSet(node);
            for (int[] d : dir) {
                int nu = u + d[0], nv = v + d[1];
                int newnode = nu * m + nv;
                if (nu >= 0 && nu < n && nv >= 0 && nv < m && vis[newnode]) {
                    dsu.unionByRank(node, newnode);
                }
            }
            vis[node] = true;
            res.add(dsu.comp);
        }
        return res;
    }
}
```

### C++ code — first solution (`set` for visited)

```cpp
class DisjointSet {
   public:
    vector<int> rank, parent, size;
    int comp;
    // Constructor
    DisjointSet(int n) {
        rank.resize(n + 1, 0);
        parent.resize(n + 1,-1);
        size.resize(n + 1,0);
        comp=0;
        
    }

    void makeSet(int node){
        if(parent[node]!=-1) return;
        parent[node]=node;
        size[node]=1;
        comp++;
    }    
    int getcomp(){
        return comp;
    }
    // Function to find ultimate parent
    int findUPar(int node) {
        if (node == parent[node]) return node;
        return parent[node] = findUPar(parent[node]);
    }

    // Function to implement union by rank
    void unionByRank(int u, int v) {
        int ulp_u = findUPar(u);
        int ulp_v = findUPar(v);
        if (ulp_u == ulp_v) return;
        if (rank[ulp_u] < rank[ulp_v]) {
            parent[ulp_u] = ulp_v;
        } else if (rank[ulp_v] < rank[ulp_u]) {
            parent[ulp_v] = ulp_u;
        } else {
            parent[ulp_v] = ulp_u;
            rank[ulp_u]++;
        }
        comp--;
    }

  
};


class Solution{
public:
vector<int> numOfIslands(int n, int m, vector<vector<int>> &A){
        DisjointSet dsu(n*m);
        vector<int> res;
        set<pair<int,int>> vis;
        vector<vector<int>> dir={{-1,0},{1,0},{0,1},{0,-1}};
        for(auto vec:A){
            int u=vec[0];
            int v=vec[1];
            int node=u*m+v; 
            dsu.makeSet(node);   
            for(int i=0;i<4;i++){
                int newu=u+dir[i][0];
                int newv=v+dir[i][1];
                if(newu>=0 && newu <n && newv>=0 && newv<m && vis.find({newu,newv})!=vis.end()){
                    int newnode=newu*m+newv;
                    dsu.unionByRank(node,newnode);
                }
            }
            vis.insert({u,v});
            res.push_back(dsu.getcomp());      
        }
        return res;
    }
};
```

### C++ code — final (`vector<bool>` for visited)

This is the same code as the reference solution. The only change from the first solution is that `set<pair<int,int>>` becomes a flat `vector<bool> vis(n*m)`, so the lookup is `O(1)` instead of `O(log q)`.

```cpp
class DisjointSet {
   public:
    vector<int> rank, parent, size;
    int comp;
    // Constructor
    DisjointSet(int n) {
        rank.resize(n + 1, 0);
        parent.resize(n + 1,-1);
        size.resize(n + 1,0);
        comp=0;
        
    }

    void makeSet(int node){
        if(parent[node]!=-1) return;
        parent[node]=node;
        size[node]=1;
        comp++;
    }    
    int getcomp(){
        return comp;
    }
    // Function to find ultimate parent
    int findUPar(int node) {
        if (node == parent[node]) return node;
        return parent[node] = findUPar(parent[node]);
    }

    // Function to implement union by rank
    void unionByRank(int u, int v) {
        int ulp_u = findUPar(u);
        int ulp_v = findUPar(v);
        if (ulp_u == ulp_v) return;
        if (rank[ulp_u] < rank[ulp_v]) {
            parent[ulp_u] = ulp_v;
        } else if (rank[ulp_v] < rank[ulp_u]) {
            parent[ulp_v] = ulp_u;
        } else {
            parent[ulp_v] = ulp_u;
            rank[ulp_u]++;
        }
        comp--;
    }

  
};


class Solution{
public:
vector<int> numOfIslands(int n, int m, vector<vector<int>> &A){
        DisjointSet dsu(n*m);
        vector<int> res;
        vector<bool>vis(n*m,false);
        vector<vector<int>> dir={{-1,0},{1,0},{0,1},{0,-1}};
        for(auto vec:A){
            int u=vec[0];
            int v=vec[1];
            int node=u*m+v; 
            dsu.makeSet(node);   
            for(int i=0;i<4;i++){
                int newu=u+dir[i][0];
                int newv=v+dir[i][1];
                 int newnode=newu*m+newv;
                if(newu>=0 && newu <n && newv>=0 && newv<m && vis[newnode]==true){
                   
                    dsu.unionByRank(node,newnode);
                }
            }
            vis[node]=true;
            res.push_back(dsu.getcomp());      
        }
        return res;
    }
};
```

### The logic

- Each cell is a node: `node = row · m + col`. `parent = -1` means the cell is still water.
- **New cell:** `makeSet(node)` sets `parent[node] = node` and does `comp++`. If the cell is already land, `makeSet` returns early and nothing changes.
- **Every 4-direction neighbour that is already land:** `unionByRank(node, neighbour)` does `comp--` only when the two roots differ. So two neighbours from the same island cost only one merge.
- `vis[node] = true` is set **after** the neighbour loop, and `comp` is recorded after every operation.
- **Why DSU:** running BFS/DFS after every query is `O(q · n · m)`. DSU makes each query about `O(α(n·m))`.

![The logic: +1 for a new cell, -1 for every real merge](svgs/ni_logic.svg)

### Dry runs

![Number of islands II dry run 3x3](svgs/ni_dry.svg)

![Number of islands II dry run 4x5](svgs/ni_big.svg)

### Time and space complexity

| | First solution (`set`) | Final (`vector<bool>`) |
|---|---|---|
| visited lookup / insert | `O(log q)` | `O(1)` |
| per operation | `O(log q)` | `O(α(n·m)) ≈ O(1)` |
| **total time** | **`O(q log q)`** | **`O(q · α(n·m)) ≈ O(q)`** |
| space | `O(n·m + q)` (`vis` holds only the added cells) | `O(n·m + q)` (full grid) |

![Number of islands II edge cases](svgs/niedge_cases.svg)

---

# Q3. LC 827 — Making a Large Island (Hard)

### Problem description

You are given an `n x n` binary matrix `grid`. You are allowed to change **at most one** `0` to be `1`.

Return the size of the largest island in `grid` after applying this operation. An island is a 4-directionally connected group of `1`s.

### Constraints

- `n == grid.length == grid[i].length`
- `1 <= n <= 500`
- `grid[i][j]` is either `0` or `1`.

### Examples

- **Example 1:** `grid = [[1,0],[0,1]]` → `3`. Change one 0 to 1 and connect two 1s; the island has area 3.
- **Example 2:** `grid = [[1,1],[1,0]]` → `4`. Change the 0 to 1 and make the island bigger; only one island has area 4.
- **Example 3:** `grid = [[1,1],[1,1]]` → `4`. There is no 0 to change; the island has area 4.

![Making a large island: what it asks](svgs/li_ask.svg)

### Java code

This Java version follows the same logic as the correct C++ code below. I tested it against a brute force.

```java
class Solution {
    class DisjointSet {
        int[] parent, size;
        DisjointSet(int n) {
            parent = new int[n + 1];
            size = new int[n + 1];
            for (int i = 0; i <= n; i++) {
                parent[i] = i;
                size[i] = 1;
            }
        }
        int findUPar(int node) {
            if (node == parent[node]) return node;
            return parent[node] = findUPar(parent[node]);
        }
        void unionBySize(int u, int v) {
            int pu = findUPar(u), pv = findUPar(v);
            if (pu == pv) return;
            if (size[pu] < size[pv]) {
                parent[pu] = pv;
                size[pv] += size[pu];
            } else {
                parent[pv] = pu;
                size[pu] += size[pv];
            }
        }
    }

    public int largestIsland(int[][] grid) {
        int n = grid.length;
        DisjointSet ds = new DisjointSet(n * n);
        int[][] dir = {{-1, 0}, {1, 0}, {0, 1}, {0, -1}};

        // Step 1: union all existing 1s
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 0) continue;
                for (int[] d : dir) {
                    int ni = i + d[0], nj = j + d[1];
                    if (ni >= 0 && ni < n && nj >= 0 && nj < n && grid[ni][nj] == 1)
                        ds.unionBySize(i * n + j, ni * n + nj);
                }
            }

        // Step 2: try flipping each 0
        int ans = 0;
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 1) {                       // also covers the all-1s grid
                    ans = Math.max(ans, ds.size[ds.findUPar(i * n + j)]);
                    continue;
                }
                int total = 1;
                Set<Integer> distinctRoots = new HashSet<>();
                for (int[] d : dir) {
                    int ni = i + d[0], nj = j + d[1];
                    if (ni >= 0 && ni < n && nj >= 0 && nj < n && grid[ni][nj] == 1) {
                        int root = ds.findUPar(ni * n + nj);
                        if (distinctRoots.add(root)) total += ds.size[root];   // count each island once
                    }
                }
                ans = Math.max(ans, total);
            }
        return ans;
    }
}
```

### The logic

- **Brute force:** flip every 0 and run a BFS each time. That is `O(n²) × O(n²) = O(n⁴)`, which is too slow.
- **Step 1:** use a DSU over all 1s and keep the **size** of every island.
- **Step 2:** for every 0, add up the sizes of its **distinct** neighbour islands, plus 1 for the cell itself. Take the maximum.
- **Edge case:** a grid with no 0 at all. The code handles it by taking the size of every 1 cell's island too.

![The logic: island sizes once, then try every 0](svgs/li_logic.svg)

### First version — without the distinct-roots check (wrong)

```cpp
class DisjointSet {
   public:
    vector<int> rank, parent, size;

    // Constructor
    DisjointSet(int n) {
        rank.resize(n + 1, 0);
        parent.resize(n + 1);
        size.resize(n + 1);
        for (int i = 0; i <= n; i++) {
            parent[i] = i;
            size[i] = 1;
        }
    }

    // Function to find ultimate parent
    int findUPar(int node) {
        if (node == parent[node]) return node;
        return parent[node] = findUPar(parent[node]);
    }

    // Function to implement union by size
    void unionBySize(int u, int v) {
        int ulp_u = findUPar(u);
        int ulp_v = findUPar(v);
        if (ulp_u == ulp_v) return;
        if (size[ulp_u] < size[ulp_v]) {
            parent[ulp_u] = ulp_v;
            size[ulp_v] += size[ulp_u];
        } else {
            parent[ulp_v] = ulp_u;
            size[ulp_u] += size[ulp_v];
        }
    }
};

class Solution {
   public:
    int largestIsland(vector<vector<int>>& grid) {
        int n = grid.size();
        DisjointSet ds(n * n);
        vector<vector<int>> dir = {{-1, 0}, {1, 0}, {0, 1}, {0, -1}};

        // Step 1: Union all existing 1s
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 0) continue;
                for (auto d : dir) {
                    int ni = i + d[0];
                    int nj = j + d[1];
                    if (ni >= 0 && ni < n && nj >= 0 && nj < n &&
                        grid[ni][nj] == 1) {
                        ds.unionBySize(i * n + j, ni * n + nj);
                    }
                }
            }
        }

        // Step 2: Try flipping each 0
        int ans = 0;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 1) {
                    // Edge case: all 1s, no 0 to flip
                    ans = max(ans, ds.size[ds.findUPar(i * n + j)]);
                    continue;
                }
                int total = 1;
                for (auto d : dir) {
                    int ni = i + d[0];
                    int nj = j + d[1];
                    if (ni >= 0 && ni < n && nj >= 0 && nj < n &&
                        grid[ni][nj] == 1) {
                        total += ds.size[ds.findUPar(ni * n + nj)];
                    }
                }
                ans = max(ans, total);
            }
        }
        return ans;
    }
};
```

**The bug:** two neighbours of the same 0 can belong to the **same island**, so its size gets added twice.
- **Example:** in `[[1,1],[1,0]]`, flipping `(1,1)` gives `1 + 3 + 3 = 7`, but the right answer is `1 + 3 = 4`.
- It only happens when a 0 has 2 or more neighbours from the same island. When every neighbour is a separate island, the answer is still right.

![The bug: the same island counted twice](svgs/li_bug.svg)

**The fix:** keep a set of roots and add each root only once.

```cpp
// Step 2: Try flipping each 0
int ans = 0;
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        if (grid[i][j] == 1) {
            ans = max(ans, ds.size[ds.findUPar(i * n + j)]);
            continue;
        }
        set<int> distinctRoots;          // ← ADD THIS
        int total = 1;
        for (auto d : dir) {
            int ni = i + d[0];
            int nj = j + d[1];
            if (ni >= 0 && ni < n && nj >= 0 && nj < n &&
                grid[ni][nj] == 1) {
                int root = ds.findUPar(ni * n + nj);
                if(distinctRoots.find(root) == distinctRoots.end()){
                    distinctRoots.insert(root);   // ← only count once
                    total += ds.size[root];
                }
            }
        }
        ans = max(ans, total);
    }
}
```

### C++ code — correct

```cpp
class DisjointSet {
   public:
    vector<int> rank, parent, size;

    // Constructor
    DisjointSet(int n) {
        rank.resize(n + 1, 0);
        parent.resize(n + 1);
        size.resize(n + 1);
        for (int i = 0; i <= n; i++) {
            parent[i] = i;
            size[i] = 1;
        }
    }

    // Function to find ultimate parent
    int findUPar(int node) {
        if (node == parent[node]) return node;
        return parent[node] = findUPar(parent[node]);
    }

    // Function to implement union by size
    void unionBySize(int u, int v) {
        int ulp_u = findUPar(u);
        int ulp_v = findUPar(v);
        if (ulp_u == ulp_v) return;
        if (size[ulp_u] < size[ulp_v]) {
            parent[ulp_u] = ulp_v;
            size[ulp_v] += size[ulp_u];
        } else {
            parent[ulp_v] = ulp_u;
            size[ulp_u] += size[ulp_v];
        }
    }
};

class Solution {
   public:
    int largestIsland(vector<vector<int>>& grid) {
        int n = grid.size();
        DisjointSet ds(n * n);
        vector<vector<int>> dir = {{-1, 0}, {1, 0}, {0, 1}, {0, -1}};

        // Step 1: Union all existing 1s
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 0) continue;
                for (auto d : dir) {
                    int ni = i + d[0];
                    int nj = j + d[1];
                    if (ni >= 0 && ni < n && nj >= 0 && nj < n &&
                        grid[ni][nj] == 1) {
                        ds.unionBySize(i * n + j, ni * n + nj);
                    }
                }
            }
        }

        // Step 2: Try flipping each 0
        int ans = 0;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 1) {
                    // Edge case: all 1s, no 0 to flip
                    ans = max(ans, ds.size[ds.findUPar(i * n + j)]);
                    continue;
                }
                int total = 1;
                set<int> distinctRoots;
                for (auto d : dir) {
                    int ni = i + d[0];
                    int nj = j + d[1];
                    if (ni >= 0 && ni < n && nj >= 0 && nj < n &&
                        grid[ni][nj] == 1) {
                        int root = ds.findUPar(ni * n + nj);
                        if (distinctRoots.find(root) == distinctRoots.end()) {
                            distinctRoots.insert(root);  // ← only count once
                            total += ds.size[root];
                        }
                    }
                }
                ans = max(ans, total);
            }
        }
        return ans;
    }
};
```

### Dry runs

![Making a large island dry run 3x3](svgs/li_dry.svg)

![Making a large island dry run 5x5](svgs/li_big.svg)

### Time and space complexity

`N = n·n` cells.

- **Time:** step 1 is `O(N · α(N))`. Step 2 is `O(4N)`, and the set never holds more than 4 roots. Total `O(N) = O(n²)`.
- **Space:** `O(N)` for the DSU arrays. The distinct-roots set is `O(1)`.

![Making a large island edge cases](svgs/liedge_cases.svg)
