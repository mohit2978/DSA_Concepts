# DSU Problems

Three questions: **LC 1319 Number of Operations to Make Network Connected**, **LC 990 Satisfiability of Equality Equations** and **LC 399 Evaluate Division**.

---

# Q1. LC 1319 — Number of Operations to Make Network Connected (Medium)

### Problem description

There are `n` computers numbered from `0` to `n - 1` connected by ethernet cables `connections` forming a network where `connections[i] = [ai, bi]` represents a connection between computers `ai` and `bi`. Any computer can reach any other computer directly or indirectly through the network.

You are given an initial computer network `connections`. You can extract certain cables between two directly connected computers, and place them between any pair of disconnected computers to make them directly connected.

Return the *minimum number of times* you need to do this in order to make all the computers connected. If it is not possible, return `-1`.

### Constraints

* `1 <= n <= 10^5`
* `1 <= connections.length <= min(n * (n - 1) / 2, 10^5)`
* `connections[i].length == 2`
* `0 <= ai, bi < n`
* `ai != bi`
* There are no repeated connections.
* No two computers are connected by more than one cable.

### Examples

### Example 1:

**Input:** `n = 4`, `connections = [[0,1],[0,2],[1,2]]`
**Output:** `1`
**Explanation:** Remove cable between computer 1 and 2 and place between computers 1 and 3.

### Example 2:

**Input:** `n = 6`, `connections = [[0,1],[0,2],[0,3],[1,2],[1,3]]`
**Output:** `2`
**Explanation:** We need 2 extra cables to connect computers 4 and 5. We can extract cables `[1,2]` and `[1,3]` and use them to connect computers 4 and 5.

### Example 3:

**Input:** `n = 6`, `connections = [[0,1],[0,2],[0,3],[1,2]]`
**Output:** `-1`
**Explanation:** There are not enough cables to connect all computers.

![Make network connected: what it asks](svgs/dp1_ask.svg)

### Java code — my solution (DSU, count spare cables)

```java
class Solution {
  public class DSU {
    int[] par;
    int[] rank;

    DSU(int v) {
      par = new int[v];
      rank = new int[v];
      for (int i = 0; i < par.length; i++) {
        par[i] = i;
        rank[i] = 0;
      }
    }


    public int find(int x) {
      if (x == par[x]) return x;
      int parent = find(par[x]);
      par[x] = parent; // for compression
      return parent;
    }

    public int getparent(int i) {
      return par[i];
    }

    public int connectedComponents() {
      int cnt = 0;
      for (int i = 0; i < par.length; i++) {
        if (par[i] == i) cnt++;
      }
      return cnt;
    }

    public void union(int x, int y) {
      if (rank[x] == rank[y]) {
        par[x] = y;
        rank[y]++;
      } else if (rank[x] < rank[y]) {
        par[x] = y;
      } else if (rank[x] > rank[y]) {
        par[y] = x;
      }
    }
  }

  private int findRedundantConnection(int n,int[][] edges) {
    DSU d = new DSU(n);
    int res = 0;
    for (int i = 0; i < edges.length; i++) {
      int v1 = edges[i][0];
      int v2 = edges[i][1];
      int p1 = d.find(v1);
      int p2 = d.find(v2);
      if (p1 != p2) {
        d.union(p1, p2);
      } else {
        res++;
      }
    }
    int comp = d.connectedComponents();
    return comp - res > 1 ? -1 : comp - 1;
  }

  public int solve(int n, int[][] Edge) {
    return findRedundantConnection(n,Edge);
  }
}
```

### The logic

- **Law of trees:** connecting `n` computers needs at least `n − 1` cables. With fewer cables it is impossible (`-1`). With `n − 1` or more, it is always possible, because spare cables can be moved.
- A **spare cable** is one whose two ends are already connected (`find(v1) == find(v2)`). That is `res++` in my code.
- Every extra component needs one cable, so the answer is **components − 1**.
- My check `comp - res > 1 ? -1 : comp - 1` says: if the spares are not enough to join the components, return -1.

![The logic: components minus one](svgs/dp1_logic.svg)

### Cleaner version (O(1) early exit + live component count)

The cable check can be done in `O(1)` before building the DSU:

```java
if (edges.length < n - 1) return -1;
```

After this check there are always enough spare cables, so `res` is no longer needed. Instead of counting `par[i] == i` in a loop at the end, start with `components = n` and do `components--` on every successful union.

