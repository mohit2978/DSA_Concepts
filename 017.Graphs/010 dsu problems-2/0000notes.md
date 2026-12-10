

Six questions: **LC 924 Minimize Malware Spread**, **LC 839 Similar String Groups**, **GfG Minimum Swaps to Sort**, **Codestudio Minimum Swaps To Make Identical Array**, **LC 1168 Optimize Water Distribution** and **LC 947 Most Stones Removed with Same Row or Column**.

---

# Q1. LC 924 — Minimize Malware Spread (Hard)

### Problem description

You are given a network of `n` nodes represented as an `n x n` adjacency matrix `graph`, where the `i`th node is directly connected to the `j`th node if `graph[i][j] == 1`.

Some nodes `initial` are initially infected by malware. Whenever two nodes are directly connected, and at least one of those two nodes is infected by malware, both nodes will be infected by malware. This spread of malware will continue until no more nodes can be infected in this manner.

Suppose `M(initial)` is the final number of nodes infected with malware in the entire network after the spread of malware stops. We will remove **exactly one node** from `initial`.

Return the node that, if removed, would minimize `M(initial)`. If multiple nodes could be removed to minimize `M(initial)`, return such a node with **the smallest index**.

Note that if a node was removed from the `initial` list of infected nodes, it might still be infected later due to the malware spread.

### Examples

- **Example 1:** `graph = [[1,1,0],[1,1,0],[0,0,1]], initial = [0,1]` → `0`
- **Example 2:** `graph = [[1,0,0],[0,1,0],[0,0,1]], initial = [0,2]` → `0`
- **Example 3:** `graph = [[1,1,1],[1,1,1],[1,1,1]], initial = [1,2]` → `1`

### Constraints

- `n == graph.length == graph[i].length`, `2 <= n <= 300`
- `graph[i][j]` is `0` or `1`, `graph[i][j] == graph[j][i]`, `graph[i][i] == 1`
- `1 <= initial.length <= n`, `0 <= initial[i] <= n - 1`
- All the integers in `initial` are **unique**.

![Minimize malware spread: what it asks](svgs/md1_ask.svg)

### Java code (DSU with a size array)

```java
class Solution {
    class DSU{
        private int[] par;
        private int[] rank;
        private int[] size;
        DSU(int v){
            par=new int[v];
            rank=new int[v];
            size=new int[v];
            Arrays.fill(par,-1);
        }
        public void makeSet(int v){
            par[v]=v;
            rank[v]=0;
            size[v]=1;
        }
        public int getsize(int v){
            int p=this.find(v);
            return size[p];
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
                size[p2]+=size[p1];
            }
            else if(rank[p1]<rank[p2]){
                par[p1]=p2;
                size[p2]+=size[p1];
            }
            else{
                par[p2]=p1;
                size[p1]+=size[p2];
            }
        }
        public void union(int v1,int v2){
            int p1=this.find(v1);
            int p2=this.find(v2);
            if(p1!=p2) this.unionHelper(p1,p2);
        }
    }
    class answer{
        int res;
        int sz;
        answer(int res,int sz){
            this.res=res;
            this.sz=sz;
        }
    }
    public int minMalwareSpread(int[][] graph, int[] initial) {
        int n=graph.length;
        DSU d=new DSU(n);
        for(int i=0;i<n;i++){
            for(int j=0;j<n;j++){
                if(graph[i][j]==1){
                if(d.find(i)==-1) d.makeSet(i);
                if(d.find(j)==-1) d.makeSet(j);
                if(d.find(i)!=d.find(j)) d.union(i,j);}
            }
        }
        Map<Integer,Integer>map=new HashMap<>();
        for(int i=0;i<initial.length;i++){
            int par=d.find(initial[i]);
            if(map.containsKey(par)==false) map.put(par,1);
            else {
                int val=map.get(par);
                map.put(par,val+1);
            }
        }
        answer a=new answer(-1,(int)-1e8);
        for(int i=0;i<initial.length;i++){
            int par=d.find(initial[i]);
            int val=map.get(par);
            if(val==1){
                int sz=d.getsize(initial[i]);
                if(sz>a.sz){
                    a.res=initial[i];
                    a.sz=sz;
                }else if(sz==a.sz){
                    a.res=Math.min(a.res,initial[i]);
                }
            }
        }
        if(a.res==-1){
            int min=n+1;
            for(int v:initial){
                min=Math.min(v,min);
            }
            return min;
        }
        return a.res;
    }
}
```

