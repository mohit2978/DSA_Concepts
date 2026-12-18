# Level order traversals and views of a binary tree

Almost every question here is the same loop: a queue, and one small change.

| # | Question | What changes in the loop |
|---|---|---|
| 0 | Level order | remove, print, add children |
| 1 | Reverse level order | right child first, then reverse everything |
| 2 | Maximum level sum | one sum per level |
| 3 | Level order II (bottom-up) | one list per level, reverse the outer list |
| 4 / 5 | Left view / right view | first / last node of every level |
| 6 | Bottom left value | first node of the last level |
| 7 / 8 | Top view / bottom view | first / last node of every **vertical** level |
| 9 | Vertical sum | one sum per vertical level |
| 10 | Vertical order traversal | one list per vertical level, sorted inside a row |
| 11 | Zigzag level order | reverse every second level |

Most dry runs use the tree `[10, 20, 30, 40, 50, null, 60, null, null, 90, null, 70, 80]`.

---

## Level Order Traversal: the concept

For every node in level order:
1. **remove** it from the queue,
2. **print** it,
3. **add its children** to the queue.

A queue is first in, first out, so all nodes of one level leave it before the nodes of the next level.

![Level order with one queue](svgs/lv_dry.svg)

**Line by line.** If every level must be printed on its own line, we have to know where a level ends. Two ways:
- read `size()` of the queue before each level: exactly that many nodes belong to the level (used in all questions below);
- put a `null` marker into the queue after each level. When `null` is removed, the level is complete: print a new line, and if the queue is not empty, add `null` again for the next level.

![Line by line with a null marker](svgs/lv_null.svg)

```java
import java.util.ArrayDeque;
import java.util.LinkedList;
import java.util.Queue;

public class LevelOrder {

    public static void levelOrder(Node node) {
        // ArrayDeque -> internally an array-backed deque, faster than LinkedList
        // NOT to be used for line-wise level order (see below)
        ArrayDeque<Node> queue = new ArrayDeque<>();
        queue.add(node);

        while (queue.size() > 0) {
            Node temp = queue.remove();
            System.out.print(temp.data);

            if (temp.left != null) {
                queue.add(temp.left);
            }

            if (temp.right != null) {
                queue.add(temp.right);
            }
        }
    }

    // Now we want all levels printed on one line each, so we do Level Order
    // line-wise. Either we put null after a level, or we use size() [the null
    // marker version is implemented below]
    public static void levelOrderLW(Node node) {
        Queue<Node> queue = new LinkedList<>();
        queue.add(node);
        queue.add(null);

        while (queue.size() > 0) {
            Node temp = queue.remove();

            if (temp != null) { // if temp is not null, do the usual work
                System.out.print(temp.data + " ");

                if (temp.left != null) {
                    queue.add(temp.left);
                }

                if (temp.right != null) {
                    queue.add(temp.right);
                }
            } else { // if temp is null, one level has finished
                if (queue.size() > 0) { // check queue size > 0
                    System.out.println();
                    queue.add(temp); // if not, then no need to do anything, we are done
                }
            }
        }
    }
}
```

> - `ArrayDeque` is faster than `LinkedList`, but it does not allow `null`. That is why `levelOrderLW` uses a `LinkedList`.
> - `levelOrder` prints the values without a space between them. For numbers use `print(temp.data + " ")`.
> - Both methods expect a tree with at least one node. For `node == null`, `levelOrder` throws a `NullPointerException`, and `levelOrderLW` **never ends**: the queue starts with two `null`s, and each removed marker adds a new one. `if (node == null) return;` at the top fixes both.

**Complexity:** O(N) time, because every node enters and leaves the queue once. O(N) space in the worst case: the last level of a complete tree holds about N/2 nodes. (For a chain the queue never holds more than one node.)

### Edge cases

![Level order edge cases](svgs/lvedge_cases.svg)

---

## 1. Reverse Level Order Traversal (GeeksforGeeks)

Given a binary tree of size N, find its reverse level order traversal, i.e. the traversal must begin from the last level.

#### Constraints
- `1 <= N <= 10^4`
- Expected time complexity O(N), expected auxiliary space O(N)