```java
class Solution {
    class DSU {
        int[] par;
        int[] rank;
        int components; // Track dynamically

        DSU(int n) {
            par = new int[n];
            rank = new int[n];
            components = n; // Start with N isolated islands
            for (int i = 0; i < n; i++) {
                par[i] = i;
                rank[i] = 0;
            }
        }

        public int find(int x) {
            if (x == par[x]) return x;
            par[x] = find(par[x]); // Path compression
            return par[x];
        }

        public void union(int x, int y) {
            int p1 = find(x);
            int p2 = find(y);
            
            // If they are already connected, do nothing
            if (p1 == p2) return; 

            // Union by Rank
            if (rank[p1] < rank[p2]) {
                par[p1] = p2;
            } else if (rank[p1] > rank[p2]) {
                par[p2] = p1;
            } else {
                par[p1] = p2;
                rank[p2]++;
            }
            // A successful merge reduces total components by 1
            components--; 
        }
    }

    public int makeConnected(int n, int[][] edges) {
        // O(1) Math Check: Do we have enough cables?
        if (edges.length < n - 1) {
            return -1;
        }

        DSU d = new DSU(n);
        
        // Build the network
        for (int[] edge : edges) {
            d.union(edge[0], edge[1]);
        }
        
        // We need (Islands - 1) cables to connect the remaining islands.
        // We already know we have enough redundant cables because of our early exit check.
        return d.components - 1;
    }
}
```

### Dry run (my solution)

![Q1 code dry run](svgs/dp1_dry.svg)

### Time and space complexity

- **Time:** `O(n + E · α(n))`. One DSU operation per cable, plus the `O(n)` component count (the cleaner version skips that loop).
- **Space:** `O(n)` for `par[]` and `rank[]`.

![Q1 edge cases](svgs/dp1edge_cases.svg)

---

# Q2. LC 990 — Satisfiability of Equality Equations (Medium)

### Problem description

You are given an array of strings `equations` that represent relationships between variables, where each string `equations[i]` is of length `4` and takes one of two different forms: `"xi==yi"` or `"xi!=yi"`. Here, `xi` and `yi` are lowercase letters (not necessarily different) that represent one-letter variable names.

Return `true` if it is possible to assign integers to variable names so as to satisfy all the given equations, or `false` otherwise.

### Constraints

- `1 <= equations.length <= 500`
- `equations[i].length == 4`
- `equations[i][0]` is a lowercase letter.
- `equations[i][1]` is either `'='` or `'!'`.
- `equations[i][2]` is `'='`.
- `equations[i][3]` is a lowercase letter.

### Examples

- **Example 1:** `["a==b","b!=a"]` → `false`. If we assign `a = 1` and `b = 1`, the first equation is satisfied but not the second. There is no way to satisfy both.
- **Example 2:** `["b==a","a==b"]` → `true`. Assign `a = 1` and `b = 1`.

![Satisfiability of equality equations: what it asks](svgs/dp2_ask.svg)

### Java code

The DSU is the usual one. The only change is that `union` checks `p1 != p2` before calling `unionHelper`.

```java
class Solution {
        class DSU{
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
            public void union(int v1,int v2){
                int p1=this.find(v1);
                int p2=this.find(v2);
                if(p1!=p2) this.unionHelper(p1,p2);
            }
        }
```

**Version 1** (my code: it handles the two failing test cases separately):

```java
    public boolean equationsPossible(String[] equations) {
        DSU d=new DSU(26);
        List<Integer>notEqualList=new ArrayList<>();
        for(int i=0;i<equations.length;i++){
            if(equations[i].charAt(1)=='='){
                int v1=(int)(equations[i].charAt(0)-'a');
                int v2=(int)(equations[i].charAt(3)-'a');
                if(d.find(v1)==-1) d.makeSet(v1);
                if(d.find(v2)==-1) d.makeSet(v2);
                d.union(v1,v2);
            }else notEqualList.add(i);
        }
        for(int i=0;i<notEqualList.size();i++){
            int idx=notEqualList.get(i);
              int v1=(int)(equations[idx].charAt(0)-'a');
              int v2=(int)(equations[idx].charAt(3)-'a');
              if(v1==v2) return false;
              int p1=d.find(v1);
              int p2=d.find(v2);
              if(p1==-1||p2==-1) continue;

             if(p1==p2) return false;
        }
        return true;
    }
}
```

**Version 2** (`makeSet` for the `!=` letters too, so both failing cases are handled the same way):

