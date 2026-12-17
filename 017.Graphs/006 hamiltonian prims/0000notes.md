## Q1. Hamiltonian Path & Hamiltonian Cycle

### The definitions

**Hamiltonian path** ⟹ visit all the vertices **without covering any vertex twice**.

For the graph with edges `0-1, 0-3, 1-2, 2-3, 2-5, 3-4, 4-5, 4-6, 5-6`:

* `0 1 2 3 4 5 6` is a **Hamiltonian path**.
* `0 1 2 5 6 4 3` is a **Hamiltonian cycle**, because `3` and `0` are connected by an edge.
* `0 3 4 6 5 2 1` is also a Hamiltonian cycle for this graph.

> **If the 1st vertex and the last vertex of a Hamiltonian path are connected by an edge, then it is a Hamiltonian cycle.**
>
> **Hamiltonian ⟹ visit ALL vertices.**

### The Problem

**Q → Print all Hamiltonian paths and Hamiltonian cycles in lexicographically increasing order.**

You are given an undirected graph and a source vertex `src`. Print every Hamiltonian path that starts at `src`. If the last vertex of a path has an edge back to `src`, it is a Hamiltonian cycle: print it with a `*` at the end; otherwise print it with a `.` at the end.

**Input:** the number of vertices `V`, the number of edges `E`, then `E` lines `v1 v2 wt`, then `src`.

#### Constraints
- `1 <= V <= 10`
- `0 <= E <= V·(V − 1) / 2`
- `0 <= src < V`

#### Example
```text
Input:
7
9
0 1 10
1 2 10
2 3 10
0 3 10
3 4 10
4 5 10
5 6 10
4 6 10
2 5 10
0

Output:
0123456.
0123465.
0125643*
0346521*
```

![Hamiltonian question](svgs/ham_question.svg)

Solution notes:

* Generally the lexicographically increasing order comes out on its own, because the adjacency list is already built in increasing order of vertex number.
* All the paths have to be printed, which means:
  * **un-visit in the post** (backtrack — set `vis[src] = false` on the way out)
  * this is `printAllPaths`-style code
  * **stop when all the vertices are visited**


**The hint:** have a variable **`csf` (count so far)** which tells how many vertices are visited, and the **base case** will be `if (csf == graph.length)`, since we print our path when all of the vertices are visited.

###  with `csf` (this one is good)

```java
public static void print_hp_and_c(ArrayList<Edge>[] graph, int src,
                                  int csf, boolean[] vis, String path, int origin) {
    if (csf == graph.length) {
        System.out.println(path);
        return;
    }

    vis[src] = true;
    for (Edge e : graph[src]) {
        if (vis[e.nbr] == false) {
            print_hp_and_c(graph, e.nbr, csf + 1, vis, path + e.nbr, src);
        }
    }
    vis[src] = false;
}
```

Called from `main()` as:

```java
int src = Integer.parseInt(br.readLine());

boolean[] vis = new boolean[vtces];
print_hp_and_c(graph, src, 1, vis, src + "", src);
```

### Now, how do we differentiate between a Hamiltonian path and a Hamiltonian cycle?

For that we pass the **origin**, which is `src` every time. So if the last vertex has a child that is the origin, then it is a **Hamiltonian cycle**, else it is a **Hamiltonian path**. In the base case:

```java
for (var val : graph[src]) {
    if (val == origin) {
        print cycle;
        return;
    }
}
print path;
return;
```

**A critical detail about the `origin` parameter.** The origin has to be the fixed starting vertex on every call. If `src` is passed in that position instead, the "origin" keeps changing to the parent of the current call. At the base case the parent is always a neighbour of the last vertex (we came from it), so **every path would be printed as a cycle**.

![Why origin must stay fixed](svgs/ham_origin.svg)

**So the origin must be kept fixed** — that is why it is explained here, so this mistake never happens.

### The final code

```java
public static void print_hp_and_c(ArrayList<Edge>[] graph, int src,
                                  int csf, boolean[] vis, String path, int origin) {
    if (csf == graph.length) {
        for (var e : graph[src]) {
            int v = e.nbr;
            if (v == origin) {              // cycle condition
                System.out.println(path + "*");
                return;
            }
        }
        System.out.println(path + ".");     // this is only a path
        return;
    }

    vis[src] = true;
    for (Edge e : graph[src]) {
        if (vis[e.nbr] == false) {
            print_hp_and_c(graph, e.nbr, csf + 1, vis, path + e.nbr, origin);
        }
    }
    vis[src] = false;
}
```

