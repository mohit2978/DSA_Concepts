# Burning Tree and its variants

| Problem | Link | What it asks |
| :--- | :--- | :--- |
| Burning Tree (GFG) | [geeksforgeeks.org/problems/burning-tree/1](https://www.geeksforgeeks.org/problems/burning-tree/1) | time to burn the whole tree from a target node |
| Amount of Time for Binary Tree to Be Infected (LeetCode 2385) | [leetcode.com/problems/amount-of-time-for-binary-tree-to-be-infected](https://leetcode.com/problems/amount-of-time-for-binary-tree-to-be-infected/) | the same question (infection instead of fire) |
| All Nodes Distance K in Binary Tree (LeetCode 863) | [leetcode.com/problems/all-nodes-distance-k-in-binary-tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/) | the nodes that catch fire exactly at second k |
| Nodes at given distance in binary tree (GFG) | [geeksforgeeks.org/problems/nodes-at-given-distance-in-binary-tree/1](https://www.geeksforgeeks.org/problems/nodes-at-given-distance-in-binary-tree/1) | the same as LeetCode 863, answer sorted |
| Burning order (which nodes burn each second) | no judge link | the list of nodes for every second |
| Burning tree with water nodes | no judge link | water nodes never burn and block the fire |
| Diameter of Binary Tree (LeetCode 543), related | [leetcode.com/problems/diameter-of-binary-tree](https://leetcode.com/problems/diameter-of-binary-tree/) | the same "longest path through a node" idea that Approach 3 uses |

## Q1. Burning Tree (GFG) / Amount of Time for Binary Tree to Be Infected (LeetCode 2385)

**Problem:** Given a binary tree and a node (`target` on GFG, value `start` on LeetCode), a fire starts at that node at second `0`. Every second, a burning node sets fire to its **left child, right child and parent**. Return the minimum time needed to burn the whole tree.

**Constraints (LeetCode 2385):**
- The number of nodes in the tree is in the range `[1, 10^5]`.
- `1 <= Node.val <= 10^5`
- Each node has a unique value.
- A node with the value `start` exists in the tree.

(GFG uses the same limits, with `int minTime(Node root, int target)` and the field `data` instead of `val`; the code below works there after renaming.)

**Example 1 (GFG):**
```
Input:          1
              /   \
             2     3
            / \     \
           4   5     6
              / \     \
             7   8     9
                        \
                        10
target = 8
Output: 7
Explanation: 8 (0s) → 5 (1s) → 2, 7 (2s) → 1, 4 (3s) → 3 (4s) → 6 (5s) → 9 (6s) → 10 (7s)
```

**Example 2 (LeetCode):**
```
Input:  root = [1,5,3,null,4,10,6,9,2], start = 3
Output: 4
```

**Example 3:**
```
Input:  root = [1], start = 1
Output: 0
```

![The question](svgs/bt_question.svg)

**Key observation:** fire moves one edge per second in every direction, so a node burns at second = its **distance** (number of edges) from the start node. The answer is the **largest distance** from the start to any node. The difficulty is that a tree node knows its children, but not its parent; the three approaches below are three ways to go "up".

### Approach 1: parent map + BFS

Turn the tree into a graph: one BFS from the root stores `child → parent` in a map. Then run a normal BFS from the start node, where the neighbours of a node are `left`, `right` and `parent`. Count the BFS levels; a `burnt` set keeps the fire from going back.

```java
class Solution {
    public int amountOfTime(TreeNode root, int start) {
        // 1. remember every node's parent, and find the start node
        Map<TreeNode, TreeNode> parent = new HashMap<>();
        TreeNode startNode = null;
        Deque<TreeNode> q = new ArrayDeque<>();
        q.add(root);
        while (!q.isEmpty()) {
            TreeNode cur = q.poll();
            if (cur.val == start) startNode = cur;
            if (cur.left != null)  { parent.put(cur.left, cur);  q.add(cur.left); }
            if (cur.right != null) { parent.put(cur.right, cur); q.add(cur.right); }
        }
        // 2. BFS from the start node, in 3 directions: left, right, parent
        Set<TreeNode> burnt = new HashSet<>();
        q.add(startNode);
        burnt.add(startNode);
        int time = -1;
        while (!q.isEmpty()) {
            int size = q.size();          // everything burning in this second
            time++;
            for (int i = 0; i < size; i++) {
                TreeNode cur = q.poll();
                for (TreeNode nb : new TreeNode[]{cur.left, cur.right, parent.get(cur)}) {
                    if (nb != null && burnt.add(nb)) q.add(nb);   // add() is false if already burnt
                }
            }
        }
        return time;
    }
}
```

![Approach 1 dry run](svgs/bt_bfs.svg)

**Time Complexity:** `O(n)`: every node is put in the map once and in the queue once. **Space Complexity:** `O(n)` for the map, the set and the queue. No recursion, so a skewed tree with `10^5` nodes is safe.

### Approach 2: path to the root + burn downward with a blocker

Find the path `start, parent, grandparent, …, root`. The `i`-th node on that path catches fire at second `i`. From there, the fire spreads **down** into the part of its subtree that is not burning yet; the child we came from (`path[i-1]`) is the **blocker**, because that subtree is already burning from below. The answer is the largest time any node gets.

```java
class Solution {
    int maxTime = 0;

    // path = start node, its parent, ..., root.  Returns true if start is in this subtree.
    boolean findPath(TreeNode node, int start, List<TreeNode> path) {
        if (node == null) return false;
        if (node.val == start) {
            path.add(node);
            return true;
        }
        if (findPath(node.left, start, path) || findPath(node.right, start, path)) {
            path.add(node);
            return true;
        }
        return false;
    }

    // fire enters node at time t and spreads DOWN, but never into blocker (already burnt)
    void burn(TreeNode node, TreeNode blocker, int t) {
        if (node == null || node == blocker) return;
        maxTime = Math.max(maxTime, t);
        burn(node.left, blocker, t + 1);
        burn(node.right, blocker, t + 1);
    }

    public int amountOfTime(TreeNode root, int start) {
        List<TreeNode> path = new ArrayList<>();
        findPath(root, start, path);
        for (int i = 0; i < path.size(); i++) {
            // the i-th ancestor catches fire at time i; skip the child we came from
            burn(path.get(i), i == 0 ? null : path.get(i - 1), i);
        }
        return maxTime;
    }
}
```

![Approach 2 dry run](svgs/bt_path.svg)

**Time Complexity:** `O(n)`: the path search is one DFS, and every node is burnt exactly once, because each subtree is skipped once it is burning. **Space Complexity:** `O(h)` for the path and the recursion.

### Approach 3: one DFS with signed return values

Each node returns one number to its parent:
- if the start is **not** in its subtree: the **height** of the subtree (counting nodes, `null = 0`), a value `>= 0`;
- if the start **is** in its subtree: `-(distance from this node to the start) - 1`, a value `< 0`.

At the start node, the fire going **down** takes `max(l, r)` seconds. At an ancestor that has the start on one side, the fire arrives after `dist` seconds and then burns the **other** subtree in `height` more seconds, so `ans = max(ans, dist + height)`. This is the same "longest path through a node" idea as the diameter of a tree.

```java
class Solution {
    int ans = 0;

    // start NOT in this subtree:  returns the height (in nodes, null = 0)       -> value >= 0
    // start IS in this subtree:   returns -(distance from node to start) - 1   -> value <  0
    int dfs(TreeNode node, int start) {
        if (node == null) return 0;
        int l = dfs(node.left, start);
        int r = dfs(node.right, start);
        if (node.val == start) {
            ans = Math.max(l, r);              // fire going down from start
            return -1;                          // distance 0
        }
        if (l >= 0 && r >= 0) return Math.max(l, r) + 1;   // start is not below this node
        if (l < 0) {                            // start is in the left subtree
            int dist = -l;                      // time when fire reaches this node
            ans = Math.max(ans, dist + r);      // then it burns down the right subtree
            return l - 1;
        } else {                                // start is in the right subtree
            int dist = -r;
            ans = Math.max(ans, dist + l);
            return r - 1;
        }
    }

    public int amountOfTime(TreeNode root, int start) {
        dfs(root, start);
        return ans;
    }
}
```

![Approach 3 dry run](svgs/bt_one.svg)

**Time Complexity:** `O(n)`: one postorder pass. **Space Complexity:** `O(h)` for the recursion: no map, no set, no path list.

*(All three approaches were tested on 1500 random trees against a brute force (BFS on the tree turned into a graph), plus the three examples: all correct. Approaches 2 and 3 are recursive: they also handled a 3000-deep chain; for very deep trees (up to `10^5` levels) Approach 1 is the safe choice.)*

## Variant 1: All Nodes Distance K in Binary Tree (LeetCode 863)

**Problem:** Given the `root` of a binary tree, a `target` node, and an integer `k`, return the values of all nodes that are at distance `k` from the target, in any order. In fire terms: the nodes that catch fire exactly at second `k`.

**Constraints:**
- The number of nodes in the tree is in the range `[1, 500]`.
- `0 <= Node.val <= 500`, all values are unique.
- `target` is a node of the tree.
- `0 <= k <= 1000`

**Example:**
```
Input:  root = [3,5,1,6,2,0,8,null,null,7,4], target = 5, k = 2
Output: [7,4,1]
```

**Idea:** Approach 2 with a fixed time: the `i`-th ancestor is `i` away, so look exactly `k - i` levels **down** from it, skipping the blocker. Stop climbing once `i > k`. (Approach 1 also works: stop the BFS after level `k`.)

```java
class Solution {
    public List<Integer> distanceK(TreeNode root, TreeNode target, int k) {
        List<TreeNode> path = new ArrayList<>();
        findPath(root, target, path);
        List<Integer> res = new ArrayList<>();
        for (int i = 0; i < path.size() && i <= k; i++) {
            // the i-th ancestor is i away: look k - i further DOWN, skipping where we came from
            kDown(path.get(i), i == 0 ? null : path.get(i - 1), k - i, res);
        }
        return res;
    }

    boolean findPath(TreeNode node, TreeNode target, List<TreeNode> path) {
        if (node == null) return false;
        if (node == target || findPath(node.left, target, path) || findPath(node.right, target, path)) {
            path.add(node);
            return true;
        }
        return false;
    }

    void kDown(TreeNode node, TreeNode blocker, int k, List<Integer> res) {
        if (node == null || node == blocker || k < 0) return;
        if (k == 0) {
            res.add(node.val);
            return;
        }
        kDown(node.left, blocker, k - 1, res);
        kDown(node.right, blocker, k - 1, res);
    }
}
```

![Distance K dry run](svgs/bt_k.svg)

*(Tested on 1500 random trees with random `k` from 0 to 6: all correct.)*

**Time Complexity:** `O(n)`. **Space Complexity:** `O(h)`.

## Variant 2: Burning order (which nodes burn in each second)

**Problem:** Instead of the time, return the nodes that catch fire in every second: `ans[t]` = the nodes that start burning at second `t`. There is no judge for this one; it is a common follow-up.

**Idea:** the same walk as Approach 2, but store each node in the list of its time. The lists are opened in order, because a node with time `t` is always reached from a node with time `t - 1`.

```java
class Solution {
    // ans.get(t) = the nodes that catch fire at second t
    public List<List<Integer>> burningOrder(TreeNode root, int start) {
        List<TreeNode> path = new ArrayList<>();
        findPath(root, start, path);
        List<List<Integer>> ans = new ArrayList<>();
        for (int i = 0; i < path.size(); i++) {
            burn(path.get(i), i == 0 ? null : path.get(i - 1), i, ans);
        }
        return ans;
    }

    boolean findPath(TreeNode node, int start, List<TreeNode> path) {
        if (node == null) return false;
        if (node.val == start || findPath(node.left, start, path) || findPath(node.right, start, path)) {
            path.add(node);
            return true;
        }
        return false;
    }

    void burn(TreeNode node, TreeNode blocker, int t, List<List<Integer>> ans) {
        if (node == null || node == blocker) return;
        if (t == ans.size()) ans.add(new ArrayList<>());   // first node of second t
        ans.get(t).add(node.val);
        burn(node.left, blocker, t + 1, ans);
        burn(node.right, blocker, t + 1, ans);
    }
}
```

![Burning order dry run](svgs/bt_order.svg)

*(Tested on 1500 random trees, comparing each second's set of nodes: all correct. `ans.size() - 1` is the burning time.)*

**Time Complexity:** `O(n)`. **Space Complexity:** `O(n)` for the answer, `O(h)` extra.

## Variant 3: Burning tree with water nodes

**Problem:** Some nodes hold **water**: they never catch fire, and the fire cannot pass through them. Return the time needed to burn every node the fire **can** reach. There is no judge for this one either.

**Idea:** Approach 1, but a neighbour that is water is never added to the queue. (With Approach 2, `burn` would simply return at a water node, and the climb would stop at the first water ancestor.)

```java
class Solution {
    // water nodes never catch fire, and fire cannot pass through them
    public int burnWithWater(TreeNode root, int start, Set<Integer> water) {
        Map<TreeNode, TreeNode> parent = new HashMap<>();
        TreeNode startNode = null;
        Deque<TreeNode> q = new ArrayDeque<>();
        q.add(root);
        while (!q.isEmpty()) {
            TreeNode cur = q.poll();
            if (cur.val == start) startNode = cur;
            if (cur.left != null)  { parent.put(cur.left, cur);  q.add(cur.left); }
            if (cur.right != null) { parent.put(cur.right, cur); q.add(cur.right); }
        }
        if (water.contains(start)) return 0;          // nothing can burn
        Set<TreeNode> burnt = new HashSet<>();
        q.add(startNode);
        burnt.add(startNode);
        int time = -1;
        while (!q.isEmpty()) {
            int size = q.size();
            time++;
            for (int i = 0; i < size; i++) {
                TreeNode cur = q.poll();
                for (TreeNode nb : new TreeNode[]{cur.left, cur.right, parent.get(cur)}) {
                    if (nb != null && !water.contains(nb.val) && burnt.add(nb)) q.add(nb);
                }
            }
        }
        return time;                                   // time to burn everything the fire can reach
    }
}
```

![Water dry run](svgs/bt_water.svg)

*(Tested on 1500 random trees with about 20% water nodes: all correct.)*

**Time Complexity:** `O(n)`. **Space Complexity:** `O(n)`.

![Edge cases](svgs/btedge_cases.svg)

## Which approach to use

| | Approach 1: parent map + BFS | Approach 2: path + blocker | Approach 3: one DFS |
| :--- | :--- | :--- | :--- |
| Extra space | `O(n)` | `O(h)` | `O(h)` |
| Deep trees (`10^5` levels) | safe (no recursion) | recursion can overflow | recursion can overflow |
| Easy to adapt to variants | yes: distance K, order, water | yes: distance K, order | only the total time |
| Idea | treat the tree as a graph | ancestors burn at time `i` | diameter-style return values |