```java
    public boolean equationsPossible(String[] equations) {
        DSU d=new DSU(26);
        List<Integer>notEqualList=new ArrayList<>();
        for(int i=0;i<equations.length;i++){
            if(equations[i].charAt(1)=='='){
                int v1=(int)(equations[i].charAt(0)-'a');
                int v2=(int)(equations[i].charAt(3)-'a');
                if(d.find(v1)==-1) d.makeSet(v1);
                if(d.find(v2)==-1) d.makeSet(v2);
                d.union(v1,v2);
            }else notEqualList.add(i);
        }
        for(int i=0;i<notEqualList.size();i++){
            int idx=notEqualList.get(i);
              int v1=(int)(equations[idx].charAt(0)-'a');
              int v2=(int)(equations[idx].charAt(3)-'a');
              if(d.find(v1)==-1) d.makeSet(v1);
              if(d.find(v2)==-1) d.makeSet(v2);
              int p1=d.find(v1);
              int p2=d.find(v2);
              if(p1==p2) return false;
        }
        return true;
    }
}
```

### The logic

- `==` is transitive: `a == b` and `b == c` give `a == c`. So put all letters that must be equal into one **DSU set** (26 letters, index `ch − 'a'`).
- **Pass 1:** union every `==`.
- **Pass 2:** for every `x != y`, if `find(x) == find(y)` they are forced equal, so return `false`.
  - Two passes are needed because an `==` that comes later can still join the two letters.
- **Two test cases failed at first:**
  - `["c==c","b==d","x!=z"]` should be `true`. `x` and `z` never appear in an `==`, so their `find()` is -1. They are not in any set, so they are not equal.
  - `["a!=a"]` should be `false`. `v1 == v2` here, so it is always a contradiction.
- Version 1 handles them with `if(v1==v2) return false;` and `if(p1==-1||p2==-1) continue;`. Version 2 just calls `makeSet` first. Then `a` and `a` share a root, which gives `false`, and `x` and `z` get different roots, which is fine.

![The logic: union all ==, then check every !=](svgs/dp2_logic.svg)

### Dry run (version 2)

`["a==b","b==c","d==f","e==g","g!=m","f!=n","e==m"]` → `false`. `g` and `m` end up in the same set through `e`.

![Q2 code dry run](svgs/dp2_dry.svg)

### Time and space complexity

- **Time:** `O(n · α(26)) ≈ O(n)`, two passes over the equations.
- **Space:** `O(26)` for the DSU plus `O(n)` for `notEqualList`.

![Q2 edge cases](svgs/dp2edge_cases.svg)

---

# Q3. LC 399 — Evaluate Division (Medium)

### Problem description

You are given an array of variable pairs `equations` and an array of real numbers `values`, where `equations[i] = [Ai, Bi]` and `values[i]` represent the equation `Ai / Bi = values[i]`. Each `Ai` or `Bi` is a string that represents a single variable.

You are also given some `queries`, where `queries[j] = [Cj, Dj]` represents the `j`th query, where you must find the answer for `Cj / Dj = ?`.

Return the answers to all queries. If a single answer cannot be determined, return `-1.0`.

**Note:** The input is always valid. You may assume that evaluating the queries will not result in division by zero and that there is no contradiction.

### Constraints

- `1 <= equations.length <= 20`
- `equations[i].length == 2`
- `1 <= Ai.length, Bi.length <= 5`
- `values.length == equations.length`
- `0.0 < values[i] <= 20.0`
- `1 <= queries.length <= 20`
- `queries[i].length == 2`
- `1 <= Cj.length, Dj.length <= 5`
- `Ai, Bi, Cj, Dj` consist of lower case English letters and digits.

### Examples

- **Example 1:**
  - `equations = [["a","b"],["b","c"]], values = [2.0,3.0]`
  - `queries = [["a","c"],["b","a"],["a","e"],["a","a"],["x","x"]]`
  - Output: `[6.00000,0.50000,-1.00000,1.00000,-1.00000]`
  - Given `a / b = 2.0` and `b / c = 3.0`, so `a / c = 6`, `b / a = 0.5`, `a / e = -1`, `a / a = 1`, `x / x = -1`.
- **Example 2:**
  - `equations = [["a","b"],["b","c"],["bc","cd"]], values = [1.5,2.5,5.0]`
  - `queries = [["a","c"],["c","b"],["bc","cd"],["cd","bc"]]`
  - Output: `[3.75000,0.40000,5.00000,0.20000]`