Called from `main()`:

```java
boolean[] vis = new boolean[vtces];
print_hp_and_c(graph, src, 1, vis, src + "", src);
```

### Why `vis[src] = false` in the post?

In "print all paths" style code you have to also do `vis[src] = false` on the way back out, because when the visits keep piling up, one path gets travelled and then `vis[src]` stays `true`, so a second path will never be travelled at all. That is why doing `vis[src] = false` in the post of the recursion is a **must**.

### The equivalent code written a different way

This is the same thing, just a different shape — a `closingEdgeFound` flag instead of an early `return`:

```java
// from main:
boolean[] visited = new boolean[vtces];
travelAround(graph, visited, src, 1, src + "", src);

static void travelAround(ArrayList<Edge>[] graph, boolean[] visited,
                         int src, int csf, String psf, int orig) {
    if (csf == graph.length) {
        System.out.print(psf);

        boolean closingEdgeFound = false;
        for (Edge e : graph[src]) {
            if (e.nbr == orig) {
                closingEdgeFound = true;
                break;
            }
        }

        if (closingEdgeFound) {
            System.out.println("*");
        } else {
            System.out.println(".");
        }

        return;
    }

    visited[src] = true;

    for (Edge e : graph[src]) {
        if (visited[e.nbr] == false) {
            travelAround(graph, visited, e.nbr, csf + 1, psf + e.nbr + "", orig);
        }
    }

    visited[src] = false;
}
```

### Dry run of the code

Take the 7-vertex graph with edges `0-1, 0-6, 1-2, 2-6, 2-3, 3-5, 3-4, 5-6, 4-5` and `src = 0`. Every call is drawn as a box with its path so far; the animation builds the whole recursion tree in the order the calls happen.

![Hamiltonian dry run](svgs/ham_dry.svg)

What the tree shows:

* The first branch `0 → 1 → 2 → 3 → 4 → 5 → 6` reaches `csf == 7`. `6` is a neighbour of `0`, so it prints **`0123456*`**.
* The branch `01235` dies twice: from `012354` and `012356` every neighbour is already visited but only 6 vertices are used.
* The branch `0126` gives two paths, **`0126534.`** and **`0126543.`** (neither `4` nor `3` touches `0`).
* The whole `06…` side dies everywhere except `0654321`, which closes back to `0`: **`0654321*`**.
* Every time a call returns, `vis[src] = false` frees its vertex, which is why `2`, `3`, `5` and `6` can appear again on later branches.

### The three conditions to remember

At the base case we find out whether our last edge is connected to the 1st vertex — the **origin**. If they are connected then it is a **Hamiltonian cycle**, else it is a **Hamiltonian path**.

1. **If the last vertex and the origin are connected**, then it is a Hamiltonian cycle in the base case, else it is a Hamiltonian path.
2. **The last node is never visited.** It is never marked as `true` — look specially at the algorithm here.
3. **`csf = 1` initially**, and it says "1 vertex has already gone in — it is not here right now", which is why the base case is `if (csf == graph.length)`.
   * If you instead set `csf = 0`, that says "0 vertices have been visited", and then the base case must be `if (csf == graph.length - 1)`, meaning `graph.length - 1` vertices have been visited so now the print will happen.
   * The last vertex is never visited, `visit[v] = true` is never done for it — it is printed directly.

### Why a disconnected graph can never have a Hamiltonian path

In a disconnected graph a Hamiltonian path is impossible, because the very definition of Hamiltonian is "travel all the vertices from `src`". If it is disconnected, how would a path even be found from one vertex to a vertex sitting outside its component?


**Complexity (Q1 — Hamiltonian paths and cycles):**

