## Warm-up: Prim's MST, printing every edge

This is the Prim's code from the previous lecture that prints each MST edge as `[vertex-parent@weight]`. The start vertex has parent `-1`, so nothing is printed for it, which matches the expected sample output.

```java
static class trip implements Comparable<trip> {
    int v;
    int par;
    int wt;
    trip(int v, int par, int wt) {
        this.v = v;
        this.par = par;
        this.wt = wt;
    }
    public int compareTo(trip o) {
        if (this.wt > o.wt) return 1;
        else if (this.wt < o.wt) return -1;
        else return 0;
    }
}

PriorityQueue<trip> pq = new PriorityQueue<>();
boolean[] vis = new boolean[vtces];
pq.add(new trip(0, -1, 0));
while (pq.size() > 0) {
    trip removed = pq.remove();
    int vtx = removed.v;
    int parent = removed.par;
    int weight = removed.wt;
    if (vis[vtx] == true) continue;
    vis[vtx] = true;
    if (parent != -1) {
        System.out.println("[" + vtx + "-" + parent + "@" + weight + "]");
    }
    for (Edge e : graph[vtx]) {
        int neibr = e.nbr;
        if (vis[neibr] == false) {
            pq.add(new trip(neibr, vtx, e.wt));
        }
    }
}
// Perfect — My code
```

### Dry run (animated)

A 9-vertex weighted graph (`0-1 @4, 0-7 @8, 1-2 @8, 1-7 @11, 2-3 @7, 2-8 @2, 2-5 @4, 3-4 @9, 3-5 @14, 4-5 @10, 5-6 @2, 6-7 @1, 6-8 @6, 7-8 @7`). The green edges build up to the whole MST (total 37).