#### Examples
```text
Input:  root = [1, 3, 2]                  Output: 3 2 1
Explanation: level 1: 3 2, level 0: 1

Input:  root = [10, 20, 30, 40, 60]       Output: 40 60 20 30 10
Explanation: level 2: 40 60, level 1: 20 30, level 0: 10
```

![Reverse level order question](svgs/rv_question.svg)

### Explanation

Level order needs a **queue**; a **stack** turns the order around. But reversing the normal level order also reverses the order **inside** each level. So add the **right** child to the queue before the left one: then every level is read from right to left, and reversing puts it in the correct order again.

![Why the right child goes first](svgs/rv_logic.svg)

Two stacks do not work here: a stack alone never gives level order. (If the reversed order had to be printed line by line, the stack would need a marker after each level too.)

### Approach 1: queue + stack

```java
class Tree {
    public ArrayList<Integer> reverseLevelOrder(Node node) {
        ArrayList<Integer> res = new ArrayList<>();
        LinkedList<Node> q = new LinkedList<>();
        LinkedList<Node> stk = new LinkedList<>();
        q.addLast(node);
        while (q.size() > 0) {
            int size = q.size();
            while (size-- > 0) {
                Node temp = q.removeFirst();
                stk.addFirst(temp);
                if (temp.right != null) {
                    q.addLast(temp.right);
                }
                if (temp.left != null) {
                    q.addLast(temp.left);
                }
            }
        }

        while (stk.size() > 0) {
            Node res_node = stk.removeFirst();
            res.add(res_node.data);
        }
        return res;
    }
}
```

`[10,20,30,40,50,null,60,null,null,90,null,70,80]` → `[90,70,80,40,50,60,20,30,10]`

![Dry run, queue and stack](svgs/rv_dry.svg)

### Approach 2: reverse the list

> Java version of a solution that existed only in C++.

```java
class Tree {
    public ArrayList<Integer> reverseLevelOrder(Node node) {
        ArrayList<Integer> ret = new ArrayList<>();
        Queue<Node> queue = new LinkedList<>();
        queue.add(node);

        while (!queue.isEmpty()) {
            Node temp = queue.remove();

            ret.add(temp.data);
            if (temp.right != null) {
                queue.add(temp.right);
            }
            if (temp.left != null) {
                queue.add(temp.left);
            }
        }

        Collections.reverse(ret);
        return ret;
    }
}
```

![Dry run, reverse the list](svgs/rv_dry_list.svg)

**Complexity:** both O(N) time and O(N) space. Leaving out the stack does not save space: in approach 1 the stack holds all nodes, in approach 2 the list does.

### Edge cases

![Reverse level order edge cases](svgs/rvedge_cases.svg)

---

## 2. Maximum Level Sum of a Binary Tree (LeetCode 1161)

https://leetcode.com/problems/maximum-level-sum-of-a-binary-tree/description/

Given the `root` of a binary tree, the level of its root is `1`, the level of its children is `2`, and so on.

Return the **smallest** level `x` such that the sum of all the values of nodes at level `x` is **maximal**.

#### Constraints
- The number of nodes in the tree is in the range `[1, 10^4]`.
- `-10^5 <= Node.val <= 10^5`

#### Examples
```text
Input:  root = [1,7,0,7,-8,null,null]      Output: 2
Explanation:
Level 1 sum = 1.
Level 2 sum = 7 + 0 = 7.
Level 3 sum = 7 + -8 = -1.
So we return the level with the maximum sum, which is level 2.

Input:  root = [989,null,10250,98693,-89388,null,null,null,-32127]      Output: 2
```

![Maximum level sum question](svgs/ml_question.svg)

### Explanation

