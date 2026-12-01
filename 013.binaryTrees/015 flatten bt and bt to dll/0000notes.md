# Q1. Number of Good Pairs (LeetCode 1512)

Not a tree question — this one was solved separately as a LeetCode daily challenge, but kept here in the same notes file.

**Problem:** Given an array of integers `nums`, return *the number of **good pairs***.

A pair `(i, j)` is called *good* if `nums[i] == nums[j]` and `i < j`.

**Example 1:**
```
Input: nums = [1,2,3,1,1,3]
Output: 4
Explanation: There are 4 good pairs (0,3), (0,4), (3,4), (2,5) 0-indexed.
```

**Example 2:**
```
Input: nums = [1,1,1,1]
Output: 6
Explanation: Each pair in the array are good.
```

**Example 3:**
```
Input: nums = [1,2,3]
Output: 0
```

**Constraints:**
- `1 <= nums.length <= 100`
- `1 <= nums[i] <= 100`

## Approach 1: Brute force

### Code

**Java**

```java
class Solution {
    public int numIdenticalPairs(int[] nums) {
        int res = 0;
        for (int i = 0; i < nums.length; i++) {
            for (int j = i + 1; j < nums.length; j++) {
                if (nums[i] == nums[j]) res++;
            }
        }
        return res;
    }
}
```



### Dry Run

![Good pairs, brute force](svgs/01a_good_pairs_brute.svg)

**Time: `O(n^2)`. Space: `O(1)`.**

## Approach 2: Sort and nC2

### Explanation

![Why nC2](svgs/01b_good_pairs_why_nc2.svg)

### Code

**Java**

```java
class Solution {
    public int numIdenticalPairs(int[] nums) {
        Arrays.sort(nums);
        int res = 0;
        for (int i = 0; i < nums.length; ) {
            int cnt = 1;
            int val = nums[i++];
            while (i < nums.length && nums[i] == val) {
                cnt++;
                i++;
            }
            res += (cnt * (cnt - 1)) / 2;
        }
        return res;
    }
}
```

**C++**

```cpp
class Solution {
public:
    int numIdenticalPairs(vector<int>& nums) {
        sort(nums.begin(), nums.end());
        int res = 0;
        for (int i = 0; i < (int)nums.size(); ) {
            int cnt = 1;
            int val = nums[i++];
            while (i < (int)nums.size() && nums[i] == val) {
                cnt++;
                i++;
            }
            res += (cnt * (cnt - 1)) / 2;
        }
        return res;
    }
};
```

### Dry Run

![Good pairs, sort](svgs/01c_good_pairs_sort.svg)

**Time: `O(n log n)`** for sorting. **Space: `O(1)` extra**, apart from what the sort itself uses.

## Approach 3: HashMap

### Code

**Java**

```java
class Solution {
    public int numIdenticalPairs(int[] nums) {
        HashMap<Integer, Integer> map = new HashMap<>();
        int res = 0;
        for (int num : nums) {
            res += map.getOrDefault(num, 0);
            map.put(num, map.getOrDefault(num, 0) + 1);
        }
        return res;
    }
}
```

**C++**

```cpp
class Solution {
public:
    int numIdenticalPairs(vector<int>& nums) {
        unordered_map<int, int> map;
        int res = 0;
        for (int num : nums) {
            res += map[num];
            map[num]++;
        }
        return res;
    }
};
```

### Dry Run

![Good pairs, map](svgs/01d_good_pairs_map.svg)

**Time: `O(n)`. Space: `O(n)`** for the map.

---

# Q2. Flatten Binary Tree to Linked List (LeetCode 114)

**Problem:** Given the `root` of a binary tree, flatten the tree into a "linked list":
- The "linked list" should use the same `TreeNode` class where the `right` child pointer points to the next node in the list and the `left` child pointer is always `null`.
- The "linked list" should be in the same order as a **pre-order traversal** of the binary tree.

**Example 1:**
```
Input: root = [1,2,5,3,4,null,6]
Output: [1,null,2,null,3,null,4,null,5,null,6]
```
```
        1                    1
      /   \                    \
     2     5        ->           2
    / \      \                     \
   3   4      6                     3
                                      \
                                       4
                                        \
                                         5
                                          \
                                           6
```

