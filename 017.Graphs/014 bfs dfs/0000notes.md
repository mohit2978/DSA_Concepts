
Seven questions:
1. LC 332 Reconstruct Itinerary
2. LC 1579 Remove Max Number of Edges to Keep Graph Fully Traversable
3. LC 802 Find Eventual Safe States
4. LC 1202 Smallest String With Swaps
5. LC 803 Bricks Falling When Hit
6. LC 753 Cracking the Safe
7. LC 787 Cheapest Flights Within K Stops

---

# Q1. LC 332 — Reconstruct Itinerary (Hard)

### Problem description

You are given a list of airline `tickets` where `tickets[i] = [fromi, toi]` represent the departure and the arrival airports of one flight. Reconstruct the itinerary in order and return it.

All of the tickets belong to a man who departs from `"JFK"`, thus, the itinerary must begin with `"JFK"`. If there are multiple valid itineraries, you should return the itinerary that has the smallest lexical order when read as a single string. For example, the itinerary `["JFK", "LGA"]` has a smaller lexical order than `["JFK", "LGB"]`.

You may assume all tickets form at least one valid itinerary. You must use all the tickets once and only once.

### Constraints

- `1 <= tickets.length <= 300`
- `tickets[i].length == 2`
- `fromi.length == 3`, `toi.length == 3`
- `fromi` and `toi` consist of uppercase English letters.
- `fromi != toi`

### Examples

- **Example 1:** `tickets = [["MUC","LHR"],["JFK","MUC"],["SFO","SJC"],["LHR","SFO"]]` → `["JFK","MUC","LHR","SFO","SJC"]`
- **Example 2:** `tickets = [["JFK","SFO"],["JFK","ATL"],["SFO","ATL"],["ATL","JFK"],["ATL","SFO"]]` → `["JFK","ATL","JFK","SFO","ATL","SFO"]`. Another valid itinerary is `["JFK","SFO","ATL","JFK","ATL","SFO"]`, but it is larger in lexical order.

![Reconstruct itinerary: what it asks](svgs/ri_ask.svg)

### Java code (Hierholzer's algorithm)

```java
class Solution {
    private void dfs(HashMap<String,PriorityQueue<String>>adj,String s,List<String>res){
        if(adj.containsKey(s)==false||adj.get(s).size()==0) {
            res.add(0,s);
            return ;}
        while(adj.get(s).size()>0){
            String nbr=adj.get(s).remove();
            dfs(adj,nbr,res);
        }
       res.add(0,s);
    }
    public List<String> findItinerary(List<List<String>> tickets) {
        HashMap<String,PriorityQueue<String>>adj=new HashMap<>();
        for(var ticket:tickets){
            String src=ticket.get(0);
            String dest=ticket.get(1);
            if(adj.containsKey(src)){
                    adj.get(src).add(dest);
            }else{
                adj.put(src,new PriorityQueue<>());
                adj.get(src).add(dest);
            }
        }
        List<String>res=new ArrayList<>();
        dfs(adj,"JFK",res);
        return res;
    }
}
```

### The logic

- **Hamiltonian vs Euler:** a Hamiltonian path visits every **vertex** once; an Euler path uses every **edge** once.
- Here every ticket is an edge and every ticket must be used once, so this is an **Euler path**.
  - In an Euler path, the start and end nodes have odd degree and all other nodes have even degree.
  - The start (JFK) has one extra outgoing edge, and the end has one extra incoming edge.
- **Why greedy fails:** always taking the smallest next airport can walk into a dead end before every edge is used.
- **Hierholzer's algorithm:**
  - DFS removes each edge as it uses it (`adj.get(s).remove()`);
  - when an airport has no edges left, add it to the **front** of the answer (`res.add(0, s)`);
  - this way a dead end ends up at the end of the answer, and a loop that was visited later gets spliced in before it.
- A `PriorityQueue` for each airport gives neighbours in lexical order, so the smallest itinerary comes out.

![The logic: Euler path with Hierholzer](svgs/ri_logic.svg)

### Dry run

![Reconstruct itinerary dry run on Example 2](svgs/ri_dry.svg)

### Time and space complexity

- **Time:** `O(E log E)`. Each of the `E` tickets is pushed into and removed from a priority queue once.
- **Space:** `O(E)` for the adjacency map, the answer and the recursion depth.

![Reconstruct itinerary edge cases](svgs/riedge_cases.svg)

---

# Q2. LC 1579 — Remove Max Number of Edges to Keep Graph Fully Traversable (Hard)

### Problem description