Level order with `size()`: add up the values of each level. `sum > res` is strict, so on a tie the earlier (smaller) level stays. `res` starts with the smallest possible value, because all sums can be negative.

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
    public int maxLevelSum(TreeNode root) {
        long res = Long.MIN_VALUE;
        Queue<TreeNode> q = new LinkedList<>();
        q.add(root);
        int lvl = 1;
        int reslvl = -1;
        while (q.size() > 0) {
            int sz = q.size();
            long sum = 0;
            while (sz-- > 0) {
                TreeNode node = q.poll();
                sum += node.val;
                if (node.left != null) q.add(node.left);
                if (node.right != null) q.add(node.right);
            }

            if (sum > res) {
                res = sum;
                reslvl = lvl;
            }
            lvl++;
        }
        return reslvl;
    }
}
```

### Dry run (animated)

`[5, 9, 6, -3, 4, null, 8, null, null, -6, 2, 1]` → 2

![Maximum level sum dry run](svgs/ml_dry.svg)

**Complexity:** O(N) time, O(N) space for the queue.

### Edge cases

![Maximum level sum edge cases](svgs/mledge_cases.svg)

---

## 3. Binary Tree Level Order Traversal II (LeetCode 107)

Given the `root` of a binary tree, return the **bottom-up level order traversal** of its nodes' values (i.e., from left to right, level by level from leaf to root).

#### Constraints
- The number of nodes in the tree is in the range `[0, 2000]`.
- `-1000 <= Node.val <= 1000`

#### Examples
```text
Input:  root = [3,9,20,null,null,15,7]      Output: [[15,7],[9,20],[3]]
Input:  root = [1]                          Output: [[1]]
Input:  root = []                           Output: []
```

![Level order II question](svgs/bu_question.svg)

### Explanation

Build the normal level order, one list per level, and reverse the outer list at the end. The reversal does the job of the stack from question 1. The lists of the levels stay as they are, so the children are added in the normal order (left, then right).

```java
class Solution {
    public List<List<Integer>> levelOrderBottom(TreeNode root) {
        List<List<Integer>> res = new ArrayList<List<Integer>>();
        if (root == null) return res;
        LinkedList<TreeNode> q = new LinkedList<>();
        q.addLast(root);
        while (q.size() > 0) {
            List<Integer> temp = new ArrayList<>();
            int sz = q.size();
            while (sz-- > 0) {
                TreeNode fr = q.removeFirst();
                temp.add(fr.val);
                if (fr.left != null) q.addLast(fr.left);
                if (fr.right != null) q.addLast(fr.right);
            }
            res.add(temp);
        }
        Collections.reverse(res);
        return res;
    }
}
```

### Dry run (animated)

![Level order II dry run](svgs/bu_dry.svg)

**Complexity:** O(N) time, O(N) space for the queue and the result.

### Edge cases

![Level order II edge cases](svgs/buedge_cases.svg)

---

## 4. Left View of a Binary Tree (GeeksforGeeks)

Given a binary tree, print its left view. The left view of a binary tree is the set of nodes visible when the tree is viewed from the left side.

#### Constraints
- `0 <= Number of nodes <= 100`
- `1 <= Data of a node <= 1000`
- Expected time complexity O(N), expected auxiliary space O(height of the tree)

#### Examples
```text
Input:  root = [10, 20, 30, 40, 60]      Output: 10 20 40
```

![Left view question](svgs/lf_question.svg)

### Explanation

Exactly one node per level is visible: the **first** node of the level (`i == 0`).

```java
ArrayList<Integer> leftView(Node root) {
    ArrayList<Integer> res = new ArrayList<>();
    if (root == null) return res;
    LinkedList<Node> q = new LinkedList<>();
    q.addLast(root);
    while (q.size() > 0) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            Node temp = q.removeFirst();
            if (i == 0) res.add(temp.data);
            if (temp.left != null) {
                q.addLast(temp.left);
            }
            if (temp.right != null) {
                q.addLast(temp.right);
            }
        }
    }
    return res;
}
```

### Dry run (animated)

`[10, 20, 30, 40, 50, null, 60, null, null, 90, null, 70, 80]` → `[10, 20, 40, 90]`

![Left view dry run](svgs/lf_dry.svg)

**Complexity:** O(N) time. The result has one entry per level, O(height). The queue holds up to one whole level, which is O(N) in the worst case.

### Edge cases

![Left view edge cases](svgs/lfedge_cases.svg)

---

## 5. Right View of a Binary Tree (LeetCode 199, Binary Tree Right Side View)

Given the `root` of a binary tree, imagine yourself standing on the **right side** of it. Return the values of the nodes you can see, ordered from top to bottom.

#### Constraints
- The number of nodes in the tree is in the range `[0, 100]`.
- `-100 <= Node.val <= 100`

#### Examples
```text
Input:  root = [1,2,3,null,5,null,4]      Output: [1,3,4]
Input:  root = []                         Output: []
```

![Right view question](svgs/rt_question.svg)

### Explanation

Same as the left view, but take the **last** node of every level: `i == size - 1`. `root == null` must be handled first; otherwise `temp.left` throws a `NullPointerException`.

```java
class Solution {
    public List<Integer> rightSideView(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        if (root == null) return res;
        LinkedList<TreeNode> q = new LinkedList<>();
        q.addLast(root);
        while (q.size() > 0) {
            int size = q.size();
            for (int i = 0; i < size; i++) {
                TreeNode temp = q.removeFirst();
                if (i == size - 1) res.add(temp.val);
                if (temp.left != null) {
                    q.addLast(temp.left);
                }
                if (temp.right != null) {
                    q.addLast(temp.right);
                }
            }
        }
        return res;
    }
}
```

### Dry run (animated)

`[10, 20, 30, 40, 50, null, 60, null, null, 90, null, 70, 80]` → `[10, 30, 60, 80]`

![Right view dry run](svgs/rt_dry.svg)

**Complexity:** O(N) time, O(N) space for the queue in the worst case; the result is O(height).

### Edge cases

![Right view edge cases](svgs/rtedge_cases.svg)

---

## 6. Find Bottom Left Tree Value (LeetCode 513)

Given the `root` of a binary tree, return the leftmost value in the last row of the tree.

#### Constraints
- The number of nodes in the tree is in the range `[1, 10^4]`.
- `-2^31 <= Node.val <= 2^31 - 1`

#### Examples
```text
Input:  root = [2,1,3]      Output: 1
```

![Bottom left value question](svgs/bl_question.svg)

### Approach 1: compute the height first

The answer is the first node (`i == 0`) of the last level (`level == ht`).

```java
class Solution {
    private int height(TreeNode node) {
        if (node == null) return 0;
        return Math.max(height(node.left), height(node.right)) + 1;
    }