**Example 2:**
```
Input: root = []
Output: []
```

**Example 3:**
```
Input: root = [0]
Output: [0]
```

**Constraints:**
- The number of nodes in the tree is in the range `[0, 2000]`.
- `-100 <= Node.val <= 100`

**Follow up:** Can you flatten the tree in-place (with `O(1)` extra space)?

## Explanation

![Flatten, the idea](svgs/02a_flatten_idea.svg)

## Approach 1: Recursion returning Pair(head, tail)

### Code

**Java**

```java
class Solution {
    class Pair {
        TreeNode head;
        TreeNode tail;
        Pair(TreeNode head, TreeNode tail) {
            this.head = head;
            this.tail = tail;
        }
    }

    private Pair helper(TreeNode root) {
        if (root.left == null && root.right == null) {
            return new Pair(root, root);
        }
        Pair lp = null;
        Pair rp = null;
        if (root.left != null) lp = helper(root.left);
        if (root.right != null) rp = helper(root.right);
        if (root.left != null && root.right != null)
            lp.tail.right = rp.head;
        TreeNode tail = (root.right == null) ? lp.tail : rp.tail;
        Pair res = new Pair(root, tail);
        res.head.right = (root.left != null) ? lp.head : rp.head;
        res.head.left = null;
        return res;
    }

    public void flatten(TreeNode root) {
        if (root == null) return;
        helper(root);
    }
}
```

**C++**

```cpp
class Solution {
    struct Pair {
        TreeNode* head;
        TreeNode* tail;
        Pair(TreeNode* head, TreeNode* tail) : head(head), tail(tail) {}
    };

    Pair helper(TreeNode* root) {
        if (root->left == nullptr && root->right == nullptr) {
            return Pair(root, root);
        }
        Pair* lp = nullptr;
        Pair* rp = nullptr;
        Pair lpVal(nullptr, nullptr), rpVal(nullptr, nullptr);
        if (root->left != nullptr) { lpVal = helper(root->left); lp = &lpVal; }
        if (root->right != nullptr) { rpVal = helper(root->right); rp = &rpVal; }
        if (root->left != nullptr && root->right != nullptr)
            lp->tail->right = rp->head;
        TreeNode* tail = (root->right == nullptr) ? lp->tail : rp->tail;
        Pair res(root, tail);
        res.head->right = (root->left != nullptr) ? lp->head : rp->head;
        res.head->left = nullptr;
        return res;
    }

public:
    void flatten(TreeNode* root) {
        if (root == nullptr) return;
        helper(root);
    }
};
```

### Dry Run 1

![Flatten using Pair](svgs/02b_flatten_pair_small.svg)

### Dry Run 2: a bigger tree

![Flatten using Pair, bigger tree](svgs/02c_flatten_pair_big.svg)

**Time: `O(n)`. Space: `O(h)`** for the recursion stack, where `h` is the height of the tree.

![alt text](<010flatten bt and bt to dll_240401_000940(3).jpg>)

## Approach 2: Right, left, node (reverse of preorder)

### Explanation

![Why right, left, node](svgs/02d_flatten_reverse_idea.svg)

### Code

**Java**

```java
class Solution {
    TreeNode prev = null;

    public void flatten(TreeNode root) {
        if (root == null) return;
        flatten(root.right); // traverse till rightmost.
        flatten(root.left);  // got to left of right most
        root.left = null;    // set left as null
        root.right = prev;   // set right to previously traversed node
        prev = root;          // set prev to current node.
    }
}
```

**C++**

```cpp
class Solution {
    TreeNode* prev = nullptr;

public:
    void flatten(TreeNode* root) {
        if (root == nullptr) return;
        flatten(root->right); // traverse till rightmost.
        flatten(root->left);  // got to left of right most
        root->left = nullptr; // set left as null
        root->right = prev;   // set right to previously traversed node
        prev = root;          // set prev to current node.
    }
};
```

