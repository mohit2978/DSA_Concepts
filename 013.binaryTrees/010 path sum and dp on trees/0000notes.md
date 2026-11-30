# Path Sum and DP on Trees

| # | Question | Path | Time | Space |
|---|---|---|---|---|
| Q1 | Count Complete Tree Nodes (LeetCode 222) | - | `O(log^2 n)` | `O(log n)` |
| Q2 | House Robber III (LeetCode 337) | - | `O(n)` | `O(h)` |
| Q3 | Maximum Sum Leaf to Root Path (GFG) | root to leaf | `O(n)` | `O(h)` |
| Q4 | Maximum Sum Root to Any Node | root to any node | `O(n)` | `O(h)` |
| Q5 | Binary Tree Maximum Path Sum (LeetCode 124) | any node to any node | `O(n)` | `O(h)` |
| Q6 | Path Sum III (LeetCode 437) | any node, downwards | `O(n * h)` | `O(h)` |
| Q7 | Path Sum (LeetCode 112) | root to leaf | `O(n)` | `O(h)` |
| Q8 | Maximum Path Sum, leaf to leaf (GFG) | leaf to leaf | `O(n)` | `O(h)` |

Here `n` = number of nodes and `h` = height of the tree (`O(log n)` if balanced, `O(n)` if skewed).

---

# Q1. Count Complete Tree Nodes (LeetCode 222) [Medium]

Link--> https://leetcode.com/problems/count-complete-tree-nodes/

## Question

Given the `root` of a **complete** binary tree, return the number of nodes. In a complete tree every level, except possibly the last, is completely filled, and the last level is filled from the left. Design an algorithm that runs in **less than `O(n)`** time.

```text
Input:  root = [1,2,3,4,5,6]     Output: 6
Input:  root = []                Output: 0
Input:  root = [1]               Output: 1
```

**Constraints:** `0 <= nodes <= 5 * 10^4`, the tree is complete.

## Idea

- Walk only left to get `lh`, and only right to get `rh`.
- If `lh == rh`, the subtree is **perfect**, so the count is `2^(lh + 1) - 1`. It is `lh + 1` because the counting starts from the **children**.
- Otherwise: `countNodes(left) + countNodes(right) + 1`.

`2^n` is the same as `1 << n`.

> **Brackets matter:** `-` runs before `<<`. So `1 << (lh+1) - 1` means `1 << lh`, which is wrong. Write `(1 << (lh+1)) - 1`.

## Code

```cpp
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int data;
 *     TreeNode *left;
 *     TreeNode *right;
 *      TreeNode(int val) : data(val) , left(nullptr) , right(nullptr) {}
 * };
 **/

class Solution {
public:
    int countNodes(TreeNode* root) { 
        if(root==nullptr) return 0;

        TreeNode* curr=root->left;
        int lh=0;
        while(curr!=nullptr){
            curr=curr->left;
            lh++;
        }

        curr=root->right;
        int rh=0;
        while(curr!=nullptr){
            curr=curr->right;
            rh++;
        }
        if(lh==rh) return (1<<(lh+1))-1;
        return countNodes(root->left)+countNodes(root->right)+1;
    }
};
```

## Dry Run 1: 6 nodes

![Count nodes, 6](svgs/01a_count_nodes_6.svg)

## Dry Run 2: 17 nodes

![Count nodes, 17](svgs/01b_count_nodes_17.svg)

## Complexity

- **Time: `O(log^2 n)`.** One child is always perfect, so only one side goes deeper: `O(log n)` levels, and `O(log n)` for the heights at each level.
- **Space: `O(log n)`** for the recursion stack.

![alt text](<005path sum _240401_000608.jpg>) ![alt text](<005path sum _240401_000608(1).jpg>) ![alt text](<005path sum _240401_000608(2).jpg>)

---

# DP on Trees (theory)

### Dynamic Programming (DP) on Trees

Dynamic Programming (DP) on Trees is a technique to solve problems where the answer for a node depends on the answers of its children. 

Think of it as **"DFS with return values."** Instead of just traversing the tree, every node asks its children for specific data, combines that data to calculate its own result, and then returns its result up to its parent.

---

### The Core Logic (Bottom-Up)
Since a parent node needs data from its children to make a decision, Tree DP almost always uses **Post-Order Traversal** (Left $\to$ Right $\to$ Root).