The same code with an **array instead of the HashMap** (only the counting part changes):

```java
        int [] map=new int[n];
        for(int i=0;i<initial.length;i++){
            int par=d.find(initial[i]);
            map[par]++;
        }
        answer a=new answer(-1,(int)-1e8);
        for(int i=0;i<initial.length;i++){
            int par=d.find(initial[i]);
            int val=map[par];
            if(val==1){
                int sz=d.getsize(initial[i]);
                if(sz>a.sz){
                    a.res=initial[i];
                    a.sz=sz;
                }else if(sz==a.sz){
                    a.res=Math.min(a.res,initial[i]);
                }
            }
        }
```

### The logic

- Malware never jumps between connected components, so think **per component**.
- If a component has **2 or more** infected nodes, removing one of them saves nothing — the other one still infects the whole component.
- If a component has **exactly 1** infected node, removing it saves the **whole component**. So pick, among those, the component with the **maximum size** (ties → smallest index).
- Use DSU to build the components. The DSU here carries an extra `size[]` array and a `getsize()` function.
- If no component has exactly one infected node, the answer is simply `min(initial)`.

![The logic: one infected node per component](svgs/md1_logic.svg)

### Dry run

![Q1 code dry run](svgs/md1_dry.svg)

### Time and space complexity

- **Time:** `O(n² · α(n))` — the double loop over the `n x n` matrix does a constant number of DSU operations per cell; the passes over `initial` are `O(k · α(n))`.
- **Space:** `O(n)` for `par[]`, `rank[]`, `size[]` and the count map/array.

![Q1 edge cases](svgs/md1edge_cases.svg)

---

# Q2. LC 839 — Similar String Groups (Hard)

### Problem description

Two strings `X` and `Y` are similar if we can swap two letters (in different positions) of `X`, so that it equals `Y`. Also two strings `X` and `Y` are similar if they are equal.

For example, `"tars"` and `"rats"` are similar (swapping at positions `0` and `2`), and `"rats"` and `"arts"` are similar, but `"star"` is not similar to `"tars"`, `"rats"`, or `"arts"`.

Together, these form two connected groups by similarity: `{"tars", "rats", "arts"}` and `{"star"}`. Notice that `"tars"` and `"arts"` are in the same group even though they are not similar. Formally, each group is such that a word is in the group if and only if it is similar to at least one other word in the group.

We are given a list `strs` of strings where every string in `strs` is an anagram of every other string in `strs`. How many groups are there?

### Examples

- **Example 1:** `strs = ["tars","rats","arts","star"]` → `2`
- **Example 2:** `strs = ["omv","ovm"]` → `1`

### Constraints

- `1 <= strs.length <= 300`, `1 <= strs[i].length <= 300`
- `strs[i]` consists of lowercase letters only.
- All words in `strs` have the same length and are anagrams of each other.

![Similar string groups: what it asks](svgs/md2_ask.svg)

### Java code (DSU of strings)

