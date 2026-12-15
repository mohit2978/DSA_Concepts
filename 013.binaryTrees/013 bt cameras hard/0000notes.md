# Next Pointers II, Binary Tree Cameras, Corresponding Node, Clone with Random Pointers

## Q1. Populating Next Right Pointers in Each Node II (LeetCode 117)

**Problem:** Given a binary tree whose nodes have `val`, `left`, `right` and `next`, populate each `next` pointer to point to its next right node (on the same level). If there is no next right node, `next` stays `null`. Initially all `next` pointers are `null`.

**Constraints:**
- The number of nodes in the tree is in the range `[0, 6000]`.
- `-100 <= Node.val <= 100`

**Example 1:**
```
Input:  root = [1,2,3,4,5,null,7]
Output: [1,#,2,3,#,4,5,7,#]
Explanation: the output is in level order following the next pointers; '#' ends each level.
```

**Example 2:**
```
Input:  root = []
Output: []
```

![The question](svgs/h1_question.svg)

**Idea:** the level that `curr` walks is already linked, so `curr` can move with `curr = curr.next`. While walking it, chain the children of every node into the level below, like building a linked list: `head` is the first child found, `tail` the last one. When the level ends, go down: `curr = head`, and reset `head = tail = null`. When a level has no children, `head` stays `null` and the loop stops.

```java
class Solution {
    public Node connect(Node root) {
        Node curr=root;
        Node head=null;
        Node tail=null;
        while(curr!=null){
            while(curr!=null){
                if(curr.left!=null){
                    if(head==null){
                        head=tail=curr.left;
                    }else{
                        tail.next=curr.left;
                        tail=curr.left;
                    }
                }
                if(curr.right!=null){
                    if(head==null){
                        head=tail=curr.right;
                    }else{
                        tail.next=curr.right;
                        tail=curr.right;
                    }
                }
                curr=curr.next;
            }
            curr=head;
            head=null;
            tail=null;
        }
        return root;
    }
}
```

![Dry run](svgs/h1_dry.svg)

*(Tested against a brute force on 1501 random trees, plus the empty tree: all correct.)*

**Time Complexity:** `O(n)`: every node is visited once as `curr` and added once as a child. **Space Complexity:** `O(1)`: only `curr`, `head` and `tail`.

![Edge cases](svgs/h1edge_cases.svg)

## Q2. Binary Tree Cameras (LeetCode 968)

**Problem:** You are given the `root` of a binary tree. We install cameras on the tree nodes where each camera at a node can monitor its parent, itself, and its immediate children. Return *the minimum number of cameras needed to monitor all nodes of the tree*.

**Constraints:**
- The number of nodes in the tree is in the range `[1, 1000]`.
- `Node.val == 0`

**Example 1:**
```
Input:  root = [0,0,null,0,0]
Output: 1
Explanation: one camera (on the root's child) monitors all nodes.
```

**Example 2:**
```
Input:  root = [0,0,null,0,null,0,null,null,0]
Output: 2
Explanation: at least two cameras are needed; cameras on the 2nd and 4th nodes work.
```

![The question](svgs/cm_question.svg)

**Idea (greedy, from the leaves up):** a camera on a leaf watches only 2 nodes; a camera on the leaf's parent watches up to 4. So never put a camera on a leaf: let its parent take it. Every node returns one of three states to its parent:
1. **C (camera):** this node has a camera.
2. **M (monitored):** no camera here, but a camera next to it watches it.
3. **N (not monitored):** no camera watches it yet; the parent must fix that.

A `null` child returns **M** (nothing needs watching there). Then, with the states of the two children:
- if **any** child is `N` → it can only be watched from here: put a camera, return `C`;
- else if **any** child is `C` → this node is watched, return `M`;
- else (both `M`) → nobody watches this node: return `N` and let the parent do it.

**Special case:** the root has no parent. If the root returns `N`, add one more camera on the root.

![The 9 cases](svgs/cm_states.svg)

