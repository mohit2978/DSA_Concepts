# Q1. Dijkstra (single source shortest path)

## Question

Given a weighted, undirected graph with `V` vertices and non-negative edge weights, and a source vertex `S`, find the shortest distance from `S` to every vertex (and, in the first version, print the path too).

## Explanation

### Dijkstra in one picture

![1a idea](svgs/1a_idea.svg)

## Way 1: simple way (vis[] array, mark when removed)

### Java (prints the path)

```java
import java.util.*;

class DijkstraPaths {
    static class Edge {
        int nbr;
        int wt;

        Edge(int nbr, int wt) {
            this.nbr = nbr;
            this.wt = wt;
        }
    }

    static class Trip implements Comparable<Trip> {
        int v;
        String psf;
        int wt;

        Trip(int v, String psf, int wt) {
            this.v = v;
            this.psf = psf;
            this.wt = wt;
        }

        public int compareTo(Trip other) {
            if (this.wt > other.wt) return 1;
            else if (this.wt < other.wt) return -1;
            else return 0;
        }
    }

    static void printShortestPaths(List<List<Edge>> graph, int src) {
        PriorityQueue<Trip> pq = new PriorityQueue<>();
        pq.add(new Trip(src, src + "", 0));
        boolean[] vis = new boolean[graph.size()];

        while (!pq.isEmpty()) {
            Trip removed = pq.remove();
            if (vis[removed.v]) continue;
            vis[removed.v] = true;
            System.out.println(removed.v + " via " + removed.psf + " @ " + removed.wt);

            for (Edge e : graph.get(removed.v)) {
                if (!vis[e.nbr]) {
                    pq.add(new Trip(e.nbr, removed.psf + e.nbr, removed.wt + e.wt));
                }
            }
        }
    }

    public static void main(String[] args) {
        int[][] edges = {
            {0, 1, 10}, {0, 3, 40}, {1, 2, 10}, {2, 3, 10},
            {3, 4, 2}, {4, 5, 3}, {4, 6, 8}, {5, 6, 3}
        };
        List<List<Edge>> graph = new ArrayList<>();
        for (int i = 0; i < 7; i++) graph.add(new ArrayList<>());
        for (int[] e : edges) {
            graph.get(e[0]).add(new Edge(e[1], e[2]));
            graph.get(e[1]).add(new Edge(e[0], e[2]));
        }
        printShortestPaths(graph, 0);
    }
}
```

### C++

```cpp
class Solution {
public:
    vector<int> dijkstra(int V, vector<vector<vector<int>>> &adj, int S) {
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
        pq.push({0, S});

        vector<int> res(V, 1e9);
        vector<bool> vis(V, false);

        while(!pq.empty()) {
            int wt = pq.top().first;
            int v = pq.top().second;
            pq.pop();

            if(vis[v]) continue;
            vis[v] = true;
            res[v] = wt;

            for(auto &it : adj[v]) {
                int nbr = it[0];
                int w = it[1];
                if(!vis[nbr]) {
                    pq.push({wt + w, nbr});
                }
            }
        }
        return res;
    }
};
```

## Dry run of the simple way

### Dry run (simple way): the 7-node graph, source 0

![1b small](svgs/1b_small.svg)

## Initializing the path correctly

The starting path must contain the actual source. In Java, use `new Trip(src, src + "", 0)`, not `new Trip(src, "0", 0)`. Hard-coding `"0"` gives the wrong printed path when the source is not zero.

---

## Way 2: relaxation way (dist[] array, push only when better)

Use this when the simple way does not get submitted in an OA.

### C++

```cpp

class Solution {
public:
    vector<int> dijkstra(int V, vector<vector<vector<int>>> &adj, int S) {
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
        vector<int> dist(V, 1e9);

        dist[S] = 0;
        pq.push({0, S});

        while (!pq.empty()) {
            int d = pq.top().first;
            int node = pq.top().second;
            pq.pop();

            if (d > dist[node]) continue;

            for (auto &it : adj[node]) {
                int adjNode = it[0];
                int edgeWeight = it[1];

                if (d + edgeWeight < dist[adjNode]) {
                    dist[adjNode] = d + edgeWeight;
                    pq.push({dist[adjNode], adjNode});
                }
            }
        }
        return dist;
    }
};

```

### Java