```java
class Solution {
    class DSU{
        int i=0;
        private int[] par;
        private int[] rank;
        private Map<String,Integer>map;

        DSU(int v){
            par=new int[v];
            rank=new int[v];
            map=new HashMap<>();
            Arrays.fill(par,-1);
        }
        public void makeSet(String str){
            map.put(str,i);
            par[i]=i;
            rank[i]=0;
            i++;
        }
        public int find(String str){
            if(map.containsKey(str)==false) return -1;
            int val=map.get(str);
            return find1(val);
        }

        private int find1(int v){
            if(par[v]==-1) return -1;
            if(v==par[v]) return v;
            int parent=find1(par[v]);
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
        public void union(String s1,String s2){
            int v1=map.get(s1);
            int v2=map.get(s2);
            union1(v1,v2);
        }
        private void union1(int v1,int v2){
            int p1=this.find1(v1);
            int p2=this.find1(v2);
            if(p1!=p2) this.unionHelper(p1,p2);
        }
        public int countcomponent(){
            int count=0;
            for(int i=0;i<par.length;i++){
                if(par[i]==i) count++;
            }
            return count;
        }
    }
    private boolean similar(String s1,String s2){

        if(s1.length()!=s2.length()) return false;
        int count=0;
        for(int i=0;i<s1.length();i++){
            if(s1.charAt(i)!=s2.charAt(i)) count++;
        }
        return count==2;
    }
    public int numSimilarGroups(String[] strs) {
        DSU d=new DSU(strs.length);
        for(int i=0;i<strs.length-1;i++){
            for(int j=i+1;j<strs.length;j++){
            if(d.find(strs[i])==-1) d.makeSet(strs[i]);
            if(d.find(strs[j])==-1) d.makeSet(strs[j]);
            //d.print();
            if(similar(strs[i],strs[j])==true){
                d.union(strs[i],strs[j]);
            }
            }
        }
        return d.countcomponent();
    }
}
```

> **Bug (tested):** when `strs` has **one** string, both loops are skipped, so `makeSet` is never called and `countcomponent()` returns `0` instead of `1`. All other tested cases are correct.

A first attempt that compares only **neighbours** (`strs[i]` with `strs[i+1]`) — **wrong**:

```java
    public int numSimilarGroups(String[] strs) {
        DSU d=new DSU(strs.length);
        for(int i=0;i<strs.length-1;i++){
                if(d.find(strs[i])==-1) d.makeSet(strs[i]);
                if(d.find(strs[i+1])==-1) d.makeSet(strs[i+1]);
                //d.print();
                if(similar(strs[i],strs[i+1])==true){
                    d.union(strs[i],strs[i+1]);
                }
        }
        return d.countcomponent();
    }
```

### The logic

- Group all similar strings together and count the **connected components**.
- All strings are anagrams, so they always have the same letters: just **count the positions where the characters differ**. Exactly `2` differences → one swap fixes it → similar.
- Make a **DSU of strings**: map each string to an index and run a normal DSU on the indices.
- Why the first attempt fails: `["blw","bwl","wlb"]` gives `2`, expected `1`. `bwl` and `wlb` are not similar, but `blw` and `wlb` are — and that pair was never compared. **Every pair (i, j)** must be checked.

![The logic: count mismatches, compare every pair](svgs/md2_logic.svg)

### Dry run

![Q2 code dry run on 6 strings](svgs/md2_dry.svg)

### Time and space complexity

- **Time:** `O(n² · L)` — every pair of the `n` strings is compared in `O(L)` (string length), plus near-constant DSU work. Accepted at 205 ms.
- **Space:** `O(n · L)` for the string → index map plus `O(n)` for `par[]` and `rank[]`.

![Q2 edge cases](svgs/md2edge_cases.svg)

---

# Q3. GfG — Minimum Swaps to Sort (Medium)

### Problem description

Given an array of `n` distinct elements, find the minimum number of swaps required to sort the array in strictly increasing order.

### Examples

- **Example 1:** `nums = {2, 8, 5, 4}` → `1` (swap 8 with 4)
- **Example 2:** `nums = {10, 19, 6, 3, 5}` → `2` (swap 10 with 3, and swap 19 with 5)

### Constraints

- `1 <= n <= 10^5`, `1 <= nums[i] <= 10^6`
- Expected Time Complexity: `O(n log n)`, Expected Auxiliary Space: `O(n)`

