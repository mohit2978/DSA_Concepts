# Q1. Sum of Distances in Tree (LeetCode 834) [Hard]

Link--> https://leetcode.com/problems/sum-of-distances-in-tree/

## Question

There is an undirected connected tree with `n` nodes labeled from `0` to `n - 1`, and `n - 1` edges. `edges[i] = [a, b]` means there is an edge between `a` and `b`.

Return an array `answer` of length `n`, where `answer[i]` is the **sum of the distances** between node `i` and **all other nodes**.

```text
Input:  n = 6, edges = [[0,1],[0,2],[2,3],[2,4],[2,5]]     Output: [8,12,6,10,10,10]
Input:  n = 1, edges = []                                  Output: [0]
Input:  n = 2, edges = [[1,0]]                             Output: [1,1]
```

**Constraints**

- `1 <= n <= 3 * 10^4`
- `edges.length == n - 1`
- `0 <= a, b < n` and `a != b`
- The input is a valid tree.

> It is called a tree, but it is given like a **graph**: no root is given, and a node can have any number of neighbours.

## Explanation

![What is asked](svgs/01a_what_is_asked.svg)

## Approach 1: BFS from every node (brute force)

```java
class Solution {
    public int[] sumOfDistancesInTree(int n, int[][] edges) {
        List<Integer>[] graph = new ArrayList[n];
        for (int i = 0; i < n; i++) graph[i] = new ArrayList<>();
        for (int[] e : edges) {
            graph[e[0]].add(e[1]);
            graph[e[1]].add(e[0]);
        }

        int[] ans = new int[n];
        for (int s = 0; s < n; s++) {
            int[] dist = new int[n];
            Arrays.fill(dist, -1);
            Queue<Integer> q = new ArrayDeque<>();
            q.add(s);
            dist[s] = 0;
            while (!q.isEmpty()) {
                int u = q.remove();
                ans[s] += dist[u];
                for (int v : graph[u]) {
                    if (dist[v] == -1) {
                        dist[v] = dist[u] + 1;
                        q.add(v);
                    }
                }
            }
        }
        return ans;
    }
}
```

```cpp
class Solution {
public:
    vector<int> sumOfDistancesInTree(int n, vector<vector<int>>& edges) {
        vector<vector<int>> graph(n);
        for (auto& e : edges) {
            graph[e[0]].push_back(e[1]);
            graph[e[1]].push_back(e[0]);
        }

        vector<int> ans(n, 0);
        for (int s = 0; s < n; s++) {
            vector<int> dist(n, -1);
            queue<int> q;
            q.push(s);
            dist[s] = 0;
            while (!q.empty()) {
                int u = q.front(); q.pop();
                ans[s] += dist[u];
                for (int v : graph[u]) {
                    if (dist[v] == -1) {
                        dist[v] = dist[u] + 1;
                        q.push(v);
                    }
                }
            }
        }
        return ans;
    }
};
```

### Dry Run

![Brute force](svgs/01b_brute_force.svg)

**Time: `O(n^2)`. Space: `O(n)`.** For `n = 3 * 10^4` this is about `10^9` steps: too slow.

## Approach 2: Two DFS (optimal)

Keep two arrays. Take `0` as the root.

- `nodes[u]` = number of nodes in the subtree of `u` (including `u`)
- `edges[u]` = sum of distances from `u`

### Step 1: postorder, why `edges[u] += edges[nbr] + nodes[nbr]`?

![Why edges plus nodes](svgs/01c_why_edges_plus_nodes.svg)

### Only postorder is not enough

This code gives the correct answer only for node `0`:

```java
class Solution {
    private void postOrder(HashSet<Integer>[] graph, int[] nodes, int[] edges, int u, int par) {
        for (int nbr : graph[u]) {
            if (nbr != par) {
                postOrder(graph, nodes, edges, nbr, u);
                nodes[u] += nodes[nbr];
                edges[u] += edges[nbr] + nodes[nbr];
            }
        }
        nodes[u]++;
    }
    public int[] sumOfDistancesInTree(int n, int[][] gedges) {
        HashSet<Integer>[] graph = new HashSet[n];
        for (int i = 0; i < n; i++) {
            graph[i] = new HashSet<>();
        }
        for (int[] edge : gedges) {
            int u = edge[0];
            int v = edge[1];
            graph[u].add(v);
            graph[v].add(u);
        }
        int[] nodes = new int[n];
        int[] edges = new int[n];

        postOrder(graph, nodes, edges, 0, -1);
        return edges;
    }
}
```

