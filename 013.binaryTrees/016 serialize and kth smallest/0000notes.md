# Serialize / Deserialize, Longest Univalue Path

## Q1. Serialize and Deserialize Binary Tree (LeetCode 297)

**Problem:** Serialization is the process of converting a data structure or object into a sequence of bits so that it can be stored in a file or memory buffer, or transmitted across a network connection link to be reconstructed later in the same or another computer environment.

Design an algorithm to serialize and deserialize a binary tree. There is no restriction on how your serialization/deserialization algorithm should work. You just need to ensure that a binary tree can be serialized to a string and this string can be deserialized to the original tree structure.

**Clarification:** The input/output format is the same as how LeetCode serializes a binary tree. You do not necessarily need to follow this format, so please be creative and come up with different approaches yourself.

**Constraints:**
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`

**Example 1:**
```
Input: root = [1,2,3,null,null,4,5]
Output: [1,2,3,null,null,4,5]
```
```
        1
      /   \
     2     3
          / \
         4   5
```

**Example 2:**
```
Input: root = []
Output: []
```

![The question](svgs/s1_question.svg)

**The core idea:** convert the tree to a string in preorder (`Node -> Left -> Right`), writing a marker (here `.`) wherever a child is missing. Preorder writes a root before its children, and the marker says exactly where a subtree ends, so this one string is enough to rebuild the exact shape. No separate size or shape information is needed.

![Serialize dry run](svgs/s1_ser.svg)

### Approach 1: recursive serialize + iterative deserialize

A **recursive** serialize (short to write) with an **iterative**, stack-based deserialize. The deserialize keeps `(node, state)` pairs on a stack: state 0 reads the left child's token, state 1 reads the right child's token, state 2 pops.

```java
class Codec {
    private class Pair {
        TreeNode node;
        int state;
    }

    // Encodes a tree to a single string.
    public String serialize(TreeNode root) {
        if (root == null) {
            return "";
        }
        StringBuilder sb = new StringBuilder();
        helper(root, sb);
        return sb.toString();
    }

    void helper(TreeNode node, StringBuilder sb) {
        if (node == null) {
            sb.append(".");
            sb.append(" ");
            return;
        }
        sb.append(node.val);
        sb.append(" ");
        helper(node.left, sb);
        helper(node.right, sb);
    }

    // Decodes your encoded data to tree.
    public TreeNode deserialize(String data) {
        if (data.length() == 0) {
            return null;
        }
        String[] darray = data.split(" ");
        Stack<Pair> st = new Stack<>();
        Pair rootp = new Pair();
        rootp.node = new TreeNode(Integer.parseInt(darray[0]));
        st.push(rootp);
        int idx = 0;
        while (st.size() > 0) {
            Pair pair = st.peek();
            if (pair.state == 0) {
                idx++;
                pair.state++;
                if (darray[idx].equals(".") == false) {
                    Pair leftp = new Pair();
                    leftp.node = new TreeNode(Integer.parseInt(darray[idx]));
                    pair.node.left = leftp.node;
                    st.push(leftp);
                }
            } else if (pair.state == 1) {
                idx++;
                pair.state++;
                if (darray[idx].equals(".") == false) {
                    Pair rightp = new Pair();
                    rightp.node = new TreeNode(Integer.parseInt(darray[idx]));
                    pair.node.right = rightp.node;
                    st.push(rightp);
                }
            } else {
                st.pop();
            }
        }
        return rootp.node;
    }
}
```

### Approach 2: iterative serialize + recursive deserialize

The serialize walks the tree with a stack of `(node, state)` pairs: state 0 handles the left child, state 1 the right child, state 2 pops. It writes exactly the same preorder string as the recursive version. The deserialize reads one token per call: a value makes a node and builds its left, then its right subtree; a `.` returns `null`.

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode(int x) { val = x; }
 * }
 */
class Codec {

    private class Pair{
        TreeNode node;
        int state;
        Pair(TreeNode node,int state){
            this.node=node;
            this.state=state;
        }
    }
    public String serialize(TreeNode root) {
        if (root==null) return "";
        StringBuilder sb=new StringBuilder();
        LinkedList<Pair>stk=new LinkedList<>();
        stk.addFirst(new Pair(root,0));
        sb.append(root.val+" ");
        while(stk.size()>0){
            Pair p=stk.getFirst();
            if(p.state==0){
                if(p.node.left!=null){
                    stk.addFirst(new Pair(p.node.left,0));
                    sb.append(p.node.left.val+" ");
                }else sb.append(". ");
                p.state=1;
            }else if(p.state==1){
                if(p.node.right!=null){
                    stk.addFirst(new Pair(p.node.right,0));
                    sb.append(p.node.right.val+" ");
                }else sb.append(". ");                
                p.state=2;
            }else stk.removeFirst();
        }
        return sb.toString();
    }

    // Decodes your encoded data to tree.
    TreeNode helper(String[] data,int[] idx){
        
        if(idx[0]==data.length-1){
            if(data[idx[0]].equals(".")) return null;
            else new TreeNode(Integer.parseInt(data[idx[0]]));
        }
        String s=data[idx[0]];
        idx[0]++;
        if(s.equals(".")==false) {
            TreeNode node=new TreeNode(Integer.parseInt(s));
            node.left=helper(data,idx);
            node.right=helper(data,idx);
            return node;
        }
        
        return null;
    }
    public TreeNode deserialize(String data) {
        if(data.length()==0) return null;
        String[] str=data.split(" ");
        int[] idx=new int[1];
        return helper(str,idx);
    }
}

// Your Codec object will be instantiated and called as such:
// Codec ser = new Codec();
// Codec deser = new Codec();
// TreeNode ans = deser.deserialize(ser.serialize(root));
```