![Minimum swaps to sort: what it asks](svgs/md3_ask.svg)

### Java code

```java
class Solution
{
    //Function to find the minimum number of swaps required to sort the array.
    public int minSwaps(int nums[])
    {
        Map<Integer,Integer>hm=new HashMap<>();
        for(int i=0;i<nums.length;i++){
            hm.put(nums[i],i);
        }
        Arrays.sort(nums);
        boolean []vis=new boolean[nums.length];
        int t_cycle_size=0;
        for(int i=0;i<nums.length;i++){
            if(vis[i]==true||hm.get(nums[i])==i) continue;
            vis[i]=true;
            int j=hm.get(nums[i]);
            int cycle_size=1;
            while(j!=i){
                vis[j]=true;
                j=hm.get(nums[j]);
                cycle_size++;
            }
            t_cycle_size+=(cycle_size-1);

        }
        return t_cycle_size;
    }
}
```

### The logic

- Draw an arrow from each index to the index where its value belongs. The arrows form **cycles**.
- A cycle of size `k` is fixed with exactly `k − 1` swaps (e.g. `2, 4, 1` is a cycle of size 3 → 2 swaps; `5, 3` is a cycle of size 2 → 1 swap).
- So `answer = Σ (cycle size − 1)`.
- In code: store `(value → original index)` in a HashMap, sort the array, then for each unvisited `i` follow `j = hm.get(nums[j])` until it comes back to `i`, counting the cycle length.
- This is graph thinking (cycles) plus a HashMap — a very good question.

![The logic: swaps = sum of (cycle size - 1)](svgs/md3_logic.svg)

### Dry runs

![Q3 code dry run on [4,3,2,1]](svgs/md3_dry.svg)

A bigger case: one cycle covering all 8 elements → 7 swaps.

![Q3 dry run on 8 elements](svgs/md3_big.svg)

### Time and space complexity

- **Time:** `O(n log n)` for the sort; following the cycles visits every index once, `O(n)`.
- **Space:** `O(n)` for the HashMap and `vis[]`.

![Q3 edge cases](svgs/md3edge_cases.svg)

---

# Q4. Codestudio — Minimum Swaps To Make Identical Array (Medium)

### Problem description

You are given two arrays, `A` and `B`, with the same elements in a different order. Your task is to make `B` identical to `A` by swapping the elements in array `B`. You have to find out the minimum number of swaps required.

### Examples

- `A = [5, 6, 4, 10]`, `B = [4, 6, 10, 5]` → `2`. In `B` swap 4 with 10 to form `[10, 6, 4, 5]`, then swap 10 with 5 to form `[5, 6, 4, 10]`, which is identical to `A`.
- `A = [1, 2, 3]`, `B = [1, 3, 2]` → `1`.

### Constraints

The constraints are not shown on the page. Assume `N` up to `10^5` and distinct values, since the HashMap is keyed by value.

![Minimum swaps to make identical array: what it asks](svgs/md4_ask.svg)

### Java code

```java
import java.util.*;
import java.io.*;
public class Solution {
    public static int minimumSwaps(int n, int[] A, int[] B) {
        Map<Integer,Integer>hm=new HashMap<>();
        for(int i=0;i<B.length;i++){
            hm.put(B[i],i);
        }
        boolean[] vis=new boolean[A.length];
        int t_cycle_length=0;
        for(int i=0;i<A.length;i++){
            if(vis[i]==true||hm.get(A[i])==i) continue;
            vis[i]=true;
            int j=hm.get(A[i]);
            int cycle_length=1;
            while(j!=i){
                vis[j]=true;
                j=hm.get(A[j]);
                cycle_length++;
            }
            t_cycle_length+=cycle_length-1;
        }
        return t_cycle_length;
    }
}
```

### The logic

- It is the **same cycle idea as Q3**, with `A` playing the role of the sorted array.
- Store `B`'s `element → index` in a HashMap.
- Then, for each index `i`, `A[i]` says which index of `B` the value must come from.
- Follow the chain, count each cycle, and add `cycle length − 1`.