- **Example 3:**
  - `equations = [["a","b"]], values = [0.5]`
  - `queries = [["a","b"],["b","a"],["a","c"],["x","y"]]`
  - Output: `[0.50000,2.00000,-1.00000,-1.00000]`

![Evaluate division: what it asks](svgs/dp3_ask.svg)

### First attempt (wrong) — weight stored on the roots directly

Only the DSU part was written:

```java
class Solution {
    class parent{
        int par;
        double wt;
        parent(int par,double wt){
            this.par=par;
            this.wt=wt;
        }

    }
    class DSU{
        private parent [] par;
        private int[] rank;
        DSU(int v){
            par=new parent[v];
            rank=new int[v];
            for(int i=0;i<v;i++){
                par[i]=new parent(-1,-1);
            }
        }
        public void makeSet(int v){
            par[v].par=v;
            par[v].wt=1;
            rank[v]=0;
        }
        public int find(int v){
            if(par[v].par==-1) return par[v].par;
            if(v==par[v].par) return par[v].par;
            return find(par[v].par);
            //par[v]=parent;
            //return parent;
        }
        public double traverse(int v,int parent){
            if(par[v].par==-1) return -1;
            if(v==parent) return 1;
            return traverse(par[v].par,parent)*par[v].wt;
        }
        private void unionHelper(int p1,int p2,double wt){
            if(rank[p1]==rank[p2]){
                par[p1].par=p2;
                par[p1].wt=wt;
                rank[p2]++;
            }
            else if(rank[p1]<rank[p2]){
                par[p1].par=p2;
                par[p1].wt=wt;
            }
            else{
                par[p2].par=p1;
                par[p2].wt=1/wt;
            }
        }
        public void union(int v1,int v2,double wt){
            int p1=this.find(v1);
            int p2=this.find(v2);
            if(p1!=p2) this.unionHelper(p1,p2,wt);
        }
    }
```

- `unionHelper` stores the **given** weight between `v1` and `v2` on the **roots** `p1` and `p2`. That is only correct when `v1` and `v2` are roots themselves.
- **Example:**
  - Start with `d / e = 5` and `f / g = 3`. Then `d / f = 2` links root `e` to root `g` with weight 2.
  - The real value is `e / g = (d/5) / (f/3) = 1.2`, not 2.
- Also, `find()` has no path compression, so `traverse()` walks the whole chain on every query.

![Why the first attempt was wrong](svgs/dp3_wrong.svg)

### Java code — weighted DSU (HashMap of strings)

```java
class Solution {
    class DSU{
            HashMap<String, String> parent;
            HashMap<String, Double> mult;
        DSU(){
            parent = new HashMap<>();
             mult = new HashMap<>();
             }

        public void makeSet(String x){
            if(parent.containsKey(x) == false){
                parent.put(x, x);
                mult.put(x, 1.0);
            }
        }
        public boolean isPresent(String x){
            return parent.containsKey(x);
        }
        public Double getMutiple(String x){
            return mult.get(x);
        }
        public String find(String x){
           if(parent.get(x).equals(x)){
                   return parent.get(x);
               }
            String cp = parent.get(x);
            String np = find(cp);

            mult.put(x, mult.get(cp) * mult.get(x));
            parent.put(x, np);

            return np;

        }
        private void unionHelper(String s1,String s2,String p1,String p2,double wt){
            double val=(mult.get(s2)*wt)/mult.get(s1);
            parent.put(p1,p2);
            mult.put(p1,val);
         }
        public void union(String s1,String s2,double wt){
            String p1=this.find(s1);
            String p2=this.find(s2);
            if(p1.equals(p2)==false) this.unionHelper(s1,s2,p1,p2,wt);
        }
    }
    public double[] calcEquation(List<List<String>> equations, double[] values, List<List<String>> queries) {
        DSU d=new DSU();
        double[] res=new double[queries.size()];
        int it=0;
        for(int i=0;i<equations.size();i++){
            String s1=equations.get(i).get(0);
            String s2=equations.get(i).get(1);
             d.makeSet(s1);
             d.makeSet(s2);
        }
       for(int i=0;i<equations.size();i++){
            String s1=equations.get(i).get(0);
            String s2=equations.get(i).get(1);
            d.union(s1,s2,values[i]);
        }
        for(int i=0;i<queries.size();i++){
            String v1=queries.get(i).get(0);
            String v2=queries.get(i).get(1);
            if(d.isPresent(v1)==false||d.isPresent(v2)==false){
                res[it++]=-1;
                continue;
            }
            String p1=d.find(v1);
            String p2=d.find(v2);
            if(p1.equals(p2)==false){
                res[it++]=-1;
                continue;
            }
            res[it++]=d.getMutiple(v1)/d.getMutiple(v2);

        }

        return res;
    }
}
```

