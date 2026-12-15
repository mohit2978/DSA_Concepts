# AVL Tree

## Is an AVL tree asked to be coded in interviews?

**Almost never.** Writing a full AVL tree (LL, LR, RR, RL rotations, insert, delete) is 100+ lines of bug-free code, which does not fit a 45-minute interview, and it tests memory more than problem solving. In real code you use `TreeMap` / `TreeSet` (Java) or `std::set` (C++), which are self-balancing BSTs (red-black trees).

What you **do** need:

- **What it is:** a BST where, for every node, the heights of the left and right subtrees differ by at most **1**.
- **Complexity:** search, insert and delete are all `O(log n)`, guaranteed (an ordinary BST can be `O(n)`).
- **Rotations:** be able to draw a rotation and explain it, e.g. "the tree is right-heavy, so rotate left: the parent goes down, its right child comes up".
- **AVL vs red-black:** AVL is more strictly balanced (better for lookup-heavy work); red-black is looser and does fewer rotations (better for insert-heavy work).
- **Exception:** low-level systems or database-engine roles may ask for a single rotation function.

---

## 1. Why AVL trees are needed

In a BST (`left < node < right`) search, insert and delete cost `O(h)`, where `h` is the height. A balanced tree has `h = O(log n)`, but inserting sorted values into an ordinary BST builds a chain with `h = O(n)`, so every operation becomes `O(n)`.

An **AVL tree** is a self-balancing BST. For every node:

```text
|height(left subtree) - height(right subtree)| <= 1
```

After an insert or a delete, **rotations** restore this rule without changing the inorder (sorted) order.

![Why AVL](svgs/avl_why.svg)

---

## 2. Height and balance factor

These notes use `height(null) = -1` and `height(leaf) = 0`, and

```text
balance = height(left) - height(right)
```

| balance | meaning |
|---|---|
| `0` | both subtrees have the same height |
| `1` | left side is one level taller |
| `-1` | right side is one level taller |
| `> 1` | left-heavy, **unbalanced** |
| `< -1` | right-heavy, **unbalanced** |

![Height and balance factor](svgs/avl_balance.svg)

### AVL node

```java
static class AVLNode {
    int val;
    AVLNode left;
    AVLNode right;

    int height;
    int balance;

    AVLNode(int val) {
        this.val = val;
        this.height = 0;
        this.balance = 0;
    }
}
```

### Updating height and balance

```java
static int height(AVLNode node) {
    return node == null ? -1 : node.height;
}

static void update(AVLNode node) {
    if (node == null) {
        return;
    }

    int leftHeight = height(node.left);
    int rightHeight = height(node.right);

    node.height = Math.max(leftHeight, rightHeight) + 1;
    node.balance = leftHeight - rightHeight;
}
```

**Ordering rule:** after a rotation, update the old (lower) root first, then the new root, because the new root's height depends on the already-correct height of its child.

---

## 3. The four imbalance cases

The node's balance tells the heavy side. The heavy child's balance tells whether the path goes straight (one rotation) or bends (two rotations).

| Case | Node | Heavy child | Operation |
|---|---|---|---|
| LL | left-heavy | left-heavy or balanced | right rotation |
| LR | left-heavy | right-heavy | left-rotate the child, then right-rotate the node |
| RR | right-heavy | right-heavy or balanced | left rotation |
| RL | right-heavy | left-heavy | right-rotate the child, then left-rotate the node |

**Why the child balance can be 0:** after an insertion the heavy child is always `+1` or `-1`. After a **deletion** it can be `0`, so the safe tests are:

```text
left-heavy node:   left child balance  >= 0 -> LL,   < 0 -> LR
right-heavy node:  right child balance <= 0 -> RR,   > 0 -> RL
```

![Which rotation](svgs/avl_rebalance.svg)

---

## 4. Right rotation (LL case)

Save `b = a.left` and `transfer = b.right` **before** changing pointers, then set `b.right = a` and `a.left = transfer`. The subtree `transfer` must be re-attached, or it is lost.

```java
static AVLNode rotateRight(AVLNode a) {
    AVLNode b = a.left;
    AVLNode transfer = b.right;

    b.right = a;
    a.left = transfer;

    update(a);
    update(b);

    return b;
}
```

The method must return `b`, because `b` is now the root of this subtree.

![Right rotation](svgs/avl_rotate_right.svg)

---

## 5. Left rotation (RR case)

