# Populating Next Right Pointers, Image Multiplication

## Q1. Populating Next Right Pointers in Each Node (LeetCode 116)

**Problem:** You are given a **perfect binary tree**: all leaves are on the same level, and every parent has two children. The node is:

```java
class Node {
    int val;
    Node left;
    Node right;
    Node next;
}
```

Populate each `next` pointer to point to its next right node. If there is no next right node, the `next` pointer should be set to `null`. Initially, all `next` pointers are `null`.

**Constraints:**
- The number of nodes in the tree is in the range `[0, 2^12 - 1]`.
- `-1000 <= Node.val <= 1000`

**Follow-up:** use only constant extra space. The recursive approach is fine: the recursion stack does not count as extra space here.

**Example 1:**
```
Input:  root = [1,2,3,4,5,6,7]
Output: [1,#,2,3,#,4,5,6,7,#]
Explanation: the output is in level order, following the next pointers;
'#' marks the end of each level.
```

**Example 2:**
```
Input:  root = []
Output: []
```

![The question](svgs/p1_question.svg)

### Approach 1: level order (BFS), O(n) space

Take the nodes out of the queue one level at a time. The first node of the level is `prev`. Each next node of the same level is `curr`: `prev.next = curr`, then `prev = curr`. The last node of a level keeps `next = null`. This works for any tree, but the queue holds a whole level, so it is not constant space.

```java
class Solution {
    public Node connect(Node root) {
        if(root==null) return root;
        LinkedList<Node>q=new LinkedList<>();
        q.addLast(root);
        while(q.size()>0){
            int sz=q.size()-1;
            Node prev=q.removeFirst();
            if(prev.left!=null) q.addLast(prev.left);
            if(prev.right!=null) q.addLast(prev.right);
            Node curr=null;
            while(sz-->0){
                curr=q.removeFirst();
                prev.next=curr;
                prev=curr;
                if(curr.left!=null) q.addLast(curr.left);
                if(curr.right!=null) q.addLast(curr.right);
            }
        }
        return root;
    }
}
```

![BFS dry run](svgs/p1_bfs.svg)

### Approach 2: recursion, no queue

