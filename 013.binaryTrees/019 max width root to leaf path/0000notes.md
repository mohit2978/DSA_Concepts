# Q1 LC129. Sum Root to Leaf Numbers

### **Problem Link**
[Sum Root to Leaf Numbers - LeetCode](https://leetcode.com/problems/sum-root-to-leaf-numbers/description/)

---

### **Problem Statement**
You are given the `root` of a binary tree containing digits from `0` to `9` only.

Each root-to-leaf path in the tree represents a number.
- For example, the root-to-leaf path `1 -> 2 -> 3` represents the number `123`.

Return the **total sum of all root-to-leaf numbers**. Test cases are generated so that the answer will fit in a **32-bit** integer.

A **leaf** node is a node with no children.

---

### **Example 1**
**Input:** `root = [1, 2, 3]`  
**Output:** `25`  
**Explanation:** The root-to-leaf path `1->2` represents the number `12`.  
The root-to-leaf path `1->3` represents the number `13`.  
Therefore, sum = `12 + 13 = 25`.

### **Example 2**
**Input:** `root = [4, 9, 0, 5, 1]`  
**Output:** `1026`  
**Explanation:** The root-to-leaf path `4->9->5` represents the number `495`.  
The root-to-leaf path `4->9->1` represents the number `491`.  
The root-to-leaf path `4->0` represents the number `40`.  
Therefore, sum = `495 + 491 + 40 = 1026`.

---

### **Constraints**
- The number of nodes in the tree is in the range `[1, 1000]`.
- `0 <= Node.val <= 9`
- The depth of the tree will not exceed `10`.

---

**Idea:** carry the number formed so far down the tree: at every node, `num = num * 10 + node.val`. At a leaf, the number is complete: add it to the sum.

```java
class Solution {
    int sum=0;
    private void helper(TreeNode node,int num,TreeNode par,TreeNode root){

        if(node.left==null && node.right==null){
            num=num*10+node.val;
            sum+=num;
            return;
        }
        
       
        num=num*10+node.val;
        if(node.left!=null )helper(node.left,num,node,root);
        if(node.right!=null )helper(node.right,num,node,root);
    }
    public int sumNumbers(TreeNode root) {
        helper(root,0,null,root);
        return sum;
    }
}
```

![Dry run](svgs/sn_dry.svg)

*(Tested on 1456 random trees with digit values whose answer fits in 32 bits: all correct.)*

**Time Complexity:** `O(n)`: each node once. **Space Complexity:** `O(h)` for the recursion (`h <= 10` here).

![Edge cases](svgs/snedge_cases.svg)

# Q2 662. Maximum Width of Binary Tree

### **Problem Link**
[Maximum Width of Binary Tree - LeetCode](https://leetcode.com/problems/maximum-width-of-binary-tree/description/)

---

### **Problem Statement**
Given the `root` of a binary tree, return the **maximum width** of the given tree.

The **maximum width** of a tree is the maximum **width** among all levels.

The **width** of one level is defined as the length between the end-nodes (the leftmost and rightmost non-null nodes), where the null nodes between the end-nodes that would be present in a complete binary tree extending down to that level are also counted into the length calculation.

It is guaranteed that the answer will in the range of a **32-bit** signed integer.

---

### **Example 1**
**Input:** `root = [1, 3, 2, 5, 3, null, 9]`  
**Output:** `4`  
**Explanation:** The maximum width exists in the third level with length 4 (`5, 3, null, 9`).

### **Example 2**
**Input:** `root = [1, 3, 2, 5, null, null, 9, 6, null, 7]`  
**Output:** `7`  
**Explanation:** The maximum width exists in the fourth level with length 7 (`6, null, null, null, null, null, 7`).

### **Example 3**
**Input:** `root = [1, 3, 2, 5]`  
**Output:** `2`  
**Explanation:** The maximum width exists in the second level with length 2 (`3, 2`).

---

### **Constraints**
- The number of nodes in the tree is in the range `[1, 3000]`.
- `-100 <= Node.val <= 100`

![The question](svgs/mw_question.svg)

### Approach 1: DFS with heap indices

Number the nodes as if the tree were a perfect binary tree stored in an array (like a heap or a segment tree): if a node has index `i`, its children have `2i` and `2i + 1`. Missing nodes still "use up" their indices, so for each depth the width is `maxIndex - minIndex + 1`. A map stores the min and max index of every depth.

```java
class Solution {
    class Pair{
        long min;
        long max;
        Pair(long min,long max){
            this.min=min;
            this.max=max;
        }
    }
    private void helper(TreeNode node ,int dep,long idx,Map<Integer,Pair>mp){
        if(node==null) return;
        helper(node.left,dep+1,2*idx,mp);
        helper(node.right,dep+1,2*idx+1,mp);
        if(mp.containsKey(dep)){
            Pair p=mp.get(dep);
            p.max=Math.max(idx,p.max);
        }else{
            mp.put(dep,new Pair(idx,idx));
        }
        Pair p=mp.get(dep);
        maxWidth=Math.max(maxWidth,p.max-p.min+1);
    }
    long maxWidth;
    public int widthOfBinaryTree(TreeNode root) {
        maxWidth=0;
        Map<Integer,Pair>mp=new HashMap<>();
        helper(root,1,1,mp);
        return (int)maxWidth;
    }
}
```

The same with 0-based heap indices (`2i + 1`, `2i + 2`):

```java
class Solution {
    class Pair{
        long min;
        long max;
        Pair(long min,long max){
            this.min=min;
            this.max=max;
        }
    }
    private void helper(TreeNode node ,int dep,long idx,Map<Integer,Pair>mp){
        if(node==null) return;
        helper(node.left,dep+1,2*idx+1,mp);
        helper(node.right,dep+1,2*idx+2,mp);
        if(mp.containsKey(dep)){
            Pair p=mp.get(dep);
            p.max=Math.max(idx,p.max);
        }else{
            mp.put(dep,new Pair(idx,idx));
        }
        Pair p=mp.get(dep);
        maxWidth=Math.max(maxWidth,p.max-p.min+1);
    }
    long maxWidth;
    public int widthOfBinaryTree(TreeNode root) {
        maxWidth=0;
        Map<Integer,Pair>mp=new HashMap<>();
        helper(root,1,1,mp);
        return (int)maxWidth;
    }
}
```

![DFS dry run](svgs/mw_dfs.svg)

**Question: is this DP on trees?**

### No. This is **NOT** Dynamic Programming on Trees.

While it uses recursion, this solution is classified as **DFS with Indexing (or Numbering)**.

Here is the distinct difference:

---

### 1. Direction of Information Flow
* **DP on Trees (Bottom-Up):**
    The parent asks the children: *"Hey, what is your height/max path?"* The children compute their answer and return it **UP** to the parent. The parent cannot solve its problem without the children's answers.
    * *Example:* Diameter, Max Path Sum.

* **This code (Top-Down):**
    The parent tells the children: *"Here is your index (`2*idx`). Go calculate your position."* The information flows **DOWN**.
    The "Width" isn't calculated by combining child results; it's calculated by aggregating the indices (min and max) at each specific depth level globally using a Map.

---

### 2. Dependency
* **DP:** The solution for Node `X` depends on the solution for `X->left` and `X->right`.
* **This code:** The width of "Level 3" does not depend on the width of "Level 4". The levels are independent. You are simply traversing the tree and tagging every node with a coordinate ID.

---

### Critical Interview Note: The "Overflow" Bug
The logic is correct for "Width", but this DFS implementation has a major flaw that interviewers will point out: **Integer Overflow**.

In a skewed tree (like a linked list going right), the index grows exponentially: $1, 3, 7, 15, 31 \dots 2^{depth}$.

* If the tree depth reaches 64, $2^{64}$ will overflow even a `long`.
* **DFS goes deep.** If the tree is depth 1000, the `idx` calculation will break completely.

---

### The "Interview Standard" Solution:
Use **BFS (Level Order Traversal)**.

* **Why?** In BFS, you process one level at a time.
* **The Trick:** At every level, you can "normalize" the indices. You can subtract the index of the first node from all other nodes in that level to keep the numbers small, preventing overflow.

```text
helper(node.right, dep + 1, 2 * idx + 1, mp); 
//                          ^^^^^^^^^^^
//                          RIGHT HERE
```
### The Math of the Explosion

In a binary tree indexing scheme:
* **Level 0:** Index 1
* **Level 1:** Index 3 (Right child)
* **Level 2:** Index 7
* **Level 10:** Index $\approx 1,024$ ($2^{10}$)
* **Level 64:** Index $\approx 1.8 \times 10^{19}$ ($2^{64}$)

---

### The "Skewed Tree" Test Case

Imagine a tree that is just a straight line of nodes always going Right. This is a valid binary tree.
In LeetCode problems, tree height can often go up to **1,000 to 3,000**.

If you go down just **65 levels** to the right:
* The formula tries to calculate $2^{65}$.
* The maximum value a 64-bit integer can hold is about $2^{64}$ (a Java `long`: $2^{63} - 1$).
* **Result:** The number wraps around to 0 (or becomes garbage/negative if signed).

---

### Why BFS fixes this but DFS cannot

* **In BFS:** We process the whole level at once. We can see the first node has index 2,000,000 and the last has 2,000,005. We can mathematically subtract 2,000,000 from both to reset them to 0 and 5 before moving to the next level. This keeps numbers small.
* **In DFS:** We dive straight to the bottom. We hit depth 1000 before we ever visit the other side of the tree. We are carrying this massive index $2^{1000}$ down with us, and we can't "reset" it because we don't know what the other nodes at that level look like yet.

---

### Summary
The overflow happens at `2 * idx` when depth > 64. Since `long` is fixed size (64-bit), they cannot physically store the index needed for a tree deeper than 64 levels.

*(Tested on 1750 trees, including 250 chains up to 300 levels deep: both DFS versions gave the right answer. Java's `long` wraps around instead of crashing, and only the difference inside one level is used, so these cases still came out right; but once the indices wrap, `Math.max` comparisons are no longer reliable. The BFS version below avoids the problem completely.)*

### Approach 2: BFS with normalized indices

*(Java version of a solution that existed only in C++.)*

```java
class Solution {
    public int widthOfBinaryTree(TreeNode root) {
        if (root == null) return 0;

        int ans = 0;
        Queue<Object[]> q = new LinkedList<>();          // {node, index}
        q.add(new Object[]{root, 0L});

        while (!q.isEmpty()) {
            int size = q.size();
            long mmin = (long) q.peek()[1];                // index of the first node of this level
            long first = 0, last = 0;

            for (int i = 0; i < size; i++) {
                Object[] cur = q.remove();
                // normalization: subtract mmin to keep the indices small
                long curId = (long) cur[1] - mmin;
                TreeNode node = (TreeNode) cur[0];

                if (i == 0) first = curId;
                if (i == size - 1) last = curId;

                if (node.left != null)
                    q.add(new Object[]{node.left, curId * 2 + 1});

                if (node.right != null)
                    q.add(new Object[]{node.right, curId * 2 + 2});
            }

            ans = Math.max(ans, (int) (last - first + 1));
        }
        return ans;
    }
}
```

### Explanation of the Logic

This solution uses **BFS (Breadth-First Search)** with a clever indexing strategy to calculate the width.

---

### 1. The Indexing Strategy
We imagine the binary tree is mapped into an array (like a Binary Heap). If a parent node has index `i`:
* **Left Child Index:** `2 * i + 1`
* **Right Child Index:** `2 * i + 2`

By assigning these indices, we preserve the relative position of nodes even if there are `null` gaps between them.

---

### 2. Level Order Traversal (BFS)
We process the tree level by level. At any specific level, the "Width" is simply the distance between the index of the last node and the index of the first node.

$$Width = Index_{last} - Index_{first} + 1$$

---

### 3. The "Normalization" Trick (Crucial)
In a very deep tree (e.g., a tree that goes only right for 1000 levels), the index `i` would become massive ($2^{1000}$), causing an **Integer Overflow**.

To fix this, at the start of every level, we **normalize** the indices.
1.  We take the index of the very first node in the current level (`mmin`).
2.  We **subtract `mmin`** from every node in that level.

This resets the indexing to start from `0` at every level, keeping numbers small while preserving the relative distance (width) between nodes.

---

### 4. Execution Flow
* **Queue:** Stores `{Node, Index}`.
* **Loop:** For each level, record `first` (index of first node) and `last` (index of last node).
* **Update Max:** `ans = max(ans, last - first + 1)`.
* **Push Children:** Calculate their new indices based on the normalized parent index.

![BFS dry run](svgs/mw_bfs.svg)

![Why raw indices overflow](svgs/mw_overflow.svg)

**Time Complexity:** `O(n)` for all three versions. **Space Complexity:** DFS `O(h)` stack plus the map (one entry per depth); BFS `O(w)` for the queue (`w` = max width).

![Edge cases](svgs/mwedge_cases.svg)

# Q Longest even sum path 

We need to tell the longest path from any node to any node such that the path weight should be even!!

### Longest Path with Even Sum (Tree DP)

This is a classic **Tree Dynamic Programming (DP)** problem. The goal is to find the longest path (number of nodes) such that the sum of all node values in that path is even.

---

### The Logic
Since a path in a tree can "curve" through a node (going from the left child, up to the node, and down to the right child), we need to check every node to see if it can serve as the **"highest point" (anchor)** of the longest path.

For every node, we need to know two specific values from its children to make a decision:
1.  **`max_even_len`**: The longest path extending down into the subtree that has an **EVEN** sum.
2.  **`max_odd_len`**: The longest path extending down into the subtree that has an **ODD** sum.

We denote the return state of our recursive DFS call as a pair: `{max_even_len, max_odd_len}`.

---

### Transition Rules (Based on `node.val`)

How the current node affects the paths coming up from its children:

* **If `node.val` is EVEN:**
    * `Even + Even = Even`: Adding this node to an existing **Even** path keeps it **Even**.
    * `Even + Odd = Odd`: Adding this node to an existing **Odd** path keeps it **Odd**.
* **If `node.val` is ODD:**
    * `Odd + Even = Odd`: Adding this node to an existing **Even** path makes it **Odd**.
    * `Odd + Odd = Even`: Adding this node to an existing **Odd** path makes it **Even**.

---

### Combining Paths (The "Anchor" Step)
At each node, we try to connect a path coming from the left child and a path coming from the right child to form a larger path passing through the current node. We only update the global maximum if the total sum of the combined path is **Even**.

**Possible "Even" combinations at the anchor node:**
1.  `Left_Even + Right_Even + Current_Node` (if `node.val` is even)
2.  `Left_Odd + Right_Odd + Current_Node` (if `node.val` is even)
3.  `Left_Even + Right_Odd + Current_Node` (if `node.val` is odd)
4.  ...and so on for all permutations that result in an even total.

---

*(Java version of a solution that existed only in C++.)*

```java
class Solution {
    int ans;

    // returns {longest EVEN-sum path going down from root, longest ODD-sum path}, in nodes
    int[] dfs(TreeNode root) {
        if (root == null) return new int[]{0, (int) -1e9};

        int[] left = dfs(root.left);
        int[] right = dfs(root.right);

        int le = left[0];
        int lo = left[1];
        int re = right[0];
        int ro = right[1];

        int me = (int) -1e9, mo = (int) -1e9;

        if (root.val % 2 == 0) {
            me = Math.max(le, re) + 1;
            mo = Math.max(lo, ro) + 1;

            if (le >= 0 && re >= 0) ans = Math.max(ans, le + re + 1);
            if (lo >= 0 && ro >= 0) ans = Math.max(ans, lo + ro + 1);
        } else {
            me = Math.max(lo, ro) + 1;
            mo = Math.max(le, re) + 1;

            if (le >= 0 && ro >= 0) ans = Math.max(ans, le + ro + 1);
            if (lo >= 0 && re >= 0) ans = Math.max(ans, lo + re + 1);
        }

        return new int[]{me, mo};
    }

    public int solve(TreeNode root) {
        ans = 0;
        dfs(root);
        return ans;
    }
}
```

> **Bug (code unchanged):** when a child exists but has no even path going down (for example an even node `2` whose only child is `9`), `le` is `-INF`, so the path made of the node alone is never counted. The single node `2` has an even sum, so the answer is `1`, but the code returns `0`. Tested against a brute force (every path between two nodes): **wrong on 57 of 1500** random trees. **Fix:** "stop at this node" is always an even path of length `0`, so clamp both sides before using them: `le = Math.max(le, 0); re = Math.max(re, 0);`. With that, 1500 of 1500 are correct.

![The bug](svgs/ev_bug.svg)

**Fixed version (added):**

```java
class Solution {
    int ans;

    // returns {longest EVEN-sum path going down from root, longest ODD-sum path}, in nodes
    int[] dfs(TreeNode root) {
        if (root == null) return new int[]{0, (int) -1e9};

        int[] left = dfs(root.left);
        int[] right = dfs(root.right);

        int le = left[0];
        int lo = left[1];
        int re = right[0];
        int ro = right[1];
        le = Math.max(le, 0);   // FIX: "stop here" is always an even (empty) path of length 0
        re = Math.max(re, 0);

        int me = (int) -1e9, mo = (int) -1e9;

        if (root.val % 2 == 0) {
            me = Math.max(le, re) + 1;
            mo = Math.max(lo, ro) + 1;

            if (le >= 0 && re >= 0) ans = Math.max(ans, le + re + 1);
            if (lo >= 0 && ro >= 0) ans = Math.max(ans, lo + ro + 1);
        } else {
            me = Math.max(lo, ro) + 1;
            mo = Math.max(le, re) + 1;

            if (le >= 0 && ro >= 0) ans = Math.max(ans, le + ro + 1);
            if (lo >= 0 && re >= 0) ans = Math.max(ans, lo + re + 1);
        }

        return new int[]{me, mo};
    }

    public int solve(TreeNode root) {
        ans = 0;
        dfs(root);
        return ans;
    }
}
```

**The same logic with comments** (the same bug, the same fix applies). *(Java version of a solution that existed only in C++.)*

```java
class Solution {
    int maxPath = 0;
    final int INF = (int) 1e9;

    // Returns {length of longest EVEN sum path, length of longest ODD sum path}.
    // These paths must start at the current node and go downwards.
    int[] dfs(TreeNode root) {
        if (root == null) {
            // Base case: null node.
            // Even sum path length is 0 (sum 0 is even).
            // Odd sum path is impossible (-INF).
            return new int[]{0, -INF};
        }

        int[] left = dfs(root.left);
        int[] right = dfs(root.right);

        int le = left[0];   // Left Even
        int lo = left[1];   // Left Odd
        int re = right[0];  // Right Even
        int ro = right[1];  // Right Odd

        int myEven = -INF, myOdd = -INF;

        // --- Logic if Current Node is Even ---
        if (root.val % 2 == 0) {
            // Extend downward paths: Even+Even=Even, Odd+Even=Odd
            myEven = Math.max(le, re) + 1;
            myOdd = Math.max(lo, ro) + 1;

            // Anchor logic: Form a path L -> Node -> R
            // We need Total Sum to be Even.
            // Options: Even + Even + Even OR Odd + Even + Odd
            maxPath = Math.max(maxPath, le + 1 + re);
            maxPath = Math.max(maxPath, lo + 1 + ro);
        }
        // --- Logic if Current Node is Odd ---
        else {
            // Extend downward paths: Odd+Odd=Even, Even+Odd=Odd
            // Note: Adding odd node flips the parity of the child's path
            myEven = Math.max(lo, ro) + 1;
            myOdd = Math.max(le, re) + 1;

            // Anchor logic: Form a path L -> Node -> R
            // We need Total Sum to be Even.
            // Options: Even + Odd + Odd OR Odd + Odd + Even
            maxPath = Math.max(maxPath, le + 1 + ro);
            maxPath = Math.max(maxPath, lo + 1 + re);
        }

        return new int[]{myEven, myOdd};
    }

    public int solve(TreeNode root) {
        maxPath = 0;
        dfs(root);
        return maxPath;
    }
}
```

![Dry run (fixed version)](svgs/ev_dry.svg)

`maximum path sum` and `maximum univalvalue path` which we have done are also dp on trees

### Complexity Analysis
* **Time Complexity:** $O(N)$, where $N$ is the number of nodes. We visit each node once and perform constant-time math at each step.
* **Space Complexity:** $O(H)$, where $H$ is the height of the tree, due to the recursion stack.

### If conditions

### Parity Logic: Combining Odd Paths through an Even Node

This specific check happens when the current node's value is **EVEN**. The line `if (lo >= 0 && ro >= 0)` checks if we can form a valid path by connecting an **Odd Sum Path** from the left and an **Odd Sum Path** from the right.

---

### 1. The Math (Parity Logic)
We want the total path sum to be **Even**. Since the current node (root) is **Even**, we look at the paths coming from the subtrees:

$$\text{Total Sum} = \text{LeftSum} + \text{RootVal} + \text{RightSum}$$

If we choose **Odd** paths from both sides:
$$\text{Odd} + \text{Even} + \text{Odd} = \mathbf{Even}$$

Because $\text{Odd} + \text{Odd} = \text{Even}$, and $\text{Even} + \text{Even} = \text{Even}$, connecting two Odd paths via an Even node creates a perfectly valid **Even path**.

---

### 2. Why check `lo >= 0` and `ro >= 0`?
In implementation, we typically initialize variables like `lo` (left-odd) and `ro` (right-odd) to a very small negative number (e.g., `-1e9`) to represent an **"Impossible"** state (i.e., no such path exists).

* **The Problem:** If `lo` is negative, the left child does not have any path with an Odd sum. 
* **The Risk:** If we didn't check `lo >= 0`, we might accidentally calculate `-1e9 + -1e9 + 1`. This would result in a massive negative number, or if we mistakenly used `0` for impossible, we would be counting paths that don't actually exist.

---

### Summary
* **Context:** `root.val` is **Even**.
* **Goal:** Find a path passing *through* the root with an **Even** total sum.
* **Logic:** This line attempts to stitch together:
    > **Left Odd Path** $\longleftrightarrow$ **Even Root** $\longleftrightarrow$ **Right Odd Path**
* **Result:** The two "Odds" cancel each other out to make the total sum **Even**.

---

---
### Why this is Classed as DP on Trees

It is called **DP on Trees** because it follows the exact same mathematical structure as standard Dynamic Programming, just on a different data structure (a tree instead of an array).

Here is the breakdown of why this specific logic classifies as DP:

---

### 1. It Uses "States" ($DP[i]$)
In standard DP (like Climbing Stairs), you define a state `dp[i] = "Ways to reach step i"`. In this problem, we implicitly define a state for every node $u$:
* **`dp[u].even`**: Length of the longest path starting at $u$ and going down with an **even** sum.
* **`dp[u].odd`**: Length of the longest path starting at $u$ and going down with an **odd** sum.

This pair `{even, odd}` is the **DP State** for that node.

---

### 2. It Has a "Recurrence Relation" (Transition)
Just like $dp[i] = dp[i-1] + dp[i-2]$, the answer for the current node depends entirely on the optimal answers of its children.

**If the current node value is Even:**
* $dp[node].even = \max(dp[left].even, dp[right].even) + 1$
* $dp[node].odd = \max(dp[left].odd, dp[right].odd) + 1$

**If the current node value is Odd:**
* $dp[node].even = \max(dp[left].odd, dp[right].odd) + 1$
* $dp[node].odd = \max(dp[left].even, dp[right].even) + 1$

This formula allows us to build the solution **Bottom-Up** (from leaves to root), which is the core definition of DP.

---

### 3. Optimal Substructure
To solve the problem for the root, you don't need to know the exact details of every path in the subtrees. You only need the **summary** (the optimal lengths) from the left and right children. The optimal solution for the whole tree is built directly from the optimal solutions of its sub-parts (subtrees).

---

### Why People Get Confused
We usually associate DP with a `dp[][]` table or array. In Tree DP, the **Recursion Stack** acts as the DP table:
1.  When `dfs(left)` returns, that value is temporarily stored in memory.
2.  We use it immediately to compute the `root`'s value.
3.  Once the `root` returns, the `left` value is discarded because it has been "absorbed" into the parent's state.

Even though there is no explicit `dp[]` array, the logic is **pure Dynamic Programming**.

---

![Edge cases](svgs/evedge_cases.svg)

# Print all nodes at a distance of K in BT

### **Problem Statement**
Given the `root` of a binary tree, the value of a target node `target`, and an integer `k`.

Return an array of the values of all nodes that have a **distance `k`** from the target node.

The answer can be returned in **any order**.

---

### **Example 1**
**Input:** `root = [3, 5, 1, 6, 2, 0, 8, null, null, 7, 4], target = 5, k = 2`  
**Output:** `[7, 4, 1]`  
**Explanation:** The nodes that are a distance 2 from the target node (with value 5) have values 7, 4, and 1.

### **Example 2**
**Input:** `root = [1], target = 1, k = 3`  
**Output:** `[]`  
**Explanation:** There are no nodes at distance 3 from the target node.

---

### **Constraints**
- The number of nodes in the tree is in the range `[1, 500]`.
- `0 <= Node.val <= 500`
- All the values `Node.val` are **unique**.
- `target` is the value of one of the nodes in the tree.
- `0 <= k <= 1000`

---

### Approach 1: turn the tree into a graph, then BFS

*(Java version of a solution that existed only in C++.)*

```java
class Solution {
    HashMap<TreeNode, List<TreeNode>> mp = new HashMap<>();

    void makegraph(TreeNode node) {
        if (node == null) return;
        makegraph(node.left);
        makegraph(node.right);
        if (node.left != null) {
            mp.computeIfAbsent(node, x -> new ArrayList<>()).add(node.left);
            mp.computeIfAbsent(node.left, x -> new ArrayList<>()).add(node);
        }
        if (node.right != null) {
            mp.computeIfAbsent(node, x -> new ArrayList<>()).add(node.right);
            mp.computeIfAbsent(node.right, x -> new ArrayList<>()).add(node);
        }
    }

    void bfs(TreeNode src, int k, List<Integer> res) {
        HashSet<TreeNode> vis = new HashSet<>();
        Queue<Object[]> q = new LinkedList<>();          // {node, distance}
        q.add(new Object[]{src, 0});
        while (q.size() > 0) {
            Object[] rem = q.remove();
            TreeNode node = (TreeNode) rem[0];
            int d = (int) rem[1];
            vis.add(node);
            if (d == k) res.add(node.val);
            for (TreeNode nbr : mp.getOrDefault(node, new ArrayList<>())) {
                if (!vis.contains(nbr)) {
                    q.add(new Object[]{nbr, d + 1});
                }
            }
        }
    }

    public List<Integer> distanceK(TreeNode root, TreeNode target, int k) {
        makegraph(root);
        List<Integer> res = new ArrayList<>();
        bfs(target, k, res);
        return res;
    }
}
```

`makegraph` is recursive: on a skewed tree with `10^4` or more nodes it can overflow the stack (the constraint here is 500 nodes, so it is fine for this problem).

# When NOT to use DFS (Depth First Search) in Tree Problems

In interviews, choosing the wrong traversal is a major **"Red Flag"** because it shows you don't understand the underlying mechanics of how algorithms interact with memory and logic.

Here is the definitive guide on when **NOT** to use DFS.

---

### 1. The "Shortest Path" Rule
* **Scenario:** You need to find the shortest distance, minimum steps, or the "closest" node.
* **Problem Examples:** "Minimum Depth of Binary Tree", "Shortest Distance between Two Nodes", "Closest Leaf Node".
* **Why DFS Fails:** DFS dives to the bottom first. It might find *a* path to the target, but to ensure it is the *shortest* path, DFS must explore **all other paths** to compare them.
* **Better Alternative:** **BFS (Breadth First Search)**. BFS guarantees that the first time you touch the target, it is via the shortest path.

### 2. The "Skewed Tree" Constraint (Stack Overflow)
* **Scenario:** The constraints state $N \ge 10^4$ or $10^5$, and the tree is not guaranteed to be balanced (e.g., it could look like a Linked List).
* **Why DFS Fails:** Recursive DFS uses the system **Call Stack**.
    * Standard Stack Size: ~1MB to 8MB.
    * Each recursive call consumes memory.
    * If the tree is a straight line of 20,000 nodes, the code will crash with `StackOverflowError` (Java) or `Segmentation Fault` (C++).
* **Better Alternative:** **BFS** (uses Heap memory for the Queue, which is much larger) or **Iterative DFS** (using an explicit stack).

### 3. The "Level-Based" Logic
* **Scenario:** The problem asks you to process nodes "Level by Level" or connect nodes at the same level.
* **Problem Examples:** "Populating Next Right Pointers", "Binary Tree Level Order Traversal", "Average of Levels".
* **Why DFS Fails:** DFS moves vertically. To connect horizontal nodes (siblings/cousins), you have to pass messy `level` variables and maintain HashMaps to remember *"where was I at this level previously?"*
* **Better Alternative:** **BFS**. It naturally processes nodes row-by-row.

### 4. The "Simultaneous Spread" Problems
* **Scenario:** Something is spreading from a starting point (like fire, water, or infection) at 1 unit per second.
* **Problem Examples:** "Time to Burn Tree", "Rotting Oranges" (Graph/Grid version).
* **Why DFS Fails:** DFS simulates one single path of fire burning to the end, then backtracks and burns another path. It cannot simulate "everything burning at once."
* **Better Alternative:** **BFS**. It perfectly simulates simultaneous expansion.

---

### Summary Checklist for Interviews

| If the problem asks for... | Do NOT use DFS because... | Use This Instead |
| :--- | :--- | :--- |
| **Minimum depth/steps** | DFS is inefficient (must check all paths). | **BFS** |
| **Nearest node/target** | DFS might find a far one first. | **BFS** |
| **Level-order output** | DFS requires extra Maps/Variables. | **BFS** |
| **Max constraints ($N > 10^5$)** | Stack Overflow risk on skewed trees. | **BFS** or **Morris Traversal** |
| **K-Distance away** | Hard to go "up" and "down" simultaneously. | **BFS + Parent Map** |

---

### One Exception
If the problem asks for **Maximum depth** or **Longest path**, DFS is totally fine (and often easier to write) because you have to visit every node anyway.

**Question:** a straight line of 20,000 nodes is only about 0.2 MB of data, so why can the recursion crash?

# Why 20,000 Recursive Calls is Dangerous

That number counts **Heap Memory** (data storage), but recursion uses **Stack Memory** (execution context). These are two very different things.

Here is the technical breakdown of why 20,000 recursive calls is dangerous, even if the data seems small.

---

### 1. The Math of a "Stack Frame"
When you call `dfs(node)`, the program doesn't just store "one pointer" (8 bytes). It pushes an entire **Stack Frame** onto the call stack.

A single stack frame contains:
* **Return Address:** Where to go back to after this function finishes (8 bytes).
* **Saved Base Pointer (RBP):** To restore the previous stack frame (8 bytes).
* **Function Arguments:** `root`, `target`, `k`, `&visited`, etc. (8-32 bytes).
* **Local Variables:** Any `int`, `bool`, or iterators declared inside the function.
* **Register Spills:** Saving CPU registers that this function needs to use.
* **Alignment Padding:** The compiler aligns frames to 16-byte boundaries for performance.

**Realistic Size:**
Even a minimal DFS function usually consumes **48 to 64 bytes** per frame in a 64-bit environment.

---

### 2. The Real Calculation
Let's redo the math for a skewed tree (linked list) of depth 20,000.

$$20,000 \text{ calls} \times 64 \text{ bytes/frame} \approx 1.28 \text{ MB}$$

---

### 3. The "Default Limit" Problem
This is where the crash happens:

* **Windows Default Stack Size:** 1 MB (Visual Studio / MSVC).
    * **Result:** $1.28 \text{ MB} > 1 \text{ MB} \rightarrow$ **Stack Overflow (Crash).**
* **Linux/Mac Default:** Usually 8 MB.
    * **Result:** 20k might pass here.
* **LeetCode/Online Judges:** Usually provide ample stack (often ~8MB or unlimited within memory), but they set strict limits on Time/Memory.

---

### 4. The "Standard Constraint" ($10^5$)
Most tree problems have constraints up to $N = 10^5$.

$$100,000 \times 64 \text{ bytes} \approx 6.4 \text{ MB}$$

This is dangerously close to the 8MB limit. If the DFS function is slightly heavier (e.g., a list or a string declared inside the recursion), it goes past 8MB easily.

---

### Summary
* The **data** (the Tree Nodes themselves) only takes ~0.2 MB on the Heap.
* But the **recursion** (the path to get there) takes ~1.2 MB+ on the Stack.

Since the **Stack is tiny** (1MB on Windows) compared to the **Heap** (GBs of RAM), DFS is unsafe for $N > 10^4$ on many standard environments. This is why iterative solutions (using an explicit stack) are preferred for "production-grade" or "safe" code—they use the Heap, which has gigabytes of space.

### Approach 2: parent map + BFS (no graph)

Instead of a full graph, store only `child → parent` (one BFS from the root). Then BFS from the target, where the neighbours of a node are its left child, right child and parent. When the BFS has gone `k` levels, everything left in the queue is the answer.

*(Java version of a solution that existed only in C++.)*

```java
class Solution {
    public List<Integer> distanceK(TreeNode root, TreeNode target, int k) {
        // Step 1: map every node to its parent (BFS from the root)
        Map<TreeNode, TreeNode> parentMap = new HashMap<>();
        Queue<TreeNode> q = new LinkedList<>();
        q.add(root);
        while (!q.isEmpty()) {
            TreeNode node = q.remove();
            if (node.left != null) {
                parentMap.put(node.left, node);
                q.add(node.left);
            }
            if (node.right != null) {
                parentMap.put(node.right, node);
                q.add(node.right);
            }
        }

        // Step 2: BFS from the target in 3 directions, one level per distance
        List<Integer> result = new ArrayList<>();
        Set<TreeNode> visited = new HashSet<>();
        q.add(target);
        visited.add(target);
        int currentDistance = 0;

        while (!q.isEmpty()) {
            if (currentDistance == k) {
                // everything still in the queue is exactly k away
                while (!q.isEmpty()) result.add(q.remove().val);
                return result;
            }
            int size = q.size();
            for (int i = 0; i < size; i++) {
                TreeNode node = q.remove();
                if (node.left != null && !visited.contains(node.left)) {
                    q.add(node.left);
                    visited.add(node.left);
                }
                if (node.right != null && !visited.contains(node.right)) {
                    q.add(node.right);
                    visited.add(node.right);
                }
                TreeNode par = parentMap.get(node);
                if (par != null && !visited.contains(par)) {
                    q.add(par);
                    visited.add(par);
                }
            }
            currentDistance++;
        }
        return result;
    }
}
```

![Dry run](svgs/dk_dry.svg)

*(Both approaches tested on 1500 random trees with random `k` from 0 to 6: all correct.)*

### **Complexity Analysis**
- **Time Complexity:** $O(N)$
  - We traverse the tree once to map parents ($O(N)$).
  - We traverse the tree again (BFS) starting from the target ($O(N)$ in worst case).
- **Space Complexity:** $O(N)$
  - To store the parent pointers map ($O(N)$).
  - To store the BFS queue and visited set ($O(N)$).

![Edge cases](svgs/dkedge_cases.svg)

# Minimum time taken to burn the Binary Tree from a Node
---

### **Problem Statement**
Given a binary tree and a **target** node value. You need to find the **minimum time** required to burn the complete binary tree if the target is set on fire.

It is known that in **1 second**, all nodes connected to a given node get burned. That is, if a node is on fire, its **left child**, **right child**, and **parent** will get burned in the next second.

Return the minimum time required to burn the entire tree.

---

### **Example 1**
**Input:**
```text
      1
    /   \
   2     3
  / \     \
 4   5     6
    /     / \
   7     8   9
target = 8
```
root = [1, 2, 3, 4, 5, null, 6, null, null, 7, null, 8, 9], target = 8

**Output:** `6`

**Explanation:** node 8 is set on fire at t = 0.
- t = 1: node 6 burns.
- t = 2: nodes 3, 9 burn.
- t = 3: node 1 burns.
- t = 4: node 2 burns.
- t = 5: nodes 4, 5 burn.
- t = 6: node 7 burns.

Total time = **6** seconds. *(The example here first said 7; the last node, 7, burns at second 6. Checked by running all three solutions below.)*

#### Constraints
1 <= Number of Nodes <= $10^4$<br>
-$10^5$ <= Node.val <= $10^5$<br>
All Node.val values are unique.

### Solution 1: graph of values + BFS

*(Java version of a solution that existed only in C++.)*

```java
class Solution {
    int res = 0;
    HashMap<Integer, List<Integer>> mp = new HashMap<>();   // value -> neighbour values

    void makegraph(TreeNode node) {
        if (node == null) return;
        makegraph(node.left);
        makegraph(node.right);
        if (node.left != null) {
            mp.computeIfAbsent(node.val, x -> new ArrayList<>()).add(node.left.val);
            mp.computeIfAbsent(node.left.val, x -> new ArrayList<>()).add(node.val);
        }
        if (node.right != null) {
            mp.computeIfAbsent(node.val, x -> new ArrayList<>()).add(node.right.val);
            mp.computeIfAbsent(node.right.val, x -> new ArrayList<>()).add(node.val);
        }
    }

    void bfs(int src) {
        HashSet<Integer> vis = new HashSet<>();
        Queue<int[]> q = new LinkedList<>();               // {value, time}
        q.add(new int[]{src, 0});

        while (q.size() > 0) {
            int[] rem = q.remove();
            vis.add(rem[0]);
            res = Math.max(res, rem[1]);
            for (int nbr : mp.getOrDefault(rem[0], new ArrayList<>())) {
                if (!vis.contains(nbr)) {
                    q.add(new int[]{nbr, rem[1] + 1});
                }
            }
        }
    }

    public int timeToBurnTree(TreeNode root, int start) {
        makegraph(root);
        bfs(start);
        return res;
    }
}
```

Beware of the Recursion Depth in makegraph. If the tree is a straight line of 10,000 nodes, makegraph will crash with a Stack Overflow. You should ideally use iteration (Queue) to build the graph too.

### Solution 2: parent map + BFS (the same pattern as Distance K)

*(Java version of a solution that existed only in C++.)*

```java
class Solution {
    public int timeToBurnTree(TreeNode root, int start) {
        Map<TreeNode, TreeNode> parentMap = new HashMap<>();
        Queue<TreeNode> q = new LinkedList<>();
        q.add(root);
        TreeNode target = null;
        while (!q.isEmpty()) {
            TreeNode node = q.remove();
            if (node.val == start) target = node;
            if (node.left != null) {
                parentMap.put(node.left, node);
                q.add(node.left);
            }
            if (node.right != null) {
                parentMap.put(node.right, node);
                q.add(node.right);
            }
        }
        Set<TreeNode> visited = new HashSet<>();
        q.add(target);
        visited.add(target);
        int currentTime = -1;
        while (!q.isEmpty()) {
            int size = q.size();
            for (int i = 0; i < size; i++) {
                TreeNode node = q.remove();
                if (node.left != null && !visited.contains(node.left)) {
                    q.add(node.left);
                    visited.add(node.left);
                }
                if (node.right != null && !visited.contains(node.right)) {
                    q.add(node.right);
                    visited.add(node.right);
                }
                TreeNode par = parentMap.get(node);
                if (par != null && !visited.contains(par)) {
                    q.add(par);
                    visited.add(par);
                }
            }
            currentTime++;
        }
        return currentTime;
    }
}
```

Why ` currentTime = -1;`? as when queue takes out src npdes of fire it do not spread ,spread is done when children of source node comes out !!

### Solution 3: parent map + BFS with a flag

*(Java version of a solution that existed only in C++.)*

```java
class Solution {
    // Method to burn the tree starting from a given node
    public int timeToBurnTree(TreeNode root, int start) {
        Map<TreeNode, TreeNode> mpp = new HashMap<>();          // child -> parent
        TreeNode target = bfsToMapParents(root, mpp, start);    // the start node
        return findMaxDistance(mpp, target);
    }

    // Map the parent of every node using BFS, and find the start node
    private TreeNode bfsToMapParents(TreeNode root, Map<TreeNode, TreeNode> mpp, int start) {
        Queue<TreeNode> q = new LinkedList<>();
        q.add(root);
        TreeNode res = new TreeNode(-1);
        while (!q.isEmpty()) {
            TreeNode node = q.remove();
            if (node.val == start) res = node;
            if (node.left != null) {
                mpp.put(node.left, node);
                q.add(node.left);
            }
            if (node.right != null) {
                mpp.put(node.right, node);
                q.add(node.right);
            }
        }
        return res;
    }

    // BFS from the target; count a second only if the fire reached a NEW node
    private int findMaxDistance(Map<TreeNode, TreeNode> mpp, TreeNode target) {
        Queue<TreeNode> q = new LinkedList<>();
        q.add(target);
        Set<TreeNode> vis = new HashSet<>();
        vis.add(target);
        int maxi = 0;

        while (!q.isEmpty()) {
            int size = q.size();
            int fl = 0;

            for (int i = 0; i < size; i++) {
                TreeNode node = q.remove();
                if (node.left != null && !vis.contains(node.left)) {
                    fl = 1;
                    vis.add(node.left);
                    q.add(node.left);
                }
                if (node.right != null && !vis.contains(node.right)) {
                    fl = 1;
                    vis.add(node.right);
                    q.add(node.right);
                }
                TreeNode par = mpp.get(node);
                if (par != null && !vis.contains(par)) {
                    fl = 1;
                    vis.add(par);
                    q.add(par);
                }
            }
            if (fl == 1) maxi++;   // the fire spread this second
        }
        return maxi;
    }
}
```

here we have used flag `fl`

### The Variable `fl` (Flag)

The variable `fl` (short for flag) is a critical logic check to prevent an **"Off-By-One"** error.

Its purpose is to answer the question: **"Did the fire actually spread to any NEW nodes during this second?"**

---

### The Problem It Solves
In a BFS simulation, the queue processes nodes level-by-level.
* **Time 0:** You start with the target node in the queue.
* **Time 1:** You process the target, and its neighbors catch fire.
* ...

#### The Last Step (The Trap)
Imagine the fire reaches the **"leaf"** nodes (the ends of the tree).
1.  The queue is **not empty** (the leaves are in there).
2.  The `while` loop runs one last time.
3.  You pop the leaves. You check their neighbors.
4.  **Result:** All neighbors are already visited or null. **No new nodes are added to the queue.**

**Without `fl`:**
If you simply did `maxi++` every time the loop ran, you would count this "Last Step" as an extra second.
* **Actual Time to Burn:** 5 seconds.
* **Result without the flag:** 6 seconds (because of the final check).

---

### With `fl`
The flag acts as a gatekeeper:
1.  **Reset `fl = 0`** at the start of the level.
2.  If you successfully push a neighbor to the queue (meaning the fire spread), **set `fl = 1`**.
3.  Only increment `maxi` if `fl == 1`.

---

### Example Walkthrough
Imagine a tiny tree: `1 -- 2` (Start at `1`).

**Iteration 1 (Processing Node 1):**
* Pop `1`.
* Check neighbor `2`: Not visited. Push `2`. Set `fl = 1`.
* End of loop: `fl` is `1`. `maxi` becomes `1`.

**Iteration 2 (Processing Node 2):**
* Pop `2`.
* Check neighbors: `1` is visited. No other neighbors.
* `fl` remains `0`.
* End of loop: `fl` is `0`. `maxi` stays `1`.

**Result:** `1` second. (Correct).
*(Without `fl`, Iteration 2 would have incremented `maxi` to `2`, which is wrong).*

![Dry run](svgs/bt_dry.svg)

*(All three solutions tested on 1500 random trees against a brute force: all correct.)*

**Time Complexity:** `O(n)` for all three. **Space Complexity:** `O(n)` for the graph or parent map, the visited set and the queue.

![Edge cases](svgs/btedge_cases.svg)

