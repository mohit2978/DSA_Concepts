# Path Sum III, Maximum Path Sum between Two Leaves

## Q1. Path Sum III (LeetCode 437)

**Problem:** Given the `root` of a binary tree and an integer `targetSum`, return the number of paths where the sum of the values along the path equals `targetSum`. The path does not need to start or end at the root or a leaf, but it must go **downwards** (only from parent nodes to child nodes).

**Constraints:**
- The number of nodes in the tree is in the range `[0, 1000]`.
- `-10^9 <= Node.val <= 10^9`
- `-1000 <= targetSum <= 1000`

**Example 1:**
```
Input:  root = [10,5,-3,3,2,null,11,3,-2,null,1], targetSum = 8
Output: 3
Explanation: the paths are 5 → 3,  5 → 2 → 1  and  -3 → 11.
```

**Example 2:**
```
Input:  root = [5,4,8,11,null,13,4,7,2,null,null,5,1], targetSum = 22
Output: 3
```

![The question](svgs/ps_question.svg)

### Approach 1: brute force, every node as a start

`travel1` visits every node; from each one, `travel2` walks down its whole subtree, adding the values, and counts every point where the running sum equals the target. The running sum is a `long`, so values up to `10^9` cannot overflow.

```java
class Solution {
    int cnt=0;
    // count the paths that START at root and go down with sum == tar
    private void travel2(TreeNode root,int tar,long sum){
        if(root==null) return;
        if(sum+root.val==tar) cnt++;
        travel2(root.left,tar,sum+root.val);
        travel2(root.right,tar,sum+root.val);
    }
    // try every node as the starting node
    private void travel1(TreeNode root,int tar){
        if(root==null) return;
        travel2(root,tar,0);
        travel1(root.left,tar);
        travel1(root.right,tar);
    }
    public int pathSum(TreeNode root, int targetSum) {
        travel1(root,targetSum);
        return cnt;
    }
}
```

![Brute force](svgs/ps_brute.svg)

**Time Complexity:** `O(n^2)` in the worst case (a chain: every start walks everything below it), `O(n log n)` for a balanced tree. **Space Complexity:** `O(h)` for the recursion.

### Approach 2: prefix sums + HashMap, `O(n)`

This is the same trick as counting subarrays with sum `k` on an array: on a root-to-node path, the sum of a piece equals `prefix at its end − prefix just before its start`. So at a node whose prefix is `sum`, every **earlier prefix on the current root path** equal to `sum − targetSum` gives one path that ends here. A HashMap counts those prefixes; `sum == targetSum` covers the path that starts at the root. When the DFS **leaves** a node, its prefix is removed from the map, because a path must go straight down and cannot use prefixes from another branch.

![The idea](svgs/ps_idea.svg)

**First version: `int` prefix sums (fails one test).**

```java
class Solution {
    int cnt=0;
    private void travel1(TreeNode root,int tar,int sum,Map<Integer,Integer>mp){
        if(root==null) return;
        sum+=root.val;
        if(sum==tar) cnt++;
        if(mp.containsKey(sum-tar)) cnt+=mp.get(sum-tar);
        mp.put(sum,mp.getOrDefault(sum,0)+1);
        travel1(root.left,tar,sum,mp);
        travel1(root.right,tar,sum,mp);
        if(mp.get(sum)==1) mp.remove(sum);
        else mp.put(sum,mp.get(sum)-1);
    }
    public int pathSum(TreeNode root, int targetSum) {
        Map<Integer,Integer>mp=new HashMap<>();
        travel1(root,targetSum,0,mp);
        return cnt;
    }
}
```

> **Bug (code unchanged):** node values go up to `10^9`, so an `int` prefix sum overflows and wraps around. On the LeetCode test `[1000000000,1000000000,null,294967296,null,1000000000,null,1000000000,null,1000000000]`, `targetSum = 0`, it returns `2` instead of `0`, because wrapped-around prefixes match by accident.

![Why the int version fails](svgs/ps_overflow.svg)

**Final version: `long` prefix sums (accepted).**

```java
class Solution {
    int cnt=0;
    private void travel1(TreeNode root,int tar,long sum,Map<Long,Integer>mp){
        if(root==null) return;
        sum+=root.val;                                   // prefix sum from the root to this node
        if(sum==tar) cnt++;                              // the path that starts at the root
        if(mp.containsKey(sum-tar)) cnt+=mp.get(sum-tar);// paths that start lower down
        mp.put(sum,mp.getOrDefault(sum,0)+1);            // this prefix is now on the path
        travel1(root.left,tar,sum,mp);
        travel1(root.right,tar,sum,mp);
        if(mp.get(sum)==1) mp.remove(sum);               // leaving the node: remove its prefix
        else mp.put(sum,mp.get(sum)-1);
    }
    public int pathSum(TreeNode root, int targetSum) {
        Map<Long,Integer>mp=new HashMap<>();
        travel1(root,targetSum,0,mp);
        return cnt;
    }
}
```