### Dry run

![Q4 code dry run](svgs/md4_dry.svg)

### Time and space complexity

- **Time:** `O(n)` — no sort is needed; each index is visited once.
- **Space:** `O(n)` for the HashMap and `vis[]`.

![Q4 edge cases](svgs/md4edge_cases.svg)

---

# Q5. LC 1168 (Premium) — Optimize Water Distribution (Hard)

### Problem description

There are `n` construction sites in a town. We want to supply water for all the construction sites by building wells and laying pipes.

For each site `i`, we can either build a well inside it directly with cost `wells[i-1]`, or pipe in water from another well to it. The costs to lay pipes between sites are given by the 2D array `cost`, where each row of `cost` contains 3 numbers `ai`, `bi` and `wi`, where `wi` is the cost to connect `ai` to `bi`. Connections are bidirectional.

Return the minimum total cost to supply water to all the construction sites.

**Input format:** the first line has `V` and `E` (houses and pipelines). The second line has `n` integers, the cost to dig a well at each house. Each of the next `E` lines has `u v c`, a pipeline between `u` and `v` with cost `c`.

### Example

```text
3 2
1 2 2
1 2 1
2 3 1
```
**Output:** `3`. There are 3 cities and 2 pipes. A well costs 1 at city 1 and 2 at cities 2 and 3; pipe 1–2 costs 1 and pipe 2–3 costs 1. Build the well at city 1 and lay both pipes: `1 + 1 + 1 = 3`.

### Constraints

- `1 <= n <= 10^4`, `wells.length == n`, `0 <= wells[i] <= 10^5`
- `1 <= cost.length <= 10^4`, `cost[i].length == 3`

![Optimize water distribution: what it asks](svgs/md5_ask.svg)

### Java code (Prim's with a virtual node 0)

```java
import java.util.*;

public class Main {
    static class Edge{
        int u;
        int v;
        int wt;
        Edge(int u,int v,int wt){
            this.u=u;
            this.v=v;
            this.wt=wt;
        }
    }
    private static int prims(ArrayList<ArrayList<Edge>> graph,int n){
        int res=0;
        PriorityQueue<Edge> pq=new PriorityQueue<>((e1,e2)->e1.wt-e2.wt);
        boolean[] vis=new boolean[n+1];
        pq.add(new Edge(0,-1,0));
        while(pq.size()>0){
            Edge e=pq.remove();
            int u=e.u;
            int v=e.v;
            int wt=e.wt;
            if(vis[u]==true) continue;
            vis[u]=true;
            res+=wt;
            for(Edge ed:graph.get(u)){
                int nbr=ed.v;
                if(vis[nbr]==false){
                    pq.add(new Edge(nbr,u,ed.wt));
                }
            }
        }
        return res;
    }
    public static int minCostToSupplyWater(int n, int[] wells, int[][] pipes) {
        ArrayList<ArrayList<Edge>>graph=new ArrayList<>();
        for(int i=0;i<n+1;i++){
            graph.add(new ArrayList<>());
        }
        for(int i=0;i<wells.length;i++){
            graph.get(0).add(new Edge(0,i+1,wells[i]));
            graph.get(i+1).add(new Edge(i+1,0,wells[i]));
        }

        for(int i=0;i<pipes.length;i++){
            int u=pipes[i][0];
            int v=pipes[i][1];
            int wt=pipes[i][2];
            graph.get(u).add(new Edge(u,v,wt));
            graph.get(v).add(new Edge(v,u,wt));
        }

        return prims(graph,n);
    }
}
```

### The logic

- The question is how a vertex's own cost can be used inside Prim's algorithm.
- Add one extra city **0** (a source with unlimited water). Digging a well at city `i` becomes an edge `0 – i` with cost `wells[i-1]`.
  - Choose for each city: dig a well (connect it to vertex 0), or connect it to another city.
  - If a city is not connected to anything else, it simply connects to 0.