* **Time — `O(V!)`** in the worst case (more precisely `O(V · V!)` if you count the cost of building each path string). This is **not** a `O(V+E)` traversal: because `vis[src]` is set back to `false` in the post, every vertex can be revisited on a different branch, so the recursion explores every possible **permutation** of the vertices. On a complete graph, from the start vertex there are `V-1` choices, then `V-2`, then `V-3`… giving `(V-1)!` root-to-leaf paths. Deciding whether *any* Hamiltonian path exists is **NP-complete**, so there is no known polynomial algorithm — brute-force backtracking is the expected answer.
* **Space — `O(V)`.** The `vis` array is `V` booleans, and the recursion depth is at most `V` (a path can never repeat a vertex, so the call stack cannot exceed the vertex count). The `path` string is also at most `V` characters — but note that in Java `path + e.nbr` creates a **new string at every call**, so if you count the transient strings the working space climbs to `O(V²)`; a `StringBuilder` with add/remove around the recursive call avoids that.
* **Why the un-visit matters for complexity:** a normal DFS marks a vertex once and never returns, which is what makes it linear. Removing that guarantee is exactly what turns this into factorial time — it is the price of enumerating *all* paths rather than just reaching every vertex once.

### Edge cases (Q1)

![Hamiltonian edge cases](svgs/hamedge_cases.svg)

> Tested: the final code, the `travelAround` version and the first `csf` version (without the `*`/`.`) all match a brute force that tries every order of the vertices, on 1500 random graphs with up to 7 vertices (adjacency lists in increasing order). The example above prints exactly the 4 lines shown.

---

## Q2. Knight's Tour

**Knight's Tour → a virtual graph question, and a question of the Hamiltonian path.**

The knight should move over **all the cells of the board**, and you have to **print the board**.

* **Every cell is a vertex**, and the **edges are all the places the knight can reach with its 2.5 move** (the L-shape).
* It is a "virtual" graph because no adjacency list is ever built — the neighbours are computed on the fly from the 8 knight moves.

> **Whenever there is a "path" question, we need to un-mark it (backtrack), as we need to get all the paths.**

### The problem

Given `n` and a starting cell `(r, c)` on an `n × n` chess board, place a knight on `(r, c)` and print **every** board in which the knight visits all `n²` cells exactly once. Each cell holds the move number (1 to `n²`) at which the knight lands there. Print a blank line after each board.

#### Constraints
- `1 <= n <= 5` (larger boards are far too slow for plain backtracking)
- `0 <= r, c < n`

#### Example
```text
Input:  n = 5, r = 0, c = 0
Output (the first of 304 boards):
1 20 17 12 3
16 11 2 7 18
21 24 19 4 13
10 15 6 23 8
25 22 9 14 5
```