Alice and Bob have an undirected graph of `n` nodes and three types of edges:
- Type 1: can be traversed by Alice only.
- Type 2: can be traversed by Bob only.
- Type 3: can be traversed by both Alice and Bob.

Given an array `edges` where `edges[i] = [typei, ui, vi]` represents a bidirectional edge of type `typei` between nodes `ui` and `vi`, find the maximum number of edges you can remove so that, after removing the edges, the graph can still be fully traversed by both Alice and Bob. The graph is fully traversed by Alice and Bob if, starting from any node, they can reach all other nodes.

Return the maximum number of edges you can remove, or return `-1` if Alice and Bob cannot fully traverse the graph.

### Constraints

- `1 <= n <= 10^5`
- `1 <= edges.length <= min(10^5, 3 * n * (n - 1) / 2)`
- `edges[i].length == 3`, `1 <= typei <= 3`, `1 <= ui < vi <= n`
- All tuples `(typei, ui, vi)` are distinct.

### Examples

- **Example 1:** `n = 4`, `edges = [[3,1,2],[3,2,3],[1,1,3],[1,2,4],[1,1,2],[2,3,4]]` → `2`. Removing `[1,1,2]` and `[1,1,3]` keeps the graph fully traversable.
- **Example 2:** `n = 4`, `edges = [[3,1,4],[3,2,4],[1,1,2],[2,1,4]]` → `0`. Removing any edge breaks it.
- **Example 3:** `n = 4`, `edges = [[3,2,3],[1,1,2],[2,3,4]]` → `-1`. Alice cannot reach node 4, and Bob cannot reach node 1.

![Remove max number of edges: what it asks](svgs/me_ask.svg)

### Java code — DSU

`union` returns `1` when the two ends are already connected (a redundant edge), else `0`. `getComp` counts roots and untouched nodes.

```java
class Solution {
        public  class DSU{
          private int[] par;
          private int[] rank;

          DSU(int v){
              par=new int[v];
              rank=new int[v];
              Arrays.fill(par,-1);
          }
          public void makeSet(int v){
              par[v]=v;
              rank[v]=0;
          }
          public int getComp(){
              int comp=0;
              for(int i=1;i<par.length;i++){
                  if(par[i]==i||par[i]==-1) comp++;
              }
              return comp;
          }
          public int find(int v){
              if(par[v]==-1) return -1;
              if(v==par[v]) return v;
              int parent=find(par[v]);
              par[v]=parent;
              return parent;
          }
          private void unionHelper(int p1,int p2){
              if(rank[p1]==rank[p2]){
                  par[p1]=p2;
                  rank[p2]++;
              }
              else if(rank[p1]<rank[p2]){
                  par[p1]=p2;
              }
              else{
                  par[p2]=p1;
              }
          }
          public int union(int v1,int v2){
              int p1=this.find(v1);
              int p2=this.find(v2);
              if(p1!=p2) {
                  this.unionHelper(p1,p2);
                  return 0;}
              else return 1;
          }
      }
    // ... maxNumEdgesToRemove below ...
}
```

### Java code — first attempt (wrong)

```java
    // uses the DSU above
    public int maxNumEdgesToRemove(int n, int[][] edges) {
        int count=0;
        DSU d1=new DSU(n+1);
        DSU d2=new DSU(n+1);
        for(var edge:edges){
            int type=edge[0];
            int src=edge[1];
            int dest=edge[2];
            if(type==3){
                if(d1.find(src)==-1) d1.makeSet(src);
                if(d1.find(dest)==-1) d1.makeSet(dest);
                count+=d1.union(src,dest);
                if(d2.find(src)==-1) d2.makeSet(src);
                if(d2.find(dest)==-1) d2.makeSet(dest);
                count+=d2.union(src,dest);
            }
            else if(type==2){
                if(d2.find(src)==-1) d2.makeSet(src);
                if(d2.find(dest)==-1) d2.makeSet(dest);
                count+=d2.union(src,dest);
            }
            else{
                if(d1.find(src)==-1) d1.makeSet(src);
                if(d1.find(dest)==-1) d1.makeSet(dest);
                count+=d1.union(src,dest);
            }
        }
        if(d1.getComp()>1||d2.getComp()>1) return -1;
        return count;
    }
}
```

- It processes edges in input order and counts **both** unions of a type-3 edge.
- If a type-1 edge comes first, the type-3 edge on the same pair is counted as removable, but that is the edge we should **keep**.
- Tested: wrong on 10 of 391 random graphs.

![Why the first attempt was wrong](svgs/me_wrong.svg)