### Dry Run

![Flatten, right left node](svgs/02e_flatten_reverse_preorder.svg)

**Time: `O(n)`. Space: `O(h)`** for the recursion stack.

![alt text](<010flatten bt and bt to dll_240401_000940(5).jpg>)

## Approach 3: Iterative, O(1) space (follow up)

### Code

**Java**

```java
class Solution {
    public void flatten(TreeNode root) {
        TreeNode curr = root;
        while (curr != null) {
            if (curr.left != null) {
                TreeNode prev = curr.left;
                while (prev.right != null) prev = prev.right; // rightmost node of the left subtree

                prev.right = curr.right;
                curr.right = curr.left;
                curr.left = null;
            }
            curr = curr.right;
        }
    }
}
```

**C++**

```cpp
class Solution {
public:
    void flatten(TreeNode* root) {
        TreeNode* curr = root;
        while (curr != nullptr) {
            if (curr->left != nullptr) {
                TreeNode* prev = curr->left;
                while (prev->right != nullptr) prev = prev->right; // rightmost node of the left subtree

                prev->right = curr->right;
                curr->right = curr->left;
                curr->left = nullptr;
            }
            curr = curr->right;
        }
    }
};
```

### Dry Run

![Flatten in O(1) space](svgs/02f_flatten_o1_space.svg)

**Time: `O(n)`.** Each `right` pointer is walked by `prev` at most once, and by `curr` at most once. **Space: `O(1)`.**

---

# Q3. Binary Tree to CDLL (GFG)

**Problem:** Given a Binary Tree of `N` edges. The task is to convert this to a Circular Doubly Linked List (**CDLL**) in-place. The `left` and `right` pointers in nodes are to be used as previous and next pointers respectively in the converted CDLL. The order of nodes in the CDLL must be the same as Inorder of the given Binary Tree. The first node of Inorder traversal (leftmost node in BT) must be the head node of the CDLL.

**Example 1:**
```
Input:
      1
    /   \
   3     2
Output:
3 1 2
2 1 3
Explanation: After converting tree to CDLL when CDLL is traversed from head to
tail and then tail to head, elements are displayed as in the output.
```

**Example 2:**
```
Input:
       10
      /   \
    20     30
   /  \
  40    60
Output:
40 20 60 10 30
30 10 60 20 40
Explanation: After converting tree to CDLL, when CDLL is traversed from head to
tail and then tail to head, elements are displayed as in the output.
```

**Constraints:**
- `1 <= N <= 10^3`
- `1 <= Data of a node <= 10^4`

**Expected Time Complexity:** `O(N)`. **Expected Auxiliary Space:** `O(h)`, where `h` = height of tree.

## Explanation

![CDLL, the idea](svgs/03a_cdll_idea.svg)

## First attempt (wrong)

![CDLL, first attempt](svgs/03b_cdll_first_attempt_wrong.svg)

![alt text](<010flatten bt and bt to dll_240401_000940(7).jpg>) ![alt text](<010flatten bt and bt to dll_240401_000940(8).jpg>)

## Correct approach: small circular lists and `concat`

### Code

**Java**

```java
class Solution {
    Node bTreeToClist(Node root) {
        return helper(root);
    }

    Node helper(Node node) {
        if (node == null) {
            return null;
        }
        Node lhead = helper(node.left);
        Node rhead = helper(node.right);

        Node onl = node;
        onl.left = onl.right = onl;

        Node s1 = concat(lhead, onl);
        Node s2 = concat(s1, rhead);

        return s2;
    }

    Node concat(Node h1, Node h2) {
        if (h1 == null) {
            return h2;
        } else if (h2 == null) {
            return h1;
        }

        Node t1 = h1.left;
        Node t2 = h2.left;

        t1.right = h2;
        h2.left = t1;

        t2.right = h1;
        h1.left = t2;

        return h1;
    }
}
```

**C++**