![Only postorder is wrong](svgs/01d_only_postorder_is_wrong.svg)

### Step 2: from parent to child

```text
edges[child] = (edges[par] - nodes[child]) + (n - nodes[child])
```

![Reroot formula](svgs/01e_reroot_formula.svg)

### Why preorder in the second DFS?

![Why preorder](svgs/01f_why_preorder.svg)

## Code

**Java**

```java
class Solution {
    private void postOrder(HashSet<Integer>[] graph, int[] nodes, int[] edges, int u, int par) {
        for (int nbr : graph[u]) {
            if (nbr != par) {
                postOrder(graph, nodes, edges, nbr, u);
                nodes[u] += nodes[nbr];
                edges[u] += edges[nbr] + nodes[nbr];
            }
        }
        nodes[u]++;
    }
    private void preOrder(HashSet<Integer>[] graph, int[] nodes, int[] edges, int u, int par) {
        for (int nbr : graph[u]) {
            if (nbr != par) {
                edges[nbr] = (edges[u] - nodes[nbr]) + (edges.length - nodes[nbr]);
                preOrder(graph, nodes, edges, nbr, u);
            }
        }
    }
    public int[] sumOfDistancesInTree(int n, int[][] gedges) {
        HashSet<Integer>[] graph = new HashSet[n];
        for (int i = 0; i < n; i++) {
            graph[i] = new HashSet<>();
        }
        for (int[] edge : gedges) {
            int u = edge[0];
            int v = edge[1];
            graph[u].add(v);
            graph[v].add(u);
        }
        int[] nodes = new int[n];
        int[] edges = new int[n];

        postOrder(graph, nodes, edges, 0, -1);
        preOrder(graph, nodes, edges, 0, -1);
        return edges;
    }
}
```

**C++**

```cpp
class Solution {
    void postOrder(vector<vector<int>>& graph, vector<int>& nodes, vector<int>& edges, int u, int par) {
        for (int nbr : graph[u]) {
            if (nbr != par) {
                postOrder(graph, nodes, edges, nbr, u);
                nodes[u] += nodes[nbr];
                edges[u] += edges[nbr] + nodes[nbr];
            }
        }
        nodes[u]++;
    }

    void preOrder(vector<vector<int>>& graph, vector<int>& nodes, vector<int>& edges, int u, int par) {
        for (int nbr : graph[u]) {
            if (nbr != par) {
                edges[nbr] = (edges[u] - nodes[nbr]) + ((int)edges.size() - nodes[nbr]);
                preOrder(graph, nodes, edges, nbr, u);
            }
        }
    }

public:
    vector<int> sumOfDistancesInTree(int n, vector<vector<int>>& gedges) {
        vector<vector<int>> graph(n);
        for (auto& edge : gedges) {
            graph[edge[0]].push_back(edge[1]);
            graph[edge[1]].push_back(edge[0]);
        }
        vector<int> nodes(n, 0), edges(n, 0);
        postOrder(graph, nodes, edges, 0, -1);
        preOrder(graph, nodes, edges, 0, -1);
        return edges;
    }
};
```

## Dry Runs

### Dry Run 1: 6 nodes (LeetCode example), answer = [8, 12, 6, 10, 10, 10]

![Dry run 1, postorder](svgs/01g_dry_run1_post.svg)

![Dry run 1, preorder](svgs/01g_dry_run1_pre.svg)

### Dry Run 2: 11 nodes, answer = [19, 24, 20, 26, 33, 33, 29, 25, 34, 34, 35]

![Dry run 2, postorder](svgs/01g_dry_run2_post.svg)

![Dry run 2, preorder](svgs/01g_dry_run2_pre.svg)