### Java code — correct (type-3 edges first)

```java
    // uses the DSU above
    public int maxNumEdgesToRemove(int n, int[][] edges) {
        int count=0;
        DSU d1=new DSU(n+1);
        DSU d2=new DSU(n+1);
        for(var edge:edges){
            int type=edge[0];
            int src=edge[1];
            int dest=edge[2];
            if(type==3){
                if(d1.find(src)==-1) d1.makeSet(src);
                if(d1.find(dest)==-1) d1.makeSet(dest);
                d1.union(src,dest);
                if(d2.find(src)==-1) d2.makeSet(src);
                if(d2.find(dest)==-1) d2.makeSet(dest);
                count+=d2.union(src,dest);
            }

        }
         for(var edge:edges){
            int type=edge[0];
            int src=edge[1];
            int dest=edge[2];
             if(type==2){
                if(d2.find(src)==-1) d2.makeSet(src);
                if(d2.find(dest)==-1) d2.makeSet(dest);
                count+=d2.union(src,dest);
             }else if(type==1){
                 if(d1.find(src)==-1) d1.makeSet(src);
                if(d1.find(dest)==-1) d1.makeSet(dest);
                count+=d1.union(src,dest);
             }
             }

        if(d1.getComp()>1||d2.getComp()>1) return -1;
        return count;
    }
}
```

### The logic

- Use **two DSUs**: `d1` for Alice's graph (type 1 + 3) and `d2` for Bob's graph (type 2 + 3).
- An edge whose ends are already connected is **redundant**, so it can be removed (`count += union(...)`).
- **Type 3 first:** one type-3 edge can do the work of a type-1 **and** a type-2 edge, so keep as many type-3 edges as possible.
  - Union each into both DSUs.
  - Count a redundant type-3 edge only **once** (from `d2`).
- Then add type 1 into `d1` and type 2 into `d2`.
- At the end, if either DSU has more than 1 component, return `-1`.

![The logic: two DSUs, type-3 edges first](svgs/me_logic.svg)

### Dry run

![Remove max number of edges dry run on Example 1](svgs/me_dry.svg)

### Time and space complexity

- **Time:** `O(E · α(n) + n)`. Two passes over the edges, plus the `getComp` scans.
- **Space:** `O(n)` for the two DSUs.

![Remove max number of edges edge cases](svgs/meedge_cases.svg)

---

# Q3. LC 802 — Find Eventual Safe States (Medium)

### Problem description

There is a directed graph of `n` nodes with each node labeled from `0` to `n - 1`. The graph is represented by a **0-indexed** 2D integer array `graph`, where `graph[i]` is an integer array of nodes adjacent to node `i`, meaning there is an edge from node `i` to each node in `graph[i]`.

A node is a **terminal node** if there are no outgoing edges. A node is a **safe node** if every possible path starting from that node leads to a **terminal node** (or another safe node).

Return *an array containing all the safe nodes of the graph*. The answer should be sorted in **ascending** order.

### Constraints

- `n == graph.length`, `1 <= n <= 10^4`
- `0 <= graph[i].length <= n`, `0 <= graph[i][j] <= n - 1`
- `graph[i]` is sorted in strictly increasing order.
- The graph may contain self-loops.
- The number of edges in the graph is in the range `[1, 4 * 10^4]`.

### Examples

- **Example 1:** `graph = [[1,2],[2,3],[5],[0],[5],[],[]]` → `[2,4,5,6]`. Nodes 5 and 6 are terminal, and every path from 2, 4, 5 and 6 ends at 5 or 6.
- **Example 2:** `graph = [[1,2,3,4],[1,2],[3,4],[0,4],[]]` → `[4]`. Only node 4 is terminal, and every path from it leads to itself.

![Find eventual safe states: what it asks](svgs/es_ask.svg)

### My first code (wrong)

```java
class Solution {
    private void dfs(int[][] graph,boolean [] vis,int i,List<Integer> res){
        vis[i]=true;
        boolean allUnvisited=true;
        for(var nbr:graph[i]){
            if(vis[nbr]==false){
                dfs(graph,vis,nbr,res);
            }else{
                allUnvisited=false;
            }
        }
        if(allUnvisited==true) res.add(i);
    }
    public List<Integer> eventualSafeNodes(int[][] graph) {
        List<Integer> res=new ArrayList<>();
        boolean [] vis=new boolean[graph.length];
        for(int i=0;i<graph.length;i++){
            if(vis[i]==false){
                dfs(graph,vis,i,res);
            }
        }
        return res;
    }
}
```