> **Note (code unchanged):** in `helper`, the line `else new TreeNode(Integer.parseInt(data[idx[0]]));` creates a node and throws it away (a `return` is missing). It does no harm: the code below it handles the last token correctly anyway, so the whole `if` block can be deleted.

![Iterative serialize dry run](svgs/s1_state.svg)

![Deserialize dry run](svgs/s1_deser.svg)

*(All four codecs in this question were tested on 1501 random trees, plus the empty tree: `deserialize(serialize(t))` gives back the same tree every time.)*

**Time Complexity: `O(n)`** for both directions in Approaches 1 and 2: every node is pushed/popped or read a constant number of times. **Space Complexity: `O(n)`** for the string and token array, plus `O(h)` for the stack or the recursion.

### Approach 3: recursion in both directions (DFS)

```java
class Codec {
    // --- SERIALIZE (Recursion) ---
    // Simple Preorder Traversal
    public String serialize(TreeNode root) {
        if (root == null) return "null,";
        // Root -> Left -> Right
        return root.val + "," + serialize(root.left) + serialize(root.right);
    }

    // --- DESERIALIZE (Recursion) ---
    public TreeNode deserialize(String data) {
        LinkedList<String> q = new LinkedList<>();
        // Split string by ',' and put all tokens in a queue
        for (String s : data.split(",")) {
            q.addLast(s);
        }
        return helper(q);
    }

    // Helper Function that does the actual recursion
    TreeNode helper(LinkedList<String> q) {
        String s = q.removeFirst();

        // Base Case: If marker is "null", return null
        if (s.equals("null")) return null;

        // Create Node
        TreeNode node = new TreeNode(Integer.parseInt(s));

        // Recursion Magic:
        // The very next items in the queue are GUARANTEED to be
        // the Left Subtree (because we serialized in Preorder).
        node.left = helper(q);

        // After Left is done, the next items are the Right Subtree.
        node.right = helper(q);

        return node;
    }
}
```

**Why DFS is easier here:**
* **No parent queue:** in BFS you have to track which parent the next child belongs to.
* **Automatic state:** the recursion remembers "I am building the left child of node 5". When `helper(q)` returns, the next line builds the right child.

**Time Complexity:** the reading side is `O(n)`. The writing side `root.val + "," + serialize(root.left) + serialize(root.right)` builds a new string at every node, copying everything below it, so it is `O(n · h)`: `O(n log n)` for a balanced tree, `O(n^2)` for a skewed one. Passing one `StringBuilder` down (as in Approach 1) makes it `O(n)`. **Space Complexity:** `O(n)` for the token queue, plus `O(h)` recursion.