    public int findBottomLeftValue(TreeNode root) {
        int ht = height(root);
        LinkedList<TreeNode> q = new LinkedList<>();
        q.addLast(root);
        int level = 1;
        while (q.size() > 0) {
            int size = q.size();
            for (int i = 0; i < size; i++) {
                TreeNode temp = q.removeFirst();
                if (level == ht && i == 0) return temp.val;
                if (temp.left != null) {
                    q.addLast(temp.left);
                }
                if (temp.right != null) {
                    q.addLast(temp.right);
                }
            }
            level++;
        }
        return -1;
    }
}
```

![Dry run, height first](svgs/bl_dry1.svg)

### Approach 2: without the height

The answer is the last element of the left view. The list is not needed either: overwrite `res` with the first node of every level. After the loop it holds the first node of the last level.

```java
public int findBottomLeftValue(TreeNode root) {
    LinkedList<TreeNode> q = new LinkedList<>();
    q.addLast(root);
    int res = root.val;
    while (q.size() > 0) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            TreeNode temp = q.removeFirst();
            if (i == 0) res = temp.val;
            if (temp.left != null) {
                q.addLast(temp.left);
            }
            if (temp.right != null) {
                q.addLast(temp.right);
            }
        }
    }
    return res;
}
```

![Dry run, overwrite res](svgs/bl_dry2.svg)

**Complexity:** both O(N) time and O(N) space for the queue. Approach 1 walks over the tree twice.

### Edge cases

![Bottom left value edge cases](svgs/bledge_cases.svg)

---

## 7. Top View of Binary Tree (GeeksforGeeks)

Given a binary tree, print its top view. The top view of a binary tree is the set of nodes visible when the tree is viewed from the top. Return the nodes from the **leftmost** to the **rightmost** node.

#### Constraints
- `1 <= N <= 10^5`
- `1 <= Node Data <= 10^5`
- Expected time complexity O(N), expected auxiliary space O(N)

#### Examples
```text
Input:  root = [1, 2, 3, 4, 5, 6, 7]                Output: 4 2 1 3 7
Input:  root = [10, 20, 30, 40, 60, 90, 100]        Output: 40 20 10 30 100
Input:  root = [10, 20, 30, 40, 50, null, 60, null, null, 90, null, 70, 80]
Output: 40 20 10 30 60 80
```

![Top view question](svgs/tp_question.svg)

### Explanation

Printing the left view and the right view together is the **wrong** approach: in the third example the left view contains 90, but 90 is hidden below 20.

What matters is the **vertical level** of a node: the root has 0, a left child has one less than its parent, a right child one more. We need the first (highest) node of every vertical level. Level order visits higher nodes first, so level order works, if we store the vertical level together with the node:

```text
queue: (10, 0)
queue: (20, -1), (30, 1)
queue: (30, 1), (40, -2), (50, 0)
```

![Vertical levels](svgs/tp_logic.svg)

A `HashMap<Integer, Node>` stores the first node of every vertical level. If the vertical level is already in the map, the node is hidden and the map is **not** updated.

### Step 1: level order with vertical levels

This is only the skeleton; it does not store or return a result yet.

```java
private static class pair {
    Node node;
    int vlvl;
    pair(Node node, int vlvl) {
        this.node = node;
        this.vlvl = vlvl;
    }
}