Because the tree is perfect, every node except a leaf has **both** children. A node links its own children:
- `node.left.next = node.right` (the two children are neighbours);
- if `node.next != null`, then `node.right.next = node.next.left` (the right child's neighbour is the first child of the node to the right).

The recursion is preorder, so when a node is visited, its own `next` was already set by its parent.

```java
class Solution {
    private void connectHelper(Node node){
        if(node.left==null && node.right==null) return;
        node.left.next=node.right;
        if(node.next!=null) {
            node.right.next=node.next.left;
        }
        connectHelper(node.left);
        connectHelper(node.right);
    }
    public Node connect(Node root) {
        if(root==null) return root;
        connectHelper(root);
        return root;
    }
}
```

![Recursive dry run](svgs/p1_rec.svg)

### Approach 3: iterative, O(1) space

The same two rules, but walking with pointers: `p1` is the leftmost node of a level, and `p2` walks that level using the `next` pointers that are already set. When `p2` falls off the end, go down: `p1 = p1.left`.

```java
class Solution {
    public Node connect(Node root) {
        Node p1 = root;

        while(p1 != null){
            Node p2 = p1;

            while(p2 != null){
                if(p2.left != null){
                    p2.left.next = p2.right;
                }

                if(p2.right != null && p2.next != null){
                    p2.right.next = p2.next.left;
                }

                p2 = p2.next;
            }

            p1 = p1.left;
        }

        return root;
    }
}
```

![Iterative dry run](svgs/p1_iter.svg)

**Time Complexity:** `O(n)` for all three: each node is linked once.
**Space Complexity:** Approach 1 `O(n)` (the queue holds up to one level, about n/2 nodes); Approach 2 `O(log n)` recursion stack (the tree is perfect, so the height is log n); Approach 3 `O(1)`.

*(Tested against a brute force on 400 random perfect trees plus the empty tree: all three approaches correct.)*

![Edge cases](svgs/p1edge_cases.svg)

## Q2. Populating Next Right Pointers in Each Node II (LeetCode 117)

**Problem:** The same as Q1, but the tree is **any** binary tree (not perfect). Populate each `next` pointer to point to its next right node; if there is none, it stays `null`.

**Constraints:**
- The number of nodes in the tree is in the range `[0, 6000]`.
- `-100 <= Node.val <= 100`

**Follow-up:** use only constant extra space (the recursion stack does not count).

**Example 1:**
```
Input:  root = [1,2,3,4,5,null,7]
Output: [1,#,2,3,#,4,5,7,#]
```

**Example 2:**
```
Input:  root = []
Output: []
```

![The question](svgs/p2_question.svg)

Now a node may have one child or none, so `node.next.left` may not exist. The neighbour of a child has to be **searched**: walk along `node.next, node.next.next, …` and take the first child found.

### Approach 1: level order (BFS)

The BFS code of Q1 does not use the perfect-tree property, so it works here unchanged. *(Tested: 1501/1501 correct on random trees.)*

### Approach 2: recursion with a search to the right

`connectNodes(tobeConnected, node)` walks from `node.next` to the right and links `tobeConnected` to the first child it finds.

```java
class Solution {
    private void connectNodes(Node tobeConnected,Node node){
        Node curr=node.next;
        while(curr!=null){
            if(curr.left!=null){
                tobeConnected.next=curr.left;
                break;
            }
            else if(curr.right!=null){
                tobeConnected.next=curr.right;
                break;
            }
            curr=curr.next;
        }
    }
    private void connectHelper(Node node){
        if(node==null) return;
        if(node.left==null && node.right==null) return;
        if(node.left!=null &&node.right!=null)
            node.left.next=node.right;
        if(node.right==null){
            connectNodes(node.left,node);
        }
        if(node.right!=null && node.next!=null) {
            connectNodes(node.right,node);

        }
        connectHelper(node.left);
        connectHelper(node.right);
    }
    public Node connect(Node root) {
        if(root==null) return root;
        connectHelper(root);
        return root;
    }
}
```

> **Bug note (code unchanged):** this version fails LeetCode's test `[2,1,3,0,7,9,1,2,null,1,0,null,null,8,8,null,null,null,null,7]`: it outputs `[2,#,1,3,#,0,7,9,1,#,2,1,0,#,7,#]`, and the `8, 8` are missing. The recursion goes **left first**. While the left subtree is being linked, the `next` pointers on the right side of the same level are not set yet, so the search to the right stops too early. Tested against a brute force: **710 of 1501** random trees correct.

![Why the left-first recursion fails](svgs/p2_bug.svg)

**Fix (added):** recurse into the **right** subtree first. Then all the `next` pointers to the right are ready before a node searches along them. Only the order of the last two calls changes:

```java
class Solution {
    private void connectNodes(Node tobeConnected,Node node){
        Node curr=node.next;
        while(curr!=null){
            if(curr.left!=null){
                tobeConnected.next=curr.left;
                break;
            }
            else if(curr.right!=null){
                tobeConnected.next=curr.right;
                break;
            }
            curr=curr.next;
        }
    }
    private void connectHelper(Node node){
        if(node==null) return;
        if(node.left==null && node.right==null) return;
        if(node.left!=null &&node.right!=null)
            node.left.next=node.right;
        if(node.right==null){
            connectNodes(node.left,node);
        }
        if(node.right!=null && node.next!=null) {
            connectNodes(node.right,node);

        }
        connectHelper(node.right);   // right subtree FIRST: the next pointers on the right must exist
        connectHelper(node.left);
    }
    public Node connect(Node root) {
        if(root==null) return root;
        connectHelper(root);
        return root;
    }
}
```

*(Tested: 1501/1501 correct.)*

![Fixed recursion dry run](svgs/p2_fix.svg)

### Approach 3: dummy node, O(1) space *(added)*

Walk the current level with `next` (it is already linked), and build the next level behind a dummy node: every child found is appended at `tail`. Then `head = dummy.next` is the first node of the next level.

```java
class Solution {
    public Node connect(Node root) {
        Node head = root;                     // first node of the current level
        while (head != null) {
            Node dummy = new Node(0);         // dummy start of the next level
            Node tail = dummy;
            for (Node cur = head; cur != null; cur = cur.next) {   // walk the current level
                if (cur.left != null)  { tail.next = cur.left;  tail = tail.next; }
                if (cur.right != null) { tail.next = cur.right; tail = tail.next; }
            }
            head = dummy.next;                // go down one level
        }
        return root;
    }
}
```

*(Tested: 1501/1501 correct.)*

![Dummy node dry run](svgs/p2_dummy.svg)

**Time Complexity:** `O(n)` for BFS and the dummy-node walk. The recursive search can walk along a level many times: `O(n^2)` in the worst case (long rows of nodes without children), `O(n)` on usual trees.
**Space Complexity:** BFS `O(n)`; recursion `O(h)` stack; dummy node `O(1)`.

![Edge cases](svgs/p2edge_cases.svg)

## Q3. Image Multiplication (GFG)

**Problem:** You are given a binary tree. Find the sum of the product of each node and its **mirror image** (the node at the mirror position in the opposite subtree of the root). Don't take a pair into account more than once. The root is the mirror image of itself. The answer may be very large: return it modulo `10^9 + 7`.

**Constraints:**
- `1 <= Number of nodes <= 10^5`
- `1 <= Data of a node <= 10^5`

**Expected Time Complexity:** `O(Number of nodes)`. **Expected Auxiliary Space:** `O(Height of the tree)`.

**Example 1:**
```
Input:
      4
    /   \
   5     6
Output: 46
Explanation: (4*4) + (5*6) = 46
```

**Example 2:**
```
Input:
              1
           /     \
          3       2
         / \     / \
        7   6   5   4
       / \   \ / \   \
      11 10  15 9 8   12
Output: 332
Explanation: (1*1) + (3*2) + (7*4) + (6*5) + (11*12) + (15*9) = 332
```

![The question](svgs/im_question.svg)

**Idea:** the root pairs with itself: add `root × root`. Then walk the two halves together: `helper(n1, n2)` adds `n1 × n2`, and the mirror of `n1.left` is `n2.right` (and the mirror of `n1.right` is `n2.left`). If either side is `null`, the pair does not exist: return.

**Modulo:** do not write `ans += (a * b) % MOD`, because `ans` itself can grow past `MOD`. Use `ans = (ans + a * b) % MOD`, from `(a + b) % M = ((a % M) + (b % M)) % M` and `(a × b) % M = ((a % M) × (b % M)) % M`.

```java
class Solution {
    long ans=0;
    long MOD=(int)(1e9+7);
    public long imgMultiply(Node root)
    {
        // code here
        if(root==null) return ans;
        ans+=(root.data*root.data)%MOD;
        helper(root.left,root.right);
        return ans;
    }
    public void helper(Node n1,Node n2){
        if(n1==null|| n2==null) return;
        ans=(ans+n1.data*n2.data)%MOD;
        helper(n1.left,n2.right);
        helper(n1.right,n2.left);
    }
}
```

> **Bug note (code unchanged):** `root.data * root.data` and `n1.data * n2.data` multiply two `int`s, so the product overflows when it passes `2^31 - 1` (for example `46341 × 46341`), before it is stored in the `long`. The values here go up to `10^5`. Tested against a brute force: correct on 1500/1500 trees with values up to 1000, but only **197/1500** with values up to `10^5`. Casting one side to `long` fixes it *(tested: 1500/1500)*:

```java
class Solution {
    long ans=0;
    long MOD=(int)(1e9+7);
    public long imgMultiply(Node root)
    {
        // code here
        if(root==null) return ans;
        ans+=((long)root.data*root.data)%MOD;      // (long): int × int overflows
        helper(root.left,root.right);
        return ans;
    }
    public void helper(Node n1,Node n2){
        if(n1==null|| n2==null) return;
        ans=(ans+(long)n1.data*n2.data)%MOD;
        helper(n1.left,n2.right);
        helper(n1.right,n2.left);
    }
}
```

![Dry run](svgs/im_dry.svg)

**A wrong version:** this code starts with `imageMultiplication(root, root)`. The pair (left, right) is visited **and** (right, left) as well, so every pair except the root is added twice. Example 1 gives `16 + 30 + 30 = 76` instead of `46`. *(Tested: wrong on 1341 of 1500 random trees. Shown with `static` removed from `imageMultiplication`, because a static method cannot use the instance field `ans`.)*

```java
class Solution {
    long MOD = 1000000007;
    long ans= 0L;
    public long imgMultiply(Node root){
    // {  ans = 0;
        imageMultiplication(root,root);
        return (ans%MOD);
    }
    // static long ans =0;
    public void imageMultiplication(Node n1, Node n2){
        if(n1==null||n2==null)return ;

        ans=(ans+n1.data*n2.data)%MOD;

        if(n1.left!=null&&n2.right!=null){
            imageMultiplication(n1.left,n2.right);
        }
        if(n1.right!=null&&n2.left!=null){
            imageMultiplication(n1.right,n2.left);
        }
    }
}
```

![Why pairs are counted twice](svgs/im_double.svg)

**Time Complexity:** `O(n)`: each mirror pair is visited once, and only half of the tree is walked as `n1`.
**Space Complexity:** `O(h)` for the recursion stack.

![Edge cases](svgs/imedge_cases.svg)

