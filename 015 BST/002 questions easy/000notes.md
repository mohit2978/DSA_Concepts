# BST: easy questions

| Q | Question | Main idea |
| :-- | :-- | :-- |
| 1 | [Insert a node](#q1-insert-a-node-into-a-bst) | walk down to the empty place |
| 2 | [Delete a node](#q2-delete-a-node-from-a-bst) | hang the right subtree below the left one |
| 3 | [Two sum](#q3-two-sum-in-a-bst) | two BST iterators |
| 4 | [Floor and ceil](#q4-floor-and-ceil-in-a-bst) | one walk from the root, keep the best value |
| 5 | [Inorder successor and predecessor](#q5-inorder-successor-and-predecessor-in-a-bst) | subtree first, otherwise an ancestor |
| 6 | [k-th smallest and k-th largest](#q6-k-th-smallest-and-k-th-largest-in-a-bst) | BST iterator, stop after k steps |
| 7 | [Correct a BST with two nodes swapped](#q7-correct-a-bst-with-two-nodes-swapped) | find the drops in the inorder |
| 8 | [Largest BST in a binary tree](#q8-largest-bst-in-a-binary-tree) | postorder, return {min, max, size} |

In all complexities, $n$ is the number of nodes and $h$ is the height: $h = O(\log n)$ in a balanced tree, $h = O(n)$ in a chain.

All solutions below existed only in C++. They are now the Java versions with the same logic. Code marked **added** is new.

Node used everywhere:

```java
class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

---

# Q1 Insert a node into a BST

(LeetCode 701)

### Problem statement

Given the root of a BST and a value `val` that is not in the tree, insert `val` and return the root. The tree must still be a BST. Any valid result is accepted.

### Constraints

- $0 \leq$ number of nodes $\leq 10^4$
- all values are distinct, and `val` is not in the tree

### Example

```text
Input:  root = [4, 2, 7, 1, 3], val = 5
Output: [4, 2, 7, 1, 3, 5]
```

![Insert question](svgs/in_question.svg)

### Logic

Every value can be inserted as a **leaf**. Compare with the current node, go left or right, and put the new node where the path ends.

![Why it is always a leaf](svgs/in_logic.svg)

### First version

It looks one step ahead: if the needed child is missing, attach the new node there.

```java
class Solution {
    public TreeNode insertIntoBST(TreeNode root, int val) {
        if (root == null) return root;
        if (root.left == null && root.right == null) {
            if (val > root.data) root.right = new TreeNode(val);
            else root.left = new TreeNode(val);
            return root;
        }
        if (root.right == null && val > root.data) {
            root.right = new TreeNode(val);
            return root;
        }
        if (root.left == null && val < root.data) {
            root.left = new TreeNode(val);
            return root;
        }
        if (val > root.data) insertIntoBST(root.right, val);
        else insertIntoBST(root.left, val);
        return root;
    }
}
```

> **Bug:** for an empty tree it returns `null`, but the answer is a tree with one node. The first line should be `if (root == null) return new TreeNode(val);`.

![Insert dry run, first version](svgs/in_dry_first.svg)

### Better version

Go down until `null`, create the node there, and let every caller store what comes back. The three extra checks and the empty tree problem disappear.

```java
class Solution {
    public TreeNode insertIntoBST(TreeNode root, int val) {
        // 1. Base case: we reached the correct insertion point
        if (root == null) {
            return new TreeNode(val);
        }

        // 2. Navigation: choose left or right
        if (val > root.data) {
            // store the right child again to catch the newly created node
            root.right = insertIntoBST(root.right, val);
        } else {
            // store the left child again to catch the newly created node
            root.left = insertIntoBST(root.left, val);
        }

        // 3. Return the original root back up the stack
        return root;
    }
}
```

![Insert dry run](svgs/in_dry.svg)

### Complexity

- **Time:** $O(h)$, one path from the root down.
- **Space:** $O(h)$ for the recursion.

### Edge cases

![Insert edge cases](svgs/inedge_cases.svg)

---

# Q2 Delete a node from a BST

(LeetCode 450)

### Problem statement

Given the root of a BST and a `key`, delete the node with this key and return the root. If the key is not in the tree, nothing changes. Any valid BST is accepted.

### Constraints

- $0 \leq$ number of nodes $\leq 10^4$
- all values are distinct

### Example

```text
Input:  root = [8, 4, 12, 2, 6, null, 14], key = 4
Output: [8, 2, 12, null, 6, null, 14]
```

![Delete question](svgs/de_question.svg)

### Logic

1. Search the key as in any BST.
2. No left child: return the right child (this also covers a leaf, then it is `null`).
3. No right child: return the left child.
4. Two children: the left child takes the place of the deleted node. Now two subtrees want to be on its right side. There are two ways:
   - **Way 1:** the old right subtree becomes its right child. Its own old right subtree is hung on the left of the **smallest** node of the right subtree (the inorder successor of the deleted node).
   - **Way 2:** it keeps its own subtrees. The whole right subtree is hung on the right of the **rightmost** node of the left subtree (the inorder predecessor of the deleted node). Only two links change, so this is the nicer one.

![Two ways to keep both subtrees](svgs/de_logic.svg)

### Code, way 2

```java
class Solution {
    public TreeNode deleteNode(TreeNode root, int key) {
        if (root == null) return root;
        if (root.data == key) {
            if (root.left == null) return root.right;
            if (root.right == null) return root.left;
            TreeNode leftnode = root.left;
            TreeNode rnode = root.right;
            TreeNode lnode = leftnode;
            while (lnode.right != null) {
                lnode = lnode.right;
            }
            lnode.right = rnode;
            return leftnode;
        }
        if (key > root.data) root.right = deleteNode(root.right, key);
        else root.left = deleteNode(root.left, key);
        return root;
    }
}
```

![Delete dry run, way 2](svgs/de_dry.svg)

### Code, way 1 (added)

```java
class Solution {
    public TreeNode deleteNode(TreeNode root, int key) {
        if (root == null) return root;
        if (root.data == key) {
            if (root.left == null) return root.right;
            if (root.right == null) return root.left;
            TreeNode leftnode = root.left;
            TreeNode smallest = root.right;
            while (smallest.left != null) {
                smallest = smallest.left;
            }
            smallest.left = leftnode.right;
            leftnode.right = root.right;
            return leftnode;
        }
        if (key > root.data) root.right = deleteNode(root.right, key);
        else root.left = deleteNode(root.left, key);
        return root;
    }
}
```

![Delete dry run, way 1](svgs/de_dry_way1.svg)

### Complexity

- **Time:** $O(h)$. Searching the key and then walking to the end of one side is together one path down.
- **Space:** $O(h)$ for the recursion.

Both ways can make the tree deeper. Many deletions can turn a balanced tree into a long one.

### Edge cases

![Delete edge cases](svgs/deedge_cases.svg)

---

# Q3 Two sum in a BST

(LeetCode 653)

### Problem statement

Given the root of a binary search tree and an integer `k`, return `true` if there are two elements in the BST whose sum is equal to `k`, otherwise `false`.

### Constraints

- $1 \leq \text{Number of Nodes} \leq 10^4$
- $-10^4 \leq \text{Node.val} \leq 10^4$
- $-10^5 \leq k \leq 10^5$

### Example

```text
Input:  root = [5, 3, 6, 2, 4, null, 7], k = 9
Output: true
Explanation: several pairs have the sum 9:
3 + 6 = 9
5 + 4 = 9
2 + 7 = 9
```

![Two sum question](svgs/ts_question.svg)

### Approaches

| Approach | Time | Space |
| :-- | :-- | :-- |
| Brute force: for every node search `k - node.data` | $O(n \cdot h)$, so $O(n^2)$ for a chain | $O(h)$ |
| Better: inorder list, then two pointers | $O(n)$ | $O(n)$ |
| Best: two BST iterators | $O(n)$ | $O(h)$ |

### Logic

![Why two pointers never skip a pair](svgs/ts_logic.svg)

The two pointers come from a **BST iterator**. See also *BST Iterator* in the [intro notes](../001%20intro%20LCA%20BST%20iterator/0000notes.md).

![BST iterator](svgs/ts_iterator.svg)

### First version: one class with two stacks

```java
class BSTIterator {
    Stack<TreeNode> stk1 = new Stack<>();
    Stack<TreeNode> stk2 = new Stack<>();

    public BSTIterator(TreeNode root) {
        TreeNode curr = root;
        while (curr != null) {
            stk1.push(curr);
            curr = curr.left;
        }
        curr = root;
        while (curr != null) {
            stk2.push(curr);
            curr = curr.right;
        }
    }

    public boolean hasNext() {
        if (!stk1.empty()) return true;
        return false;
    }

    public boolean hasPrev() {
        if (!stk2.empty()) return true;
        return false;
    }

    public TreeNode next() {
        if (stk1.empty()) return null;
        TreeNode node = stk1.pop();
        TreeNode curr = node.right;
        while (curr != null) {
            stk1.push(curr);
            curr = curr.left;
        }
        return node;
    }

    public TreeNode prev() {
        if (stk2.empty()) return null;
        TreeNode node = stk2.pop();
        TreeNode curr = node.left;
        while (curr != null) {
            stk2.push(curr);
            curr = curr.right;
        }
        return node;
    }
}

class Solution {
    public boolean twoSumBST(TreeNode root, int k) {
        if (root.left == null && root.right == null) return false;
        BSTIterator it = new BSTIterator(root);
        TreeNode v1 = it.next();
        TreeNode v2 = it.prev();
        while (v1.data + v2.data != k) {
            if (v1.data + v2.data < k) v1 = it.next();
            else v2 = it.prev();
            if (v1 == v2) return false;
        }
        return true;
    }
}
```

### Second version: one iterator class with a `reverse` flag

```java
// BST iterator for the inorder and the reverse inorder
class BSTIterator {
    private Stack<TreeNode> st = new Stack<>();
    private boolean reverse;
    // reverse = false:  left, root, right   (increasing order)
    // reverse = true:   right, root, left   (decreasing order)

    public BSTIterator(TreeNode root, boolean isReverse) {
        reverse = isReverse;
        pushAll(root);
    }

    // push all left nodes, or all right nodes if reverse
    private void pushAll(TreeNode node) {
        while (node != null) {
            st.push(node);
            node = reverse ? node.right : node.left;
        }
    }

    // are there more elements?
    public boolean hasNext() {
        return !st.empty();
    }

    // next element of the inorder or the reverse inorder
    public int next() {
        TreeNode node = st.pop();
        if (!reverse) pushAll(node.right);
        else pushAll(node.left);
        return node.data;
    }
}

class Solution {
    public boolean twoSumBST(TreeNode root, int k) {
        if (root == null) return false;

        BSTIterator l = new BSTIterator(root, false); // smallest to largest
        BSTIterator r = new BSTIterator(root, true);  // largest to smallest

        int i = l.next();
        int j = r.next();

        while (i < j) {
            if (i + j == k) return true;
            else if (i + j < k) i = l.next();
            else j = r.next();
        }
        return false;
    }
}
```

The same loop with an extra `hasNext()` check before every `next()` (it uses the same `BSTIterator`):

```java
class SolutionWithChecks {
    public boolean findTarget(TreeNode root, int k) {
        if (root == null) return false;

        BSTIterator l = new BSTIterator(root, false);
        BSTIterator r = new BSTIterator(root, true);

        int i = l.next(); // smallest value
        int j = r.next(); // largest value

        while (i < j) {
            if (i + j == k) return true;

            if (i + j < k) {
                // sum too small: move the left iterator forward
                if (!l.hasNext()) break;
                i = l.next();
            } else {
                // sum too big: move the right iterator backward
                if (!r.hasNext()) break;
                j = r.next();
            }
        }
        return false;
    }
}
```

### Dry run

Both versions make the same moves.

![Two sum dry run](svgs/ts_dry.svg)

### Comparison

| | First version | Second version |
| :-- | :-- | :-- |
| Iterator | one class with two stacks | one class, two objects |
| Only one direction needed | the other stack is still built | create only one iterator |
| Repeated code | left and right loops written twice | one `pushAll` with a flag |
| End of the loop | `v1 == v2`, the same node | `i < j`, the same as in a sorted array |
| Empty tree | `NullPointerException` at `root.left` | returns `false` |

> **Correction:** it looks as if `next()` could return `null` and crash the first version. This can not happen for a tree with at least two nodes. `v1` and `v2` start at the two ends and only one of them moves by one value per step, so they always meet at the same node first, and the loop returns `false` there. For the same reason the `hasNext()` checks in the last code are never needed. Only the empty tree is a problem, and the constraints exclude it.

The second version is still the better one to write in an interview, because the iterator can be reused in many questions.

### Complexity

- **Time:** $O(n)$. One `next()` call can push many nodes, but each node is pushed once and popped once per iterator. So `next()` is $O(1)$ on average (amortized).
- **Space:** $O(h)$ for the two stacks: $O(\log n)$ if balanced, $O(n)$ for a chain.

### Edge cases

![Two sum edge cases](svgs/tsedge_cases.svg)

---

# Q4 Floor and ceil in a BST

### Problem statement

Given a binary search tree and a key, find the **floor** and **ceil** values of that key in the BST.

- **Floor:** the largest value in the BST that is smaller than or equal to the key.
- **Ceil:** the smallest value in the BST that is greater than or equal to the key.

If the floor or the ceil does not exist, return -1 for that value.

### Constraints

- The number of nodes is in the range $[1, 10^5]$.
- $1 \leq$ `Node.val` $\leq 10^9$
- $1 \leq$ `key` $\leq 10^9$

### Examples

```text
Input:  root = [10, 5, 15, 2, 6], key = 7
Output: Floor: 6, Ceil: 10
Explanation: the values are {2, 5, 6, 10, 15}. The largest value <= 7 is 6, the smallest value >= 7 is 10.

Input:  root = [10, 5, 15, 2, 6], key = 1
Output: Floor: -1, Ceil: 2
Explanation: there is no value <= 1. The smallest value >= 1 is 2.
```

![Floor and ceil question](svgs/fc_question.svg)

### Logic

**Floor**, starting with "nothing found":

- `node > key`: too large for a floor. We need a value `<= key`, so go **left**.
- `node < key`: a possible floor, `floorval = max(floorval, node)`. Now we want a larger one, so go **right**.
- `node == key`: this is the floor. Stop.

**Ceil** is the mirror image:

- `node < key`: too small for a ceil, so go **right**.
- `node > key`: a possible ceil, `ceilval = min(ceilval, node)`. Now we want a smaller one, so go **left**.
- `node == key`: this is the ceil. Stop.

![Which side can still be better](svgs/fc_logic.svg)

### Two pass solution

```java
class Solution {
    int floorval = -1;
    int ceilval = (int) 1e7 + 1;

    void getFloor(TreeNode root, int val) {
        if (root == null) {
            return;
        }
        if (root.data == val) {
            floorval = val;
            return;
        } else if (root.data < val) {
            floorval = Math.max(floorval, root.data);
            getFloor(root.right, val);
        } else getFloor(root.left, val);
    }

    void getCeil(TreeNode root, int val) {
        if (root == null) {
            return;
        }
        if (root.data == val) {
            ceilval = val;
            return;
        } else if (root.data > val) {
            ceilval = Math.min(ceilval, root.data);
            getCeil(root.left, val);
        } else getCeil(root.right, val);
    }

    public int[] floorCeilOfBST(TreeNode root, int key) {
        getFloor(root, key);
        getCeil(root, key);
        ceilval = (ceilval == (int) 1e7 + 1) ? -1 : ceilval;
        return new int[]{floorval, ceilval};
    }
}
```

First pass, floor of 65:

![Floor dry run](svgs/fc_dry_floor.svg)

Second pass, ceil of 65:

![Ceil dry run](svgs/fc_dry_ceil.svg)

### One pass solution

Both searches walk the same path, so one walk can update both values.

```java
class Solution {
    int floorval = -1;
    int ceilval = (int) 1e7 + 1;

    void getCeil(TreeNode root, int val) {
        if (root == null) {
            return;
        }
        if (root.data == val) {
            ceilval = val;
            floorval = val;
            return;
        } else if (root.data > val) {
            ceilval = Math.min(ceilval, root.data);
            getCeil(root.left, val);
        } else {
            floorval = Math.max(floorval, root.data);
            getCeil(root.right, val);
        }
    }

    public int[] floorCeilOfBST(TreeNode root, int key) {
        getCeil(root, key);
        ceilval = (ceilval == (int) 1e7 + 1) ? -1 : ceilval;
        return new int[]{floorval, ceilval};
    }
}
```

![One pass dry run](svgs/fc_dry_one.svg)

> **Bug in both solutions:** the start value `1e7 + 1` is too small, because values go up to $10^9$. Example: `root = [20000000]`, `key = 5`. The ceil is 20000000, but `min(10000001, 20000000)` stays at the start value and the result is -1. Use `Integer.MAX_VALUE` as the start value in both places.
>
> The two values are also fields of the class, so a second call on the same object starts with old values.

### Version without these two problems (added)

On the way down every new candidate is automatically better than the last one, so `max` and `min` are not needed.

```java
class Solution {
    public int[] floorCeilOfBST(TreeNode root, int key) {
        int floorval = -1, ceilval = -1;
        while (root != null) {
            if (root.data == key) return new int[]{key, key};
            if (root.data < key) {
                floorval = root.data;
                root = root.right;
            } else {
                ceilval = root.data;
                root = root.left;
            }
        }
        return new int[]{floorval, ceilval};
    }
}
```

### Complexity

| Solution | Time | Space |
| :-- | :-- | :-- |
| Two pass | $O(h)$ | $O(h)$ recursion |
| One pass | $O(h)$ | $O(h)$ recursion |
| Loop | $O(h)$ | $O(1)$ |

### Edge cases

![Floor and ceil edge cases](svgs/fcedge_cases.svg)

---

# Q5 Inorder successor and predecessor in a BST

### Problem statement

Given a binary search tree and a key, find the **inorder successor** and the **inorder predecessor** of the key.

- **Inorder predecessor:** the node with the largest value that is strictly smaller than the key.
- **Inorder successor:** the node with the smallest value that is strictly greater than the key.

If one of them does not exist, return -1 for it.

### Constraints

- The number of nodes is in the range $[1, 10^5]$.
- $1 \leq$ `Node.val` $\leq 10^9$
- $1 \leq$ `key` $\leq 10^9$

### Examples

```text
Input:  root = [10, 5, 15, 2, 6, 12, 20], key = 10
Output: Predecessor: 6, Successor: 12
Explanation: the inorder is [2, 5, 6, 10, 12, 15, 20]. 6 is before 10, and 12 is after 10.

Input:  root = [10, 5, 15, 2, 6, 12, 20], key = 2
Output: Predecessor: -1, Successor: 5
Explanation: 2 is the first value, so there is no predecessor. 5 comes after 2.
```

![Predecessor and successor question](svgs/ps_question.svg)

### Logic

**Brute force:** write the inorder into a list and look at the neighbours of the key: $O(n)$ time and space.

**Better:** three short walks: find the key, then the predecessor, then the successor.

- The key has a **left child**: the predecessor is the largest value of the left subtree. This is the same predecessor as in Morris traversal.
- The key has **no left child**: the predecessor is an ancestor. It is the **last node where we turned right** on the way to the key.
- The successor is the mirror image: smallest value of the right subtree, otherwise the **last node where we turned left**.

For a missing child it is tempting to take only the parent. That is right only if the last turn was in the fitting direction. Otherwise the ancestor is further up, as for 56 below.

![Subtree first, otherwise an ancestor](svgs/ps_logic.svg)

### Code

```java
class Solution {
    TreeNode ancpred = null;
    TreeNode ancsucc = null;

    TreeNode inorderPred(TreeNode node) {
        if (node.left == null) return null;
        TreeNode curr = node.left;
        while (curr.right != null) curr = curr.right;
        return curr;
    }

    TreeNode inorderSucc(TreeNode node) {
        if (node.right == null) return null;
        TreeNode curr = node.right;
        while (curr.left != null) curr = curr.left;
        return curr;
    }

    TreeNode find(TreeNode root, int val) {
        if (root == null) return root;
        if (val == root.data) return root;
        if (val > root.data) {
            ancpred = root;
            return find(root.right, val);
        } else {
            ancsucc = root;
            return find(root.left, val);
        }
    }

    public int[] succPredBST(TreeNode root, int key) {
        TreeNode node = find(root, key);
        int[] res = {-1, -1};
        if (node == null) return res;
        TreeNode pred = inorderPred(node);
        TreeNode succ = inorderSucc(node);
        if (pred != null)
            res[0] = pred.data;
        else if (ancpred != null)
            res[0] = ancpred.data;
        if (succ != null)
            res[1] = succ.data;
        else if (ancsucc != null)
            res[1] = ancsucc.data;
        return res;
    }
}
```

`ancpred` and `ancsucc` are fields. Use a new `Solution` object for every call, or set them to `null` first.

### Dry runs

Key with both children:

![Dry run, values in the subtrees](svgs/ps_dry_subtree.svg)

Key is a leaf, and the predecessor is not the parent:

![Dry run, values are ancestors](svgs/ps_dry_ancestor.svg)

### Complexity

- **Time:** $O(h)$. Each of the three walks goes only down.
- **Space:** $O(h)$ for the recursion of `find`.

### Edge cases

![Predecessor and successor edge cases](svgs/psedge_cases.svg)

---

# Q6 k-th smallest and k-th largest in a BST

(LeetCode 230 asks only for the k-th smallest.)

### Problem statement

Given the root of a BST and an integer `k`, return the k-th smallest and the k-th largest value (1-indexed) as `[smallest, largest]`.

### Constraints

- $1 \leq k \leq$ number of nodes

### Example

```text
Input:  root = [3, 1, 4, null, 2], k = 1
Output: [1, 4]
```

![k-th smallest and largest question](svgs/kt_question.svg)

### Logic

**Brute force:** write the inorder into a list and take index `k - 1` and `n - k`.

**Optimal:** use a BST iterator from each end, and stop after `k` steps.

![Why an iterator is enough](svgs/kt_logic.svg)

### Iterator solution

```java
class BSTIterator {
    private Stack<TreeNode> st = new Stack<>();
    private boolean reverse;

    // push all left nodes, or all right nodes if reverse
    private void pushAll(TreeNode node) {
        while (node != null) {
            st.push(node);
            node = reverse ? node.right : node.left;
        }
    }

    public BSTIterator(TreeNode root, boolean isReverse) {
        this.reverse = isReverse;
        pushAll(root);
    }

    public boolean hasNext() {
        return !st.empty();
    }

    public int next() {
        TreeNode node = st.pop();
        if (!reverse) pushAll(node.right);
        else pushAll(node.left);
        return node.data;
    }
}

class Solution {
    public List<Integer> kLargesSmall(TreeNode root, int k) {
        List<Integer> res = new ArrayList<>();
        BSTIterator it1 = new BSTIterator(root, false);
        BSTIterator it2 = new BSTIterator(root, true);
        while (k > 0) {
            int v1 = it1.next();
            int v2 = it2.next();
            if (k == 1) {
                res.add(v1);
                res.add(v2);
            }
            k--;
        }
        return res;
    }
}
```

![k-th dry run, iterators](svgs/kt_dry.svg)

### Recursive solution

```java
class Solution {
    private int k;
    private int result;

    // k-th smallest element
    public int kthSmallest(TreeNode root, int k) {
        this.k = k;
        this.result = -1;
        inorder(root);
        return result;
    }

    // k-th largest element
    public int kthLargest(TreeNode root, int k) {
        this.k = k;
        this.result = -1;
        reverseInorder(root);
        return result;
    }

    public List<Integer> kLargesSmall(TreeNode root, int k) {
        return Arrays.asList(kthSmallest(root, k), kthLargest(root, k));
    }

    private void inorder(TreeNode node) {
        if (node != null) {
            inorder(node.left);
            if (--k == 0) {
                result = node.data;
                return;
            }
            inorder(node.right);
        }
    }

    private void reverseInorder(TreeNode node) {
        if (node != null) {
            reverseInorder(node.right);
            if (--k == 0) {
                result = node.data;
                return;
            }
            reverseInorder(node.left);
        }
    }
}
```

**Hidden cost:** `return` at `k == 0` leaves only the current call. The parents continue, and `k` becomes negative.

![k-th dry run, recursion](svgs/kt_dry_rec.svg)

**Can the recursion stop early?** Yes. Change the first line of both helpers to `if (node == null || k <= 0) return;`. The calls that are already open still finish, but no new subtree is entered. The time becomes $O(h + k)$.

### Comparison

| | Iterator | Recursive |
| :-- | :-- | :-- |
| Time | $O(h + k)$, only the needed nodes | $O(n)$, two walks over almost the whole tree |
| Space | $O(h)$, two stacks | $O(h)$, call stack |
| State | inside the iterator objects | in the fields `k` and `result` of the class |
| Two threads, same object | safe | not safe, both change `k` |
| Pause or stop | at any time | only with an extra check |
| Reuse | two sum, k-th element, recover BST, flatten | only this question |

In an interview: name the iterator approach first, write the iterator class, then the short loop.

### Edge cases

![k-th edge cases](svgs/ktedge_cases.svg)

---

# Q7 Correct a BST with two nodes swapped

(LeetCode 99)

### Problem statement

Given the root of a binary search tree, where the values of exactly two nodes were swapped by mistake, recover the tree without changing its structure.

### Constraints

- $1 \leq \text{Number of Nodes} \leq 10^4$
- $-2^{31} \leq \text{Node.val} \leq 2^{31} - 1$

### Example

```text
Input:  root = [1, 3, null, null, 2]
Output: [3, 1, null, null, 2]
Explanation: 3 cannot be a left child of 1 because 3 > 1. Swapping 1 and 3 makes the BST valid.
```

![Recover BST question](svgs/rc_question.svg)

### Logic

The inorder of a BST is increasing. Two swapped values make one or two **drops**, places where a value is smaller than the one before it.

- First drop: `first = prev` (the value that is too large), and `second = curr`.
- Second drop, if there is one: `second = curr` (the value that is too small).
- Swap the values of `first` and `second`.

![One drop or two drops](svgs/rc_logic.svg)

### Iterator solution

Here `next()` returns the **node**, because its value has to be changed later.

```java
class BSTIterator {
    private Stack<TreeNode> st = new Stack<>();
    private boolean reverse;

    // push all left nodes, or all right nodes if reverse
    private void pushAll(TreeNode node) {
        while (node != null) {
            st.push(node);
            node = reverse ? node.right : node.left;
        }
    }

    public BSTIterator(TreeNode root, boolean isReverse) {
        this.reverse = isReverse;
        pushAll(root);
    }

    public boolean hasNext() { return !st.empty(); }

    public TreeNode next() {
        if (st.empty()) return null;
        TreeNode node = st.pop();
        if (!reverse)
            pushAll(node.right);
        else
            pushAll(node.left);
        return node;
    }
}

class Solution {
    public void recoverTree(TreeNode root) {
        if (root == null) return;
        BSTIterator it = new BSTIterator(root, false);
        TreeNode prev = it.next();

        TreeNode curr = null;
        TreeNode first = null;
        TreeNode second = null;
        while (it.hasNext()) {
            curr = it.next();
            if (prev.data > curr.data) {
                if (first == null) {
                    first = prev;
                    second = curr;
                } else {
                    second = curr;
                    break;
                }
            }
            prev = curr;
        }
        if (first != null && second != null) { // swap if both exist
            int temp = first.data;
            first.data = second.data;
            second.data = temp;
        }
    }
}
```

Two drops:

![Recover dry run, two drops](svgs/rc_dry.svg)

One drop, because the swapped values are neighbours in the inorder:

![Recover dry run, one drop](svgs/rc_dry_adjacent.svg)

### Recursive solution

It uses three variables. `middle` is used only if there is no second drop.

```java
class Solution {
    private TreeNode first, middle, last, prev;

    public void recoverTree(TreeNode root) {
        first = middle = last = prev = null;

        inorder(root); // find the two nodes

        if (first != null && last != null) {
            swap(first, last);   // not neighbours
        } else if (first != null && middle != null) {
            swap(first, middle); // neighbours
        }
    }

    private void inorder(TreeNode node) {
        if (node == null) return;

        inorder(node.left);

        if (prev != null && prev.data > node.data) {
            if (first == null) {
                first = prev;  // first wrong node
                middle = node; // in case the nodes are neighbours
            } else {
                last = node;   // last wrong node
            }
        }

        prev = node;
        inorder(node.right);
    }

    private void swap(TreeNode a, TreeNode b) {
        int temp = a.data;
        a.data = b.data;
        b.data = temp;
    }
}
```

![Recover dry run, recursive](svgs/rc_dry_rec.svg)

### Comparison

| | Iterator | Recursive |
| :-- | :-- | :-- |
| Variables | `first`, `second`: one rule for both cases | `first`, `middle`, `last`: two cases at the end |
| Stops at the second drop | yes, `break` | no, it visits all nodes |
| Very deep tree | stack on the heap, no `StackOverflowError` | can overflow the call stack |
| Reuse | the iterator is a separate tool | the logic is inside the inorder |

The iterator solution is a normal inorder with an explicit stack. A **Morris traversal** with the same `first` / `second` rule would need only $O(1)$ space.

### Complexity

- **Time:** $O(n)$
- **Space:** $O(h)$

### Edge cases

![Recover BST edge cases](svgs/rcedge_cases.svg)

---

# Q8 Largest BST in a binary tree

(LeetCode 333)

### Problem statement

Given the root of a binary tree with integer values, return the size of the largest subtree that is also a BST.

A binary search tree has these properties:

- The left subtree of a node contains only values less than the node's value.
- The right subtree of a node contains only values greater than the node's value.
- Both subtrees are also binary search trees.

### Constraints

- $1 \leq \text{Number of Nodes} \leq 10^4$
- $1 \leq \text{Node.val} \leq 10^5$

### Examples

```text
Input:  root = [2, 1, 3]
Output: 3
Explanation: the whole tree is a BST with 3 nodes.

Input:  root = [50, 30, 20, 10, 40]
Output: 3
Explanation: the subtree of 30 (10, 30, 40) is the largest BST.
```

![Largest BST question](svgs/lb_question.svg)

### Why is the second answer 3 and not 4 (10, 30, 40, 50)?

A subtree is a node and **all** of its descendants. If you take 50, you must also take its right child 20.

- Tree of 50: the right child must be greater than 50, but 20 < 50. Not a BST.
- Tree of 30: 10 < 30 < 40. A BST of size 3.
- Tree of 20: a leaf, a BST of size 1.

The largest one has size 3.

### Logic: every node reports to its parent

![What every node reports](svgs/lb_logic.svg)

Each node returns three values for its subtree:

- `minNode`: the smallest value
- `maxNode`: the largest value
- `maxSize`: the size of the largest BST found inside

A node is the root of a BST if `left.maxNode < node.data && node.data < right.minNode`. No extra `isBST` flag is needed: a broken subtree returns `MIN_VALUE, MAX_VALUE`, and then this check is false for every ancestor.

### Which traversal fits?

| Traversal | Order | Fits? |
| :-- | :-- | :-- |
| Preorder | root, left, right | No. The node knows nothing about its children yet. |
| Inorder | left, root, right | No. The right child has not been visited yet. |
| **Postorder** | left, right, root | **Yes.** Both children have reported. |
| Morris inorder | left, root, right | No. Same problem as inorder. |

Brute force is possible: call `isValidBST` (for example with an inorder) for every node. This is $O(n^2)$ in the worst case.

**Rule of thumb:**

- Question about **subtrees** (sum, count, largest BST): postorder.
- Question about the **sorted sequence** (k-th smallest, validate the whole BST): inorder.

### Code

```java
class NodeValue {
    int maxNode, minNode, maxSize;

    NodeValue(int minNode, int maxNode, int maxSize) {
        this.maxNode = maxNode;
        this.minNode = minNode;
        this.maxSize = maxSize;
    }
}

class Solution {
    NodeValue helper(TreeNode node) {
        if (node == null) {
            return new NodeValue(Integer.MAX_VALUE, Integer.MIN_VALUE, 0);
        }

        // postorder: get the information from the children first
        NodeValue left = helper(node.left);
        NodeValue right = helper(node.right);

        // is this node the root of a BST?
        // 1. greater than the maximum of the left subtree
        // 2. smaller than the minimum of the right subtree
        if (left.maxNode < node.data && node.data < right.minNode) {
            // the new min is left.minNode (or the node itself if left is empty)
            // the new max is right.maxNode (or the node itself if right is empty)
            return new NodeValue(
                Math.min(node.data, left.minNode),
                Math.max(node.data, right.maxNode),
                left.maxSize + right.maxSize + 1
            );
        }

        // not a BST: return an impossible range, so that the parent can never be a BST
        // and pass on the largest size found so far
        return new NodeValue(Integer.MIN_VALUE, Integer.MAX_VALUE, Math.max(left.maxSize, right.maxSize));
    }

    public int largestBST(TreeNode root) {
        return helper(root).maxSize;
    }
}
```

![Largest BST dry run](svgs/lb_dry.svg)

### Is this DP on trees?

Yes. It is a bottom-up (postorder) DP:

- **State:** `{minNode, maxNode, maxSize}` of a subtree.
- **Transition:** the state of a node depends only on the states of its two children.
- **Order:** leaves first, then upwards.

Other questions with the same pattern: Binary Tree Maximum Path Sum (LeetCode 124), Diameter of Binary Tree (LeetCode 543), Balanced Binary Tree (LeetCode 110).

### Complexity

- **Time:** $O(n)$, every node is visited once.
- **Space:** $O(h)$ for the recursion.

### Edge cases

![Largest BST edge cases](svgs/lbedge_cases.svg)