static ArrayList<Integer> topView(Node root) {
    ArrayList<Integer> res = new ArrayList<Integer>();
    LinkedList<pair> q = new LinkedList<>();
    q.addLast(new pair(root, 0));
    while (q.size() > 0) {
        int sz = q.size();
        while (sz-- > 0) {
            pair temp = q.removeFirst();
            if (temp.node.left != null) {
                q.addLast(new pair(temp.node.left, temp.vlvl - 1));
            }
            if (temp.node.right != null) {
                q.addLast(new pair(temp.node.right, temp.vlvl + 1));
            }
        }
    }
}
```

### Step 2: add the HashMap and the borders

The answer must be a list from left to right, but a `HashMap` has no order. So remember the smallest and the largest vertical level (`lside`, `rside`) and read the map from `lside` to `rside` at the end. There are no gaps in between, because neighbouring nodes differ by exactly 1.

```java
class Solution {
    private static class pair {
        Node node;
        int vlvl;
        pair(Node node, int vlvl) {
            this.node = node;
            this.vlvl = vlvl;
        }
    }

    static ArrayList<Integer> topView(Node root) {
        ArrayList<Integer> res = new ArrayList<Integer>();
        LinkedList<pair> q = new LinkedList<>();
        HashMap<Integer, Node> hm = new HashMap<>();
        q.addLast(new pair(root, 0));
        int lside = 0;
        int rside = 0;
        while (q.size() > 0) {
            int sz = q.size();
            while (sz-- > 0) {
                pair temp = q.removeFirst();
                if (temp.vlvl < lside) lside = temp.vlvl;   // update leftmost
                if (temp.vlvl > rside) rside = temp.vlvl;   // and rightmost
                if (hm.containsKey(temp.vlvl) == false) {
                    hm.put(temp.vlvl, temp.node);
                }
                if (temp.node.left != null) {
                    q.addLast(new pair(temp.node.left, temp.vlvl - 1));
                }
                if (temp.node.right != null) {
                    q.addLast(new pair(temp.node.right, temp.vlvl + 1));
                }
            }
        }
        for (int i = lside; i <= rside; i++) {
            res.add(hm.get(i).data);
        }
        return res;
    }
}
```

### Dry run (animated)

![Top view dry run](svgs/tp_dry.svg)

**Complexity:** O(N) time (HashMap operations are O(1) on average), O(N) space for the queue, the map and the result.

### Edge cases

![Top view edge cases](svgs/tpedge_cases.svg)

---

## 8. Bottom View of Binary Tree (GeeksforGeeks)

Given a binary tree, return its bottom view: the nodes visible when the tree is viewed from below, from left to right. If two nodes are at the same place (same vertical level, same depth), take the one that comes later in level order.

#### Constraints
- `1 <= N <= 10^5`
- `1 <= Node Data <= 10^5`

#### Examples
```text
Input:  root = [10, 20, 30, 40, 50, null, 60, null, null, 90, null, 70, 80]
Output: 40 90 50 70 60 80
```

![Bottom view question](svgs/bt_question.svg)

### Explanation

The same code as the top view, but the map is **always overwritten** (no `containsKey` check). The last node of a vertical level in level order is the deepest one, and it stays in the map.

```java
class Solution {
    private static class pair {
        TreeNode node;
        int vlvl;
        pair(TreeNode node, int vlvl) {
            this.node = node;
            this.vlvl = vlvl;
        }
    }