The mirror image: `b = a.right`, `transfer = b.left`, then `b.left = a`, `a.right = transfer`.

```java
static AVLNode rotateLeft(AVLNode a) {
    AVLNode b = a.right;
    AVLNode transfer = b.left;

    b.left = a;
    a.right = transfer;

    update(a);
    update(b);

    return b;
}
```

![Left rotation](svgs/avl_rotate_left.svg)

**Rotation invariant:** a rotation changes the shape but keeps the inorder order (`values of T1 < b < values of transfer < a < values of T4`, or its mirror), so the BST property stays valid.

---

## 6. Double rotations

**LR:** the node is left-heavy but its left child is right-heavy (a bend). First turn LR into LL:

```java
root.left = rotateLeft(root.left);
```

then fix LL:

```java
return rotateRight(root);
```

**RL:** the node is right-heavy but its right child is left-heavy. First turn RL into RR:

```java
root.right = rotateRight(root.right);
```

then:

```java
return rotateLeft(root);
```

![Double rotations](svgs/avl_double.svg)

---

## 7. One rebalancing helper

Every insertion and deletion calls this on each node on the way back up:

```java
static AVLNode rebalance(AVLNode root) {
    if (root == null) {
        return null;
    }

    update(root);

    if (root.balance > 1) {
        if (root.left.balance >= 0) {
            // LL
            return rotateRight(root);
        } else {
            // LR
            root.left = rotateLeft(root.left);
            return rotateRight(root);
        }
    }

    if (root.balance < -1) {
        if (root.right.balance <= 0) {
            // RR
            return rotateLeft(root);
        } else {
            // RL
            root.right = rotateRight(root.right);
            return rotateLeft(root);
        }
    }

    return root;
}
```

**Why `> 1` and `< -1`:** in a correctly maintained AVL tree the imbalance only reaches `+2` or `-2`. Testing

```java
root.balance > 1
root.balance < -1
```

is more defensive than checking exactly `2` and `-2`, which helps when balancing an arbitrary BST (Q3).

---

## Q1. Insert into an AVL tree

**Problem:** Given the root of an AVL tree and a value, insert the value and return the root, so that the tree is still a valid AVL tree (a BST with every `|balance| <= 1`). A value that is already present is ignored.

**Constraints:**
- Up to `10^5` insertions; values fit in an `int`.
- After every insertion the tree must be height-balanced.

**Example 1:**
```
Input:  insert 30, 20, 10 into an empty tree
Output: [20,10,30]
Explanation: 30 -> 20 -> 10 is a chain (LL at 30), so 30 is rotated right.
```

**Example 2:**
```
Input:  insert 10, 20, 30, 40, 50, 25
Output: [30,20,40,10,25,null,50]
```

![The question](svgs/ins_question.svg)

### Algorithm

1. Do an ordinary recursive BST insertion.
2. On the way back from the recursion, call `rebalance` on each ancestor (it updates height and balance first).
3. Return the (possibly new) root of each subtree.

```java
static AVLNode insert(AVLNode root, int value) {
    if (root == null) {
        return new AVLNode(value);
    }

    if (value < root.val) {
        root.left = insert(root.left, value);
    } else if (value > root.val) {
        root.right = insert(root.right, value);
    } else {
        // Duplicate policy: ignore this value.
        return root;
    }

    return rebalance(root);
}
```

**Why the return value must be stored:** a rotation changes the root of the subtree, so

```java
root.left = insert(root.left, value);
```

is required; calling `insert(root.left, value)` without the assignment loses the new subtree root. The top-level call must also keep the result:

```java
root = insert(root, value);
```

![Insert logic](svgs/ins_logic.svg)

![Insert dry run](svgs/ins_dry.svg)

**Time Complexity:** `O(log n)` per insertion: the tree stays balanced, so the path is `O(log n)` and each ancestor does `O(1)` work (at most one rebalance actually rotates, because the rotated subtree gets back its old height). **Space Complexity:** `O(log n)` recursion stack.

**Common insertion mistakes:**
- Rebalancing before the recursive insert.
- Not updating the height before checking the balance.
- Updating the balance but not the height.
- Returning the old root after a rotation.
- Not storing the recursive return value.
- Choosing the rotation from the inserted value; this breaks in deletion, where the child balances must be checked.

![Edge cases](svgs/insedge_cases.svg)

---

## Q2. Delete from an AVL tree