### Approach 4: level order (BFS), no recursion

```java
class Codec {
    public String serialize(TreeNode root) {
        if (root == null) return "null";
        LinkedList<TreeNode> q = new LinkedList<>();
        q.addLast(root);
        StringBuilder res = new StringBuilder();
        while (!q.isEmpty()) {
            TreeNode node = q.removeFirst();
            if (node != null) {
                res.append(node.val).append(",");
                q.addLast(node.left);
                q.addLast(node.right);
            } else {
                res.append("null,");
            }
        }
        return res.toString();
    }

    public TreeNode deserialize(String data) {
        if (data.equals("null")) return null;
        String[] tokens = data.split(",");
        int i = 0;
        TreeNode root = new TreeNode(Integer.parseInt(tokens[i++]));
        LinkedList<TreeNode> q = new LinkedList<>();
        q.addLast(root);
        while (!q.isEmpty()) {
            TreeNode node = q.removeFirst();
            if (i >= tokens.length) break;
            if (!tokens[i].equals("null")) {
                node.left = new TreeNode(Integer.parseInt(tokens[i]));
                q.addLast(node.left);
            }
            i++;
            if (i >= tokens.length) break;
            if (!tokens[i].equals("null")) {
                node.right = new TreeNode(Integer.parseInt(tokens[i]));
                q.addLast(node.right);
            }
            i++;
        }
        return root;
    }
}
```

![BFS serialize dry run](svgs/s1_bfs.svg)

**Time Complexity: `O(n)`** for both directions: every node is enqueued and dequeued once. **Space Complexity: `O(n)`** for the string and tokens; the queue holds at most one level (`O(w)`, `w` = the width of the tree), and it lives on the heap, not the call stack.

### Recursion depth: can 10^4 nodes overflow the stack?