### Dry Run 3: 10 nodes, answer = [18, 22, 16, 30, 30, 24, 20, 24, 28, 28]

![Dry run 3, postorder](svgs/01g_dry_run3_post.svg)

![Dry run 3, preorder](svgs/01g_dry_run3_pre.svg)

### Dry Run 4: 12 nodes, answer = [25, 23, 29, 29, 33, 31, 39, 39, 41, 35, 45, 45]

![Dry run 4, postorder](svgs/01g_dry_run4_post.svg)

![Dry run 4, preorder](svgs/01g_dry_run4_pre.svg)

## Approach 3: The same idea without recursion

For a very deep tree, Approach 2 can give a `StackOverflowError`. This version has no recursion.

**Java**

```java
class Solution {
    public int[] sumOfDistancesInTree(int n, int[][] gedges) {
        List<Integer>[] graph = new ArrayList[n];
        for (int i = 0; i < n; i++) graph[i] = new ArrayList<>();
        for (int[] e : gedges) {
            graph[e[0]].add(e[1]);
            graph[e[1]].add(e[0]);
        }

        int[] order = new int[n], par = new int[n], nodes = new int[n], edges = new int[n];
        int size = 1;          // order[0] = 0 is the root
        par[0] = -1;
        for (int i = 0; i < size; i++) {
            int u = order[i];
            for (int v : graph[u]) {
                if (v != par[u]) {
                    par[v] = u;
                    order[size++] = v;
                }
            }
        }

        for (int i = n - 1; i >= 0; i--) {  // children first
            int u = order[i];
            nodes[u]++;
            if (par[u] != -1) {
                nodes[par[u]] += nodes[u];
                edges[par[u]] += edges[u] + nodes[u];
            }
        }

        for (int i = 1; i < n; i++) {       // parents first
            int u = order[i];
            edges[u] = (edges[par[u]] - nodes[u]) + (n - nodes[u]);
        }
        return edges;
    }
}
```

**C++**

```cpp
class Solution {
public:
    vector<int> sumOfDistancesInTree(int n, vector<vector<int>>& gedges) {
        vector<vector<int>> graph(n);
        for (auto& e : gedges) {
            graph[e[0]].push_back(e[1]);
            graph[e[1]].push_back(e[0]);
        }

        vector<int> order(1, 0), par(n, -1), nodes(n, 0), edges(n, 0);
        for (int i = 0; i < (int)order.size(); i++) {
            int u = order[i];
            for (int v : graph[u]) {
                if (v != par[u]) {
                    par[v] = u;
                    order.push_back(v);
                }
            }
        }

        for (int i = n - 1; i >= 0; i--) {  // children first
            int u = order[i];
            nodes[u]++;
            if (par[u] != -1) {
                nodes[par[u]] += nodes[u];
                edges[par[u]] += edges[u] + nodes[u];
            }
        }

        for (int i = 1; i < n; i++) {       // parents first
            int u = order[i];
            edges[u] = (edges[par[u]] - nodes[u]) + (n - nodes[u]);
        }
        return edges;
    }
};
```

### Dry Run

![Iterative](svgs/01i_iterative.svg)

## Corner Cases and Edge Cases

**1. Only one node:** there is no other node, so the answer is `[0]`.

![n = 1](svgs/01h_edge_n1.svg)

**2. Two nodes, edge given in the opposite order:** the graph is undirected, so both directions are added.

![n = 2](svgs/01h_edge_n2.svg)

**3. Straight line:** the deepest recursion. `n` can be `3 * 10^4`, so the recursion can be `3 * 10^4` levels deep. With the default stack size, Approach 2 in Java can give a `StackOverflowError` here. Approach 3 is safe.

![Path](svgs/01h_edge_path.svg)

**4. Star, `0` is the centre**

![Star, centre](svgs/01h_edge_star_center.svg)

**5. Star, `0` is a leaf:** any node can be taken as the root.

![Star, leaf](svgs/01h_edge_star_leaf.svg)

**6. Going back to the parent:** edges are in both directions, so without `if (nbr != par)` the recursion never ends.

**7. Overflow:** the largest answer is for the end of a straight line, `n * (n - 1) / 2`, about `4.5 * 10^8`. It fits in an `int`.