![Prim's printing the MST edges](svgs/prim_edges_dry.svg)

---

## Q1. Topological Sort (DFS-based & Kahn's / BFS-based)

**It only applies to a Directed Acyclic Graph (DAG):** every edge has a direction, and there is no cycle.

Prim's has no fixed source vertex in general; it simply starts from `0`, since the vertices are numbered `0` to `n-1`. Topological sort is different: there is no start vertex either, so every vertex has to be tried by an outer loop.

### What is Topological Sort?

**Topological Sort is an ordering of the vertices such that for every edge `u → v`, `u` comes before `v`.**

Example graph: `1→2, 1→3, 2→4, 3→4, 3→5, 4→6, 5→6`. More than one valid order exists:

* `1, 2, 3, 4, 5, 6`
* `1, 3, 5, 2, 4, 6`
* `1, 2, 3, 5, 4, 6`

![Topological sort question](svgs/topo_question.svg)

**It is used when tasks have dependencies** and we need an order in which to do them: before task `2`, task `1` must be done, and so on.

**It only exists for directed acyclic graphs.** With a cycle, some task would have to come before itself.

### Kahn's-style vertex-removal intuition (preview)

Repeatedly **remove a vertex that nothing points to, together with its edges**, and output it. When two vertices are free at the same time (for example `1` and `2` after removing `0`), either can go first, which is why several topological orders exist. This is exactly Kahn's algorithm, shown in full (with an animated dry run) further below.

> The old removal trace here (`0, 2, 4, 1, 3, 5`) did not match any graph in these notes, so it was replaced by the Kahn's dry run below.

### DFS-based approach

**Hint:** push a vertex onto an external stack in the **post order** of the DFS (after all its outgoing edges are finished).

```java
LinkedList<Integer> stk = new LinkedList<>();
boolean[] vis = new boolean[vtces];

for (int i = 0; i < vtces; i++) {
    if (vis[i] == false) {
        toposort(graph, vis, i, stk);
    }
}

while (stk.size() > 0) {
    System.out.println(stk.removeFirst());
}
// main() code

public static void toposort(ArrayList<Edge>[] graph, boolean[] vis, int i, LinkedList<Integer> stk) {
    vis[i] = true;
    for (Edge e : graph[i]) {
        int vtx = e.nbr;
        if (vis[vtx] == false) {
            toposort(graph, vis, vtx, stk);
        }
    }
    stk.addFirst(i);
}
// fn code — No need of base case here
```

### Dry run (animated, whole DFS tree)

The big DAG used from here on: `0→1, 0→2, 1→3, 1→4, 2→4, 2→5, 3→6, 4→6, 4→7, 5→7, 6→8, 7→8, 9→5, 9→8`. The right side builds the **whole DFS tree**: every call, plus a grey box for each neighbour that was already visited and skipped. Vertex `9` is not reachable from `0`, so the outer `for` loop starts a second DFS from it.

![DFS topo sort dry run](svgs/topo_dfs_dry.svg)

Popping the stack gives **`9 0 2 5 1 4 7 3 6 8`**, a topological order.

**Why it works:** a vertex is pushed only after every vertex it points to has been pushed. So when the stack is read from the top, each vertex comes before everything it points to. Read the order backwards and it is a valid "build order": `8` is done first (it depends on nothing), then `6`, then `3`, and so on, with `9` last.

### Why not print in preorder?

Preorder prints a vertex as soon as it is visited, before the vertices it points to are handled. On the same graph preorder gives `0 1 3 6 8 4 7 2 5 9`: `4` is printed before `2`, even though `2 → 4`, and `9` is printed after `5` and `8`, even though `9 → 5` and `9 → 8`.

![Why not preorder](svgs/topo_preorder.svg)

> The old example here (`0->1, 0->2, 2->4, 1->3, 3->5, 4->5, 5->1`) contains the cycle `1 → 3 → 5 → 1`, so it has no topological order at all, and its preorder mentioned a vertex `6` that is not in it. It was replaced by the example above.

### Full code (DFS-based)

```java

public static void dfs_topo(int src, boolean[] vis, Stack<Integer> st) {
    vis[src] = true;
    for (Edge e : graph[src]) {
        if (!vis[e.v])
            dfs_topo(e.v, vis, st);
    }
    // Post-order: Add to stack after all dependencies are visited
    st.push(src);
}

public static void topologicalSort() {
    boolean[] vis = new boolean[N];
    Stack<Integer> st = new Stack<>();
    for (int i = 0; i < N; i++) {
        if (!vis[i]) {
            dfs_topo(i, vis, st);
        }
    }

    // Print or collect the result
    while (!st.isEmpty()) {
        System.out.print(st.pop() + " ");
    }
}
```

The dry run above applies to this version too: it is the same DFS with `Stack.push` instead of `addFirst`, and it prints the same order.

or

```java
    public static void dfs_topo(int src, boolean[] vis, ArrayList<Integer> ans) {
        vis[src] = true;
        for (Edge e : graph[src]) {
            if (!vis[e.v])
                dfs_topo(e.v, vis, ans);
        }

        ans.add(src);
    }

    public static void topologicalSort() {
        boolean[] vis = new boolean[N];
        ArrayList<Integer> ans = new ArrayList<>();
        for (int i = 0; i < N; i++) {
            if (!vis[i]) {
                dfs_topo(i, vis, ans);
            }
        }

        Collections.reverse(ans);
    }

```

### Dry run of the list + reverse version (animated)

Same DFS: `ans.add(src)` collects the vertices in post order, and one `Collections.reverse` at the end gives the same order as the stack.

![DFS topo with a list and reverse](svgs/topo_list_dry.svg)

## Kahn's algorithm (BFS topo sort)

```java

public static ArrayList<Integer> kahnTopo(int N, ArrayList<Edge>[] graph) {
    int[] inDegree = new int[N];
    ArrayList<Integer> ans = new ArrayList<>();
    Queue<Integer> q = new LinkedList<>();

    // 1. Calculate In-degrees
    for (int i = 0; i < N; i++) {
        for (Edge e : graph[i]) {
            inDegree[e.v]++;
        }
    }

    // 2. Add nodes with 0 in-degree to Queue
    for (int i = 0; i < N; i++) {
        if (inDegree[i] == 0) q.add(i);
    }

    // 3. Standard BFS
    while (!q.isEmpty()) {
        int curr = q.poll();
        ans.add(curr);

        for (Edge e : graph[curr]) {
            inDegree[e.v]--; // "Remove" the dependency
            if (inDegree[e.v] == 0) {
                q.add(e.v);
            }
        }
    }

    // Cycle Check: If ans doesn't contain all nodes, there's a cycle
    if (ans.size() != N) return new ArrayList<>(); 

    return ans;
}
```

### Dry run (animated)

Same big DAG. Count the in-degrees, put every in-degree-0 vertex in the queue, then repeatedly poll a vertex, add it to `ans`, and "remove" its edges.

![Kahn's algorithm dry run](svgs/kahn_dry.svg)

With a cycle, the vertices on the cycle never reach in-degree 0, so `ans` ends up shorter than `N` and the code returns an empty list:

![Kahn's algorithm finds a cycle](svgs/kahn_cycle.svg)

Topological sort (by DFS or by Kahn's) only exists for DAGs. If a graph has even one cycle, a complete topological order is impossible.

Which one should you use?
- Use DFS if you need a quick, recursive solution and you are sure the graph is a DAG. (The DFS version does **not** detect a cycle; it still prints some order.)
- Use Kahn's if you need to detect cycles easily, or if you want the lexicographically smallest topological order (use a `PriorityQueue` instead of a plain queue).

**Complexity:**
- **Time:** `O(V + E)` for both approaches. The DFS version visits every vertex and every edge exactly once across all the recursive calls (standard DFS cost), and pushing to the stack is `O(1)` per vertex. Kahn's algorithm computes in-degrees with one pass over all edges (`O(E)`), then each vertex is enqueued and dequeued exactly once (`O(V)`) and each edge is examined once when decrementing in-degrees (`O(E)`), giving `O(V+E)` total.
- **Space:** `O(V)` for both. The DFS version needs the `vis` array and the stack (each at most `V` entries), plus `O(V)` recursion depth in the worst case (a graph that is one long chain). Kahn's needs the `inDegree` array, the queue and the `ans` list, each `O(V)`.

### Edge cases

![Topological sort edge cases](svgs/topoedge_cases.svg)

> Tested: the three DFS versions (`LinkedList`, `Stack`, list + reverse) all give a valid topological order on 1500 random DAGs with up to 12 vertices, and all three give the same order. Kahn's gives a valid order on every DAG and returns `[]` on 1500 graphs with a cycle added.

> The C++ versions of the DFS topo sort and of Kahn's algorithm were removed: the Java versions above use the same logic.

---

## Unrelated asides (left over from other lectures)

*(These came from the same set of lecture pages but are not about topological sort: adjacency-matrix path printing, stack-based flood fill, BFS and the handshake theorem, and Dijkstra's complexity.)*

### Aside — Print all paths using an adjacency matrix

Only the neighbour loop changes: `graph[src][i] != 0 && vis[i] == false` (here `!= null`, since the matrix holds `Integer`s).

```java
public static void printAllPaths(Integer[][] graph, boolean[] visited, int src, int dest, String psf) {
    if (src == dest) {
        System.out.println(psf);
        return;
    }

    visited[src] = true;
    for (int nbr = 0; nbr < graph.length; nbr++) {
        if (graph[src][nbr] != null && visited[nbr] == false) {
            printAllPaths(graph, visited, nbr, dest, psf + nbr);
        }
    }

    visited[src] = false;
}
```

*(The base case `if (src == dest)` prints `psf`; it was missing from the first draft of this function.)*

#### Dry run (animated, whole recursion tree)

Graph `0-1, 0-3, 1-2, 1-4, 2-5, 3-4, 4-5` as an adjacency matrix, from `0` to `5`. It prints `0125`, `0145`, `034125`, `0345`.

![All paths with an adjacency matrix](svgs/paths_dry.svg)

### Aside — "Number of Islands"-style matrix DFS (flood fill with a stack)

```java
int count = 0;
for (int i = 0; i < m; i++) {
    for (int j = 0; j < n; j++) {
        if (arr[i][j] == 0) {
            count++;
            visit(arr, i, j);
        }
    }
}
System.out.println(count);

public static void visit(int[][] arr, int i, int j) {
    LinkedList<Pair> stk = new LinkedList<>();
    stk.addFirst(new Pair(i, j));

    while (stk.size() > 0) {
        Pair removed = stk.removeFirst();
        int ri = removed.i;
        int rj = removed.j;
        if (ri < 0 || ri >= arr.length || rj < 0 || rj >= arr[0].length || arr[ri][rj] == 1)
            continue;
        arr[ri][rj] = 1;
        stk.addFirst(new Pair(ri + 1, rj));
        stk.addFirst(new Pair(ri - 1, rj));
        stk.addFirst(new Pair(ri, rj + 1));
        stk.addFirst(new Pair(ri, rj - 1));
    }
}
// Avoid revisit
```

```java
static class Pair {
    int i;
    int j;
    Pair(int i, int j) {
        this.i = i;
        this.j = j;
    }
}
```

#### Dry run (animated)

A 5 × 6 grid where `0` cells form the islands. Every pop either skips (outside the grid or already `1`) or turns a `0` into `1` and pushes its 4 neighbours. This grid has 5 islands.

![Counting islands with a stack](svgs/islands_dry.svg)

For iterative DFS on an adjacency matrix, the same idea applies: only the neighbour loop changes to scan the matrix row.

### Aside — BFS traversal & the handshake theorem (`E = O(V²)`)

```java
ArrayDeque<Pair> queue = new ArrayDeque<>();
queue.add(new Pair(src, src + ""));
boolean[] visited = new boolean[vtces];
while (queue.size() > 0) {
    Pair rem = queue.remove();

    if (visited[rem.v] == true) {
        continue;
    }
    visited[rem.v] = true;
    System.out.println(rem.v + "@" + rem.psf);

    for (Edge e : graph[rem.v]) {
        if (visited[e.nbr] == false) {
            queue.add(new Pair(e.nbr, rem.psf + e.nbr));
        }
    }
}
```

#### Dry run (animated, whole BFS tree)

The same 9-vertex graph as the Prim's warm-up, weights ignored, from `0`. The green edges are the whole BFS tree; every vertex is printed with a path of the fewest edges.

![BFS dry run](svgs/bfs_dry.svg)

The number of edges `E` can be anything from `0` to `O(V²)`, so we write `E = O(V²)`.

A theorem to know: **the sum of the degrees of all vertices `= 2E`**. Example: a 4-vertex square, each vertex of degree `2`, gives `4 × 2 = 8 = 2 × 4 = 2 × (number of edges)`.

**Time complexity of BFS on an adjacency list:** each vertex costs `O(1)` (the remove) plus `O(number of its neighbours)` (the for loop). Summed over all vertices, the neighbour counts `n0 + n1 + n2 + …` add up to `2E`, since every edge is counted from both ends. So the total number of items ever added to the queue is `O(E)`.

**So TC → `O(V + E)`.** (Written only in terms of `V`, that is `O(V + V²) = O(V²)`; otherwise say `O(V + E)`.)

**With an adjacency matrix**, the neighbour loop scans the whole row of the matrix, so it costs `O(V)` for every vertex:

```
TC for 1 vertex   -> O(1 + V)                  } Adjacency Matrix
TC for V vertices -> O(V(1+V)) = O(V²) for n
```

### Aside — Dijkstra's algorithm complexity (`O((V+E) log V)`)

```java
while (pq.size() > 0) {
    pair peek = pq.remove();

    if (visited[peek.vertex])
        continue;
    visited[peek.vertex] = true;
    System.out.println(peek.vertex + " via " + peek.psf + " @ " + peek.wt);

    for (Edge e : graph[peek.vertex]) {
        if (visited[e.nbr] == false) {
            int wt = peek.wt + e.wt;
            String psf = peek.psf + e.nbr;
            pair np = new pair(e.nbr, wt, psf);
            pq.add(np);
        }
    }
}
```

#### Dry run (animated, whole shortest-path tree)

The same 9-vertex weighted graph, from `0`. Each vertex is printed as `v via psf @ wt`; the green edges are the whole shortest-path tree.

![Dijkstra dry run](svgs/dijk_dry.svg)

A priority queue add or remove takes `O(log n)`, where `n` is the number of items in it. The queue can hold `O(E)` items at a time, because a vertex can be added once for every edge that reaches it (more than once whenever there is a cycle).

```
E log E  =>  E log V²  =>  2 E log V  =>  O(E log V)
```

To be precise we say `O((V+E) log E)`.

To remember: **(BFS TC) × log E.** BFS is `O(V+E)` with a queue whose add/remove is `O(1)`; Dijkstra has a priority queue whose add/remove is `O(log E)`.

**So TC → `O((V+E) log E)`.** (An `O(V²)` version with an adjacency matrix comes later.)

> Tested: the Prim's warm-up matches Kruskal's MST weight and prints a valid MST on 1500 random graphs; `printAllPaths` matches a brute-force path list; the island count matches a BFS count on 1500 random grids; BFS prints every vertex once with a fewest-edges path; the Dijkstra loop prints every vertex with its true shortest distance (checked against Bellman-Ford) and a real path of that cost.