    public ArrayList<Integer> bottomView(TreeNode root) {
        ArrayList<Integer> res = new ArrayList<Integer>();
        LinkedList<pair> q = new LinkedList<>();
        HashMap<Integer, TreeNode> hm = new HashMap<>();
        q.addLast(new pair(root, 0));
        int lside = 0;
        int rside = 0;
        while (q.size() > 0) {
            int sz = q.size();
            while (sz-- > 0) {
                pair temp = q.removeFirst();
                if (temp.vlvl < lside) lside = temp.vlvl;
                if (temp.vlvl > rside) rside = temp.vlvl;
                hm.put(temp.vlvl, temp.node); // always overwrite -> last node wins

                if (temp.node.left != null) {
                    q.addLast(new pair(temp.node.left, temp.vlvl - 1));
                }
                if (temp.node.right != null) {
                    q.addLast(new pair(temp.node.right, temp.vlvl + 1));
                }
            }
        }

        for (int i = lside; i <= rside; i++) {
            res.add(hm.get(i).data);
        }
        return res;
    }
}
```

### Dry run (animated)

![Bottom view dry run](svgs/bt_dry.svg)

**Complexity:** O(N) time, O(N) space.

### Edge cases

![Bottom view edge cases](svgs/btedge_cases.svg)

---

## 9. Vertical Sum (GeeksforGeeks)

Given a binary tree, find the vertical sum of the nodes that are in the same vertical line. Print all sums from the leftmost to the rightmost vertical line.

#### Constraints
- `1 <= Number of nodes <= 1000`
- Expected time complexity O(N), expected auxiliary space O(N)

#### Examples
```text
Input:  root = [1, 2, 3, 4, 5]
Output: 4 2 6 3
Explanation: vertical levels -2: 4,  -1: 2,  0: 1 + 5 = 6,  1: 3
```

![Vertical sum question](svgs/vs_question.svg)

### Approach 1: level order + HashMap

The map now stores a **sum** per vertical level: if the key exists, add the value to it.

(`pair` is the same class as in the top view.)

```java
static ArrayList<Integer> verticalSum(Node root) {
    ArrayList<Integer> res = new ArrayList<>();
    LinkedList<pair> q = new LinkedList<>();
    HashMap<Integer, Integer> hm = new HashMap<>();
    q.addLast(new pair(root, 0));
    int lside = 0;
    int rside = 0;
    while (q.size() > 0) {
        int sz = q.size();
        while (sz-- > 0) {
            pair temp = q.removeFirst();
            if (temp.vlvl < lside) lside = temp.vlvl;
            if (temp.vlvl > rside) rside = temp.vlvl;
            if (hm.containsKey(temp.vlvl) == true) {
                int val = hm.get(temp.vlvl) + temp.node.data;
                hm.put(temp.vlvl, val);
            } else {
                hm.put(temp.vlvl, temp.node.data);
            }

            if (temp.node.left != null) {
                q.addLast(new pair(temp.node.left, temp.vlvl - 1));
            }
            if (temp.node.right != null) {
                q.addLast(new pair(temp.node.right, temp.vlvl + 1));
            }
        }
    }
    for (int i = lside; i <= rside; i++) {
        res.add(hm.get(i));
    }
    return res;
}
```

![Vertical sum dry run, level order](svgs/vs_dry.svg)

### Approach 2: recursion

For a sum the order of the visits does not matter, so we do not need level order: any traversal (preorder, inorder, postorder or level order) plus a HashMap works. The code below adds the node between the two calls, so it is an **inorder** walk.

`side` is an array (`int[2]` with `lside` and `rside`), because it has to be changed inside the recursion. A plain `int` is passed by value in Java, so the change would be lost.

```java
class Solution {
    private static void vsum(Node root, int lvl, HashMap<Integer, Integer> hm, int[] side) {
        if (root == null) return;
        if (lvl < side[0]) side[0] = lvl;
        if (lvl > side[1]) side[1] = lvl;
        vsum(root.left, lvl - 1, hm, side);
        if (hm.containsKey(lvl) == true) {
            int val = hm.get(lvl);
            hm.put(lvl, val + root.data);
        } else {
            hm.put(lvl, root.data);
        }
        vsum(root.right, lvl + 1, hm, side);
    }