## Complexity

| Approach | Time | Space |
|---|---|---|
| BFS from every node | `O(n^2)` | `O(n)` |
| Two DFS | `O(n)`, each edge is used a constant number of times | `O(n)` for the graph, both arrays and the recursion stack |
| Without recursion | `O(n)` | `O(n)` for the graph and the arrays |

> **Small note on BST:** going only left or only right in a BST takes `O(h)`, where `h` is the height. It is `O(log n)` only if the BST is **balanced**. A skewed BST takes `O(n)`.

![alt text](<009sum of distance in tree_240401_000913.jpg>) ![alt text](<009sum of distance in tree_240401_000913(1).jpg>) ![alt text](<009sum of distance in tree_240401_000913(2).jpg>) ![alt text](<009sum of distance in tree_240401_000913(3).jpg>) ![alt text](<009sum of distance in tree_240401_000913(4).jpg>) ![alt text](<009sum of distance in tree_240401_000913(5).jpg>) ![alt text](<009sum of distance in tree_240401_000913(6).jpg>) ![alt text](<009sum of distance in tree_240401_000913(7).jpg>) ![alt text](<009sum of distance in tree_240401_000913(8).jpg>) ![alt text](<009sum of distance in tree_240401_000913(9).jpg>) ![alt text](<009sum of distance in tree_240401_000913(10).jpg>) ![alt text](<009sum of distance in tree_240401_000913(11).jpg>) ![alt text](<009sum of distance in tree_240401_000913(12).jpg>)

---

# Q2. Construct a Full Binary Tree from Preorder and Postorder

## Question

A **full binary tree** is a tree in which every node has either **0 or 2** children. Construct a full binary tree from its preorder and postorder. All values are different.

```text
Input:   preorder  = [1, 2, 4, 5, 3, 6, 8, 9, 7]
         postorder = [4, 5, 2, 8, 9, 6, 7, 3, 1]

Output:          1
               /   \
              2     3
             / \   / \
            4   5 6   7
                 / \
                8   9
```

## Explanation

### Types of binary trees

![Tree types](svgs/02a_tree_types.svg)

### Why a full tree?

![Why a full tree](svgs/02b_why_full_tree.svg)

### How do we find the left and right parts?

![How to split](svgs/02c_how_to_split.svg)

| Part | Preorder range | Postorder range |
|---|---|---|
| Root | `stpre` | `edpost` |
| Left | `stpre + 1` to `stpre + element` | `stpost` to `stpost + element - 1` |
| Right | `stpre + element + 1` to `edpre` | `stpost + element` to `edpost - 1` |

## Code

**Java**

```java
class Solution {
    private TreeNode constructTree(int[] pre, int[] post, int stpre, int edpre, int stpost, int edpost, Map<Integer, Integer> map) {
        if (stpre > edpre) return null;
        if (stpre == edpre) {
            return new TreeNode(pre[stpre]);
        }
        TreeNode node = new TreeNode(pre[stpre]);
        int leftSt = pre[stpre + 1];
        int idx = map.get(leftSt);
        int element = idx - stpost + 1;
        node.left = constructTree(pre, post, stpre + 1, stpre + element, stpost, stpost + element - 1, map);
        node.right = constructTree(pre, post, stpre + element + 1, edpre, stpost + element, edpost - 1, map);
        return node;
    }
    public TreeNode constructFromPrePost(int[] preorder, int[] postorder) {
        Map<Integer, Integer> map = new HashMap<>();
        for (int i = 0; i < postorder.length; i++) {
            map.put(postorder[i], i);
        }
        return constructTree(preorder, postorder, 0, preorder.length - 1, 0, postorder.length - 1, map);
    }
}
```

**C++**