```java
class Solution {
    int count = 0;
    final int CAMERA = 1;
    final int MONITORED = 2;
    final int NOT_MONITORED = 3;

    public int minCameraCover(TreeNode root) {
        int val = helper(root);

        if(val == NOT_MONITORED){
            count++;
        }
        return count;
    }

    public int helper(TreeNode node){
        if(node == null){
            return MONITORED;
        }

        int left = helper(node.left);
        int right = helper(node.right);

        if(left == NOT_MONITORED || right == NOT_MONITORED){
            count++;
            return CAMERA;
        } else if(left == CAMERA || right == CAMERA){
            return MONITORED;
        } else {
            return NOT_MONITORED;
        }
    }
}
```

**Same logic with an enum** (own solution):

```java
class Solution {
    int cnt=0;
    private enum status{
        CAMERA,
        MONITORED,
        NOTMONITORED
    }
    private status helper(TreeNode node){
        if(node==null) return status.MONITORED;
        status l=helper(node.left);
        status r=helper(node.right);
        if(l==status.NOTMONITORED || r== status.NOTMONITORED){
            cnt++;
            return status.CAMERA;
        }else if(l==status.CAMERA || r== status.CAMERA) return status.MONITORED;
        else return status.NOTMONITORED;
    }
    public int minCameraCover(TreeNode root) {
        return helper(root)==status.NOTMONITORED?cnt+1:cnt;
    }
}
```

![Dry run](svgs/cm_dry.svg)

*(Both codes tested on 1500 random trees against a tree DP that tries all three states for every node, which was itself checked against an exhaustive search on 300 small trees: all correct.)*

**Time Complexity:** `O(n)`: one postorder pass. **Space Complexity:** `O(h)` for the recursion.

![Edge cases](svgs/cmedge_cases.svg)

## Q3. Find a Corresponding Node of a Binary Tree in a Clone of That Tree (LeetCode 1379)

**Problem:** Given two binary trees `original` and `cloned` and a reference to a node `target` in the original tree. The `cloned` tree is a copy of the `original` tree. Return *a reference to the same node* in the `cloned` tree. You may not change either tree or the `target` node, and the answer must be a reference to a node in the `cloned` tree.

**Constraints:**
- The number of nodes in the tree is in the range `[1, 10^4]`.
- The values of the nodes of the tree are unique.
- `target` node is a node from the `original` tree and is not `null`.

**Follow up:** could you solve the problem if repeated values on the tree are allowed?

**Example 1:**
```
Input:  tree = [7,4,3,null,null,6,19], target = 3
Output: 3
```

**Example 2:**
```
Input:  tree = [7], target = 7
Output: 7
```

**Idea:** walk both trees **together**, the same step in each. When the node in `original` **is** `target` (compared by reference, `n1 == tar`), the node at the same place in `cloned` is the answer. Because the comparison is by reference and not by value, this also answers the follow-up: repeated values do not matter.

```java
class Solution {
    TreeNode res,tar;
    private final boolean helper(final TreeNode n1,final TreeNode n2){
        if(n1==null) return false;
        if(n1==tar){
            res=n2;
            return true;
        }
        boolean v1=helper(n1.left,n2.left);
        if(v1==true) return true;
        boolean v2=helper(n1.right,n2.right);
        if(v2==true) return true;
        return false;
    }
    public final TreeNode getTargetCopy(final TreeNode original, final TreeNode cloned, final TreeNode target) {
        res=null;
        this.tar=target;
        helper(original,cloned);
        return res;
    }
}
```

![Dry run](svgs/fc_dry.svg)