![Prefix-sum dry run](svgs/ps_dry.svg)

*(Tested against a brute force on 1500 random trees with small values and 1500 with values up to `10^9`, plus both examples: the brute force and the `long` version are always correct. The `int` version passed the random tests but fails the LeetCode input above.)*

**Time Complexity:** `O(n)`: each node does `O(1)` average map work. **Space Complexity:** `O(h)` for the map and the recursion (only the current root path is in the map).

![Edge cases](svgs/psedge_cases.svg)

## Q2. Maximum Path Sum between Two Leaves (GFG)

**Problem:** Given a binary tree in which each node contains a number, find the maximum possible path sum from one leaf node to another leaf node. **Note:** here a leaf node is a node that is connected to **exactly one** other node, so a root with only one child also counts as a leaf.

**Example 1:**
```
Input:        3
            /   \
           4     5
          / \
       -10   4
Output: 16
Explanation: the maximum sum lies between the leaves 4 and 5:  4 + 4 + 3 + 5 = 16.
```

**A similar problem (Coding Ninjas, "Maximum Path Sum Between Two Leaves"):** all values are non-negative, and if the tree has only one leaf the answer is `-1`. Constraints there: `1 <= N <= 5000`, `0 <= data <= 10^5`. Example: `5 6 2 4 3 -1 -1 9 7 …` (tree `5(6(4(9,7),3),2)`) → `26`, the path `9 → 4 → 6 → 5 → 2`.

![The question](svgs/ll_question.svg)

**Idea:** `helper(node)` returns the best sum from `node` **down to a leaf** (one side only), with four cases:
1. **Both children:** a leaf-to-leaf path can bend here, so update `max` with `left + right + node.data`; return `max(left, right) + node.data`.
2. **Only a left child:** return `left + node.data` (no path can bend at this node).
3. **Only a right child:** return `right + node.data`.
4. **No child (a leaf):** return `node.data`.

The return value and the value stored in `max` are different things: the return is the best **one-side** path upward; `max` keeps the best **two-side** path seen anywhere.

```java
class Solution
{
    int max;
    int maxPathSum(Node root)
    {
        max = Integer.MIN_VALUE;
        helper(root);
        return max;
    }

    int helper(Node node){
        if(node.left != null && node.right != null){
            int left = helper(node.left);
            int right = helper(node.right);

            max = Math.max(max, left + right + node.data);

            return Math.max(left, right) + node.data;
        } else if(node.left != null){
            int left = helper(node.left);
            return left + node.data;
        } else if(node.right != null){
            int right = helper(node.right);
            return right + node.data;
        } else {
            return node.data;
        }
    }
}
```

![Dry run](svgs/ll_dry.svg)

**The root with one child:** `max` only sees paths that bend at a node with two children. If the root has only one child, the root itself is a leaf (GFG's definition), so the path from the root down to the best leaf, which is `helper(root)`, is also a leaf-to-leaf path. The final version takes the larger of the two.

```java
class Solution
{
    int max; // maximum leaf-to-leaf sum seen so far
    int maxPathSum(Node root)
    {
        max = Integer.MIN_VALUE;

        if(root.left != null && root.right != null){
            helper(root);
            return max;
        } else {
            // GFG counts a root with only one child as a leaf too
            int val = helper(root);
            return Math.max(val, max);
        }
    }

    int helper(Node node){
        if(node.left != null && node.right != null){
            int left = helper(node.left);
            int right = helper(node.right);

            max = Math.max(max, left + right + node.data);

            return Math.max(left, right) + node.data;
        } else if(node.left != null){
            int left = helper(node.left);
            return left + node.data;
        } else if(node.right != null){
            int right = helper(node.right);
            return right + node.data;
        } else {
            return node.data;
        }
    }
}
```

![Root with one child](svgs/ll_root.svg)

*(Tested against a brute force (every pair of leaves, where a leaf is a node with exactly one neighbour) on 1500 random trees: the final version is always correct. The first version is correct whenever the root has two children (1378 of 1378), but fails on the other 85 trees: for example `[1, 2]` gives `Integer.MIN_VALUE` instead of `3`.)*

**Time Complexity:** `O(n)`: one postorder pass. **Space Complexity:** `O(h)` for the recursion.

![Edge cases](svgs/lledge_cases.svg)