```cpp
class Solution {
    Node* concat(Node* h1, Node* h2) {
        if (h1 == nullptr) {
            return h2;
        } else if (h2 == nullptr) {
            return h1;
        }

        Node* t1 = h1->left;
        Node* t2 = h2->left;

        t1->right = h2;
        h2->left = t1;

        t2->right = h1;
        h1->left = t2;

        return h1;
    }

    Node* helper(Node* node) {
        if (node == nullptr) {
            return nullptr;
        }
        Node* lhead = helper(node->left);
        Node* rhead = helper(node->right);

        Node* onl = node;
        onl->left = onl->right = onl;

        Node* s1 = concat(lhead, onl);
        Node* s2 = concat(s1, rhead);

        return s2;
    }

public:
    Node* bTreeToClist(Node* root) {
        return helper(root);
    }
};
```

### Dry Run 1

![CDLL dry run 1](svgs/03c_cdll_dry_run_small.svg)

### Dry Run 2

![CDLL dry run 2](svgs/03d_cdll_dry_run_example2.svg)

### Dry Run 3: a bigger tree

![CDLL dry run 3](svgs/03e_cdll_dry_run_page.svg)

**Time: `O(N)`.** Each `concat` changes only 4 pointers. **Space: `O(h)`** for the recursion stack.

![alt text](<010flatten bt and bt to dll_240401_000940(9).jpg>) ![alt text](<010flatten bt and bt to dll_240401_000940(10).jpg>) ![alt text](<010flatten bt and bt to dll_240401_000940(11).jpg>) ![alt text](<010flatten bt and bt to dll_240401_000940(12).jpg>)

---

# Q4. Construct Tree from Inorder and LevelOrder (GFG)

**Problem:** Given inorder and level-order traversals of a Binary Tree, construct the Binary Tree and return the root Node.

**Input:** First line consists of `T` test cases. First line of every test case consists of `N`, denoting number of elements in respective arrays. Second and third line consists of arrays containing Inorder and Level-order traversal respectively.

**Output:** Single line output, print the preOrder traversal of the constructed tree.

**Constraints:** `1 <= T <= 100`, `1 <= N <= 100`.

**Example:**
```
Input:
2
3
1 0 2
0 1 2
7
3 1 4 0 5 2 6
0 1 2 3 4 5 6
Output:
0 1 2
0 1 3 4 2 5 6
```

## Explanation

![Why smallest level index is the root](svgs/04a_in_level_why.svg)

## Code

**Java**

```java
class GfG
{
    Node buildTree(int inord[], int level[])
    {
        HashMap<Integer, Integer> map = new HashMap<>();
        for(int i = 0; i < level.length; i++){
            map.put(level[i], i);
        }
        
        Node root = helper(inord, map, 0, inord.length - 1);
        return root;
    }
    
    public Node helper(int[] inord, HashMap<Integer, Integer> map, int lo, int hi){
        if(lo > hi){
            return null;
        }
        
        int minidx = lo; // assuming lo of inorder has least index in levelorder
        for(int i = lo + 1; i <= hi; i++){
            if(map.get(inord[i]) < map.get(inord[minidx])){
                minidx = i;
            }
        }
        
        Node node = new Node(inord[minidx]);
        node.left = helper(inord, map, lo, minidx - 1);
        node.right = helper(inord, map, minidx + 1, hi);
        
        return node;
    }
}
```

**C++**

```cpp
class GfG
{
public:
    Node* buildTree(int inord[], int level[], int n)
    {
        unordered_map<int, int> map;
        for (int i = 0; i < n; i++) {
            map[level[i]] = i;
        }

        Node* root = helper(inord, map, 0, n - 1);
        return root;
    }

    Node* helper(int inord[], unordered_map<int, int>& map, int lo, int hi) {
        if (lo > hi) {
            return nullptr;
        }

        int minidx = lo; // assuming lo of inorder has least index in levelorder
        for (int i = lo + 1; i <= hi; i++) {
            if (map[inord[i]] < map[inord[minidx]]) {
                minidx = i;
            }
        }

        Node* node = new Node(inord[minidx]);
        node->left = helper(inord, map, lo, minidx - 1);
        node->right = helper(inord, map, minidx + 1, hi);

        return node;
    }
};
```

## Dry Run 1

