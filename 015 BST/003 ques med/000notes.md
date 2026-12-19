# BST: medium questions

| Q | Question | Main idea |
| :-- | :-- | :-- |
| 1 | [Is the tree a BST?](#q1-check-if-a-tree-is-a-bst) | range (min, max), or inorder must be increasing |
| 2 | [Build a BST from its preorder](#q2-build-a-bst-from-its-preorder) | one shared index and a range |
| 3 | [Build a BST from its postorder](#q3-build-a-bst-from-its-postorder) | read from the back, right side first |
| 4 | [Closest element](#q4-closest-element-in-a-bst) | only the search path matters |
| 5 | [Delete a node](#q5-delete-a-node-in-a-bst) | copy the largest value of the left side |
| 6 | [k-th smallest with O(1) space](#q6-k-th-smallest-element-with-o1-space) | Morris traversal with a counter |
| 7 | [BST to greater tree](#q7-convert-a-bst-to-a-greater-tree) | reverse inorder with a running sum |

$N$ is the number of nodes and $H$ is the height: $H = O(\log N)$ in a balanced tree, $H = O(N)$ in a chain.

Node in the Java codes, if nothing else is written:

```java
class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode() {}
    TreeNode(int val) { this.val = val; }
    TreeNode(int val, TreeNode left, TreeNode right) {
        this.val = val;
        this.left = left;
        this.right = right;
    }
}
```

---

# Q1 Check if a tree is a BST

(LeetCode 98)

### Problem statement

Given the root node of a binary tree, return `true` if the tree is a **binary search tree (BST)**, otherwise return `false`.

A valid BST is defined as follows:

- The **left subtree** of a node contains only nodes with keys **strictly less than** the node's key.
- The **right subtree** of a node contains only nodes with keys **strictly greater than** the node's key.
- Both subtrees must also be binary search trees.

### Constraints

- The number of nodes is in the range $[1, 10^4]$.
- $-2^{31} \leq$ `Node.val` $\leq 2^{31} - 1$

### Examples

```text
Input:  root = [5, 3, 6, 2, 4, null, 7]
Output: true
Explanation: for every node, all nodes on the left are smaller and all nodes on the right are larger.

Input:  root = [5, 3, 6, 4, 2, null, 7]
Output: false
Explanation: 4 is the left child of 3, but 4 > 3. Also 2 is the right child of 3, but 2 < 3.
```

![Validate BST question](svgs/vb_question.svg)

### Wrong code: compare only with the children

```cpp
class Solution {
   public:
    bool isBST(TreeNode* root) {
        if (root == nullptr) return true;
        if (root->left != nullptr && root->data <= root->left->data) return false;
		if (root->right != nullptr && root->data >= root->right->data) return false;
		return isBST(root->left) & isBST(root->right);
		 }
};
```

It fails for `root = [5, 1, 8, null, null, 3, 9]`. Node 3 is in the right subtree of 5, so it must be larger than 5. The code never compares 3 with 5.

![Dry run of the wrong code](svgs/vb_dry_wrong.svg)

### Approach 1: range (min, max)

1. The root can have any value: `(-infinity, +infinity)`.
2. Going to the **left child**, the maximum becomes the value of the current node.
3. Going to the **right child**, the minimum becomes the value of the current node.

![Why a range works](svgs/vb_logic.svg)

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
    bool helper(TreeNode* node, long long min, long long max) {
        if (node == nullptr) return true;
        if (node->data <= min || node->data >= max) return false;
        return helper(node->left, min, node->data) &
               helper(node->right, node->data, max);
    }

   public:
    bool isBST(TreeNode* root) {
        if (root == nullptr) return true;
        return helper(root, LLONG_MIN, LLONG_MAX);
    }
};
```

The limits are `long long` because a node can have the value `INT_MIN` or `INT_MAX` itself.

> `&` always evaluates both sides. With `&&` the right side is skipped when the left side is already `false`. The result is the same, but `&&` can stop earlier.

![Dry run, range](svgs/vb_dry_range.svg)

### Approach 2: Morris traversal

The inorder of a BST must be strictly increasing. Morris traversal gives the inorder without a stack.

```java
class Solution {
    public TreeNode rightmost(TreeNode node,TreeNode curr){
        while(node.right!=null&&node.right!=curr){
            node=node.right;
        }
        return node;
    }
 
    public boolean isValidBST(TreeNode root) {
        TreeNode curr=root;
        TreeNode prev=null;
        while(curr!=null){
            TreeNode left=curr.left;
            if(left==null){
                if(prev!=null&&prev.val>=curr.val) return false;
                prev=curr;
                curr=curr.right;
            }
            else{
                TreeNode rmn=rightmost(left,curr);
                if(rmn.right==null){
                    rmn.right=curr;
                    curr=curr.left;
                }
                else{
                    rmn.right=null;
                    if(prev.val>=curr.val) return false;
                    prev=curr;
                    curr=curr.right;
                }
            
            }
            
        }
        return true;
        
    }
}
```

> **Careful:** `return false` in the middle of the walk can leave threads in the tree, and then the tree contains a cycle. The answer is correct, but the tree must not be used afterwards. To avoid this, store the result in a variable and finish the loop.

![Dry run, Morris](svgs/vb_dry_morris.svg)

### Approach 3: BST iterator

The same inorder check with an explicit stack.

```cpp
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 *     int val;
 *     TreeNode *left;
 *     TreeNode *right;
 *     TreeNode() : val(0), left(nullptr), right(nullptr) {}
 *     TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
 *     TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
 * };
 */
 class BSTIterator {
    stack<TreeNode*> st;
    bool reverse;
    
    // Helper function to push all left or right nodes
    void pushAll(TreeNode* node) {
        while (node != nullptr) {
            st.push(node);
            node = (reverse) ? node->right : node->left;
        }
    }
    
public:
    BSTIterator(TreeNode* root, bool isReverse) : reverse(isReverse) {
        pushAll(root);
    }
    
    // Check if there are more elements in the BST
    bool hasNext() {
        return !st.empty();
    }
    
    // Get the next element in the inorder or reverse inorder traversal
   TreeNode* next() {
        TreeNode* node = st.top();
        st.pop();
        if (!reverse) pushAll(node->right);
        else pushAll(node->left);
        return node;
    }
};
class Solution {
    
public:
    bool isValidBST(TreeNode* root) {
        if(root==nullptr) return true;
        BSTIterator it=BSTIterator(root,false);
        TreeNode* prev=it.next();
        while(it.hasNext()){
            TreeNode * curr=it.next();
            if(prev->val> curr->val) return false;
            prev=curr;
        }
        return true;
    }
};
```

> **Bug:** equal values are not allowed in a BST, but `prev->val > curr->val` lets them pass. For `[2, 2, 2]` it returns `true`, and the correct answer is `false`. The check must be `prev->val >= curr->val`.

![Dry run, BST iterator](svgs/vb_dry_iterator.svg)

### Comparison

| Approach | Logic | Time | Space | Note |
| :-- | :-- | :-- | :-- | :-- |
| Recursive | passes a range (min, max) | $O(N)$ | $O(H)$ | the standard answer |
| BST iterator | inorder with a stack | $O(N)$ | $O(H)$ | easy to read, can stop early |
| Morris traversal | inorder with threads | $O(N)$ | $O(1)$ | changes the tree while it runs |

**In an interview:** write the iterator or the range solution. Both avoid the "grandparent" bug of the wrong code. Then mention Morris traversal:

> "If memory is very limited and only one thread uses the tree, I could use Morris traversal. It needs constant extra space, but it changes the tree temporarily."

### Edge cases

![Validate BST edge cases](svgs/vbedge_cases.svg)

---

# Q2 Build a BST from its preorder

(LeetCode 1008)

### Problem statement

Given an array of integers `preorder`, which is the **preorder traversal** of a BST, construct the tree and return its root. It is guaranteed that a BST exists for the given input.

In a BST, any descendant of `Node.left` has a value strictly less than `Node.val`, and any descendant of `Node.right` has a value strictly greater than `Node.val`. A preorder traversal visits the node first, then `Node.left`, then `Node.right`.

### Constraints

- $1 \leq$ `preorder.length` $\leq 100$
- $1 \leq$ `preorder[i]` $\leq 1000$
- All the values of `preorder` are unique.

### Examples

```text
Input:  preorder = [8, 5, 1, 7, 10, 12]
Output: [8, 5, 10, 1, 7, null, 12]

Input:  preorder = [1, 3]
Output: [1, null, 3]
```

![Build from preorder question](svgs/pr_question.svg)

### First idea: sort it

Copy the preorder array and sort it. The sorted array is the inorder, and a tree can be built from preorder and inorder. This costs $O(N \log N)$ for the sort and $O(N)$ extra space. The goal is to use only the preorder.

### Approach 1: search the first larger value, O(N²)

`pre[st]` is the root. Everything up to the first larger value belongs to the left subtree, the rest to the right subtree.

For `8, 5, 1, 7, 10, 12`:

- 8 is the node, `5, 1, 7` is the left part, `10, 12` is the right part
- in `5, 1, 7`: 5 is the node, 1 is left, 7 is right because 7 > 5
- in `10, 12`: 10 is the node, there is no left part because 12 > 10, and 12 is right

```java
class Solution {
    private TreeNode construct(int[] pre,int st,int ed){
        if(st==ed) return new TreeNode(pre[st]);
        TreeNode node=new TreeNode(pre[st]);
        int rtSt=ed+1;
        for(int i=st+1;i<=ed;i++){
            if(pre[i]>pre[st]){
                rtSt=i;
                break;
            }
        }
        if(rtSt!=st+1) node.left=construct(pre,st+1,rtSt-1);
        if(rtSt!=ed+1) node.right=construct(pre,rtSt,ed);
        return node;
    }
    public TreeNode bstFromPreorder(int[] preorder) {
        return construct(preorder,0,preorder.length-1);
    }
}
```

![Dry run, search the first larger value](svgs/pr_dry_loop.svg)

The loop runs in every call, so the worst case (a decreasing array) is $O(N^2)$.

### Approach 2: range, first try (wrong)

Idea: walk through the array and give every position a range `(lLimit, rLimit)`. A value becomes a node only if it fits.

```java
class Solution {
    private TreeNode construct(int[] pre,int i,int lLimit,int rLimit){
        if(i>pre.length-1) return null;
        TreeNode node=null;
        if(pre[i]>lLimit && pre[i]<rLimit) {
            node=new TreeNode(pre[i]);
            node.left=construct(pre,i+1,lLimit,node.val);
            node.right=construct(pre,i+1,node.val,rLimit);
        }
        return node;
    }
    public TreeNode bstFromPreorder(int[] preorder) {
        return construct(preorder,0,Integer.MIN_VALUE,Integer.MAX_VALUE);
    }
}
```

For `[8, 5, 1, 7, 10, 12]` it returns `[8, 5, null, 1]`. Wrong answer.

![Dry run of the wrong version](svgs/pr_dry_wrong.svg)

### Approach 3: range with one shared index, O(N)

Make `i` a field. Then the right call starts after all values that the left call has used.

```java
class Solution {
    int i=0;
    private TreeNode construct(int[] pre,int lLimit,int rLimit){
         if(i>pre.length-1) return null;
         TreeNode node=null;
         if(pre[i]>lLimit && pre[i]<rLimit) {
             node=new TreeNode(pre[i]);
             i++;
             node.left=construct(pre,lLimit,node.val);
             node.right=construct(pre,node.val,rLimit);
            }
         return node;   
    }
    public TreeNode bstFromPreorder(int[] preorder) {
        return construct(preorder,Integer.MIN_VALUE,Integer.MAX_VALUE);
    }
}
```

> `i` is never set back to 0, so a second call on the same object returns `null`. Add `i=0;` at the start of `bstFromPreorder` to avoid this.

Dry run for `[50, 25, 12, 37, 30, 40, 75, 62, 60, 70, 87]`. The questions at every step are:

- Does the value fit on the left of the last node?
- If not, does it fit on its right?
- If not, go up and ask the right side of the parent.

![Dry run, shared index and range](svgs/pr_dry.svg)

**The lower limit is not needed.** You can remove `lLimit` and check only `pre[i] < rLimit`:

![Is the lower limit needed?](svgs/pr_logic.svg)

### Approach 4: next greater element, O(N)

The right subtree starts at the next greater element of the root. Compute it for all indexes with a stack, and the loop of approach 1 disappears. The price is $O(N)$ extra space for the stack and the array.

Code added (the idea had no code):

```java
class Solution {
    private int[] nge; // index of the next greater element, or n

    private TreeNode construct(int[] pre, int st, int ed) {
        if (st > ed) return null;
        TreeNode node = new TreeNode(pre[st]);
        int rtSt = Math.min(nge[st], ed + 1);
        node.left = construct(pre, st + 1, rtSt - 1);
        node.right = construct(pre, rtSt, ed);
        return node;
    }

    public TreeNode bstFromPreorder(int[] preorder) {
        int n = preorder.length;
        nge = new int[n];
        Stack<Integer> st = new Stack<>();
        for (int i = n - 1; i >= 0; i--) {
            while (!st.isEmpty() && preorder[st.peek()] < preorder[i]) st.pop();
            nge[i] = st.isEmpty() ? n : st.peek();
            st.push(i);
        }
        return construct(preorder, 0, n - 1);
    }
}
```

![Dry run, next greater element](svgs/pr_dry_nge.svg)

### Complexity

| Approach | Time | Space |
| :-- | :-- | :-- |
| Sort, then preorder + inorder | $O(N \log N)$ | $O(N)$ |
| 1. Search the first larger value | $O(N^2)$ worst case | $O(H)$ recursion |
| 3. Shared index and range | $O(N)$ | $O(H)$ recursion |
| 4. Next greater element | $O(N)$ | $O(N)$ |

In approach 3 every value is used once, and each node makes two calls, so there are $2N + 1$ calls in total.

### Edge cases

![Build from preorder edge cases](svgs/predge_cases.svg)

---

# Q3 Build a BST from its postorder

### Problem statement

You are given an array `postOrder` with `N` elements. It is the postorder traversal of a binary search tree. Construct the BST from it.

A BST has these properties:

- The left subtree of a node contains only nodes with data less than the node's data.
- The right subtree of a node contains only nodes with data greater than the node's data.
- Both subtrees must also be binary search trees.

### Example

```text
Input:  postOrder = [2, 4, 3, 7, 6, 5]
Output: [5, 3, 6, 2, 4, null, 7]
```

![Build from postorder question](svgs/po_question.svg)

### Logic

Use the range idea of Q2, but start at the **last** index and go backwards. Read backwards, the postorder is node, **right**, left. So the right call must come first.

Why does it fail if the left call comes first? The larger values come first from the back. The left call rejects them and ends with `null`. Then the right call takes them. After that the smaller values come, but no call is left for them.

![Why the right call comes first](svgs/po_logic.svg)

### Code

This version uses the generic node class `BinaryTreeNode<T>` with `data`, `left` and `right`.

```java
class Solution {
    static int i;

    private static BinaryTreeNode<Integer> construct(int[] post,int lLimit,
    int rLimit){
        if(i<0) return null;
        BinaryTreeNode<Integer> node=null;
        if(post[i]>lLimit && post[i]<rLimit) {
            node=new BinaryTreeNode<>(post[i]);
            i--;
            node.right=construct(post,node.data,rLimit);
            node.left=construct(post,lLimit,node.data);
        }
        return node;
    }

    public static BinaryTreeNode<Integer> constructBST(int[] postOrder) {
        i=postOrder.length-1;
        return construct(postOrder,Integer.MIN_VALUE,Integer.MAX_VALUE);
    }
}
```

Dry run for `[12, 30, 40, 37, 25, 60, 70, 62, 87, 75, 50]`:

![Dry run, postorder](svgs/po_dry.svg)

### Complexity

- **Time:** $O(N)$, every value is used once.
- **Space:** $O(H)$ for the recursion.

### Edge cases

![Build from postorder edge cases](svgs/poedge_cases.svg)

---

# Q4 Closest element in a BST

### Problem statement

Given a BST and an integer `K`, find the least absolute difference between any node value of the BST and `K`. Complete the function `minDiff()`, which takes the root and `K` and returns this difference.

Expected time and space: $O(\text{height of the BST})$.

### Constraints

- $1 \leq$ number of nodes $\leq 10^5$
- $1 \leq$ node values, `K` $\leq 10^5$

### Examples

```text
Input:  root = [10, 2, 11, 1, 5, null, null, null, null, 3, 6, null, 4], K = 13
Output: 2
Explanation: the node nearest to 13 is 11.

Input:  root = [8, 1, 9, null, 4, null, 10, 3], K = 9
Output: 0
Explanation: the node nearest to 9 is 9.
```

![Closest element question](svgs/cl_question.svg)

### Logic

Do not visit all nodes. In a BST we go only to one side, so the time is $O(H)$.

![Why one path is enough](svgs/cl_logic.svg)

**Rule:** BST questions where you go to only one side at every node are $O(H)$.

### Code

```java
class Solution
{
    //Function to find the least absolute difference between any node
    //value of the BST and the given integer.
    static int mnD;
    static int minDiff(Node  root, int K)
    {
        mnD=Integer.MAX_VALUE;
        travel(root,K);
        return mnD;
    }
    static void travel(Node  node, int K){
        if(node==null) return;
        int diff=Math.abs(node.data-K);
        mnD=Math.min(mnD,diff);
        if(K>node.data) travel(node.right,K);
        if(K<node.data) travel(node.left,K);
    }
}
```

If `K` is found, neither `if` is true and the walk ends with difference 0. If the closest **node** is needed, store the node whenever the minimum changes.

![Dry run, K = 69](svgs/cl_dry.svg)

### Without a static variable (code added)

Return the difference from below and compare it with the difference of the current node on the way back.

```java
class Solution {
    static int minDiff(Node root, int K) {
        if (root == null) return Integer.MAX_VALUE;
        int diff = Math.abs(root.data - K);
        if (diff == 0) return 0;
        return Math.min(diff, minDiff(K > root.data ? root.right : root.left, K));
    }
}
```

![Dry run, returning the difference](svgs/cl_dry_return.svg)

### Complexity

- **Time:** $O(H)$
- **Space:** $O(H)$ for the recursion

### Edge cases

![Closest element edge cases](svgs/cledge_cases.svg)

---

# Q5 Delete a node in a BST

(LeetCode 450)

### Problem statement

Given the root of a BST and a `key`, delete the node with this key. Return the root of the BST, which may have changed.

The deletion has two stages:

1. Search for the node to remove.
2. If the node is found, delete it.

### Constraints

- The number of nodes is in the range $[0, 10^4]$.
- $-10^5 \leq$ `Node.val` $\leq 10^5$
- Each node has a **unique** value.
- `root` is a valid binary search tree.
- $-10^5 \leq$ `key` $\leq 10^5$

Follow up: can you solve it in $O(\text{height of tree})$?

### Examples

```text
Input:  root = [5, 3, 6, 2, 4, null, 7], key = 3
Output: [5, 4, 6, 2, null, null, 7]
Explanation: another valid answer is [5, 2, 6, null, 4, null, 7]. The code below returns this one.

Input:  root = [5, 3, 6, 2, 4, null, 7], key = 0
Output: [5, 3, 6, 2, 4, null, 7]
Explanation: the tree does not contain 0.

Input:  root = [], key = 0
Output: []
```

![Delete node question](svgs/dl_question.svg)

### Logic

1. **Leaf:** simply delete it.
2. **One child:** the parent takes this child directly.
3. **Two children:** replace the value with the largest value of the left side or the smallest value of the right side. The code uses the largest of the left side. Then delete this value from the left side. That node never has two children, because it has no right child.

![Three cases](svgs/dl_logic.svg)

### First version (wrong)

```java
class Solution {
    private TreeNode getLeftMax(TreeNode node){
        TreeNode curr=node;
        while(node.right!=null){
            curr=curr.right;
        }
        return curr;
    }
    private TreeNode deleteHelper(TreeNode node,int key){
        if(node==null)return null;
        if(node.val==key){
            if(node.left==null && node.right==null) return null;
            else if(node.left==null || node.right==null) {
                return node.left==null?node.right:node.left;
            }else{
                TreeNode leftMx=getLeftMax(node.left);
                node.val=leftMx.val;
                node.left=deleteHelper(node.left,leftMx.val);
                return node;
            }
        }
        if(key>node.val) node.left=deleteHelper(node.right,key);
        else node.right=deleteHelper(node.left,key);
        return node;
    }
    public TreeNode deleteNode(TreeNode root, int key) {
        if(root==null) return null;
        deleteHelper(root,key);
        return root;
    }
}
```

The idea is right, but there are three small mistakes:

1. `getLeftMax` tests `node.right` instead of `curr.right`.
2. The result of the right side is stored on the left side, and the other way round.
3. The result of `deleteHelper(root, key)` is not stored. This matters when the root itself is deleted and has at most one child.

![Three mistakes](svgs/dl_mistakes.svg)

### Correct version

```java
class Solution {
    private TreeNode getLeftMax(TreeNode node){
        TreeNode curr=node;
        while(curr.right!=null){
            curr=curr.right;
        }
        return curr;
    }
    private TreeNode deleteHelper(TreeNode node,int key){
        if(node==null)return null;
        if(node.val==key){
            if(node.left==null && node.right==null) return null;
            else if(node.left==null || node.right==null) {
                return node.left==null?node.right:node.left;
            }else{
                TreeNode leftMx=getLeftMax(node.left);
                node.val=leftMx.val;
                node.left=deleteHelper(node.left,leftMx.val);
                return node;
            }
        }
        if(key>node.val) node.right=deleteHelper(node.right,key);
        else node.left=deleteHelper(node.left,key);
        return node;
    }
    public TreeNode deleteNode(TreeNode root, int key) {
        if(root==null) return null;
        root=deleteHelper(root,key);
        return root;
    }
}
```

![Dry run, delete 25](svgs/dl_dry.svg)

### Complexity

- **Time:** $O(H)$. Search, find the largest value on the left, and delete it: each of them is at most one path down.
- **Space:** $O(H)$ for the recursion.

The [easy questions](../002%20questions%20easy/000notes.md) solve the same problem by moving links instead of copying a value. Copying a value keeps the tree from getting deeper.

### Edge cases

![Delete node edge cases](svgs/dledge_cases.svg)

---

# Q6 k-th smallest element with O(1) space

(LeetCode 230)

### Problem statement

Given the root of a binary search tree and an integer `k`, return the k-th smallest value (1-indexed) of all the values of the nodes in the tree.

### Constraints

- The number of nodes in the tree is $n$.
- $1 \leq k \leq n \leq 10^4$
- $0 \leq$ `Node.val` $\leq 10^4$

Follow up: if the BST is modified often (insert and delete) and you need the k-th smallest frequently, how would you optimize?

### Examples

```text
Input:  root = [3, 1, 4, null, 2], k = 1
Output: 1

Input:  root = [5, 3, 6, 2, 4, null, null, 1], k = 3
Output: 3
```

![k-th smallest question](svgs/ks_question.svg)

### Logic

To solve a tree question in $O(1)$ extra space, use **Morris traversal**. The inorder of a BST is sorted. So, where Morris would print a node, increase `count`. When `count == k`, return this node.

![Morris traversal with a counter](svgs/ks_logic.svg)

### Code

```java
class Solution {
    public int kthSmallest(TreeNode root, int k) {
        TreeNode curr = root;
        int count = 0;

        while(curr != null){
            if(curr.left == null){
                count++;
                if(count == k){
                    return curr.val;
                }

                curr = curr.right;
            } else {
                TreeNode iop = curr.left;
                while(iop.right != null && iop.right != curr){
                    iop = iop.right;
                }

                if(iop.right == null){
                    iop.right = curr; // making the thread
                    curr = curr.left;
                } else {
                    iop.right = null;

                    count++;
                    if(count == k){
                        return curr.val;
                    }
                    curr = curr.right;
                }
            }
        }

        return -1;
    }
}
```

(`iop` is the inorder predecessor.)

![Dry run, k = 7](svgs/ks_dry.svg)

> **Careful:** returning at `count == k` can leave threads in the tree. Then the tree contains cycles, and a later traversal never ends. If the tree is still needed, store the answer and let the loop finish.

### Follow up: many inserts, deletes and queries

Store the size of its subtree in every node. Insert and delete walk along one path and update the sizes there. With the size of the left side you know at each node where the k-th value is:

- `k <= left size`: it is on the left.
- `k == left size + 1`: it is this node.
- otherwise skip the left side and the node: `k -= left size + 1`, go right.

![Follow up dry run, k = 8](svgs/ks_dry_size.svg)

Code added:

```java
class SizedBST {
    static class Node {
        int val, size = 1;
        Node left, right;
        Node(int val) { this.val = val; }
    }

    Node root;

    private int size(Node node) { return node == null ? 0 : node.size; }

    private void update(Node node) { node.size = size(node.left) + size(node.right) + 1; }

    void insert(int val) { root = insert(root, val); }

    private Node insert(Node node, int val) {
        if (node == null) return new Node(val);
        if (val < node.val) node.left = insert(node.left, val);
        else if (val > node.val) node.right = insert(node.right, val);
        update(node);
        return node;
    }

    void delete(int val) { root = delete(root, val); }

    private Node delete(Node node, int val) {
        if (node == null) return null;
        if (val < node.val) node.left = delete(node.left, val);
        else if (val > node.val) node.right = delete(node.right, val);
        else {
            if (node.left == null) return node.right;
            if (node.right == null) return node.left;
            Node mx = node.left;
            while (mx.right != null) mx = mx.right;
            node.val = mx.val;
            node.left = delete(node.left, mx.val);
        }
        update(node);
        return node;
    }

    int kthSmallest(int k) {
        Node node = root;
        while (node != null) {
            int left = size(node.left);
            if (k == left + 1) return node.val;
            if (k <= left) node = node.left;
            else {
                k -= left + 1;
                node = node.right;
            }
        }
        return -1;
    }
}
```

### Complexity

| Solution | Time | Extra space |
| :-- | :-- | :-- |
| Morris with a counter | $O(N)$ | $O(1)$ |
| Stored sizes | $O(H)$ per insert, delete and query | $O(N)$ for the sizes |

$H$ stays $O(\log N)$ only in a balanced BST (AVL or red-black tree).

### Edge cases

![k-th smallest edge cases](svgs/ksedge_cases.svg)

---

# Q7 Convert a BST to a greater tree

([LeetCode 538](https://leetcode.com/problems/convert-bst-to-greater-tree/description/))

### Problem statement

Given the `root` of a binary search tree (BST), convert it to a **greater tree**: every key of the BST is changed to the original key plus the sum of all keys greater than the original key.

A **binary search tree** satisfies these constraints:

- The left subtree of a node contains only nodes with keys **less than** the node's key.
- The right subtree of a node contains only nodes with keys **greater than** the node's key.
- Both subtrees must also be binary search trees.

### Constraints

- The number of nodes in the tree is in the range $[0, 10^4]$.
- $-10^4 \leq$ `Node.val` $\leq 10^4$
- All the values in the tree are **unique**.
- `root` is guaranteed to be a valid binary search tree.

### Examples

```text
Input:  root = [4, 1, 6, 0, 2, 5, 7, null, null, null, 3, null, null, null, 8]
Output: [30, 36, 21, 36, 35, 26, 15, null, null, null, 33, null, null, null, 8]

Input:  root = [0, null, 1]
Output: [1, null, 1]
```

![Greater tree question](svgs/gt_question.svg)

### Logic

The normal inorder (left, root, right) gives the values in ascending order. Here each node needs the sum of the **larger** values, so process the largest values first with a **reverse inorder**:

1. Visit the **right** subtree (largest values).
2. Process the **root**: `node.val += sum`, and add the old value to `sum`.
3. Visit the **left** subtree (smallest values).

![Why the reverse inorder](svgs/gt_logic.svg)

### Code

```java
class Solution {
    int sum;
    private void helper(TreeNode node){
        if(node==null) return ;
        helper(node.right);
        int val=node.val;
        node.val+=sum;
        sum+=val;
        helper(node.left);
        
    }
    public TreeNode convertBST(TreeNode root) {
        sum=0;
        helper(root);
        return root;
    }
}
```

![Greater tree dry run](svgs/gt_dry.svg)

### Complexity

- **Time:** $O(N)$, each node is visited once.
- **Space:** $O(H)$ for the recursion stack: $O(N)$ for a skewed tree, $O(\log N)$ for a balanced tree.

### Edge cases

![Greater tree edge cases](svgs/gtedge_cases.svg)