- The question becomes a plain **MST**, so both Prim's and Kruskal work. This is the level-1 Prim's algorithm; `res += wt` adds the MST cost.
- Converting the edge list into a graph (`graph.get(0)` for the wells, both directions for every pipe) is the important step.

![The logic: wells become edges from a virtual node 0](svgs/md5_logic.svg)

### Dry runs

![Q5 Prim dry run on the sample](svgs/md5_dry.svg)

![Q5 Prim dry run on 5 sites](svgs/md5_big.svg)

### Time and space complexity

- **Time:** `O((V + E) log E)` with `V = n + 1` and `E = n + pipes`. Every edge goes into the priority queue at most twice.
- **Space:** `O(V + E)` for the graph, the priority queue and `vis[]`.

![Q5 edge cases](svgs/md5edge_cases.svg)

---

# Q6. LC 947. Most Stones Removed with Same Row or Column

On a 2D plane, we place `n` stones at some integer coordinate points. Each coordinate point may have at most one stone.

A stone can be **removed** if it shares either **the same row** or **the same column** as another stone that has not been removed.

Given an array `stones` of length `n` where `stones[i] = [xi, yi]` represents the location of the `ith` stone, return the largest possible number of stones that can be removed.

### Example 1:

**Input:** `stones = [[0,0],[0,1],[1,0],[1,2],[2,1],[2,2]]`
**Output:** `5`
**Explanation:** One way to remove 5 stones is as follows:
1. Remove stone `[2,2]` because it shares the same row as `[2,1]`.
2. Remove stone `[2,1]` because it shares the same column as `[0,1]`.
3. Remove stone `[0,1]` because it shares the same row as `[0,0]`.
4. Remove stone `[1,2]` because it shares the same row as `[1,0]`.
5. Remove stone `[1,0]` because it shares the same column as `[0,0]`.
Stone `[0,0]` cannot be removed since it does not share a row/column with another stone still on the plane.

### Example 2:

**Input:** `stones = [[0,0],[0,2],[1,1],[2,0],[2,2]]`
**Output:** `3`
**Explanation:** One way to make 3 moves is as follows:
1. Remove stone `[2,2]` because it shares the same row as `[2,0]`.
2. Remove stone `[2,0]` because it shares the same column as `[0,0]`.
3. Remove stone `[0,2]` because it shares the same row as `[0,0]`.
Stones `[0,0]` and `[1,1]` cannot be removed since they do not share a row/column with another stone still on the plane.

### Example 3:

**Input:** `stones = [[0,0]]`
**Output:** `0`
**Explanation:** `[0,0]` is the only stone on the plane, so you cannot remove it.

### Constraints:

* `1 <= stones.length <= 1000`
* `0 <= xi, yi <= 10^4`
* No two stones are at the same coordinate point.

![Most stones removed: what it asks](svgs/md6_ask.svg)

### Java code (DSU on rows and columns)

This Java version follows the same logic as the C++ union-by-size code further below. It is tested against a brute force.

```java
class Solution {
    private Map<Integer, Integer> parent = new HashMap<>();
    private Map<Integer, Integer> size = new HashMap<>();
    private int islands = 0;

    private int find(int x) {
        // first time we see this row / column: a new island of size 1
        if (!parent.containsKey(x)) {
            parent.put(x, x);
            size.put(x, 1);
            islands++;
        }
        if (parent.get(x) != x) {
            parent.put(x, find(parent.get(x)));   // path compression
        }
        return parent.get(x);
    }

    private void unite(int x, int y) {
        int rootX = find(x);
        int rootY = find(y);
        if (rootX == rootY) return;
        // union by size: smaller island goes under the bigger one
        if (size.get(rootX) < size.get(rootY)) {
            parent.put(rootX, rootY);
            size.put(rootY, size.get(rootY) + size.get(rootX));
        } else {
            parent.put(rootY, rootX);
            size.put(rootX, size.get(rootX) + size.get(rootY));
        }
        islands--;
    }

    public int removeStones(int[][] stones) {
        for (int[] stone : stones) {
            int row = stone[0];
            int col = stone[1] + 10001;   // offset so a column never collides with a row
            unite(row, col);
        }
        return stones.length - islands;
    }
}
```