**Problem:** Given the root of an AVL tree and a value, delete the node with that value (if present) and return the root, so that the tree is still a valid AVL tree.

**Constraints:**
- Up to `10^5` operations; values fit in an `int`.
- The value may be absent; then the tree is unchanged.

**Example 1:**
```
Input:  root = [20,10,30,null,null,null,40], delete 10
Output: [30,20,40]
Explanation: 20 becomes right-heavy (RR), so it is rotated left.
```

**Example 2:**
```
Input:  root = [8,5,11,3,7,10,12,2,4,6,null,9,null,null,null,1], delete 12
Output: [5,3,8,2,4,7,10,1,null,null,null,6,null,9,11]
Explanation: rotations are needed at two ancestors, 11 and then 8.
```

![The question](svgs/del_question.svg)

### Step 1: ordinary BST deletion

Find the node with BST ordering. With **zero or one child**, return the surviving child:

```java
if (root.left == null) {
    return root.right;
}

if (root.right == null) {
    return root.left;
}
```

With **two children**, copy the maximum of the left subtree (predecessor) or the minimum of the right subtree (successor) into the node, then delete that value from where it was.

![Delete cases](svgs/del_logic.svg)

### Step 2: rebalance on the return path

Deletion can make a subtree shorter, which can unbalance an ancestor. After the BST deletion:

```java
return rebalance(root);
```

### Java implementation

```java
static AVLNode delete(AVLNode root, int value) {
    if (root == null) {
        return null;
    }

    if (value < root.val) {
        root.left = delete(root.left, value);
    } else if (value > root.val) {
        root.right = delete(root.right, value);
    } else {
        if (root.left == null) {
            return root.right;
        }

        if (root.right == null) {
            return root.left;
        }

        AVLNode predecessor = maximum(root.left);
        root.val = predecessor.val;
        root.left = delete(root.left, predecessor.val);
    }

    return rebalance(root);
}

static AVLNode maximum(AVLNode node) {
    while (node.right != null) {
        node = node.right;
    }
    return node;
}
```

### Why deletion is more subtle

Insertion adds one node; after the first repair the subtree is back to its old height, so higher ancestors are fine. Deletion can make a subtree shorter **after** a rotation too, so several ancestors may need rotations. The recursion therefore rebalances every ancestor.

**Child balance 0:** after a deletion, `root.balance = 2` with `root.left.balance = 0` is possible. It is an LL case and needs a single right rotation. That is why the tests are

```java
root.left.balance >= 0
root.right.balance <= 0
```

![Child balance zero](svgs/del_zero.svg)

![Delete dry run](svgs/del_dry.svg)

**Time Complexity:** `O(log n)` per deletion (path length `O(log n)`, `O(1)` work per ancestor, up to `O(log n)` rotations in total). **Space Complexity:** `O(log n)` recursion stack.

**Common deletion mistakes:**
- Doing the BST deletion but never rebalancing.
- Returning early in the two-children case before rebalancing.
- Copying the predecessor but not deleting its original node.
- Using strict `> 0` / `< 0` child tests, which mishandle a child balance of 0.
- Rebalancing only near the removed node instead of all ancestors.

![Edge cases](svgs/deledge_cases.svg)

---

## Q3. Balance a Binary Search Tree (LeetCode 1382)

**Problem:** Given the `root` of a binary search tree, return a **balanced** binary search tree with the same node values. If there is more than one answer, return any of them. A BST is balanced if the depth of the two subtrees of every node never differs by more than `1`.

**Constraints:**
- The number of nodes in the tree is in the range `[1, 10^4]`.
- `1 <= Node.val <= 10^5`

**Example 1:**
```
Input:  root = [1,null,2,null,3,null,4,null,null]
Output: [2,1,3,null,null,null,4]
Explanation: [3,1,4,null,2] is also correct.
```

**Example 2:**
```
Input:  root = [2,1,3]
Output: [2,1,3]
```

![The question](svgs/bal_question.svg)

**Difference from AVL insertion:** an AVL insertion starts from a balanced tree and adds one node. Here the input can be a long chain whose balance is far beyond `±2`, so one rotation per node is not enough.

### Approach 1: inorder list + rebuild from the middle

The inorder traversal of a BST is sorted. For a sorted range, make the middle value the root and build the left half and the right half recursively. Picking the middle keeps the two sides within one node of each other, so the result is balanced.