```java
import java.util.*;

class DijkstraRelaxation {
    public int[] dijkstra(int V, ArrayList<ArrayList<ArrayList<Integer>>> adj, int S) {
        PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));
        int[] dist = new int[V];
        Arrays.fill(dist, 1_000_000_000);
        dist[S] = 0;
        pq.add(new int[]{0, S});

        while (!pq.isEmpty()) {
            int[] entry = pq.remove();
            int d = entry[0];
            int node = entry[1];
            if (d > dist[node]) continue;

            for (ArrayList<Integer> edge : adj.get(node)) {
                int adjNode = edge.get(0);
                int edgeWeight = edge.get(1);
                if (d + edgeWeight < dist[adjNode]) {
                    dist[adjNode] = d + edgeWeight;
                    pq.add(new int[]{dist[adjNode], adjNode});
                }
            }
        }
        return dist;
    }
}
```

---

# Comparing both ways on a big graph

The graph (undirected, source 0):

- `1–4` weight 8
- `2–5` weight 8
- `4–7` weight 6
- `0–3` weight 1
- `5–7` weight 1
- `3–5` weight 2
- `4–8` weight 9
- `7–8` weight 7
- `8–9` weight 8
- `1–5` weight 5
- `5–9` weight 9
- `5–8` weight 3
- `3–6` weight 8
- `2–3` weight 1
- `5–6` weight 6
- `0–1` weight 8
- `6–9` weight 3

### Big graph, SIMPLE way (vis[] + push every unvisited neighbour)

![2a simple](svgs/2a_simple.svg)

### Big graph, RELAXATION way (push only if dist improves)

![2b relax](svgs/2b_relax.svg)

### Same graph, two ways: the numbers

![2c compare](svgs/2c_compare.svg)

### The two ways side by side

![2d table](svgs/2d_table.svg)

---

# Why `if (d > dist[node]) continue;` (lazy deletion)

### The stale entry: why  if (d > dist[node]) continue

![3a stale](svgs/3a_stale.svg)

A C++ / Java priority queue has no decrease-key. When a cheaper route is found, a new entry is pushed and the old one stays as a **stale** entry. The check throws it away when it is popped. It is for speed, not correctness: without it, the node is processed again with a worse distance and its neighbours are re-checked for nothing.

# Why negative weights break Dijkstra

![3b negative](svgs/3b_negative.svg)

# Time and Space Complexity

![3t tc](svgs/3t_tc.svg)

---

# Q2. Get shortest path from 1 to n, given an edge list

Uses the relaxation way plus a `par[]` array to rebuild the path.

```java
class Solution {
  record Pair(int v, int wt) {}

  public List<Integer> shortestPath(int n, int m, int[][] edges) {
    List<List<Pair>> graph = new ArrayList<>(n + 1);
    for (int i = 0; i <= n; i++) {
      graph.add(new ArrayList<>());
    }
    for (int[] edge : edges) {
      int u = edge[0];
      int v = edge[1];
      int wt = edge[2];
      graph.get(u).add(new Pair(v, wt));
      graph.get(v).add(new Pair(u, wt));
    }

    PriorityQueue<Pair> pq = new PriorityQueue<>((a, b) -> Integer.compare(a.wt(), b.wt()));
    boolean[] vis = new boolean[n + 1];
    int[] par = new int[n + 1];
    for (int i = 1; i <= n; i++) par[i] = i;
    int[] dist = new int[n + 1];
    Arrays.fill(dist, Integer.MAX_VALUE);
    pq.add(new Pair(1, 0));

    while (!pq.isEmpty()) {
      Pair p = pq.poll();
      int v = p.v();
      if (vis[v] == true) continue;
      vis[v] = true;
      int wt = p.wt();
      for (Pair nbr : graph.get(v)) {
        if (!vis[nbr.v()] && wt + nbr.wt() < dist[nbr.v()]) {
          par[nbr.v()] = v;
          dist[nbr.v()] = wt + nbr.wt();
          pq.offer(new Pair(nbr.v(), wt + nbr.wt()));
        }
      }
    }
    if (par[n] == n) return new ArrayList<>(Arrays.asList(-1));
    List<Integer> path = new ArrayList<>();
    int node = n;
    while (par[node] != node) {
      path.add(node);
      node = par[node];
    }
    path.add(1);
    Collections.reverse(path);
    path.add(0, dist[n]);
    return path;
  }
}

```