![Inorder and level order](svgs/04b_in_level_dry_run.svg)

## Dry Run 2: a bigger tree

![Inorder and level order, bigger tree](svgs/04c_in_level_page.svg)

## Complexity

| Tree | Time | Why |
|---|---|---|
| Balanced | `O(N log N)` | each level scans `N` elements in total, and there are `log N` levels |
| Skewed | `O(N^2)` | `(N-1) + (N-2) + ... + 1` comparisons, like Quick Sort |

![Skewed tree](svgs/04d_in_level_skewed.svg)

**Space: `O(N)`** for the map, plus `O(h)` for the recursion stack.

![alt text](<010flatten bt and bt to dll_240401_000940(14).jpg>) ![alt text](<010flatten bt and bt to dll_240401_000940(15).jpg>) ![alt text](<010flatten bt and bt to dll_240401_000940(16).jpg>) ![alt text](<010flatten bt and bt to dll_240401_000940(17).jpg>)

---

# Q5. Distribute Coins in Binary Tree (LeetCode 979)

**Problem:** You are given the `root` of a binary tree with `n` nodes where each `node` in the tree has `node.val` coins. There are `n` coins in total throughout the whole tree.

In one move, we may choose two adjacent nodes and move one coin from one node to another. A move may be from parent to child, or from child to parent.

Return *the **minimum** number of moves required to make every node have **exactly** one coin*.

**Example 1:**
```
Input: root = [3,0,0]
Output: 2
Explanation: From the root of the tree, we move one coin to
its left child, and one coin to its right child.
```

**Example 2:**
```
Input: root = [0,3,0]
Output: 3
Explanation: From the left child of the root, we move two coins to the root [taking two moves].
Then, we move one coin from the root of the tree to the right child.
```

**Constraints:**
- The number of nodes in the tree is `n`.
- `1 <= n <= 100`
- `0 <= Node.val <= n`
- The sum of all `Node.val` is `n`.

## Explanation

![Distribute coins, the idea](svgs/05a_coins_idea.svg)

## Code

**Java**

```java
class Solution {
    int movements=0;
    private class Pair{
        int node;
        int coins;
        Pair(int node,int coins){
            this.node=node;
            this.coins=coins;
        }
    }
    private Pair movements(TreeNode node){
        if(node==null) return new Pair(0,0);
        Pair lpair=movements(node.left);
        Pair rpair=movements(node.right);
        int nodes=lpair.node+rpair.node+1;
        int coins=lpair.coins+rpair.coins+node.val;
        movements+=Math.abs(nodes-coins);
        return new Pair(nodes,coins);
    }
    public int distributeCoins(TreeNode root) {
        movements(root);
        return movements;
    }
}
```

**C++**

```cpp
class Solution {
    int movements = 0;
    struct Pair {
        int node;
        int coins;
        Pair(int node, int coins) : node(node), coins(coins) {}
    };

    Pair solve(TreeNode* node) {
        if (node == nullptr) return Pair(0, 0);
        Pair lpair = solve(node->left);
        Pair rpair = solve(node->right);
        int nodes = lpair.node + rpair.node + 1;
        int coins = lpair.coins + rpair.coins + node->val;
        movements += abs(nodes - coins);
        return Pair(nodes, coins);
    }

public:
    int distributeCoins(TreeNode* root) {
        solve(root);
        return movements;
    }
};
```

## Dry Run 1

![Coins, example 1](svgs/05b_coins_300.svg)

## Dry Run 2

![Coins, example 2](svgs/05c_coins_030.svg)

## Dry Run 3: a bigger tree

![Coins, bigger tree](svgs/05d_coins_page.svg)

**Time: `O(n)`.** Each node is visited once. **Space: `O(h)`** for the recursion stack.

 ![alt text](<010flatten bt and bt to dll_240401_000940(19).jpg>) ![alt text](<010flatten bt and bt to dll_240401_000940(20).jpg>) ![alt text](<010flatten bt and bt to dll_240401_000940(21).jpg>) ![alt text](<010flatten bt and bt to dll_240401_000940(22).jpg>)