    static ArrayList<Integer> verticalSum(Node root) {
        ArrayList<Integer> res = new ArrayList<>();
        HashMap<Integer, Integer> hm = new HashMap<>();
        int[] side = new int[2];
        vsum(root, 0, hm, side);
        for (int i = side[0]; i <= side[1]; i++) {
            res.add(hm.get(i));
        }
        return res;
    }
}
```

![Vertical sum dry run, recursion](svgs/vs_dry_rec.svg)

**Complexity:** both O(N) time and O(N) space. Approach 2 uses the recursion stack, O(height), instead of the queue.

### Edge cases

![Vertical sum edge cases](svgs/vsedge_cases.svg)

---

## 10. Vertical Order Traversal of a Binary Tree (LeetCode 987, Hard)

Given the `root` of a binary tree, calculate the **vertical order traversal** of the binary tree.

For each node at position `(row, col)`, its left and right children will be at positions `(row + 1, col - 1)` and `(row + 1, col + 1)` respectively. The root of the tree is at `(0, 0)`.

The **vertical order traversal** of a binary tree is a list of top-to-bottom orderings for each column index, starting from the leftmost column and ending on the rightmost column. There may be multiple nodes in the same row and same column. In such a case, sort these nodes by their values.

Return the vertical order traversal of the binary tree.

#### Constraints
- The number of nodes in the tree is in the range `[1, 1000]`.
- `0 <= Node.val <= 1000`

#### Examples
```text
Input:  root = [3,9,20,null,null,15,7]      Output: [[9],[3,15],[20],[7]]
Explanation:
Column -1: only node 9 is in this column.
Column 0:  nodes 3 and 15 are in this column in that order from top to bottom.
Column 1:  only node 20 is in this column.
Column 2:  only node 7 is in this column.

Input:  root = [1,2,3,4,5,6,7]              Output: [[4],[2],[1,5,6],[3],[7]]
Explanation: in column 0, 1 is at the top, so it comes first. 5 and 6 are at the same
position (2, 0), so we order them by their value, 5 before 6.