![Knight's tour question](svgs/kt_question.svg)

### The code (added)

> This question had no code in these notes. This is the standard backtracking version: the same shape as Q1 (mark the cell with the move number, try the 8 moves, un-mark in the post).

```java
public static void printKnightsTour(int[][] chess, int r, int c, int upcomingMove) {
    if (r < 0 || c < 0 || r >= chess.length || c >= chess.length || chess[r][c] > 0) {
        return;
    }
    if (upcomingMove == chess.length * chess.length) {
        chess[r][c] = upcomingMove;
        displayBoard(chess);
        chess[r][c] = 0;
        return;
    }
    chess[r][c] = upcomingMove;
    printKnightsTour(chess, r - 2, c + 1, upcomingMove + 1);
    printKnightsTour(chess, r - 1, c + 2, upcomingMove + 1);
    printKnightsTour(chess, r + 1, c + 2, upcomingMove + 1);
    printKnightsTour(chess, r + 2, c + 1, upcomingMove + 1);
    printKnightsTour(chess, r + 2, c - 1, upcomingMove + 1);
    printKnightsTour(chess, r + 1, c - 2, upcomingMove + 1);
    printKnightsTour(chess, r - 1, c - 2, upcomingMove + 1);
    printKnightsTour(chess, r - 2, c - 1, upcomingMove + 1);
    chess[r][c] = 0;
}

public static void displayBoard(int[][] chess) {
    for (int i = 0; i < chess.length; i++) {
        for (int j = 0; j < chess[0].length; j++) {
            System.out.print(chess[i][j] + " ");
        }
        System.out.println();
    }
    System.out.println();
}
```

Called as `printKnightsTour(new int[n][n], r, c, 1);`.

### Dry run (animated)

The first complete board the code prints for `n = 5` from `(0, 0)`, move by move. The wrong turns before it (cells that run out of free moves) are undone by `chess[r][c] = 0`.

![Knight's tour dry run](svgs/kt_dry.svg)

**Complexity (Q2 — Knight's Tour):**

* **Time — exponential**, bounded by `O(8^(n²))`: each of the `n²` moves can branch into up to 8 cells. In practice the board edges and visited cells cut most branches, but it is still only usable up to `n = 5`.
* **Space — `O(n²)`**: the board, plus a recursion depth of up to `n²` calls.

### Edge cases (Q2)

![Knight's tour edge cases](svgs/ktedge_cases.svg)

> Tested: for every `n` from 1 to 5 and every starting cell, each printed board is a valid tour (starts at `(r, c)`, every next number is one knight move away) and the number of boards matches an independent count (304 from a corner of the 5 × 5 board, 64 from the centre).

---

## Q3. Iterative DFS

**Iterative DFS → in BFS, in place of the Queue just use a Stack. Nothing else at all.**

### The problem

Given an undirected graph and a source `src`, print every vertex reachable from `src` as `v@path`, where `path` is the route the DFS took to reach `v`. Use a stack instead of recursion; neighbours are pushed in the order of the adjacency list.

#### Constraints
- `1 <= V <= 10`
- `0 <= E <= V·(V − 1) / 2`
- `0 <= src < V`

#### Example
```text
Input:  7 vertices, edges 0-1, 0-3, 1-2, 2-3, 3-4, 4-5, 4-6, 5-6,  src = 0
Output:
0@0
3@03
4@034
6@0346
5@03465
2@032
1@0321
```

![Iterative DFS question](svgs/idfs_question.svg)

### The code

```java
static class Edge {
    int src;
    int nbr;

    Edge(int src, int nbr) {
        this.src = src;
        this.nbr = nbr;
    }
}

static class Pair {
    int v;
    String path;

    Pair(int v, String path) {
        this.v = v;
        this.path = path;
    }
}

// inside main:
int src = Integer.parseInt(br.readLine());
boolean[] vis = new boolean[vtces];
LinkedList<Pair> stk = new LinkedList<>();
stk.addFirst(new Pair(src, src + ""));
while (stk.size() > 0) {
    Pair removed = stk.removeFirst();
    if (vis[removed.v] == true) continue;
    vis[removed.v] = true;
    System.out.println(removed.v + "@" + removed.path);
    for (Edge e : graph[removed.v]) {
        if (vis[e.nbr] == false) {
            stk.addFirst(new Pair(e.nbr, removed.path + e.nbr));
        }
    }
}
```

> Note it is `e.nbr` that is pushed, **not** `e.v` — that is the small trap here.

### The BFS pattern, and how it changes here

**A way to remember BFS → `remove`, `mark*`, `work`, `add*`.**

The **reverse order** comes out in this one, because it is a stack: whatever goes in last comes out first.

### Dry run

Same graph as the example, `src = 0`. The stack is shown with its top first.

![Iterative DFS dry run](svgs/idfs_dry.svg)

`1@01` will **never** be printed, as `1` is already visited by then.

### Why iterative at all?

Roughly **10,000 items** can go into Java's stack, so recursion calls can go to about 10,000 — after that you get a **StackOverflow** in Java. That is why we have to use iterative sometimes: this Stack is allocated in the **heap** and the heap has no such limit, so iterative is better.

The same thing happens in **DP**: if you write a solution and it doesn't work and there is a stack overflow, then you need to write it iteratively.

Whenever you get stuck in recursion in Java, always go for the iterative solution, as you might be dying by stack overflow. **Not only in graphs but wherever there is a stack overflow, use the iterative solution.**

**Complexity (Q3 — Iterative DFS):**

* **Time — `O(V + E)`.** Every vertex is *printed* exactly once, guarded by the `if (vis[removed.v]) continue;` check, and when it is popped we scan its adjacency list once — summed over all vertices that walks every edge once. The subtlety is that a vertex can be **pushed** more than once (once per unvisited neighbour that sees it), so the stack can hold up to `O(E)` entries; those duplicates are discarded in `O(1)` each by the `continue`, so they do not change the bound.
* **Space — `O(V + E)`.** The `vis` array is `O(V)`, but the stack itself can grow to `O(E)` because of those duplicate pushes. On top of that, each `Pair` carries a path string of length up to `O(V)`, so if you store paths the real memory is `O(E · V)` — drop the path field and it collapses back to `O(E)`.
* **The whole point:** this is asymptotically identical to recursive DFS, but the storage moved from the **call stack (a few MB, hard limit ~10⁴ frames in Java)** to the **heap (gigabytes)**. Same complexity, no `StackOverflowError`.

### Edge cases (Q3)

![Iterative DFS edge cases](svgs/idfsedge_cases.svg)

> Tested on 1500 random graphs (up to 9 vertices): every reachable vertex is printed exactly once, nothing else is printed, and every printed path starts at `src`, ends at `v`, repeats no vertex and only uses real edges. The example prints exactly the 7 lines shown.

---

## MST — Minimum Spanning Tree

### The categories

* Minimum wire to connect all PCs → **Prim's Algorithm**
* Minimum Spanning Tree → **Kruskal**, **Prim's**
* Shortest Path → **BFS** (Level 1), **Dijkstra** (Level 1), **Bellman-Ford** (Level 2), **Floyd-Warshall** (Level 2)

> **Prim's is like Dijkstra, and you must know it.**

### What is an MST?

![Spanning trees vs MST](svgs/mst_spanning.svg)

**MST (Minimum Spanning Tree) →**

1. A **subset of the graph** which has **all the vertices** and **not all the edges**.
2. It must be **connected** and **acyclic**.

A graph can have several spanning trees. **The one whose sum of edge weights is the least among all the spanning trees is the Minimum Spanning Tree.**

---

## Q4. Prim's Algorithm (Minimum Spanning Tree)

### The problem

We have laptops and LAN cable, and we need to **connect all of the laptops using the minimum amount of LAN cable**.

Formally: given a connected, undirected, weighted graph with `V` vertices (adjacency list `adj`, each entry `[nbr, wt]`), return the **sum of the edge weights of its Minimum Spanning Tree**.

#### Constraints
- `2 <= V <= 1000`
- `V − 1 <= E <= V·(V − 1) / 2`
- `1 <= w <= 1000`
- the graph is connected, with no self-loops and no repeated edges

#### Examples
```text
Input:  V = 3, edges 0-1 @5, 1-2 @3, 0-2 @1
Output: 4          (edges 0-2 and 1-2)

Input:  V = 2, edge 0-1 @5
Output: 5
```

![Prim's question](svgs/prim_question.svg)

The graph: 7 vertices with edges `0-3 @ 40`, `0-1 @ 10`, `1-2 @ 10`, `2-3 @ 10`, `3-4 @ 2`, `4-5 @ 3`, `4-6 @ 8`, `5-6 @ 3`.

**Two algorithms for this → Prim's and Kruskal.** Prim's is like Dijkstra, so we study it in Level 1.

### The approach

Here we can assume **any vertex** as the starting point. Let's assume `0` is the starting point.

We use a **priority queue** and put a triplet in it: **`(vertex v, parent v, weight wt)`**.

In Dijkstra we have `psf` (path so far); here we have, in place of `psf`, the **parent** in the triplet.

The BFS pattern still applies: **`remove`, `mark*`, `work`, `add*`**.

### The code

```java
class Solution {
    static class trip{
        int v;
        int wt;
        trip(int v,int wt){
            this.v=v;
            this.wt=wt;
        }
    }
    public int spanningTree(int V, List<List<List<Integer>>> adj) {
        PriorityQueue<trip> pq=new PriorityQueue<>((trip a,trip b)-> (a.wt-b.wt));
        pq.add(new trip(0 ,0));
        boolean[] vis=new boolean[V];
        int wt=0;
        while(pq.size()>0){
            trip rem=pq.remove();
            if(vis[rem.v]==true) continue;
            vis[rem.v]=true;
            wt+=rem.wt;
            for(var itr:adj.get(rem.v)){
                int nbr=itr.get(0);
                int w=itr.get(1);
                if(vis[nbr]==false){
                    pq.add(new trip(nbr,w));
                }
            }
        }
        
       return wt;
    }
}


```

### Dry run (animated)

The priority queue holds `(vertex, parent, weight)`; it is listed smallest weight first. Stale entries (the vertex is already in the tree) are popped and skipped.

![Prim's dry run](svgs/prim_dry.svg)

**MST edges: `0-1(10)`, `1-2(10)`, `2-3(10)`, `3-4(2)`, `4-5(3)`, `5-6(3)` → total weight 38.**

### The difference between Dijkstra and Prim's

Prim's puts **`(v, parent, cost)`** into the queue; Dijkstra puts **`(v, psf, cost)`** into it.

> **Dijkstra has "cost so far", but Prim's has only the cost (of this one edge).**

Take a slightly modified version of the same graph: `0-3` is now **20** and `5-6` is now **6**. Both algorithms run the same loop side by side below; only the number pushed into the queue differs.

![Prim's vs Dijkstra](svgs/pvd_dry.svg)

> **Prim's did not take `0-3`**, because reaching `3` via `2-3` costs only `10`, which is less than `20`.
> **Dijkstra did take `0-3`**, because for Dijkstra `psf = "0123"` gives `csf = 30`, whereas going directly gives `csf = 20`.
>
> Correction: the old trace here listed Dijkstra reaching `6` as `(6, "03456", 31)`. The code actually reaches `6` at cost **30** through `0-3-4-6` (`22 + 8`), which is cheaper than `0-3-4-5-6` (`25 + 6 = 31`). The SVG shows the corrected run.

The rest gets deleted and stuck at `continue` (all pre-marked).

**Prim's is like: in the priority queue, put in whatever is connected, and whatever is connected and minimum will come out.**
**Dijkstra is shortest path, so in that we need to add the current path + edge weight.**

The **cost of an MST** can be found even for a **disconnected graph** — the code below just sums whatever it can reach; run the outer loop over all components if you need the full forest.


### Java code for Q4 that also prints the MST edges (added)

```java
class Solution {
    static class Trip {
        int v;
        int parent;
        int wt;

        Trip(int v, int parent, int wt) {
            this.v = v;
            this.parent = parent;
            this.wt = wt;
        }
    }

    public static void primsMST(int V, List<List<int[]>> adj) {
        PriorityQueue<Trip> pq = new PriorityQueue<>((a, b) -> a.wt - b.wt);
        pq.add(new Trip(0, -1, 0));
        boolean[] vis = new boolean[V];
        int total = 0;

        while (pq.size() > 0) {
            Trip rem = pq.remove();
            if (vis[rem.v] == true) continue;   // stale entry, skip
            vis[rem.v] = true;

            if (rem.parent != -1) {
                System.out.println(rem.parent + "-" + rem.v + "@" + rem.wt);
                total += rem.wt;
            }

            for (int[] itr : adj.get(rem.v)) {
                int nbr = itr[0];
                int w = itr[1];
                if (vis[nbr] == false) {
                    pq.add(new Trip(nbr, rem.v, w));   // only the edge weight
                }
            }
        }
        System.out.println("MST weight = " + total);
    }
}
```

**Complexity (Q4 — Prim's Algorithm):**

* **Time — `O(E log E)`, which is the same as `O(E log V)`.** Each edge can be pushed into the priority queue at most once from each of its two endpoints, so the heap holds up to `O(E)` entries and every push/pop costs `log E`. Since `E ≤ V²`, `log E ≤ log V² = 2 log V`, so the two forms are interchangeable. The `if (vis[rem.v]) continue;` guard makes the stale duplicates free — they are discarded in `O(1)`.
* **Space — `O(E + V)`.** In the worst case the min-heap stores all `E` edges, and the `visited` array takes `O(V)`. The adjacency list itself is `O(V + E)` but that is the input.
* **Why it is the *same* shape as Dijkstra:** both are "pop the cheapest frontier item, mark it, push its unvisited neighbours". The **only** difference is what number goes into the heap — Prim's pushes `w` (the single edge), Dijkstra pushes `dist[u] + w` (the accumulated path). That one token is what turns a shortest-path algorithm into a minimum-spanning-tree algorithm, and it costs nothing in complexity.
* **Versus Kruskal (`O(E log E)` too):** Kruskal sorts *all* edges up front and uses DSU; Prim's grows a single tree from one vertex. Prefer Prim's on **dense** graphs (many edges) and Kruskal on **sparse** ones.

### Edge cases (Q4)

![Prim's edge cases](svgs/primedge_cases.svg)

> Tested: `spanningTree` and `primsMST` both match Kruskal's MST weight on 1500 random connected graphs (2 to 10 vertices, weights 1 to 20). The edges `primsMST` prints are real edges, form a tree with `V − 1` edges, and add up to that weight.

---

## Q5. Dijkstra's Algorithm

### The problem

Given a weighted, undirected graph with `V` vertices (adjacency list `adj`, each entry `[nbr, wt]`) and a source `S`, return the **shortest distance from `S` to every vertex**. A vertex that cannot be reached gets `1e9` in this code.

#### Constraints
- `1 <= V <= 1000`
- `0 <= wt <= 1000` (no negative weights)
- `0 <= S < V`

#### Examples
```text
Input:  V = 2, edge 0-1 @9, S = 0
Output: [0, 9]

Input:  V = 3, edges 0-1 @1, 0-2 @6, 1-2 @3, S = 2
Output: [4, 3, 0]
```

![Dijkstra question](svgs/dij_question.svg)

#### java


```java
class Solution
{
    static class trip{
        int v;
        int wt;
        trip(int v,int wt){
            this.v=v;
            this.wt=wt;
        }
    }
    public  int[] dijkstra(int V, ArrayList<ArrayList<ArrayList<Integer>>> adj, int S)
    {
        PriorityQueue<trip> pq=new PriorityQueue<>((trip a,trip b)-> (a.wt-b.wt));
        pq.add(new trip(S ,0));
        boolean[] vis=new boolean[V];
        int[] res=new int[V];

        // if nit reachable return infinity
        Arrays.fill(res, (int)1e9);
        while(pq.size()>0){
            trip rem=pq.remove();
            if(vis[rem.v]==true) continue;
            vis[rem.v]=true;
            res[rem.v]=rem.wt;
            for(var itr:adj.get(rem.v)){
                int nbr=itr.get(0);
                int w=itr.get(1);
                if(vis[nbr]==false){
                    pq.add(new trip(nbr,rem.wt+w));
                }
            }
        }
        
       return res;
    }
}

```

----
#### java2

```java
// Online Java Compiler
// Use this editor to write, compile and run your Java code online
import java.util.*;
class Main {
    static class trip{
        int v;
        int wt;
        String psf;
        trip(int v,int wt,String psf){
            this.v=v;
            this.wt=wt;
            this.psf=psf;
        }
        
        @Override
        public String toString() {
            return "shortest path to src to "+ v + " path = " + wt + " path=" + psf;
        }
    }
    public static void printShortestPaths(List<List<int[]>> g,int src){
        PriorityQueue<trip> pq=new PriorityQueue<>((trip a,trip b)-> (a.wt-b.wt));
        pq.add(new trip(src ,0, src +""));
        boolean[] vis=new boolean[g.size()];
        
        while(pq.size()>0){
            trip rem=pq.remove();
            if(vis[rem.v]==true) continue;
            vis[rem.v]=true;
            System.out.println(rem);
            for(int[] itr:g.get(rem.v)){
                int nbr=itr[0];
                int w=itr[1];
                if(vis[nbr]==false){
                    pq.add(new trip(nbr,rem.wt+w,rem.psf+","+nbr));
                }
            }
        }
        
        
    }
    public static void main(String[] args) {
        // ===== TEST CASE 1 =====
        // Graph from example:
        // A(0) -4- B(1) -1- C(2) -3- E(4)
        //  \15/         \2/   \1/
        //    C(2)       D(3)---E(4)
        int n1 = 5; // A=0, B=1, C=2, D=3, E=4
        List<List<int[]>> graph1 = new ArrayList<>();
        for (int i = 0; i < n1; i++) graph1.add(new ArrayList<>());
        addEdge(graph1, 0, 1, 4);
        addEdge(graph1, 0, 2, 15);
        addEdge(graph1, 1, 2, 1);
        addEdge(graph1, 1, 3, 2);
        addEdge(graph1, 2, 4, 3);
        addEdge(graph1, 3, 4, 1);

        System.out.println("Test Case 1:");
        printShortestPaths(graph1, 0);

        // ===== TEST CASE 2 =====
        // Simple triangle
        // A(0) -5- B(1)
        // B(1) -2- C(2)
        // A(0) -9- C(2)
        int n2 = 3;
        List<List<int[]>> graph2 = new ArrayList<>();
        for (int i = 0; i < n2; i++) graph2.add(new ArrayList<>());
        addEdge(graph2, 0, 1, 5);
        addEdge(graph2, 1, 2, 2);
        addEdge(graph2, 0, 2, 9);

        System.out.println("\nTest Case 2:");
        printShortestPaths(graph2, 0);

        // ===== TEST CASE 3 =====
        // Linear chain: A -2- B -2- C -2- D
        int n3 = 4;
        List<List<int[]>> graph3 = new ArrayList<>();
        for (int i = 0; i < n3; i++) graph3.add(new ArrayList<>());
        addEdge(graph3, 0, 1, 2);
        addEdge(graph3, 1, 2, 2);
        addEdge(graph3, 2, 3, 2);

        System.out.println("\nTest Case 3:");
        printShortestPaths(graph3, 0);
    }

    // Helper: add undirected edge
    static void addEdge(List<List<int[]>> graph, int u, int v, int w) {
        graph.get(u).add(new int[]{v, w});
        graph.get(v).add(new int[]{u, w});
    }
}



/*
Test Case 1:
shortest path to src to 0 path = 0 path=0
shortest path to src to 1 path = 4 path=0,1
shortest path to src to 2 path = 5 path=0,1,2
shortest path to src to 3 path = 6 path=0,1,3
shortest path to src to 4 path = 7 path=0,1,3,4

Test Case 2:
shortest path to src to 0 path = 0 path=0
shortest path to src to 1 path = 5 path=0,1
shortest path to src to 2 path = 7 path=0,1,2

Test Case 3:
shortest path to src to 0 path = 0 path=0
shortest path to src to 1 path = 2 path=0,1
shortest path to src to 2 path = 4 path=0,1,2
shortest path to src to 3 path = 6 path=0,1,2,3

=== Code Execution Successful ===
*/
```
### Dry run (animated)

`printShortestPaths` on Test Case 1 of the code above (`0-1 @4, 0-2 @15, 1-2 @1, 1-3 @2, 2-4 @3, 3-4 @1`, source 0). The queue holds `(vertex, cost so far, path so far)`.

![Dijkstra dry run](svgs/dij_dry.svg)

**Complexity (Q5 — Dijkstra's Algorithm):**

* **Time — `O(E log V)`.** Every edge can trigger at most one push into the priority queue (one per relaxation that improves a distance), so the heap holds up to `O(E)` entries; each push and pop costs `log E`, and `log E ≤ log V² = 2 log V = O(log V)`. Hence `O(E log V)`. The `if (vis[rem.v]) continue;` line is what keeps the stale duplicates cheap — without it you would re-expand already-finalised vertices.
* **Space — `O(V + E)`.** The `dist`/`vis` arrays are `O(V)`, and the priority queue can grow to `O(E)` because of those duplicate entries. Iterative, so no recursion stack. **In the path-printing version each queue entry also carries a `psf` string of length up to `O(V)`, pushing the real memory to `O(E · V)`** — that is the cost of remembering routes, not just distances.
* **The constraint that matters:** Dijkstra requires **non-negative** edge weights. Once a vertex is popped and marked, its distance is treated as final; a negative edge could later offer a cheaper route, and there is no mechanism to un-finalise it. For negative weights you need Bellman-Ford.

### Edge cases (Q5)

![Dijkstra edge cases](svgs/dijedge_cases.svg)

> Tested: `dijkstra` matches Bellman-Ford on 1500 random graphs (some vertices unreachable, weights 1 to 20). `printShortestPaths` prints each reachable vertex exactly once, with the right distance and a real path from the source of exactly that cost. Its `main` prints exactly the output in the comment.

> The C++ versions were removed: each one had a Java version above with the same logic (Q1 Hamiltonian, Q3 iterative DFS, Q4 Prim's both versions, Q5 Dijkstra both versions).