### The logic

- Removing stones greedily fails (the L-shape trap below).
- Treat every stone as an edge between its **row** and its **column**. Connected stones form islands, and every island of `k` stones can be reduced to exactly 1 stone.
- So `answer = stones − islands`.
- Add `10001` to every column so a column never collides with a row of the same number.

![The logic: answer = stones - islands](svgs/md6_logic.svg)

### Dry run

![Q6 dry run on Example 2](svgs/md6_dry.svg)

### Time and space complexity

- **Time:** `O(n · α(n)) ≈ O(n)` — one `unite` per stone.
- **Space:** `O(n)` — at most `2n` row/column keys in the maps.

![Q6 edge cases](svgs/md6edge_cases.svg)

### Wrong approach: greedy frequency count

```cpp
class Solution {
public:
    int maxRemove(vector<vector<int>>& stones, int n) {
        sort(stones.begin(),stones.end());
      unordered_map<int,int>xcor;
      unordered_map<int,int>ycor;
        for(auto cor:stones){
            xcor[cor[0]]++;
            ycor[cor[1]]++;
        }

        int ans=0;
        for(auto cor:stones){
            if(xcor[cor[0]]>1 ||ycor[cor[1]]>1){
                ans++;
                xcor[cor[0]]--;
                ycor[cor[1]]--;
            }
        }
        return ans;

    }
};
```

**Why the greedy fails (the bridge trap):**
- It assumes the removal order does not matter as long as the row or column count is > 1.
- Take 3 stones in an L shape: `[[0,0], [0,1], [1,0]]`. `[0,0]` is the corner. The best play removes `[0,1]` and `[1,0]` and keeps `[0,0]` → **2 removals**.
- The greedy looks at `[0,0]` first: `xcor[0] = 2`, so it removes it (`ans = 1`, `x0` and `y0` drop to 1).
- Now `[0,1]` has `xcor[0] = 1` and `ycor[1] = 1` → it stays. `[1,0]` has `xcor[1] = 1` and `ycor[0] = 1` → it stays.
- Output `1`, correct `2`. Removing the corner first broke the bridge that joined the other two stones.

### Graph view

- Stones that share a row or column are joined by an edge, and a group of joined stones is a **connected component** (an island).
- Any island of `k` stones can be reduced to exactly 1 stone: remove the bridge stones last.
- So no simulation is needed: **`max removed = total stones − number of islands`**. Example: 6 stones in 2 islands → `6 − 2 = 4`.
- Islands can be counted with DFS/BFS or with **Union-Find (DSU)**.

### Union-Find recap

- **`find(x)`** returns the root (leader) of `x`'s set. If A → B → C, `find(A) = C`.
  - **Path compression:** after the search, A points straight to C, so later searches are almost `O(1)`.
- **`union(x, y)`** finds both roots. If they differ, the two sets are separate islands: attach one root under the other, and the island count drops by 1.

### Rows and columns as nodes (the 10001 offset)

- A stone at `[r, c]` means `union(row r, column c)`.
- Row `2` and column `2` would both be the number `2`. Coordinates are at most `10^4`, so add `10001` to every column: row 2 stays `2`, column 2 becomes `10003`.
- Stone `[2, 2]` → `union(2, 10003)`.
- A row or column seen for the first time in `find` is a new island (`islands++`).

### C++ code (path compression only)