A second attempt (returning the flag up the recursion) is also wrong:

```java
class Solution {
    private boolean dfs(int[][] graph,boolean [] vis,int i,List<Integer> res){
        vis[i]=true;
        boolean allUnvisited=true;
        for(var nbr:graph[i]){
            if(vis[nbr]==false){
                allUnvisited= dfs(graph,vis,nbr,res);
            }else{
                 allUnvisited=false;
            }
        }
        if(allUnvisited==true) res.add(i);
        return allUnvisited;
    }
    public List<Integer> eventualSafeNodes(int[][] graph) {
        List<Integer> res=new ArrayList<>();
        boolean [] vis=new boolean[graph.length];
        for(int i=0;i<graph.length;i++){
            if(vis[i]==false){
                dfs(graph,vis,i,res);
            }
        }
        return res;
    }
}
```

- One boolean `vis[]` cannot tell "visited because safe" from "visited because it is on a cycle".
- A node pointing at an already-visited **safe** node is wrongly marked unsafe, and cycle nodes can be wrongly added.
- Tested: 295/800 and 472/800.

![Why the first attempt was wrong](svgs/es_wrong.svg)

### Java code — three states + sort

```java
class Solution {
    private boolean dfs(int[][] graph,int [] vis,int i,List<Integer> res){
        vis[i]=1;
        boolean isSafe=true;
        for(var nbr:graph[i]){
            if(vis[nbr]==0){
                isSafe=isSafe& dfs(graph,vis,nbr,res);
            }else if(vis[nbr]==2){
                isSafe=isSafe&true;
            }else{
                isSafe=isSafe&false;
            }
        }
        if(isSafe==true) {
            vis[i]=2;
            res.add(i);}
        return isSafe;
    }
    public List<Integer> eventualSafeNodes(int[][] graph) {
        List<Integer> res=new ArrayList<>();
        int [] vis=new int[graph.length];
        for(int i=0;i<graph.length;i++){
            if(vis[i]==0){
                dfs(graph,vis,i,res);
            }
        }
        Collections.sort(res);
        return res;
    }
}
```

### Java code — three states, no sort

Add the safe nodes in index order after each DFS call, so no sort is needed:

```java
class Solution {
    private boolean dfs(int[][] graph,int [] vis,int i,List<Integer> res){
        vis[i]=1;
        boolean isSafe=true;
        for(var nbr:graph[i]){
            if(vis[nbr]==0){
                isSafe=isSafe& dfs(graph,vis,nbr,res);
            }else if(vis[nbr]==2){
                 isSafe=isSafe&true;
            }else{
                 isSafe=isSafe&false;
            }
        }
        if(isSafe==true) {
            vis[i]=2;
           // res.add(i);
           }
        return isSafe;
    }
    public List<Integer> eventualSafeNodes(int[][] graph) {
        List<Integer> res=new ArrayList<>();
        int [] vis=new int[graph.length];
        for(int i=0;i<graph.length;i++){
            if(vis[i]==0){
                dfs(graph,vis,i,res);
            }
            if(vis[i]==2){
                res.add(i);
            }
        }
        //Collections.sort(res);
        return res;
    }
}
```

### The logic

- A node is unsafe if some path from it reaches a **cycle**, or reaches a node that is already known to be unsafe.
- **DFS with three states:**
  - `0` = unvisited;
  - `1` = on the current DFS path, or known unsafe;
  - `2` = safe.
- Reaching a node in state `1` means a cycle, so `isSafe = false`. State 1 is never cleared, so an unsafe node stays unsafe for later DFS calls too.
- If every neighbour is safe, set `vis[i] = 2`. Then either add `i` and sort at the end, or collect every `i` with `vis[i] == 2` in index order (no sort).

![The logic: DFS with three states](svgs/es_logic.svg)

### Dry run

![Find eventual safe states dry run on Example 1](svgs/es_dry.svg)

### Time and space complexity

- **Time:** `O(V + E)` for the DFS, plus `O(V log V)` for the sort in the first version.
- **Space:** `O(V)` for `vis` and the recursion.

![Find eventual safe states edge cases](svgs/esedge_cases.svg)

---

# Q4. LC 1202 — Smallest String With Swaps (Medium)

### Problem description

You are given a string `s`, and an array of pairs of indices in the string `pairs`, where `pairs[i] = [a, b]` indicates 2 indices (0-indexed) of the string.

You can swap the characters at any pair of indices in the given `pairs` **any number of times**.