```cpp
class Solution {
    TreeNode* constructTree(vector<int>& pre, vector<int>& post, int stpre, int edpre, int stpost, int edpost, unordered_map<int, int>& map) {
        if (stpre > edpre) return nullptr;
        if (stpre == edpre) {
            return new TreeNode(pre[stpre]);
        }
        TreeNode* node = new TreeNode(pre[stpre]);
        int leftSt = pre[stpre + 1];
        int idx = map[leftSt];
        int element = idx - stpost + 1;
        node->left = constructTree(pre, post, stpre + 1, stpre + element, stpost, stpost + element - 1, map);
        node->right = constructTree(pre, post, stpre + element + 1, edpre, stpost + element, edpost - 1, map);
        return node;
    }

public:
    TreeNode* constructFromPrePost(vector<int>& preorder, vector<int>& postorder) {
        unordered_map<int, int> map;
        for (int i = 0; i < (int)postorder.size(); i++) {
            map[postorder[i]] = i;
        }
        return constructTree(preorder, postorder, 0, preorder.size() - 1, 0, postorder.size() - 1, map);
    }
};
```

## Dry Runs

### Dry Run 1: 9 nodes

![Full tree, dry run 1](svgs/02d_full_dry_run1.svg)

### Dry Run 2: 11 nodes

![Full tree, dry run 2](svgs/02d_full_dry_run2.svg)

### Dry Run 3: 13 nodes

![Full tree, dry run 3](svgs/02d_full_dry_run3.svg)

### Dry Run 4: right heavy tree

![Full tree, dry run 4](svgs/02d_full_dry_run4.svg)

## Corner Cases and Edge Cases

**1. Only one node:** `pre[stpre + 1]` must not be read, so `stpre == edpre` is checked first.

![One node](svgs/02e_full_edge_one.svg)

**2. Three nodes:** the smallest full tree with children.

![Three nodes](svgs/02e_full_edge_three.svg)

**3. Left heavy tree**

![Left heavy](svgs/02e_full_edge_left_heavy.svg)

**4. Even number of nodes:** not possible. A full tree always has an **odd** number of nodes, because children are added two at a time.

## Complexity

- **Time: `O(n)`.** The map is built once, and each node does `O(1)` work.
- **Space: `O(n)`** for the map, plus `O(h)` for the recursion stack.

![alt text](<009sum of distance in tree_240401_000913(13).jpg>) ![alt text](<009sum of distance in tree_240401_000913(14).jpg>) ![alt text](<009sum of distance in tree_240401_000913(15).jpg>)

---

# Q3. Construct Binary Tree from Preorder and Postorder Traversal (LeetCode 889) [Medium]

Link--> https://leetcode.com/problems/construct-binary-tree-from-preorder-and-postorder-traversal/

## Question

Given two integer arrays `preorder` and `postorder` of the same binary tree with **distinct** values, reconstruct and return the binary tree. If there are multiple answers, you can return **any** of them.

```text
Input:  preorder = [1,2,4,5,3,6,7], postorder = [4,5,2,6,7,3,1]     Output: [1,2,3,4,5,6,7]
Input:  preorder = [1], postorder = [1]                             Output: [1]
```

**Constraints**

- `1 <= preorder.length <= 30`, and `postorder.length == preorder.length`
- `1 <= preorder[i], postorder[i] <= preorder.length`
- All values are unique, and both arrays belong to the same binary tree.

**Difference from Q2:** here the tree may **not** be full. If a node has only one child, we cannot know whether it is left or right. Our code always makes it the **left** child.

## First attempt (wrong)

```java
class Solution {
    private TreeNode constructTree(int[] pre, int[] post, int stpre, int edpre, int stpost, int edpost, Map<Integer, Integer> map) {
        if (stpre > edpre) return null;
        if (stpre == edpre) {
            return new TreeNode(pre[stpre]);
        }
        TreeNode node = new TreeNode(pre[stpre]);
        int leftSt = pre[stpre + 1];
        int idx = map.get(leftSt);
        int leftEd = stpre + 1 + idx; // WRONG
        node.left = constructTree(pre, post, stpre + 1, leftEd, stpost, idx, map);
        node.right = constructTree(pre, post, leftEd + 1, edpre, idx + 1, edpost - 1, map);
        return node;
    }
    public TreeNode constructFromPrePost(int[] preorder, int[] postorder) {
        Map<Integer, Integer> map = new HashMap<>();
        for (int i = 0; i < postorder.length; i++) {
            map.put(postorder[i], i);
        }
        return constructTree(preorder, postorder, 0, preorder.length - 1, 0, postorder.length - 1, map);
    }
}
```