Yes, for a skewed tree. A tree with `10^4` nodes in a chain makes the recursion `10^4` calls deep, and every call is a frame on the **call stack**, which is small (Java's default thread stack is about 512 KB to 1 MB). The BFS version keeps its nodes in a queue on the **heap**, which is limited only by RAM.

**Tested** on a chain of `10^4` nodes with Java's default stack:
* Approach 1 (recursive serialize): `StackOverflowError`.
* Approach 2 (recursive deserialize): `StackOverflowError`.
* Approach 3 (both recursive): `StackOverflowError`.
* Approach 4 (BFS): works.

LeetCode usually runs with a bigger stack, so the recursive versions are still accepted there.

| | DFS (recursion) | BFS (queue) |
| :--- | :--- | :--- |
| **Memory lives on** | the call stack (small) | the heap (large) |
| **Dangerous case** | deep, skewed trees (depth `n`) | very wide trees (width about `n / 2`), still small on the heap |
| **Failure mode** | `StackOverflowError` | `OutOfMemoryError`, only for huge inputs |

**In short:** DFS is shorter and is the usual interview answer. If the interviewer asks "what if the tree is very deep?", switch to BFS (or an iterative stack).

![Recursion depth vs queue width](svgs/s1_stack.svg)

![Edge cases](svgs/s1edge_cases.svg)

## Q2. Longest Univalue Path (LeetCode 687)

**Problem:** Given the `root` of a binary tree, return *the length of the longest path, where each node in the path has the same value*. This path may or may not pass through the root.

**The length of the path** between two nodes is represented by the number of edges between them.

**Example 1:**
```
Input: root = [5,4,5,1,1,null,5]
Output: 2
Explanation: The shown image shows that the longest path of the same value (i.e. 5).
```
```
        5
      /   \
     4     5
    / \     \
   1   1     5
```

**Example 2:**
```
Input: root = [1,4,5,4,4,null,5]
Output: 2
Explanation: The shown image shows that the longest path of the same value (i.e. 4).
```
```
        1
      /   \
     4     5
    / \     \
   4   4     5
```

**Constraints:**
- The number of nodes in the tree is in the range `[0, 10^4]`.
- `-1000 <= Node.val <= 1000`
- The depth of the tree will not exceed `1000`.

![The question](svgs/lu_question.svg)

**The idea:** we want the path where all node values are identical, so at any given node, ask: "what's the longest same-value path that extends *downward* from me, going only through my left child?" and the same question going only through my right child. If the left child's value matches this node's own value, the left-extension is `1 + (whatever the left child itself could extend)` — otherwise, going that way breaks the matching-value chain, so the left-extension is `0` (same reasoning for the right side). Every node then checks: does the path that goes *through* me (left-extension + right-extension) beat the best path found so far anywhere in the tree? That "best found so far" is a single running value tracked across the whole recursion, since the actual best univalue path doesn't have to pass through the root — it can be hiding entirely inside some subtree. Whatever a node ultimately hands back up to its own parent, though, can only be *one* of its two extensions (`max(leftExtension, rightExtension)`), since a path handed upward has to continue in a single direction, not branch both ways.

**A neat implementation trick:** rather than tracking the two extensions (edge-counts) directly, it's convenient to have the helper function count **nodes** instead of edges along the way (so a single node "on its own" reports a count of `1`), and only convert to the requested edge-count once, right at the very end (`answer = nodeCount - 1`). To make the very first (root) call always report its true self-extension regardless of any "parent value" to match against, an out-of-range sentinel value (`-1001`, since the constraints guarantee real values stay within `[-1000, 1000]`) is passed in for that initial call only, meaning "don't filter by any parent value here."

**Java:**
```java
class Solution {
    int len;
    private int helper(TreeNode node, int val) {
        if (node == null) return 0;
        int lx = helper(node.left, node.val);
        int rx = helper(node.right, node.val);
        int mxVal = Math.max(lx, rx) + 1;
        len = Math.max(len, lx + rx + 1);
        if (val != -1001) {
            if (node.val != val) return 0;
            else return mxVal;
        }
        return mxVal;
    }
    public int longestUnivaluePath(TreeNode root) {
        if (root == null) return 0;
        len = 0;
        helper(root, -1001);
        return len - 1;
    }
}
```

Walking through why this works: `lx` is the recursive call on `node.left`, but passing `node.val` (not the caller's own filter) — so `lx` answers "assuming I only care about paths matching *this* node's value, how many nodes can I extend through `node.left`?" If `node.left`'s own value doesn't match, that call immediately returns `0` (killing that branch), otherwise it returns its own `mxVal` (its longest self-extension, computed unconditionally on the way down). `len` is updated **unconditionally**, on every single call, using this node's own `lx + rx + 1` — the node-count of the longest same-value path *centered at this node* — regardless of whether the node's value happens to match what its own parent wanted. Only the **return value** (what the parent gets to use) is filtered by the `val` parameter.

**Dry run** on Example 1 (`root = [5,4,5,1,1,null,5]`, tree `5(4(1,1), 5(null,5))`), with the code's node counts (`len` is in nodes):
- Leaves `1`, `1`: `lx = rx = 0`, `len = 1`. Their value is not `4`, so each returns `0` to node `4`.
- Node `4`: `lx = rx = 0`, `len` stays `1`. `4` is not `5`, so it returns `0` to the root.
- Leaf `5` (bottom right): `len` stays `1`; it matches its parent `5`, so it returns `1`.
- Node `5` (right child of the root): `lx = 0`, `rx = 1`, so `len = max(1, 0 + 1 + 1) = 2`; it matches the root, so it returns `2`.
- Root `5`: `lx = 0` (from `4`), `rx = 2`, so `len = max(2, 0 + 2 + 1) = 3`.

**Final answer:** `len - 1 = 3 - 1 = 2` edges (the path `root(5) → right(5) → right.right(5)`).

**Long dry run** on a 10-node tree where the best path goes through the root:

![Dry run](svgs/lu_dry.svg)

*(Tested against a brute force (diameter of each same-value component) on 1501 random trees with values 0 to 2: all correct.)*

**Time Complexity: `O(n)`**: one postorder pass, `O(1)` work per node. **Space Complexity: `O(h)`**: only the recursion stack (`h` = height; at most 1000 here by the constraints).

![Edge cases](svgs/luedge_cases.svg)