```java
import java.util.*;

class Solution {
    public TreeNode balanceBST(TreeNode root) {
        List<Integer> values = new ArrayList<>();
        inorder(root, values);
        return build(values, 0, values.size() - 1);
    }

    private void inorder(
        TreeNode root,
        List<Integer> values
    ) {
        if (root == null) {
            return;
        }

        inorder(root.left, values);
        values.add(root.val);
        inorder(root.right, values);
    }

    private TreeNode build(
        List<Integer> values,
        int left,
        int right
    ) {
        if (left > right) {
            return null;
        }

        int middle = left + (right - left) / 2;
        TreeNode root = new TreeNode(values.get(middle));

        root.left = build(values, left, middle - 1);
        root.right = build(values, middle + 1, right);

        return root;
    }
}
```

![Rebuild dry run](svgs/bal_rebuild.svg)

**Time Complexity:** `O(n)` (inorder `O(n)` + rebuild `O(n)`). **Space Complexity:** `O(n)` for the list, plus `O(n)` recursion stack for the inorder on a chain (the rebuild itself is only `O(log n)` deep).

**Reusing the existing nodes:** store node references instead of values,

```java
List<TreeNode> nodes
```

and set new `left`/`right` links during the middle recursion. No new nodes are allocated, but the list is still `O(n)`.

### Approach 2: balancing with rotations

Reuse the stored height, the balance factor, both rotations and the four-case selector, bottom-up:

1. balance the left subtree;
2. balance the right subtree;
3. update the node's height;
4. rotate the node if needed;
5. repeat until this subtree satisfies the balance rule.

LeetCode's `TreeNode` has no height field. Either keep the heights outside the node:

```java
Map<TreeNode, Integer> heights = new IdentityHashMap<>();
```

or copy the tree into a node type that stores the height, as here:

```java
static AVLNode balanceWithRotations(AVLNode root) {
    if (root == null) {
        return null;
    }

    root.left = balanceWithRotations(root.left);
    root.right = balanceWithRotations(root.right);
    update(root);

    while (Math.abs(root.balance) > 1) {
        root = rebalance(root);

        // A large pre-existing imbalance may require further
        // balancing of a subtree exposed by the rotation.
        root.left = balanceWithRotations(root.left);
        root.right = balanceWithRotations(root.right);
        update(root);
    }

    return root;
}
```

![Rotations dry run](svgs/bal_rotations.svg)

**Caution:** for an arbitrary chain, the balance can be much larger than `2`, one rotation does not finish the job, heights must be updated after every pointer change, and nodes moved by a rotation may still be unbalanced. That is why the loop balances the children again after each rotation.

**Time Complexity:** `O(n)` for an already balanced tree, but **`O(n^2)` in the worst case**: on a sorted chain the code makes about `2n^2` recursive calls (measured for n = 250 to 2000; about 7300 rotations for n = 1000), because every rotation re-walks both subtrees. **Space Complexity:** `O(h)` recursion stack, `O(n)` on the initial chain.

| Approach | Time | Extra space | Reuses nodes? |
|---|---:|---:|---|
| Inorder list + rebuild | `O(n)` | `O(n)` | optionally |
| Rotations (code above) | `O(n^2)` worst case | `O(h)` stack + height per node | yes |

The inorder rebuild is shorter, easier to prove, and the usual answer for LeetCode 1382.

![Edge cases](svgs/baledge_cases.svg)

---

## Complete reusable AVL class