Return the lexicographically smallest string that `s` can be changed to after using the swaps.

### Constraints

- `1 <= s.length <= 10^5`
- `0 <= pairs.length <= 10^5`
- `0 <= pairs[i][0], pairs[i][1] < s.length`
- `s` only contains lower case English letters.

### Examples

- **Example 1:** `s = "dcab"`, `pairs = [[0,3],[1,2]]` → `"bacd"`
- **Example 2:** `s = "dcab"`, `pairs = [[0,3],[1,2],[0,2]]` → `"abcd"`
- **Example 3:** `s = "cba"`, `pairs = [[0,1],[1,2]]` → `"abc"`

![Smallest string with swaps: what it asks](svgs/ss_ask.svg)

### Java code — DSU + array of PriorityQueues

The DSU is the same class as in Q2.

```java
    // uses the DSU from Q2
    public String smallestStringWithSwaps(String s, List<List<Integer>> pairs) {
        DSU d=new DSU(s.length());
        for(int i=0;i<s.length();i++){
            d.makeSet(i);
        }
        for(var p:pairs){
            int u=p.get(0);
            int v=p.get(1);
            d.union(u,v);
        }
        PriorityQueue<Character>[] pqs=new PriorityQueue[s.length()];
        for(int i=0;i<pqs.length;i++){
            pqs[i]=new PriorityQueue<Character>();
        }
        for(int i=0;i<s.length();i++){
            int p=d.find(i);
            char ch=s.charAt(i);
            pqs[p].add(ch);
        }
        StringBuilder res=new StringBuilder();
        for(int i=0;i<s.length();i++){
            int p=d.find(i);
            char ch=pqs[p].remove();
            res.append(ch);
        }
        return res.toString();
    }
}
```

### Java code — DSU + HashMap of PriorityQueues

```java
    // uses the DSU from Q2
    public String smallestStringWithSwaps(String s, List<List<Integer>> pairs) {
        DSU d=new DSU(s.length());
        for(int i=0;i<s.length();i++){
            d.makeSet(i);
        }
        for(var p:pairs){
            int u=p.get(0);
            int v=p.get(1);
            d.union(u,v);
        }
        Map<Integer,PriorityQueue<Character>>pqs=new HashMap<>();
        for(int i=0;i<s.length();i++){
            int p=d.find(i);
            pqs.putIfAbsent(p,new PriorityQueue<>());
            pqs.get(p).add(s.charAt(i));
        }
        StringBuilder res=new StringBuilder();
        for(int i=0;i<s.length();i++){
            int p=d.find(i);
            char ch=pqs.get(p).remove();
            res.append(ch);
        }
        return res.toString();
    }
}
```

### The logic

- Swaps are transitive. If `[0,2]` and `[2,5]` can be swapped, then indices 0, 2 and 5 can be arranged in **any** order. So each connected group of indices is a DSU set.
- `makeSet` every index first. Indices that are in no pair stay as their own set, and `find` never returns -1.
- Put a **min-heap** of letters on every root.
- Rebuild the string from left to right: position `i` takes the smallest letter left in its root's heap.
- The HashMap version only creates heaps for roots that exist.

![The logic: DSU groups plus a min-heap per group](svgs/ss_logic.svg)

### Dry run

![Smallest string with swaps dry run](svgs/ss_dry.svg)

### Time and space complexity

- **Time:** `O(n log n + p · α(n))`. Every letter is added to and removed from a heap once.
- **Space:** `O(n)` for the DSU and the heaps.

![Smallest string with swaps edge cases](svgs/ssedge_cases.svg)

---

# Q5. LC 803 — Bricks Falling When Hit (Hard)

### Problem description

You are given an `m x n` binary `grid`, where each `1` represents a brick and `0` represents an empty space. A brick is **stable** if:
- It is directly connected to the top of the grid, or
- At least one other brick in its four adjacent cells is **stable**.

You are also given an array `hits`, which is a sequence of erasures we want to apply. Each time we want to erase the brick at the location `hits[i] = (rowi, coli)`, the brick at that location (if it exists) will disappear. Some other bricks may no longer be stable because of that erasure and will **fall**. Once a brick falls, it is **immediately** erased from the `grid` (i.e., it does not land on other stable bricks).

Return *an array* `result`*, where each* `result[i]` *is the number of bricks that will* **fall** *after the* `ith` *erasure is applied.*

Note that an erasure may refer to a location with no brick, and if it does, no bricks drop.

### Constraints