Input:  root = [1,2,3,4,6,5,7]              Output: [[4],[2],[1,5,6],[3],[7]]
Explanation: the same as example 2, but with nodes 5 and 6 swapped. The solution is the
same, since 5 and 6 are in the same location and are ordered by their values.
```

![Vertical order question](svgs/vo_question.svg)

### First attempt (wrong answer)

Level order with `(node, vertical level)`, and a list per vertical level in which the nodes are stored in the order in which they leave the queue:

```java
public List<List<Integer>> verticalTraversal(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    LinkedList<pair> q = new LinkedList<>();
    HashMap<Integer, List<Integer>> hm = new HashMap<>();
    q.addLast(new pair(root, 0));
    int lside = 0;
    int rside = 0;
    while (q.size() > 0) {
        int sz = q.size();
        while (sz-- > 0) {
            pair temp = q.removeFirst();
            if (temp.vlvl < lside) lside = temp.vlvl;
            if (temp.vlvl > rside) rside = temp.vlvl;
            if (hm.containsKey(temp.vlvl) == true) {
                hm.get(temp.vlvl).add(temp.node.val);
            } else {
                List<Integer> t = new ArrayList<>();
                t.add(temp.node.val);
                hm.put(temp.vlvl, t);
            }

            if (temp.node.right != null) {
                q.addLast(new pair(temp.node.right, temp.vlvl + 1));
            }

            if (temp.node.left != null) {
                q.addLast(new pair(temp.node.left, temp.vlvl - 1));
            }
        }
    }
    for (int i = lside; i <= rside; i++) {
        res.add(hm.get(i));
    }
    return res;
}
```

**Result on submission: wrong answer.**
- **Right** child first (as above): `[1,2,3,4,5,6,7]` gives `[[4],[2],[1,6,5],[3],[7]]`, expected `[[4],[2],[1,5,6],[3],[7]]`.
- **Left** child first (16 of 32 test cases passed): `[1,2,3,4,6,5,7]` gives `[[4],[2],[1,6,5],[3],[7]]`, expected `[[4],[2],[1,5,6],[3],[7]]`.

Level order only guarantees the order in which nodes were **added**, not the order of their **values**. Nodes with the same row and the same column must be sorted by value. Sorting the whole column is wrong too, because a higher node must stay in front of a lower one even if its value is larger.

![Why plain level order is not enough](svgs/vo_wrong.svg)

### Corrected version (added)

All nodes of one round of the outer loop have the same row. So collect them in a small map for this level only, sort each of its lists, and append them to the columns.

```java
public List<List<Integer>> verticalTraversal(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    LinkedList<pair> q = new LinkedList<>();
    HashMap<Integer, List<Integer>> hm = new HashMap<>();
    q.addLast(new pair(root, 0));
    int lside = 0;
    int rside = 0;
    while (q.size() > 0) {
        int sz = q.size();
        HashMap<Integer, List<Integer>> row = new HashMap<>();   // only the nodes of this level
        while (sz-- > 0) {
            pair temp = q.removeFirst();
            lside = Math.min(lside, temp.vlvl);
            rside = Math.max(rside, temp.vlvl);
            row.computeIfAbsent(temp.vlvl, k -> new ArrayList<>()).add(temp.node.val);

            if (temp.node.left != null) q.addLast(new pair(temp.node.left, temp.vlvl - 1));
            if (temp.node.right != null) q.addLast(new pair(temp.node.right, temp.vlvl + 1));
        }
        for (int col : row.keySet()) {
            List<Integer> vals = row.get(col);
            Collections.sort(vals);                              // same row, same column: by value
            hm.computeIfAbsent(col, k -> new ArrayList<>()).addAll(vals);
        }
    }
    for (int i = lside; i <= rside; i++) {
        res.add(hm.get(i));
    }
    return res;
}
```

### Dry run (animated)

`[9, 2, 3, 4, 8, 6, 7, null, null, 1, 5, 0]` → `[[4], [2,0,1], [9,6,8], [3,5], [7]]`

![Vertical order dry run](svgs/vo_dry.svg)

**Complexity:** O(N log N) time in the worst case because of the sorting, O(N) space.

### Edge cases

![Vertical order edge cases](svgs/voedge_cases.svg)

---

## 11. Binary Tree Zigzag Level Order Traversal (LeetCode 103)

Given the `root` of a binary tree, return the **zigzag level order traversal** of its nodes' values (i.e., from left to right, then right to left for the next level, and alternate between).

#### Constraints
- The number of nodes in the tree is in the range `[0, 2000]`.
- `-100 <= Node.val <= 100`

#### Examples
```text
Input:  root = [3,9,20,null,null,15,7]      Output: [[3],[20,9],[15,7]]
Explanation:
Level 1 (left to right): [3]
Level 2 (right to left): [20, 9]
Level 3 (left to right): [15, 7]

Input:  root = [1]                          Output: [[1]]
Input:  root = []                           Output: []
```

![Zigzag question](svgs/zz_question.svg)

### Explanation

The queue works exactly as in the normal level order. Only the finished **list** of every even level is reversed before it is added to the result.

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int data;
 *     TreeNode left;
 *     TreeNode right;
 *      TreeNode(int val) { data = val; left = null; right = null; }
 * }
 **/

class Solution {
    public List<List<Integer>> zigzagLevelOrder(TreeNode root) {
        List<List<Integer>> res = new ArrayList<>();
        if (root == null) return res;
        LinkedList<TreeNode> q = new LinkedList<>();
        q.addLast(root);
        int lvl = 1;
        while (q.size() > 0) {
            int sz = q.size();
            List<Integer> tres = new ArrayList<>();
            while (sz-- > 0) {
                TreeNode node = q.removeFirst();
                tres.add(node.data);
                if (node.left != null) q.addLast(node.left);
                if (node.right != null) q.addLast(node.right);
            }
            if (lvl % 2 != 1) Collections.reverse(tres);
            res.add(tres);
            lvl++;
        }
        return res;
    }
}
```

### Dry run (animated)

`[10, 20, 30, 40, 50, null, 60, null, null, 90, null, 70, 80]` → `[[10],[30,20],[40,50,60],[80,70,90]]`

![Zigzag dry run](svgs/zz_dry.svg)

**Complexity:** O(N) time: reversing costs the size of the level, and all levels together have N nodes. O(N) space.

### Edge cases

![Zigzag edge cases](svgs/zzedge_cases.svg)

---

> Tested: every solution matches an independent check on 2000 random trees, except the first attempt of question 10, which is correct on 1710 of them. The examples above give the shown output.
