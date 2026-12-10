

Part 1 revises the graph topics so far: DSU, DFS vs DSU, Kahn's, Kruskal, Prim vs Dijkstra and Kosaraju. Part 2 solves **LC 685 Redundant Connection II**.

---

# Part 1 — Revision

### DSU: where it is used

- DSU is used for **similarity**: if `s1 = s2` and `s2 = s3`, then `s1 = s3`. This is a transitive relation, like in Sentence Similarity.
- So DSU is useful even when the question does not look like a graph.

### DSU optimisations

- Always **find the parents first**, then union the parents. Never union the nodes directly.
- **Path compression:** the first `find()` walks the whole chain. After that, every `find()` is `O(1)`.
- **TC of union / find:**
  - only path compression → `O(log n)`;
  - only union by rank → `O(log n)`;
  - **both** → `O(α(n)) ≈ O(1)`.
- The core of DSU is `find()`, which is recursive.

![DSU optimisations](svgs/rv_dsu_opt.svg)

### DFS vs DSU

- **DFS** is `O(V + E)`, and this is **exact**.
- **DSU** is `O(V)` to initialise `par` and `rank`, plus `O(E)` to process every edge. That `O(E)` is only **average**, like `O(1)` array access vs `O(1)` HashMap access; the array is better.
- So on a fixed graph, DFS is a little better.
- **DSU wins on a dynamic graph:** add an edge, ask a query, add another edge, ask again. DFS must rerun every time, `O(V · (V + E))`. DSU handles everything in about `O(V + E)` total.

![DFS vs DSU on a growing graph](svgs/rv_dfs_vs_dsu.svg)

### Kahn's algorithm (topological sort)

- Topological sort puts every node **after** all of its dependencies. Kahn's algorithm finds it iteratively.
- It **only works on a DAG**. In a cyclic graph, no node has in-degree 0, so there is nowhere to start.
- An undirected edge is an edge in **both** directions, which is already a cycle. So topo sort is not possible in an undirected graph.