```cpp
#include <vector>
#include <unordered_map>

using namespace std;

class Solution {
private:
    unordered_map<int, int> parent;
    int islands = 0;

    // Returns the ultimate root (boss) of x
    int find(int x) {
        // If we have never seen this row/col before, it becomes its own boss
        // and we have discovered a new isolated island.
        if (parent.find(x) == parent.end()) {
            parent[x] = x;
            islands++;
        }
        
        // Path Compression: Point directly to the top-level boss
        if (parent[x] != x) {
            parent[x] = find(parent[x]); 
        }
        
        return parent[x];
    }

    // Connects two nodes. If they merge, total islands decrease.
    void unite(int x, int y) {
        int rootX = find(x);
        int rootY = find(y);
        
        if (rootX != rootY) {
            parent[rootX] = rootY; // Make rootY the boss of rootX
            islands--;             // Two islands merged into one
        }
    }

public:
    int removeStones(vector<vector<int>>& stones) {
        for (auto& stone : stones) {
            int row = stone[0];
            int col = stone[1] + 10001; // Offset to prevent row/col collisions
            
            unite(row, col);
        }
        
        // Max removed is total stones minus the surviving single stones per island
        return stones.size() - islands;
    }
};
```

### Union by size

This version attaches `rootX` under `rootY` without checking which set is bigger. Path compression alone already makes it fast, and with `n ≤ 1000` union by size would not change the running time. For large inputs, use union by size (or rank) to keep the trees balanced:

```cpp
#include <vector>
#include <unordered_map>

using namespace std;

class Solution {
private:
    unordered_map<int, int> parent;
    unordered_map<int, int> size; // NEW: Tracks the size of each island
    int islands = 0;

    int find(int x) {
        if (parent.find(x) == parent.end()) {
            parent[x] = x;
            size[x] = 1; // NEW: A newly discovered island has a size of 1
            islands++;
        }
        
        // Path Compression
        if (parent[x] != x) {
            parent[x] = find(parent[x]); 
        }
        
        return parent[x];
    }

    void unite(int x, int y) {
        int rootX = find(x);
        int rootY = find(y);
        
        if (rootX != rootY) {
            // UNION BY SIZE: Always attach the smaller island to the larger one
            if (size[rootX] < size[rootY]) {
                parent[rootX] = rootY;         // X reports to Y
                size[rootY] += size[rootX];    // Y's island grows by the size of X
            } else {
                parent[rootY] = rootX;         // Y reports to X
                size[rootX] += size[rootY];    // X's island grows by the size of Y
            }
            islands--; // Two islands merged into one
        }
    }

public:
    int removeStones(vector<vector<int>>& stones) {
        for (auto& stone : stones) {
            int row = stone[0];
            int col = stone[1] + 10001; 
            
            unite(row, col);
        }
        
        return stones.size() - islands;
    }
};
```

**Size or rank?** Either works. Size is usually preferred:
- Path compression shrinks the tree height but does not update the rank, so rank stops being the real height.
- Size stays exact (the number of nodes in the set), and it is useful in other problems, such as Q1 above.

### Complexity of the two versions

**Space:**
- **Path compression only:** `O(N)`. The `parent` map holds at most `2N` keys (rows and columns).
- **Plus union by size:** still `O(N)`. The extra `size` map doubles the memory, and constants are dropped.

**Time:**

| Version | Amortized per operation | Worst single operation |
|---|---|---|
| Path compression only | `O(log N)` | `O(N)` |
| Path compression + union by size | `O(α(N))` ≈ `O(1)` | `O(log N)` |

- **Without union by size, a chain can form:** `unite(1,2)`, `unite(2,3)`, `unite(3,4)`, `unite(4,5)` make 2 the root of 1, then 3 the root of 2, and so on. That is a linked list of height `N`, so the first `find(1)` costs `O(N)`. Path compression flattens it only after that search.
- **With union by size, the height stays small:** the smaller tree always goes under the larger one, so the height never exceeds `log₂(N)`. A single `find` is at most `O(log N)`.
- **Both together** give `O(α(N))`, where α is the inverse Ackermann function. α(N) ≤ 5 for any practical N, so this is effectively constant time.