`idx` is counted from the start of the **whole** postorder, but the current range starts at `stpost`. We need the **number of nodes** on the left: `element = idx - stpost + 1`.

![Wrong left end](svgs/03a_wrong_left_end.svg)

## Correct Code

**Java**

```java
class Solution {
    private TreeNode constructTree(int[] pre, int[] post, int stpre, int edpre, int stpost, int edpost, Map<Integer, Integer> map) {
        if (stpre > edpre) return null;
        if (stpre == edpre) {
            return new TreeNode(pre[stpre]);
        }
        TreeNode node = new TreeNode(pre[stpre]);
        int leftSt = pre[stpre + 1];
        int idx = map.get(leftSt);
        int element = idx - stpost + 1;
        node.left = constructTree(pre, post, stpre + 1, stpre + element, stpost, stpost + element - 1, map);
        node.right = constructTree(pre, post, stpre + element + 1, edpre, stpost + element, edpost - 1, map);
        return node;
    }
    public TreeNode constructFromPrePost(int[] preorder, int[] postorder) {
        Map<Integer, Integer> map = new HashMap<>();
        for (int i = 0; i < postorder.length; i++) {
            map.put(postorder[i], i);
        }
        return constructTree(preorder, postorder, 0, preorder.length - 1, 0, postorder.length - 1, map);
    }
}
```

**C++**

```cpp
class Solution {
    TreeNode* constructTree(vector<int>& pre, vector<int>& post, int stpre, int edpre, int stpost, int edpost, unordered_map<int, int>& map) {
        if (stpre > edpre) return nullptr;
        if (stpre == edpre) {
            return new TreeNode(pre[stpre]);
        }
        TreeNode* node = new TreeNode(pre[stpre]);
        int leftSt = pre[stpre + 1];
        int idx = map[leftSt];
        int element = idx - stpost + 1;
        node->left = constructTree(pre, post, stpre + 1, stpre + element, stpost, stpost + element - 1, map);
        node->right = constructTree(pre, post, stpre + element + 1, edpre, stpost + element, edpost - 1, map);
        return node;
    }

public:
    TreeNode* constructFromPrePost(vector<int>& preorder, vector<int>& postorder) {
        unordered_map<int, int> map;
        for (int i = 0; i < (int)postorder.size(); i++) {
            map[postorder[i]] = i;
        }
        return constructTree(preorder, postorder, 0, preorder.size() - 1, 0, postorder.size() - 1, map);
    }
};
```

## Dry Runs

### Dry Run 1: LeetCode example

![889, dry run 1](svgs/03b_889_dry_run1.svg)

### Dry Run 2: not a full tree, 8 nodes

![889, dry run 2](svgs/03b_889_dry_run2.svg)

### Dry Run 3: not a full tree, 12 nodes

![889, dry run 3](svgs/03b_889_dry_run3.svg)

### Dry Run 4: the root has only one child

![889, dry run 4](svgs/03b_889_dry_run4.svg)

## Corner Cases and Edge Cases

**1. Only one node**

![889, one node](svgs/03c_889_edge_one.svg)

**2. Two nodes:** the right range is empty, so `stpre > edpre` returns `null`.

![889, two nodes](svgs/03c_889_edge_two.svg)

**3. Every node has one child:** a left chain is returned, even if the original was a right chain. Both have the same preorder and postorder, so it is accepted.

![889, chain](svgs/03c_889_edge_chain.svg)

## Complexity

- **Time: `O(n)`.** The map is built once, and each node does `O(1)` work. Without the map, searching in postorder makes it `O(n^2)` for a skewed tree.
- **Space: `O(n)`** for the map, plus `O(h)` for the recursion stack.

![alt text](<009sum of distance in tree_240401_000913(16).jpg>) ![alt text](<009sum of distance in tree_240401_000913(17).jpg>) ![alt text](<009sum of distance in tree_240401_000913(18).jpg>) ![alt text](<009sum of distance in tree_240401_000913(19).jpg>)