- `m == grid.length`, `n == grid[i].length`
- `1 <= m, n <= 200`
- `grid[i][j]` is `0` or `1`.
- `1 <= hits.length <= 4 * 10^4`
- `hits[i].length == 2`, `0 <= xi <= m - 1`, `0 <= yi <= n - 1`
- All `(xi, yi)` are unique.

### Examples

- **Example 1:** `grid = [[1,0,0,0],[1,1,1,0]]`, `hits = [[1,0]]` → `[2]`. Erasing `(1,0)` leaves `(1,1)` and `(1,2)` unsupported, so they fall.
- **Example 2:** `grid = [[1,0,0,0],[1,1,0,0]]`, `hits = [[1,1],[1,0]]` → `[0,0]`. No brick falls after either erasure.

![Bricks falling when hit: what it asks](svgs/br_ask.svg)

### Java code

The DSU class (with `getSize`) is not on the handwritten pages. The one below is added to match how `hitBricks` uses it.

```java
class Solution {
    // DSU with size (this class is not on the handwritten pages; added to match how hitBricks uses it)
    class DSU{
        int[] par;
        int[] size;
        DSU(int v){
            par=new int[v];
            size=new int[v];
        }
        public void makeSet(int v){
            par[v]=v;
            size[v]=1;
        }
        public int find(int v){
            if(v==par[v]) return v;
            return par[v]=find(par[v]);
        }
        public int getSize(int root){
            return size[root];
        }
        public void union(int v1,int v2){
            int p1=find(v1),p2=find(v2);
            if(p1==p2) return;
            if(size[p1]<size[p2]){int t=p1;p1=p2;p2=t;}
            par[p2]=p1;
            size[p1]+=size[p2];
        }
    }
    void handleUnionOfAllNbrs(int[][] grid, int i, int j,DSU d){
        int n=grid[0].length;
        int m=grid.length;
            int bno = i * n + j + 1;
            int[][] dirs={{1,0},{-1,0},{0,1},{0,-1}};
            for(int[] dir: dirs){
                int ni = i + dir[0];
                int nj = j + dir[1];

                if(ni >= 0 && ni < m && nj >= 0 && nj < n && grid[ni][nj] == 1){
                    int nbno = ni * n + nj + 1;
                    d.union(bno, nbno);
                }
            }

            if(i == 0){
                d.union(0, bno);
            }
        }
    public int[] hitBricks(int[][] grid, int[][] hits) {
        int m=grid.length;
        int n=grid[0].length;
        DSU d=new DSU(m*n+1);
        for(int i=0;i<m*n+1;i++){
            d.makeSet(i);
        }
        for(var hit:hits){
            int x=hit[0];
            int y=hit[1];
            if(grid[x][y]==1) grid[x][y]=2;
        }

        for(int i=0;i<m;i++){
            for(int j=0;j<n;j++){
                if(grid[i][j]==1){
                    handleUnionOfAllNbrs(grid, i, j,d);
                }
            }
        }
         int[] res = new int[hits.length];
        for(int i = hits.length - 1; i >= 0; i--){
            int x = hits[i][0];
            int y = hits[i][1];

            if(grid[x][y] == 2){
                int bricksIn0 = d.getSize(d.find(0));
                grid[x][y] = 1;
                handleUnionOfAllNbrs(grid, x, y,d);
                int newBricksIn0 = d.getSize(d.find(0));
                if(newBricksIn0 > bricksIn0){
                 res[i] =  newBricksIn0 - bricksIn0 - 1;
                }

            }
        }
         return res;
    }
}
```

### The logic

- Removing a brick is hard for a DSU, because a DSU can only **join** sets. So go **backwards in time**: remove all hit bricks first (mark them `2`), build the DSU, then add the hits back from last to first.
- **Virtual node 0 = the roof.** Brick `(i, j)` is node `i·n + j + 1`, and every brick in row 0 is unioned with node 0. Bricks in the roof's set are the stable ones.
- **Adding hit `i` back:**
  - `fallen = newRoofSize − oldRoofSize − 1`, where the −1 is the hit brick itself;
  - only bricks that joined the roof because of this brick had fallen.
- **The `grid[x][y] == 2` check:** a hit on an empty cell must add nothing.
  - Without it, the empty cell is "added back" as a brick, and the counts go wrong.
  - For example, `[[1,1,1],[0,1,0],[0,0,0]]` with hits `[[0,2],[2,0],[0,1],[1,2]]` should give `[0,0,1,0]`, but gives `[0,0,2,0]` without the check.

![The logic: reverse the hits plus DSU with a roof node](svgs/br_logic.svg)

### Dry run