### The logic (weighted DSU)

- Variables are strings (they can be like `"bc"`), so use HashMaps: `parent` (string → string) and `mult` (string → double).
- **`mult[x] = x / parent(x)`**, which says how many times its parent `x` is.
- **`find` with path compression:**
  - while returning, `mult[x] = mult[cp] · mult[x]` and `parent[x] = root`;
  - after that, `mult[x] = x / root`.
- **`union(s1, s2, wt)`** with `s1 / s2 = wt` and roots `p1`, `p2`:
  - `p1 / p2 = (s1 / mult[s1]) / (s2 / mult[s2]) = wt · mult[s2] / mult[s1]`;
  - so `parent[p1] = p2` and `mult[p1] = val`. No union by rank is used here.
- **Query `x / y`:**
  - either variable missing → `-1`;
  - different roots → `-1` (for example `a/b = 4`, `c/d = 8`, then `a/d` cannot be found);
  - otherwise the answer is `mult[x] / mult[y]`.
- **Example:** `b = 30a` and `c = 20a` give `b / c = 30 / 20 = 1.5`.

![The logic: weighted DSU](svgs/dp3_logic.svg)

### Dry run (weighted DSU)

Equations `b/a=2, c/b=3, d/c=4, e/d=5, x/y=2, y/e=0.5`. Queries `e/a, c/e, x/a, a/z, d/d` → `120, 0.05, 120, -1, 1`.

![Q3 weighted DSU dry run](svgs/dp3_dry.svg)

### Java code — DFS on a map of maps

Build `a → (b, 2)` and `b → (a, 1/2)` for every equation. Then, for each query, run a DFS that multiplies the weights along the path.

```java
class Solution {
    // using DFS
    private  Map<String, Map<String, Double>> makeGraph(List<List<String>> e, double[] values){
            // build a graph
            // like a -> b = values[i]
            // and b -> a  = 1.0 / values[i];
            Map<String, Map<String, Double>> graph = new HashMap<>();
            String u, v;

            for(int i = 0; i < e.size(); i++){
                u = e.get(i).get(0);
                v = e.get(i).get(1);

                graph.putIfAbsent(u, new HashMap<>());
                graph.get(u).put(v, values[i]);

                graph.putIfAbsent(v, new HashMap<>());
                graph.get(v).put(u, 1/values[i]);

            }
            return graph;
    }

    public double[] calcEquation(List<List<String>> equations, double[] values, List<List<String>> queries) {
        Map<String, Map<String, Double>> graph = makeGraph(equations, values);

        double []ans = new double[queries.size()];

        // check for every Querie
        // store it in ans array;
        for(int i = 0; i < queries.size(); i++){
            ans[i] = dfs(queries.get(i).get(0) , queries.get(i).get(1) , new HashSet<>(), graph);
        }
        return ans;
    }

    public double dfs(String src, String dest, Set<String> visited, Map<String, Map<String, Double>> graph){
        // check the terminated Case
        // if string is not present in graph return -1.0;
        // like [a, e] or [x, x] :)
        if(graph.containsKey(src ) == false)
            return -1.0;

        // simply say check src and dest are equal :) then return dest
        // store it in weight varaible;
        //case like [a,a] also handle
        if(graph.get(src).containsKey(dest)){
            return graph.get(src).get(dest);
        }

        visited.add(src);

        for(Map.Entry<String, Double> nbr : graph.get(src).entrySet()){
            if(visited.contains(nbr.getKey()) == false){
                double weight = dfs(nbr.getKey(), dest, visited, graph);

                // if weight is not -1.0(terminate case)
                // then mutliply it
                // like in querie   a -> c => 2 * 3 = 6
                if(weight != -1.0){
                    return nbr.getValue() * weight;
                }
            }
        }
        return -1.0;
    }
}
```

A more compact DFS version:

```java
class Solution {
    public double[] calcEquation(List<List<String>> equations, double[] values, List<List<String>> queries) {
        Map<String, Map<String, Double>> neib = new HashMap<>();
        for (int i = 0; i < equations.size(); i++) {
            neib.putIfAbsent(equations.get(i).get(0), new HashMap<>());
            neib.putIfAbsent(equations.get(i).get(1), new HashMap<>()); //if a/b = 2
            neib.get(equations.get(i).get(0)).put(equations.get(i).get(1), values[i]); //a = 2b
            neib.get(equations.get(i).get(1)).put(equations.get(i).get(0), 1 / values[i]); //b = 1/2a
        }

        double[] res = new double[queries.size()];
        for (int i = 0; i < queries.size(); i++) {
            res[i] = dfs(queries.get(i).get(0), queries.get(i).get(1), neib, new HashSet<>());
        }
        return res;
    }

private double dfs(String curr, String target, Map<String, Map<String, Double>> neib, HashSet<String> visited) {
        if (!neib.containsKey(curr))
            return -1; //no element in graph at all (x/x in first example)
        visited.add(curr);
        if (curr.equals(target))
            return 1;
        for (Map.Entry<String, Double> entry : neib.get(curr).entrySet()) {
            if (visited.contains(entry.getKey())) continue;
            double res = dfs(entry.getKey(), target, neib, visited);
            if (res > 0)
                return res * entry.getValue();
        }
        return -1; //no correlation between curr and target found
    }
}
```

### Dry run (DFS)

![Q3 DFS dry run](svgs/dp3_dfs.svg)

### Time and space complexity

- **Weighted DSU:**
  - building takes `O(E · α)` and each query about `O(α)`, so `O((E + Q) · α)` in total;
  - space `O(V)` for the two maps.
  - Union by rank is not used, so it is very close to `O(1)` per operation but not exactly.
- **DFS:**
  - every query runs a fresh DFS, so `O(Q · (V + E))`;
  - space `O(V + E)` for the graph plus `O(V)` for `visited` and the recursion.

![Q3 edge cases](svgs/dp3edge_cases.svg)

---

# Handwritten pages

### Q2 — LC 990 Satisfiability of Equality Equations
![alt text](<008dsu problems_240113_014003.jpg>) ![alt text](<008dsu problems_240113_014003(1).jpg>) ![alt text](<008dsu problems_240113_014003(2).jpg>) ![alt text](<008dsu problems_240113_014003(3).jpg>) ![alt text](<008dsu problems_240113_014003(4).jpg>) ![alt text](<008dsu problems_240113_014003(5).jpg>) ![alt text](<008dsu problems_240113_014003(6).jpg>) ![alt text](<008dsu problems_240113_014003(7).jpg>)

### Q3 — LC 399 Evaluate Division
![alt text](<008dsu problems_240113_014003(8).jpg>) ![alt text](<008dsu problems_240113_014003(9).jpg>) ![alt text](<008dsu problems_240113_014003(10).jpg>) ![alt text](<008dsu problems_240113_014003(11).jpg>) ![alt text](<008dsu problems_240113_014003(12).jpg>) ![alt text](<008dsu problems_240113_014003(13).jpg>) ![alt text](<008dsu problems_240113_014003(14).jpg>) ![alt text](<008dsu problems_240113_014003(15).jpg>) ![alt text](<008dsu problems_240113_014003(16).jpg>) ![alt text](<008dsu problems_240113_014003(17).jpg>) ![alt text](<008dsu problems_240113_014003(18).jpg>) ![alt text](<008dsu problems_240113_014003(19).jpg>) ![alt text](<008dsu problems_240113_014003(20).jpg>) ![alt text](<008dsu problems_240113_014003(21).jpg>) ![alt text](<008dsu problems_240113_014003(22).jpg>) ![alt text](<008dsu problems_240113_014003(23).jpg>) ![alt text](<008dsu problems_240113_014003(24).jpg>) ![alt text](<008dsu problems_240113_014003(25).jpg>) ![alt text](<008dsu problems_240113_014003(26).jpg>) ![alt text](<008dsu problems_240113_014003(27).jpg>) ![alt text](<008dsu problems_240113_014003(28).jpg>) ![alt text](<008dsu problems_240113_014003(29).jpg>) ![alt text](<008dsu problems_240113_014003(30).jpg>) ![alt text](<008dsu problems_240113_014003(31).jpg>) ![alt text](<008dsu problems_240113_014003(32).jpg>) ![alt text](<008dsu problems_240113_014003(33).jpg>) ![alt text](<008dsu problems_240113_014003(34).jpg>)