1.  **Base Case:** Leaf nodes calculate their value (trivial case) and return it.
2.  **Recursive Step:** An internal node collects values from all its children.
3.  **Transition:** The node applies logic (e.g., max, sum, if/else) to combine the children's values with its own value.

---

### Common Patterns

#### 1. The "Select or Ignore" Pattern (Vertex Cover / House Robber)
For every node `u`, you have two choices:
* **Choice 1: Include `u`** in the result. (Constraint: Usually means you cannot include `u`'s children).
* **Choice 2: Exclude `u`.** (Constraint: You are free to include or exclude children).

> **Example:** House Robber III (Max money, cannot rob parent and child).
> **State returned by node:** `pair<int, int> {withRoot, withoutRoot}`
> * `withRoot = node.val + sum(child.withoutRoot)`
> * `withoutRoot = sum(max(child.withRoot, child.withoutRoot))`

#### 2. The "Path" Pattern (Diameter / Max Path Sum)
For every node `u`, you calculate the best path passing through it.
* **Result at Node:** `left_path + right_path + node.val` (This updates a global maximum).
* **Return to Parent:** `max(left_path, right_path) + node.val` (You can only extend one branch up to the parent).

> House Robber III is solved completely in **Q2**, and the path pattern in **Q5**.

---

### Why Tree DP is Distinct from Standard DP

* **No Explicit DP Table:** Unlike standard DP on arrays or grids (where you use `dp[i]` or `dp[i][j]`), we rarely store the state in a separate table or hash map. Because we visit each node exactly once in a bottom-up fashion, the **"DP table"** is essentially the values returned through the recursion call stack.
* **Time Complexity:** $O(N)$ — Every node and edge is processed exactly once.
* **Space Complexity:** $O(H)$ — This represents the height of the tree ($H$) for the recursion stack. In a balanced tree, this is $O(\log N)$, and in a skewed tree, it is $O(N)$.

---

### Summary for Interviews

If you encounter a tree problem asking for **"Maximum Sum," "Longest Path,"** or **"Minimum Cost"** subject to constraints (such as "no two adjacent nodes"), it is almost certainly **DP on Trees**.

To solve it, your primary job is to figure out:
> **"What specific values does the parent need to receive from its children to make its own decision?"**

---

Q--> then whats point of calling it dp? in dp we store the recursive tree so that it is not calulated again.

### Why "Tree DP" is a Confusing Name

You are absolutely right to be skeptical. This is one of the most confusing naming conventions in algorithms.

In **"Standard DP"** (like Fibonacci or Knapsack), the entire point is **Overlapping Subproblems**: different branches of the recursion tree need the exact same value, so we store it (memoize) to avoid re-calculating it.

In **"Tree DP,"** we visit every node exactly once (Post-Order Traversal). There are **no overlapping subproblems**. Node A's subtree is distinct from Node B's subtree. We never "look up" a value we calculated 5 steps ago.

---

### So why is it called "DP on Trees"?

It is called DP because it satisfies the **Optimal Substructure** property, which is the other half of the definition of Dynamic Programming.

#### 1. Optimal Substructure
The solution to the problem for a parent node (e.g., "Max path sum through Root") can be constructed optimally from the solutions of its children (e.g., "Max path sum ending at Left Child" and "Max path sum ending at Right Child").

We are building a larger optimal solution from smaller optimal solutions. This structure—defining a state $dp(u)$ based on $dp(v)$ for all children $v$—is mathematically identical to the recurrence relations used in standard DP.

#### 2. The "Table" is Implicit
* In **Array DP**, we fill a physical table `dp[i]`.
* In **Tree DP**, the "table" is the recursion stack. The return value from `dfs(node)` is the memoized value for that subtree. Since we process the tree bottom-up, we are effectively "filling the table" from leaves to root.

---

### The Verdict

* **Is it "True" DP (Memoization)?** No. It’s really just DFS with a recurrence relation.
* **Why the name?** Because we define a "state" (like $dp[u] = \{taken, not\_taken\}$) and transition using that state, just like in Knapsack or Longest Common Subsequence. The community kept the name "DP" to signal **"You need a recurrence relation here,"** not necessarily "You need a hash map."

If you called it **"DFS with accumulation,"** you would be more accurate, but **"Tree DP"** is the standard term you will hear in competitive programming and interviews.

---

Q--> Can i say any postorder calculation in tree problem is dp in tree?



### The Post-Order Traversal & Tree DP Connection

This is a massive insight, and you are 100% correct. Almost every **Post-order Traversal** problem can be conceptually classified as **Dynamic Programming (DP) on Trees**.

Here is why your observation is spot on:

---

### 1. The Mapping is Perfect

| DP Principle | Post-order Principle |
| :--- | :--- |
| **Optimal Substructure:** Solve subproblems first, then combine them to solve the main problem. | **Traversal Order:** Process left child (subproblem 1), process right child (subproblem 2), then use their results to process the root. |

They are literally the same logic applied to the tree structure.

---

### 2. Why Post-order is the "Engine" of Tree DP

In an array-based DP, you iterate $0 \to N$ because $dp[i]$ depends on $dp[i-1]$. In a tree, a parent node's "state" depends on its children's "states." To have the children's data ready when the parent is processed, you **must** use Post-order.

* **Left/Right calls:** These are your "recursive lookups" for subproblem solutions.
* **Return statement:** This is how you "store" the result for the parent to use.
* **The Root processing:** This is your **Recurrence Relation** in action.

---

### 3. Examples of this "Secret" DP
* **Tree Height:** $H(u) = 1 + \max(H(left), H(right))$. This is a DP recurrence!
* **Diameter of Tree:** Uses heights of subtrees to update a global max.
* **Subtree Sum:** $Sum(u) = u.val + Sum(left) + Sum(right)$.

### Summary
If you are moving data **upward** from leaves to the root to make a decision, you are doing Tree DP. Post-order traversal is simply the vehicle that makes that DP possible.

---
### Why This Insight is Useful for Interviews

Many candidates panic when they hear the term **"DP on Trees"** because it sounds like a complex, niche graph theory topic. However, realizing the connection to traversal simplifies everything.

---

### 1. The Trick: Removing the Fear
If you realize it is just **Post-order Traversal**, the complexity disappears. 
* Instead of worrying about "filling a DP table," you are simply **returning values** from children.
* You aren't managing complex indices; you are just writing a recursive function.

---

### 2. The "State" Difference
The only difference between "Simple Recursion" (like finding the Height of a tree) and "Hard DP on Trees" (like House Robber III) is **what you return**.

| Problem Type | Complexity | What You Return |
| :--- | :--- | :--- |
| **Simple Recursion** | Low | Return a single integer (e.g., `height`). |
| **Complex Tree DP** | High | Return a **struct** or a **pair** (e.g., `{max_if_included, max_if_excluded}`). |

The logic remains the same; you just carry more "baggage" (data) up the tree.

---

### 3. The Verdict
Yes. You should absolutely treat them as the same concept.

* **Subtrees** = Subproblems.
* **Root** = State Transition.
* **Base Case (Leaf)** = DP Initialization.

If you master **Post-order Traversal**, you have effectively mastered 90% of **DP on Tree** problems.

---

# Q2. House Robber III (LeetCode 337) [Medium]

Link--> https://leetcode.com/problems/house-robber-iii/

## Question

Houses form a binary tree, and each node has some money. If two **directly connected** houses (parent and child) are robbed, the police are called. Return the maximum money that can be robbed.

```text
Input:  root = [3,2,3,null,3,null,1]     Output: 7     (3 + 3 + 1)
Input:  root = [3,4,5,1,3,null,1]        Output: 9     (4 + 5)
```

**Constraints:** `1 <= nodes <= 10^4`, `0 <= Node.val <= 10^4`.

## Idea

This is the **select or ignore** pattern. Each node returns two values:

- `include = node.val + left.exclude + right.exclude` (children cannot be robbed)
- `exclude = max(left) + max(right)` (each child is free to choose)

The answer is the bigger of the two at the root.

## Code

**C++**

```cpp
struct Result {
    int includeNode;
    int excludeNode;
};

Result solve(TreeNode* root) {
    if (!root) return {0, 0};

    // Post-order traversal
    Result left = solve(root->left);
    Result right = solve(root->right);

    // If we include this node, we MUST exclude its children
    int include = root->val + left.excludeNode + right.excludeNode;

    // If we exclude this node, we can take the max of including or excluding children
    int exclude = max(left.includeNode, left.excludeNode) + 
                  max(right.includeNode, right.excludeNode);

    return {include, exclude};
}
```

The answer is `max(includeNode, excludeNode)` of `solve(root)`.

**Java**

```java
class Solution {
    // returns {include, exclude}
    private int[] solve(TreeNode root) {
        if (root == null) return new int[]{0, 0};

        int[] left = solve(root.left);
        int[] right = solve(root.right);

        int include = root.val + left[1] + right[1];
        int exclude = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);

        return new int[]{include, exclude};
    }
    public int rob(TreeNode root) {
        int[] ans = solve(root);
        return Math.max(ans[0], ans[1]);
    }
}
```

## Dry Run 1

![House robber, 7](svgs/02a_house_robber_7.svg)

## Dry Run 2

![House robber, 9](svgs/02b_house_robber_9.svg)

## Complexity

- **Time: `O(n)`.** Each node is visited once.
- **Space: `O(h)`** for the recursion stack.

---

# The family of Max Path Sum questions

| Type | Where does the path start and end? | Question |
|---|---|---|
| Root to leaf | root, and must end at a leaf | Q3 |
| Root to node | root, and can end anywhere | Q4 |
| Node to node | anywhere to anywhere | Q5 |
| Leaf to leaf | both ends are leaves | Q8 |

The first two are easy, because the start is known. In node to node even the start is not known, so **Q4 becomes a part of Q5**.

![alt text](<005path sum _240401_000608(3).jpg>) ![alt text](<005path sum _240401_000608(4).jpg>)

---

# Q3. Maximum Sum Leaf to Root Path (GFG) [Medium]

## Question

Given a binary tree, find the maximum sum of a path from a **leaf to the root**.

```text
      1                10
     / \              /  \
    2   3           -2    7
                    / \
                   8  -4

Output: 4           Output: 17
```

**Constraints:** `1 <= nodes <= 10^5`, `-10^6 <= max sum path <= 10^6`.

## Idea

Go to every leaf with any DFS, carrying the sum. Update the answer **only at a leaf**.

- `mxsum` starts from `Integer.MIN_VALUE`, because the answer can be negative.
- Why not the base case `root == null`? A node with **one** child would then update the answer from its missing side, as if it were a leaf. So check `left == null && right == null`.
- `root.left.data` is read before the call, so `if (root.left != null)` is needed to avoid a `NullPointerException`.

## Code

```java
class Solution
{
    private static void solve(Node root, int[] mxsum, int sum) {
        if (root.left == null && root.right == null) {
            mxsum[0] = Math.max(mxsum[0], sum);
            return;
        }
        if (root.left != null) solve(root.left, mxsum, sum + root.left.data);
        if (root.right != null) solve(root.right, mxsum, sum + root.right.data);
    }
    public static int maxPathSum(Node root)
    {
        if (root == null) return 0;
        int[] mxsum = new int[1];
        mxsum[0] = Integer.MIN_VALUE;
        solve(root, mxsum, root.data);
        return mxsum[0];
    }
}
```

## Dry Run 1

![Leaf to root](svgs/03a_max_leaf_to_root.svg)

## Dry Run 2: negative answer

![Leaf to root, negative](svgs/03b_max_leaf_to_root_negative.svg)

## Complexity

- **Time: `O(n)`.**
- **Space: `O(h)`** for the recursion stack. It cannot be `O(1)` with recursion.

![alt text](<005path sum _240401_000608(5).jpg>) ![alt text](<005path sum _240401_000608(6).jpg>)

---

# Q4. Maximum Sum Root to Any Node

## Question

Same as Q3, but the path starts from the root and can end at **any** node. With negative values, stopping early can be better than going to a leaf.

```text
          10
         /  \
       -2   -7
       / \   /
      8  -4 -1
     /
   -9

Output: 16     (10 -> -2 -> 8)
```

## Idea

Only one change: update the answer at **every** node, not only at a leaf.

## Code

```java
class Solution
{
    private static void solve(Node root, int[] mxsum, int sum) {
        if (root == null) return;
        sum += root.data;
        mxsum[0] = Math.max(mxsum[0], sum); // every node can be the end
        solve(root.left, mxsum, sum);
        solve(root.right, mxsum, sum);
    }
    public static int maxRootToNodeSum(Node root)
    {
        int[] mxsum = new int[1];
        mxsum[0] = Integer.MIN_VALUE;
        solve(root, mxsum, 0);
        return mxsum[0];
    }
}
```

## Dry Run

![Root to any node](svgs/04_max_root_to_any_node.svg)

## Complexity

- **Time: `O(n)`.**
- **Space: `O(h)`.**

![alt text](<005path sum _240401_000608(7).jpg>)

---

# Q5. Binary Tree Maximum Path Sum (LeetCode 124) [Hard]

Link--> https://leetcode.com/problems/binary-tree-maximum-path-sum/

## Question

A **path** is a sequence of nodes where each adjacent pair is connected by an edge. A node can appear **at most once**. The path does not need to pass through the root. Return the maximum path sum of any **non-empty** path.

```text
Input:  root = [1,2,3]                      Output: 6      (2 -> 1 -> 3)
Input:  root = [-10,9,20,null,null,15,7]    Output: 42     (15 -> 20 -> 7)
```

**Constraints:** `1 <= nodes <= 3 * 10^4`, `-1000 <= Node.val <= 1000`.

## Idea

At every node there are **two different values**:

| Value | Formula | Used for |
|---|---|---|
| **`val`** (returned) | `max(lsum, rsum) + root.val` | the parent can extend only **one** side |
| **`mxsum`** (global) | `lsum + rsum + root.val` | the path **bends** here, it cannot go to the parent |

`lsum = max(solve(left), 0)`: take a side **only if its sum is greater than 0**. With `0`, one formula covers all four choices: only the node, node + left, node + right, and left + node + right.

`mxsum` starts from `Integer.MIN_VALUE`, because all values can be negative.

## First attempt (wrong)

```java
class Solution {
    private int solve(TreeNode root, int[] mxsum) {
        if (root == null) return 0;
        if (root.left == null && root.right == null) return root.val;
        int lsum = solve(root.left, mxsum);
        int rsum = solve(root.right, mxsum);
        mxsum[1] = Math.max(mxsum[1], Math.max(lsum, rsum) + root.val);
        mxsum[0] = Math.max(lsum + rsum + root.val, mxsum[0]);
        return mxsum[1];
    }
    public int maxPathSum(TreeNode root) {
        if (root == null) return 0;
        if (root.left == null && root.right == null) return root.val;
        int[] mxsum = new int[2];
        mxsum[0] = Integer.MIN_VALUE;
        mxsum[1] = Integer.MIN_VALUE;
        solve(root, mxsum);
        return mxsum[0];
    }
}
```

**Mistake 1: a negative side is forced into the path.** It also never updates the answer at a leaf.

![Wrong code 1](svgs/05e_max_path_sum_wrong_code.svg)

**Mistake 2: it returns `mxsum[1]`, a global value.** One subtree can then get the value of another subtree.

![Wrong code 2](svgs/05f_max_path_sum_wrong_return.svg)

## Correct code, version 1 (two values)

`mxsum[0]` = node to node, `mxsum[1]` = best sum going down from any node. The **local** `val` is returned.

```java
class Solution {
    private int solve(TreeNode root, int[] mxsum) {
        if (root == null) return 0;
        int lsum = Math.max(solve(root.left, mxsum), 0);
        int rsum = Math.max(solve(root.right, mxsum), 0);
        int val = Math.max(lsum, rsum) + root.val;
        mxsum[1] = Math.max(mxsum[1], val);
        mxsum[0] = Math.max(lsum + rsum + root.val, mxsum[0]);
        return val;
    }
    public int maxPathSum(TreeNode root) {
        int[] mxsum = new int[2];
        mxsum[0] = Integer.MIN_VALUE;
        mxsum[1] = Integer.MIN_VALUE;
        solve(root, mxsum);
        return mxsum[0];
    }
}
```

### Dry Run

![Max path sum, two values](svgs/05c_max_path_sum_two_slots.svg)

### Complexity

- **Time: `O(n)`.**
- **Space: `O(h)`.**

## Correct code, version 2 (precise)

`mxsum[1]` is never used in the answer, so remove it.

```java

/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    private int solve(TreeNode root,int[] mxsum){
        if(root==null) return 0;
        int lsum=Math.max(solve(root.left,mxsum),0);
        int rsum=Math.max(solve(root.right,mxsum),0);
        int val=Math.max(lsum,rsum)+root.val;
        mxsum[0]=Math.max(lsum+rsum+root.val,mxsum[0]);
        return val;
    }
    public int maxPathSum(TreeNode root) {
        int[] mxsum=new int[1];
        mxsum[0]=Integer.MIN_VALUE;
        solve(root,mxsum);
        return mxsum[0];
    }
}
```

### Dry Run 1

![Max path sum, 42](svgs/05a_max_path_sum_42.svg)

### Dry Run 2

![Max path sum, 49](svgs/05b_max_path_sum_49.svg)

### Dry Run 3: all values negative

![Max path sum, all negative](svgs/05d_max_path_sum_all_negative.svg)

### Complexity

- **Time: `O(n)`.** Each node is visited once.
- **Space: `O(h)`** for the recursion stack.

![alt text](<005path sum _240401_000608(8).jpg>) ![alt text](<005path sum _240401_000608(9).jpg>) ![alt text](<005path sum _240401_000608(10).jpg>) ![alt text](<005path sum _240401_000608(11).jpg>) ![alt text](<005path sum _240401_000608(12).jpg>) ![alt text](<005path sum _240401_000608(13).jpg>) ![alt text](<005path sum _240401_000608(14).jpg>) ![alt text](<005path sum _240401_000608(15).jpg>)

## Is it DP on trees?

### Yes, This is Textbook "DP on Trees"

You have correctly identified that **Post-order Traversal + State Calculation = DP on Trees**. Here is why your code fits the definition perfectly:

---

### 1. You have a "DP State"
In Dynamic Programming, a function returns the answer to a specific subproblem.
* **Your Subproblem (Return Value):** The `solve` function returns the *"Maximum path sum starting at the current node and going down exactly one side (left or right)."*
* This return value is the **State** that you pass up to the parent.

### 2. You have a "Transition Equation"
You calculate the current node's value based strictly on the optimal values of its children.
* **Math:** $State(node) = node.val + \max(State(left), State(right))$
* This is the classic DP recurrence relation: 
$$F(n) = Val(n) + \max(F(left), F(right))$$

### 3. "Answer" vs. "State"
In many DP problems, the "answer" isn't necessarily the final state—it's the maximum value found during the transition process.
* **State (passed up):** `max(lsum, rsum) + root.val` (This path can be extended further up to the parent).
* **Answer (Global Max):** `lsum + rsum + root.val` (The path "bends" here; it is a complete path that cannot be extended to the parent).

---

### Summary
* **Post-order Traversal = Bottom-Up DP.**
* Since you calculate the children first (`left`, `right`) and use their results to compute the current node's data, you are performing Dynamic Programming.
* You are essentially **"memoizing"** the result of the children (implicitly via the recursion stack) to solve the parent's subproblem.

---

# Q6. Path Sum III (LeetCode 437) [Medium]

Link--> https://leetcode.com/problems/path-sum-iii/

## Question

Given the `root` of a binary tree and `targetSum`, return the **number of paths** whose sum equals `targetSum`. The path can start and end anywhere, but it must go **downwards** (parent to child).

```text
Input:  root = [10,5,-3,3,2,null,11,3,-2,null,1], targetSum = 8         Output: 3
Input:  root = [5,4,8,11,null,13,4,7,2,null,null,5,1], targetSum = 22   Output: 3
```

**Constraints:** `0 <= nodes <= 1000`, `-10^9 <= Node.val <= 10^9`, `-1000 <= targetSum <= 1000`.

## Idea

- `travel1` goes to every node and makes it the **start**.
- `travel2` goes down from that start, with the sum starting from `0`.
- After a match, keep going down: later values can cancel out and match again.
- `sum` is `long`, because `1000 * 10^9` does not fit in an `int`.

## Code

```java
class Solution {
    int cnt = 0;
    private void travel2(TreeNode root, int tar, long sum) {
        if (root == null) return;
        if (sum + root.val == tar) cnt++;
        travel2(root.left, tar, sum + root.val);
        travel2(root.right, tar, sum + root.val);
    }
    private void travel1(TreeNode root, int tar) {
        if (root == null) return;
        travel2(root, tar, 0);
        travel1(root.left, tar);
        travel1(root.right, tar);
    }
    public int pathSum(TreeNode root, int targetSum) {
        travel1(root, targetSum);
        return cnt;
    }
}
```

## Dry Run

![Path sum 3](svgs/06_path_sum_3.svg)

## Complexity

- **Time: `O(n * h)`**, because a node is visited once for each of its ancestors (and itself). It is `O(n^2)` for a skewed tree and `O(n log n)` for a balanced tree.
- **Space: `O(h)`** for the recursion stack.

![alt text](<005path sum _240401_000608(16).jpg>) ![alt text](<005path sum _240401_000608(17).jpg>)

---

# Q7. Path Sum (LeetCode 112) [Easy]

Link--> https://leetcode.com/problems/path-sum/

## Question

Given the `root` of a binary tree and `targetSum`, return `true` if there is a **root to leaf** path whose sum equals `targetSum`.

```text
Input:  root = [5,4,8,11,null,13,4,7,2,null,null,null,1], targetSum = 22     Output: true
Input:  root = [1,2,3], targetSum = 5                                        Output: false
Input:  root = [], targetSum = 0                                             Output: false
```

**Constraints:** `0 <= nodes <= 5000`, `-1000 <= Node.val, targetSum <= 1000`.

## Idea

- Reached `null`: nothing found here, return `false`.
- At a **leaf**: check whether what is left of `tar` equals its value.
- Otherwise subtract the value, and ask both children.
- **Corner case:** an empty tree with `targetSum = 0` is `false`, because there is no path.

## Code

```java
class Solution {
    private boolean travel(TreeNode root, int tar) {
        if (root == null) return false;
        if (root.left == null && root.right == null)
            return tar - root.val == 0 ? true : false;
        tar -= root.val;
        boolean v1 = travel(root.left, tar);
        boolean v2 = travel(root.right, tar);
        return v1 | v2;
    }
    public boolean hasPathSum(TreeNode root, int targetSum) {
        if (root == null) return false;
        return travel(root, targetSum);
    }
}
```

`v1 | v2` checks both sides always. `travel(left) || travel(right)` can stop early.

## Dry Run 1

![Path sum, true](svgs/07a_path_sum_true.svg)

## Dry Run 2

![Path sum, false](svgs/07b_path_sum_false.svg)

## Complexity

- **Time: `O(n)`.**
- **Space: `O(h)`.**

![alt text](<005path sum _240401_000608(18).jpg>) ![alt text](<005path sum _240401_000608(19).jpg>)

---

# Q8. Maximum Path Sum, leaf to leaf (GFG) [Hard]

## Question

Return the maximum sum of a path from a **leaf to another leaf**. If the root has only one child, the root is also counted as an end, so a straight path from the root to a leaf can be the answer.

```text
            -15
           /    \
          5      6
         / \    / \
       -8   1  3   9
       / \          \
      2   6          0
                    / \
                   4  -1
                      /
                    10

Output: 27     (3 -> 6 -> 9 -> 0 -> -1 -> 10)
```

## Idea

- `solve` returns the best sum from a node down to a **leaf**.
- If **both** children exist, the path can turn here: `res = max(res, ls + rs + root.data)`.
- If only one child exists, the path must come from that child. `max(ls, rs)` is **not** used: the missing side gives `0`, which would wrongly win over a negative side.

## Code

```java
/* class Node
{
    int data;
    Node left, right;

    Node(int item)
    {
        data = item;
        left = right = null;
    }
} */
class Solution {

    int res;

    int solve(Node root) {
        if (root == null) return 0;

        if (root.left == null && root.right == null) return root.data;

        int ls = solve(root.left);
        int rs = solve(root.right);

        if (root.left != null && root.right != null) {

            res = Math.max(res, ls + rs + root.data);
            return Math.max(ls, rs) + root.data;
        }

        if (root.left == null) {
            return rs + root.data;
        } else {
            return ls + root.data;
        }
    }
    int maxPathSum(Node root) {
        res = Integer.MIN_VALUE;
        int h = solve(root);
        if (root.left == null || root.right == null) {
            res = Math.max(res, h);
        }
        return res; // Return the maximum path sum
        
    }
}
```

## Why the extra check in `maxPathSum`?

`solve` updates `res` only at nodes with **both** children. If the root has one child, two things can happen:

- **Straight line:** no node has both children, so `res` is never updated. The root to leaf sum `h` is the answer.
- **A turning node below the root:** `res` is already updated, so take the bigger of `res` and `h`.

## Dry Run 1

![Leaf to leaf, 27](svgs/08a_leaf_to_leaf_27.svg)

## Dry Run 2: straight line

![Leaf to leaf, straight](svgs/08b_leaf_to_leaf_straight.svg)

## Dry Run 3: the turning node is below the root

![Leaf to leaf, turn below root](svgs/08c_leaf_to_leaf_v_below_root.svg)

## Complexity

- **Time: `O(n)`.** Each node is visited once.
- **Space: `O(h)`** for the recursion stack.