![Bricks falling when hit dry run](svgs/br_dry.svg)

### Time and space complexity

- **Time:** `O((m·n + h) · α(m·n))`. Every cell is unioned with up to 4 neighbours once, and every hit once more.
- **Space:** `O(m · n)` for the DSU.

![Bricks falling when hit edge cases](svgs/bredge_cases.svg)

---

# Q6. LC 753 — Cracking the Safe (Hard)

### Problem description

There is a safe protected by a password. The password is a sequence of `n` digits where each digit can be in the range `[0, k - 1]`.

The safe has a peculiar way of checking the password. When you enter in a sequence, it checks the **most recent** `n` **digits** that were entered each time you type a digit. For example, if the correct password is `"345"` and you enter `"012345"`, the safe unlocks after typing `5`, because the most recent 3 digits are then `"345"`.

Return *any string of* **minimum length** *that will unlock the safe* **at some point** *of entering it*.

### Constraints

- `1 <= n <= 4`
- `1 <= k <= 10`
- `1 <= k^n <= 4096`

### Examples

- **Example 1:** `n = 1`, `k = 2` → `"10"`. `"01"` also works.
- **Example 2:** `n = 2`, `k = 2` → `"01100"`. It contains `"00"`, `"01"`, `"10"` and `"11"`. `"01100"`, `"10011"` and `"11001"` would also unlock the safe.

![Cracking the safe: what it asks](svgs/cs_ask.svg)

### Java code (DFS / backtracking)

```java
class Solution {
    public boolean solve(int n,int k,StringBuilder sb,Set<String>vis,int pow){
     if(pow==vis.size()){
         return true;
     }
     boolean ans=false;
     for(int j=0;j<k;j++){
         sb.append(j);
         String s1=sb.substring(sb.length()-n);
         if(vis.contains(s1)==false){
             vis.add(s1);
            ans= solve(n,k,sb,vis,pow);
            if(ans==true) return true;
            vis.remove(s1);

         }
          sb.deleteCharAt(sb.length()-1);
     }
     return false;
    }
    public String crackSafe(int n, int k) {
        Set<String>set=new HashSet<>();
        int pow=(int)Math.pow(k,n);
        StringBuilder sb=new StringBuilder();
        for(int i=0;i<n;i++){
            sb.append('0');
        }
        set.add(sb.toString());
        solve(n,k,sb,set,pow);
        return sb.toString();
    }
}
```

### The logic

- There are `k^n` passwords, and each new digit creates exactly one new password (the last `n` digits). So the shortest answer has length `k^n + n − 1`, and every new digit must create a **new** password.
- Start with `n` zeros. Try appending each digit `0..k−1`, and keep it only if the new last-`n` window has not been seen.
- If no digit works, **backtrack**: remove the digit and its window from the set.
- Stop as soon as the set has all `k^n` passwords.
- This is a Hamiltonian-style path over passwords: visit each one exactly once.

![The logic: DFS and backtracking over windows](svgs/cs_logic.svg)

### Dry run

![Cracking the safe dry run n = 3, k = 2](svgs/cs_dry.svg)

### Time and space complexity

- **Time:** about `O(k^n · k · n)` in practice; each step builds a window of length `n`. Backtracking is rare, and the answer is found almost greedily.
- **Space:** `O(k^n · n)` for the set and the StringBuilder, plus `O(k^n)` recursion depth.

![Cracking the safe edge cases](svgs/csedge_cases.svg)

---

# Q7. LC 787 — Cheapest Flights Within K Stops (Medium)

### Problem description

There are `n` cities connected by some number of flights. You are given an array `flights` where `flights[i] = [fromi, toi, pricei]` indicates that there is a flight from city `fromi` to city `toi` with cost `pricei`.

You are also given three integers `src`, `dst`, and `k`. Return the **cheapest price** from `src` to `dst` with at most `k` stops. If there is no such route, return `-1`.

### Constraints

- `1 <= n <= 100`
- `0 <= flights.length <= (n * (n - 1) / 2)`
- `flights[i].length == 3`, `0 <= fromi, toi < n`, `fromi != toi`
- `1 <= pricei <= 10^4`
- There will not be any multiple flights between two cities.
- `0 <= src, dst, k < n`, `src != dst`

### Examples

- **Example 1:** `n = 4`, `flights = [[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]]`, `src = 0`, `dst = 3`, `k = 1` → `700`. The route `0 → 1 → 3` costs 700. The route `0 → 1 → 2 → 3` is cheaper (400) but uses 2 stops.
- **Example 2:** `n = 3`, `flights = [[0,1,100],[1,2,100],[0,2,500]]`, `src = 0`, `dst = 2`, `k = 1` → `200`
- **Example 3:** the same flights with `k = 0` → `500`