```java
public class AVLTree {
    static class Node {
        int value;
        int height;
        int balance;
        Node left;
        Node right;

        Node(int value) {
            this.value = value;
        }
    }

    private Node root;

    public void insert(int value) {
        root = insert(root, value);
    }

    public void delete(int value) {
        root = delete(root, value);
    }

    public boolean contains(int value) {
        Node current = root;

        while (current != null) {
            if (value < current.value) {
                current = current.left;
            } else if (value > current.value) {
                current = current.right;
            } else {
                return true;
            }
        }

        return false;
    }

    private Node insert(Node node, int value) {
        if (node == null) {
            return new Node(value);
        }

        if (value < node.value) {
            node.left = insert(node.left, value);
        } else if (value > node.value) {
            node.right = insert(node.right, value);
        } else {
            return node;
        }

        return rebalance(node);
    }

    private Node delete(Node node, int value) {
        if (node == null) {
            return null;
        }

        if (value < node.value) {
            node.left = delete(node.left, value);
        } else if (value > node.value) {
            node.right = delete(node.right, value);
        } else {
            if (node.left == null) {
                return node.right;
            }

            if (node.right == null) {
                return node.left;
            }

            Node predecessor = node.left;
            while (predecessor.right != null) {
                predecessor = predecessor.right;
            }

            node.value = predecessor.value;
            node.left = delete(node.left, predecessor.value);
        }

        return rebalance(node);
    }

    private Node rebalance(Node node) {
        update(node);

        if (node.balance > 1) {
            if (balance(node.left) < 0) {
                node.left = rotateLeft(node.left);
            }
            return rotateRight(node);
        }

        if (node.balance < -1) {
            if (balance(node.right) > 0) {
                node.right = rotateRight(node.right);
            }
            return rotateLeft(node);
        }

        return node;
    }

    private Node rotateRight(Node a) {
        Node b = a.left;
        Node transfer = b.right;

        b.right = a;
        a.left = transfer;

        update(a);
        update(b);
        return b;
    }

    private Node rotateLeft(Node a) {
        Node b = a.right;
        Node transfer = b.left;

        b.left = a;
        a.right = transfer;

        update(a);
        update(b);
        return b;
    }

    private void update(Node node) {
        int leftHeight = height(node.left);
        int rightHeight = height(node.right);

        node.height = Math.max(leftHeight, rightHeight) + 1;
        node.balance = leftHeight - rightHeight;
    }

    private int height(Node node) {
        return node == null ? -1 : node.height;
    }

    private int balance(Node node) {
        return node == null ? 0 : node.balance;
    }
}
```

---

## Revision

### Rotation decision table

| Node balance | Heavy-child balance | Case | Fix |
|---:|---:|---|---|
| `> 1` | `>= 0` | LL | rotate right |
| `> 1` | `< 0` | LR | rotate left child, then rotate right |
| `< -1` | `<= 0` | RR | rotate left |
| `< -1` | `> 0` | RL | rotate right child, then rotate left |

**Memory shortcut:** same direction = one rotation; a bend = two rotations. The final rotation is always opposite to the heavy side (left-heavy → final right rotation, right-heavy → final left rotation).

### Invariants to check after every insert, delete or rotation

- **BST:** all left values `<` node value `<` all right values.
- **Height:** `node.height = max(height(node.left), height(node.right)) + 1`.
- **Balance:** `node.balance = height(node.left) - height(node.right)`.
- **AVL:** `-1 <= node.balance <= 1`.
- **Links:** no subtree is lost in a rotation; the transfer subtree is re-attached.

### Common rotation bugs

**1. Losing the transfer subtree.** Wrong:

```java
b.right = a;
a.left = null;
```

Right:

```java
AVLNode transfer = b.right;
b.right = a;
a.left = transfer;
```

**2. Updating heights in the wrong order.** After a rotation:

```java
update(oldRoot);
update(newRoot);
```

**3. Not returning the new root.** Every rotation changes the subtree root.

**4. Stale balance factors.** Call `update(root)` before choosing a rotation.

**5. Mixing up LR and RL.** LR: left child rotates left, then the node rotates right. RL: right child rotates right, then the node rotates left.

**6. Thinking a rotation changes only two links.** The transfer subtree moves too, and it must keep the BST order.

### Complexity summary

| Operation | Ordinary BST (worst case) | AVL tree |
|---|---:|---:|
| Search | `O(n)` | `O(log n)` |
| Insert | `O(n)` | `O(log n)` |
| Delete | `O(n)` | `O(log n)` |
| One rotation | — | `O(1)` |
| Rebuild a balanced BST from inorder | — | `O(n)` |

Each AVL node stores `O(1)` extra data (height, balance).

### Final checklist

- An AVL tree is a BST that is also height-balanced.
- Use one height convention everywhere (here `height(null) = -1`).
- Balance factor = left height − right height.
- Update the height before checking the balance.
- LL → right rotation; RR → left rotation.
- LR → rotate the child left, then the node right; RL → rotate the child right, then the node left.
- After a rotation, update the old root before the new root.
- Insert and delete must return the (possibly rotated) subtree root.
- Delete must rebalance every ancestor on the way back.
- A child balance of `0` only happens after a delete and is treated as LL / RR.
- For LeetCode 1382, inorder + rebuild from the middle is the clean `O(n)` solution.