*(Tested on 1500 random trees: the returned node is in `cloned`, is not the target itself, and has the target's value.)*

**Time Complexity:** `O(n)`: each pair is visited at most once, and the search stops as soon as the target is found. **Space Complexity:** `O(h)` for the recursion.

![Edge cases](svgs/fcedge_cases.svg)

## Q4. Clone a Binary Tree with Random Pointers (GFG)

**Problem:** Given a special binary tree that has `random` pointers along with the usual `left` and `right` pointers, clone the given tree. The function `cloneTree()` takes the root and returns the root of the cloned tree. (The judge prints `1` if the tree is cloned correctly, else `0`.)

**Constraints:**
- `1 <= Number of nodes <= 100`
- `1 <= Data of a node <= 1000`

**Expected Time Complexity:** `O(N)`. **Expected Auxiliary Space:** `O(N)`.

**Example 1:**
```
Input:        6
            /   \
           3     8        random:  1 → 3,   5 → 6
          / \
         1   5
Output: 1   (the tree was cloned successfully)
```

![The question](svgs/cl_question.svg)

**Easy approach:** a `HashMap` from each original node to its copy; then `copy.random = map.get(node.random)`. That needs `O(n)` extra space.

**`O(1)` extra space (the same trick as cloning a linked list with random pointers):**
1. **createDuplicates (postorder):** put a copy `x'` as the **left child** of every node `x`: `x'.left = x.left`, `x'.right = null`, `x.left = x'`. Postorder means the children are done first, so the call does not have to step over copies.
2. **setRandoms:** now `x.left` is `x'` and `x.random.left` is `(x.random)'`, so `x'.random = x.random.left`. Recurse into `x.left.left` (the real left child, skipping the copy) and `x.right`.
3. **removeDuplicates (postorder):** take the copy out: `dup = x.left`, restore `x.left = x.left.left`, and give `dup` the copies returned by the children: `dup.left = leftDup`, `dup.right = rightDup`. Return `dup`.

A first version of step 3 set `node.left = dup.left` **after** `dup.left = leftDup`. That reads the new value and points the original at the copy `b'`, so the order matters: restore `node.left` first.

```java
class Solution{
    public Tree cloneTree(Tree tree){
        // add code here.
        createDuplicates(tree);
        setRandoms(tree);
        Tree dup = removeDuplicates(tree);
        return dup;
    }

    public void createDuplicates(Tree node){
        if(node == null){
            return;
        }

        createDuplicates(node.left);
        createDuplicates(node.right);

        Tree duplicate = new Tree(node.data);
        duplicate.left = node.left;
        duplicate.right = null;
        node.left = duplicate;
    }

    public void setRandoms(Tree orig){
        if(orig == null){
            return;
        }

        setRandoms(orig.left.left);
        setRandoms(orig.right);

        if(orig.random != null){
            orig.left.random = orig.random.left;
        }
    }

    public Tree removeDuplicates(Tree node){
        if(node == null){
            return null;      // the page has "return;" here: a compile error in a method that returns Tree
        }

        Tree leftDup = removeDuplicates(node.left.left);
        Tree rightDup = removeDuplicates(node.right);

        Tree dup = node.left;
        node.left = node.left.left;
        dup.left = leftDup;
        dup.right = rightDup;

        return dup;
    }
}
```

> **Notes:** the `removeDuplicates` written on the page had `return;` for `node == null`, which does not compile in a method that returns `Tree`. The code above uses `return null;` (no other change). An earlier `setRandoms` on the page did not check `orig.random != null`; the final version above does, so a node whose random pointer is `null` is skipped.

![Step 1 dry run](svgs/cl_dup.svg)

![Step 2 dry run](svgs/cl_rand.svg)

![Step 3 dry run](svgs/cl_split.svg)

*(Tested on 1500 random trees with random pointers: the clone has the same shape, values and random pointers, it shares no node with the original, and the original is unchanged.)*

**Time Complexity:** `O(n)`: three passes over the tree. **Space Complexity:** `O(1)` extra apart from the `O(h)` recursion stack (the `HashMap` approach needs `O(n)`). Storing the copy inside the tree itself works like hashing: the "map" from `x` to `x'` is just `x.left`.

![Edge cases](svgs/cledge_cases.svg)