![Cheapest flights within K stops: what it asks](svgs/cf_ask.svg)

### Java code — bounded Bellman-Ford

```java
class Solution {
    public int CheapestFlight(int n, int[][] flights, int src, int dst, int k) {
              int [] dist=new int[n];
        Arrays.fill(dist,Integer.MAX_VALUE);
        dist[src]=0;
        int[] dist1=null;
        for(int i=0;i<=k;i++){
            dist1=dist.clone();
            for(var flight:flights){
                int u=flight[0];
                int v=flight[1];
                int wt=flight[2];
                if(dist[u]!=Integer.MAX_VALUE){
                    dist1[v]=Math.min(dist[u]+wt,dist1[v]);
                }
            }
            dist=dist1;
        }
        return dist[dst]==Integer.MAX_VALUE?-1:dist[dst];
    }
}
```

### Java code — level-order BFS

The same level-order BFS (queue of `{stops, node, dist}`) written in Java; tested 800/800.

```java
class Solution {
    /* Function to find cheapest price from
    src to dst with at most k stops */
    public int CheapestFlight(int n, int[][] flights, int src, int dst, int k) {

        // To store the graph
        List<int[]>[] adj = new ArrayList[n];
        for (int i = 0; i < n; i++) adj[i] = new ArrayList<>();

        // Adding edges to the graph
        for (int[] it : flights) {
            adj[it[0]].add(new int[]{it[1], it[2]});
        }

        // To store minimum distance
        int[] minDist = new int[n];
        Arrays.fill(minDist, (int) 1e9);
        minDist[src] = 0;

        /* Queue storing the elements of
        the form {stops, node, dist} */
        Queue<int[]> q = new LinkedList<>();

        // Add the source to the queue
        q.add(new int[]{0, src, 0});

        // Until the queue is empty
        while (!q.isEmpty()) {

            // Get the element from queue
            int[] p = q.poll();

            int stops = p[0]; // stops
            int node = p[1];  // node
            int dist = p[2];  // distance

            /* If the number of stops taken exceed k,
            skip and move to the next element */
            if (stops > k) continue;

            // Traverse all the neighbors
            for (int[] it : adj[node]) {

                int adjNode = it[0]; // Adjacent node
                int edgeWt = it[1];  // Edge weight

                /* If the tentative distance to
                reach adjacent node is smaller
                than the known distance and number
                of stops doesn't exceed k */
                if (dist + edgeWt < minDist[adjNode] && stops <= k) {

                    // Update the known distance
                    minDist[adjNode] = dist + edgeWt;

                    // Add the new element to queue
                    q.add(new int[]{stops + 1, adjNode, dist + edgeWt});
                }
            }
        }

        /* If the destination is
        unreachable, return -1 */
        if (minDist[dst] == (int) 1e9)
            return -1;

        // Otherwise return the result
        return minDist[dst];
    }
}
```

### The logic

- **`k` stops = at most `k + 1` flights**, so run Bellman-Ford for only `k + 1` rounds. Round `r` finds the cheapest price using at most `r` flights.
- **Why `dist.clone()`:**
  - with one array, round 1 could set `B = 10` from `A → B` and then use `B → C` in the **same** round, which is 2 flights in one round;
  - with the clone, reads come from `dist` (the last round) and writes go into `dist1`.
- `if(dist[u] != MAX_VALUE)` stops `MAX_VALUE + wt` from overflowing into a negative number.
- **Plain Dijkstra fails here:** a min-heap orders by **cost**, so it can spend all the stops on a cheap long path. The level-order BFS orders by **stops** instead, and keeps the cheapest price found for each node.

![The logic: k + 1 rounds of Bellman-Ford on a cloned array](svgs/cf_logic.svg)

### Dry run

![Cheapest flights Bellman-Ford dry run on 8 cities](svgs/cf_dry.svg)

### Time and space complexity

| | Bellman-Ford | Level-order BFS |
|---|---|---|
| Time | `O(k · E)` — scans every flight in each of the `k + 1` rounds | about `O(E · k)` worst case — only explores flights out of reached cities |
| Space | `O(n)` — two arrays | `O(n + E)` — adjacency list + queue |
| Code | very short, no graph needed | needs the adjacency list |

![Cheapest flights within K stops edge cases](svgs/cfedge_cases.svg)

---