![Kahn's algorithm only works on a DAG](svgs/rv_kahn_dag.svg)

### Kruskal's algorithm (MST)

- Kruskal turns a graph into a tree of **minimum total weight** (MST).
- **DSU** connects the vertices and also checks that no cycle is formed.
- A **priority queue** (or sorting) gives the minimum-weight edge each time.
- If the input is an **edge list** like `[[v1, v2, w1], [v3, v4, w2], …]`, Kruskal is the natural choice. Whenever an edge list is given, think of DSU first.

### Prim vs Dijkstra

- **Prim** finds the MST: the cheapest way to **connect** all nodes.
- **Dijkstra** finds shortest paths from one source: the cheapest way to **reach** each node. It is correct only when every edge weight is non-negative.
- On the same graph they can build **different trees**, so they are very different things.

![Prim vs Dijkstra on the same graph](svgs/rv_prim_vs_dijkstra.svg)

### Kosaraju's algorithm (strongly connected components)

- **Steps:**
  1. Do a DFS and push each node on a stack when it finishes (topological order).
  2. **Transpose** the graph (reverse every edge).
  3. Pop nodes from the stack and run DFS on the transposed graph. Each DFS visits exactly one SCC.
- **Why transpose:** in the original graph, a DFS from one component can leak into another through a connecting edge such as `2 → 4`. After transposing, that edge is reversed. The cycles inside each SCC do not change, but a DFS can no longer cross into another component.

---

# Part 2 — Q1. LC 685 Redundant Connection II (Hard)

### Problem description

In this problem, a rooted tree is a **directed** graph such that there is exactly one node (the root) for which all other nodes are descendants of this node, and every node has exactly one parent, except for the root node, which has no parents.

The given input is a directed graph that started as a rooted tree with `n` nodes (with distinct values from `1` to `n`), with one additional directed edge added. The added edge has two different vertices chosen from `1` to `n`, and was not an edge that already existed.

The resulting graph is given as a 2D-array of `edges`. Each element of `edges` is a pair `[ui, vi]` that represents a **directed** edge connecting nodes `ui` and `vi`, where `ui` is a parent of child `vi`.

Return an edge that can be removed so that the resulting graph is a rooted tree of `n` nodes. If there are multiple answers, return the answer that occurs last in the given 2D-array.

### Constraints

- `n == edges.length`
- `3 <= n <= 1000`
- `edges[i].length == 2`
- `1 <= ui, vi <= n`
- `ui != vi`

### Examples

- **Example 1:** `edges = [[1,2],[1,3],[2,3]]` → `[2,3]`
- **Example 2:** `edges = [[1,2],[2,3],[3,4],[4,1],[1,5]]` → `[4,1]`

![Redundant connection II: what it asks](svgs/rv1_ask.svg)

### Java code (indegree scan + DSU cycle check)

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
             this.unionHelper(p1,p2);
        }
    }
    private int[] iscycle(int[][] edges,int bl1,int bl2){
        DSU d=new DSU(edges.length+1);
        for(int i=0;i<edges.length;i++){
                if(i==bl1) continue;
                int v1=edges[i][0];
                int v2=edges[i][1];
                if(d.find(v1)==-1) d.makeSet(v1);
                if(d.find(v2)==-1) d.makeSet(v2);
                int p1=d.find(v1);
                int p2=d.find(v2);
                //System.out.println(v1+" "+v2+" "+p1+" "+p2);
                if(p1!=p2){
                    d.union(v1,v2);
                }else {
                    if(bl1==-1) return edges[i];
                    else return edges[bl2];
                }
        }
        return edges[bl1];
    }
    public int[] findRedundantDirectedConnection(int[][] edges) {
        int[] indegree=new int[edges.length+1];
        Arrays.fill(indegree,-1);
        int bl1=-1;
        int bl2=-1;
        int par_2_vertex=-1;
        for(int i=0 ;i<edges.length;i++){
            if(indegree[edges[i][1]]==-1) indegree[edges[i][1]]=i;
            else{
                    bl1=i;
                    bl2=indegree[edges[i][1]];
                    break;
            }
        }

        return iscycle(edges,bl1,bl2);
    }
}
```

### The logic

- **Redundant Connection I** only had to remove a cycle, because that graph was undirected. Here the graph is directed, so there are **3 cases**:
  1. **Two parents, no cycle.** Some node has in-degree 2. Remove one of its two parent edges, the later one.
  2. **Cycle only.** Every node has one parent, but the extra edge points back up (for example to the root) and closes a cycle. This is the same as Redundant Connection I: the DSU edge that joins two already-connected nodes is the answer.
  3. **Two parents and a cycle.** The answer is the parent edge that lies **inside** the cycle, even if it is not the later one.
- **Step 1, the in-degree scan:**
  - Fill `indegree[v]` with -1 at the start.
  - The first time `v` gets a parent, store that edge's index.
  - The second time, set `bl1 = i` (the 2nd edge) and `bl2 = indegree[v]` (the 1st edge), and stop.
- **Step 2, `iscycle`:** run DSU over all edges while **skipping `bl1`**.
  - In a directed graph, DSU cannot tell *which* edge makes the cycle. It can still tell *whether* a cycle exists, and that is all we need.
- **What to return:**
  - cycle found and `bl1 == -1` → `edges[i]`, the cycle edge (case 2);
  - cycle found and `bl1 != -1` → skipping `bl1` was wrong, so return `edges[bl2]` (case 3);
  - no cycle → skipping `bl1` fixed everything, so return `edges[bl1]` (case 1).
- In this `find()`, `par[v] == -1` returns -1, so no extra `getParent()` function is needed.
- `union()` calls `find()` first, then `unionHelper()` on the parents.

![The logic: three cases](svgs/rv1_logic.svg)

### Dry runs (one per case)

![Dry run case 1: two parents, no cycle](svgs/rv1_dry_parent.svg)

![Dry run case 2: cycle only](svgs/rv1_dry_cycle.svg)

![Dry run case 3: two parents and a cycle](svgs/rv1_dry_both.svg)

### Time and space complexity

- **Time:** `O(n · α(n)) ≈ O(n)`. One scan for in-degrees, plus one DSU pass with near-constant `find` and `union`.
- **Space:** `O(n)` for `indegree[]`, `par[]` and `rank[]`.

![Q1 edge cases](svgs/rv1edge_cases.svg)

---

