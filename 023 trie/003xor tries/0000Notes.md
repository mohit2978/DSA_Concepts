# Q1. Maximum XOR of Two Numbers in an Array (LeetCode 421)

Link--> https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/

## Question

Given an integer array `nums`, return the maximum result of `nums[i] XOR nums[j]`, where `0 <= i <= j < n`.

```text
Input: nums = [3,10,5,25,2,8]
Output: 28
Explanation: The maximum result is 5 XOR 25 = 28.

Input: nums = [14,70,53,83,49,91,36,80,92,51,66,70]
Output: 127
```

**Constraints:**

- `1 <= nums.length <= 2 * 10^5`
- `0 <= nums[i] <= 2^31 - 1`

**Hint:** tries can be used where we have bitwise operations: a number is a string of bits, and we deal with its prefixes.

## Explanation

### XOR: when is the result 1?

![1a xor](svgs/1a_xor.svg)

### Think of the numbers in binary. Brute force

![1b brute](svgs/1b_brute.svg)

### Why do we start from the MSB?

![1c msb](svgs/1c_msb.svg)

### Insert 11000, 00010, 01010, 10110, 10011

![1d insert](svgs/1d_insert.svg)

### Search the best partner of 11000

![1e search](svgs/1e_search.svg)

### How to read one bit, and its opposite

![1f bits](svgs/1f_bits.svg)

### Why from bit 30 and not 31?

![1g bit30](svgs/1g_bit30.svg)

### Sir's way (max_xor) and the leaf trick

![1h sir](svgs/1h_sir.svg)

## Code (Java, 185 ms)

```java
class Solution {
class Trie {
    Node root;
     class Node{
        int no;
        Node[] next;
        public Node(){
            this.no=0;
            this.next=new Node[2];
        }
    }
     
    public Trie() {
         root=new Node();
       
    }
    
    public void insert(int n) {
        Node node=root;
        for(int i=30;i>=0;i--){
            int bit=(n & (1<<i))==0?0:1;
            if(node.next[bit]==null){
                node.next[bit]=new Node();
            }
            node=node.next[bit];
        }
        node.no=n;
    }
    
    public int searchMaxXor(int n) {
        Node node=root;
        for(int i=30;i>=0;i--){
            int bit=(n&(1<<i))==0?0:1;
            if(node.next[1-bit]==null){
                node=node.next[bit];
            }
            else node=node.next[1-bit];
        }
        return n^node.no;
      }
}
    public int findMaximumXOR(int[] nums) {
        Trie t=new Trie();
        for(int n:nums){
            t.insert(n);
        }
        int mxXor=Integer.MIN_VALUE;
        for(int n:nums){
            mxXor=Math.max(mxXor,t.searchMaxXor(n));
        }
        return mxXor;
    }
}
```

## Sir's code (builds `max_xor` while walking)

```java
// searching part of Sir's code (only this part is on the page)
for(int i = 30; i >= 0; i--){
    int bit = (num & (1 << i)) == 0? 0: 1;
    int cbit = Math.abs(bit - 1);

    if(temp.children[cbit] != null){
        temp = temp.children[cbit];
        max_xor = max_xor | (1 << i);
    } else {
        temp = temp.children[bit];
    }
}

res = Math.max(res, max_xor);
```

## AI code (one pass)

```java
class Solution {
    // 1. Make Node static to save memory (no reference to outer class)
    static class Node {
        Node[] children = new Node[2];
        // We don't strictly need to store 'no' at the leaf if we track the value sum, 
        // but your approach is easier to code!
        int value; 
    }

    static class Trie {
        Node root;

        public Trie() {
            root = new Node();
        }

        public void insert(int num) {
            Node node = root;
            for (int i = 30; i >= 0; i--) {
                int bit = (num >> i) & 1; // Faster than (n & (1<<i))
                if (node.children[bit] == null) {
                    node.children[bit] = new Node();
                }
                node = node.children[bit];
            }
            node.value = num; // Store value at leaf
        }

        public int getMaxXor(int num) {
            Node node = root;
            for (int i = 30; i >= 0; i--) {
                int bit = (num >> i) & 1;
                int opposite = 1 - bit;
                
                // GREEDY STRATEGY: Try to go opposite
                if (node.children[opposite] != null) {
                    node = node.children[opposite];
                } else {
                    // No choice, forced to go same way
                    node = node.children[bit];
                }
            }
            // XOR the input with the best match we found
            return num ^ node.value;
        }
    }

    public int findMaximumXOR(int[] nums) {
        Trie trie = new Trie();
        
        // Optimization: Insert first number to avoid checking "is Trie empty"
        trie.insert(nums[0]);
        
        int maxXor = 0;
        
        // One-Pass Optimization:
        // We can insert and search in one loop.
        // Even if we search before inserting everyone, it works because XOR is commutative.
        // (A ^ B is the same as B ^ A)
        for (int i = 1; i < nums.length; i++) {
            trie.insert(nums[i]);
            maxXor = Math.max(maxXor, trie.getMaxXor(nums[i]));
        }
        
        return maxXor;
    }
}
```

### Dry run of the one-pass loop

![1l onepass](svgs/1l_onepass.svg)

### What is different in the AI code?

![1m ai](svgs/1m_ai.svg)

## Detailed Dry Runs

### Dry Run 1: [3, 10, 5, 25, 2, 8]

![1i dry1](svgs/1i_dry1.svg)

### Dry Run 2: example 2 (12 numbers)

![1j dry2](svgs/1j_dry2.svg)

### Dry Run 3: [8, 10, 2], every bit of every insert

![1k dry3](svgs/1k_dry3.svg)

## Edge Cases

### 1. Only one number: n ^ n = 0

![1x one](svgs/1x_one.svg)

### 2. All the numbers are equal

![1x same](svgs/1x_same.svg)

### 3. Zero and another number

![1x zero](svgs/1x_zero.svg)

### 4. Two opposite numbers: all bits are 1

![1x two](svgs/1x_two.svg)

### 5. Powers of 2

![1x power](svgs/1x_power.svg)

### 6. Numbers of very different sizes

![1x len](svgs/1x_len.svg)

## Time Complexity: `O(31 * n) = O(n)`

### Time complexity

![1n time](svgs/1n_time.svg)

## Space Complexity: `O(31 * n) = O(n)`

### Space complexity

![1o space](svgs/1o_space.svg)

---

# Q2. Count Pairs With XOR in a Range (LeetCode 1803)

Link--> https://leetcode.com/problems/count-pairs-with-xor-in-a-range/

## Question

Given a **(0-indexed)** integer array `nums` and two integers `low` and `high`, return the number of **nice pairs**.

A **nice pair** is a pair `(i, j)` where `0 <= i < j < nums.length` and `low <= (nums[i] XOR nums[j]) <= high`.

```text
Input: nums = [1,4,2,7], low = 2, high = 6
Output: 6
Explanation: All nice pairs (i, j) are as follows:
    - (0, 1): nums[0] XOR nums[1] = 5
    - (0, 2): nums[0] XOR nums[2] = 3
    - (0, 3): nums[0] XOR nums[3] = 6
    - (1, 2): nums[1] XOR nums[2] = 6
    - (1, 3): nums[1] XOR nums[3] = 3
    - (2, 3): nums[2] XOR nums[3] = 5

Input: nums = [9,8,4,2,1], low = 5, high = 14
Output: 8
Explanation: All nice pairs (i, j) are as follows:
    - (0, 2): nums[0] XOR nums[2] = 13
    - (0, 3): nums[0] XOR nums[3] = 11
    - (0, 4): nums[0] XOR nums[4] = 8
    - (1, 2): nums[1] XOR nums[2] = 12
    - (1, 3): nums[1] XOR nums[3] = 10
    - (1, 4): nums[1] XOR nums[4] = 9
    - (2, 3): nums[2] XOR nums[3] = 6
    - (2, 4): nums[2] XOR nums[4] = 5
```

**Constraints:**

- `1 <= nums.length <= 2 * 10^4`
- `1 <= nums[i] <= 2 * 10^4`
- `1 <= low <= high <= 2 * 10^4`

## Explanation

### The idea: high + 1 and low

![2a range](svgs/2a_range.svg)

### Insert with count

![2b insert count](svgs/2b_insert_count.svg)

### Four cases of one bit

![2c cases](svgs/2c_cases.svg)

### Example: lim = 5 (0101), n = 9 (1001)

![2d example1](svgs/2d_example1.svg)

### Example: k = 10110 (22), num = 11000 (24)

![2e example2](svgs/2e_example2.svg)

### Picture of lim = 10 (1010) on a full trie

![2f lim10](svgs/2f_lim10.svg)

### Why check first, and insert after it?

![2g check first](svgs/2g_check_first.svg)

### Why 20 bits?

![2h bits20](svgs/2h_bits20.svg)

## Code (Java, 209 ms)

```java
class Solution {
    class Trie {
    Node root;
     class Node{
        int count;
        Node[] next;
        public Node(){
            this.count=0;
            this.next=new Node[2];
        }
    }
     
    public Trie() {
         root=new Node();
       
    }
    
    public void insert(int n) {
        Node node=root;
        for(int i=20;i>=0;i--){
            int bit=(n & (1<<i))==0?0:1;
            if(node.next[bit]==null){
                node.next[bit]=new Node();
            }
            node=node.next[bit];
            node.count++;
        }
        
    }
    private int countHelper(int n,int lim){
        int cnt=0;
        Node temp = root;
        for(int i = 20; i >= 0; i--){
            int limbit = (lim & (1 << i)) == 0? 0: 1;
            int bit = (n & (1 << i)) == 0? 0: 1;
            int rbit = 1-bit;
            
            if(limbit == 1){
                if(temp.next[bit] != null){
                    cnt += temp.next[bit].count;
                }
                
                temp = temp.next[rbit];
            } else {
                temp = temp.next[bit];
            }
            
            if(temp == null){
                break;
            }
        }  
        
        return cnt;
    }
    
    public int countXorPair(int n,int low,int high) {
        int cnt=0;
        cnt+=countHelper(n,high+1);
        cnt-=countHelper(n,low);
        return cnt;
      }
}
    public int countPairs(int[] nums, int low, int high) {
        Trie t=new Trie();
        int res=0;
        for(int n:nums){
            res+=t.countXorPair(n,low,high);
            t.insert(n);
        }
        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [1, 4, 2, 7], low = 2, high = 6

![2i dry1](svgs/2i_dry1.svg)

### Dry Run 2: [9, 8, 4, 2, 1], low = 5, high = 14

![2j dry2](svgs/2j_dry2.svg)

### Dry Run 3: [2, 3, 4, 5, 7, 8, 10], low = 4, high = 12 (short)

![2k dry3](svgs/2k_dry3.svg)

## Edge Cases

### 1. Only one number: no pair

![2x one](svgs/2x_one.svg)

### 2. All equal: xor is 0, but low is at least 1

![2x same](svgs/2x_same.svg)

### 3. Low == high

![2x eq](svgs/2x_eq.svg)

### 4. Every pair is in the range

![2x all](svgs/2x_all.svg)

### 5. Every xor is too big

![2x none](svgs/2x_none.svg)

### 6. Duplicate numbers make separate pairs

![2x dup](svgs/2x_dup.svg)

## Time Complexity: `O(21 * n) = O(n)`

### Time complexity

![2l time](svgs/2l_time.svg)

## Space Complexity: `O(21 * n) = O(n)`

### Space complexity

![2m space](svgs/2m_space.svg)

---

# Q3. Maximum XOR With an Element From Array (LeetCode 1707)

Link--> https://leetcode.com/problems/maximum-xor-with-an-element-from-array/

## Question

You are given an array `nums` of non-negative integers. You are also given a `queries` array, where `queries[i] = [xi, mi]`.

The answer to the `i`-th query is the maximum bitwise `XOR` value of `xi` and any element of `nums` that does not exceed `mi`. In other words, the answer is `max(nums[j] XOR xi)` for all `j` such that `nums[j] <= mi`. If all elements in `nums` are larger than `mi`, then the answer is `-1`.

Return an integer array `answer`, where `answer.length == queries.length` and `answer[i]` is the answer to the `i`-th query.

```text
Input: nums = [0,1,2,3,4], queries = [[3,1],[1,3],[5,6]]
Output: [3,3,7]
Explanation:
1) 0 and 1 are the only two integers not greater than 1. 0 XOR 3 = 3 and 1 XOR 3 = 2. The larger of the two is 3.
2) 1 XOR 2 = 3.
3) 5 XOR 2 = 7.

Input: nums = [5,2,4,6,6,3], queries = [[12,4],[8,1],[6,3]]
Output: [15,-1,5]
```

**Constraints:**

- `1 <= nums.length, queries.length <= 10^5`
- `queries[i].length == 2`
- `0 <= nums[j], xi, mi <= 10^9`

## Explanation

### What does the question ask?

![3a question](svgs/3a_question.svg)

### My wrong solution: what is lost?

![3b wrong bits](svgs/3b_wrong_bits.svg)

### Second problem of my solution: it is ONLINE

![3c online](svgs/3c_online.svg)

### Offline query: sort by m, keep the index

![3d offline](svgs/3d_offline.svg)

### Why  if (node == null) return -1 ?

![3e empty](svgs/3e_empty.svg)

## My wrong solution (3 / 67 test cases)

```text
nums = [536870912,0,534710168,330218644,142254206]
queries = [[558240772,1000000000],[307628050,1000000000],[3319300,1000000000],[2751604,683297522],[214004,404207941]]
Output:   [854108304,439134316,328997520,327631072,330170208]
Expected: [1050219420,844498962,540190212,539622516,330170208]
```

```java
class Solution {
class Trie {
    Node root;
     class Node{
        int no;
        Node[] next;
        public Node(){
            this.no=-1;
            this.next=new Node[2];
        }
    }

    public Trie() {
         root=new Node();

    }

    public void insert(int n) {
        Node node=root;
        for(int i=20;i>=0;i--){
            int bit=(n & (1<<i))==0?0:1;
            if(node.next[bit]==null){
                node.next[bit]=new Node();
            }
            node=node.next[bit];
        }
       node.no=n;
    }
    private int traverseAll(int n,int lim,int i,Node node){
        if(i<0){
            return n^node.no;
        }
        int res=-1;
        if(node.no!=-1){
            res= n^node.no;

        }
        for(int j=0;j<2;j++){
            if(node.next[j]!=null)
              res=Math.max(res,traverseAll(n,lim,i-1,node.next[j]));
        }
        return res;

    }
    private int maxXorhelper(int n,int lim,int i,Node node){
        if(i<0){
            return n^node.no;
        }
        int res=-1;
        if(node.no!=-1){
            res= n^node.no;

        }
        int limbit = (lim & (1 << i)) == 0? 0: 1;

        if(limbit==1){
            int r1=-1,r2=-1;
            if(node.next[0]!=null){
                r1=traverseAll(n,lim,i-1,node.next[0]);
            }
            if(node.next[1]!=null){
                r2=maxXorhelper(n,lim,i-1,node.next[1]);
            }
            return Math.max(Math.max(r1,r2),res);
        }
        else   if(node.next[0]!=null){
                return Math.max(maxXorhelper(n,lim,i-1,node.next[0]),res);
            }
        else return -1;
    }
    public int maxXor(int n,int lim){
        return maxXorhelper(n,lim,20,root);
    }

}
    public int[] maximizeXor(int[] nums, int[][] queries) {
        int[] res=new int[queries.length];
        Arrays.fill(res,-1);
        Trie t=new Trie();
        for(int num:nums){
            t.insert(num);
        }
        for(int i=0;i<queries.length;i++){
            res[i]=t.maxXor(queries[i][0],queries[i][1]);
        }
        return res;
    }
}
```

## Correct code (offline queries, Java, 375 ms)

```java
class Solution {
class Trie {
    Node root;
     class Node{
        int no;
        Node[] next;
        public Node(){
            this.no=-1;
            this.next=new Node[2];
        }
    }
     
    public Trie() {
         root=new Node();
       
    }
    
    public void insert(int n) {
        Node node=root;
        for(int i=30;i>=0;i--){
            int bit=(n & (1<<i))==0?0:1;
            if(node.next[bit]==null){
                node.next[bit]=new Node();
            }
            node=node.next[bit];
        }
       node.no=n; 
    }
    public int traverseMaxXor(int n) {
         Node node=root;
        for(int i=30;i>=0;i--){
            int bit=(n&(1<<i))==0?0:1;
            if(node==null) return -1;
            if(node.next[1-bit]==null){
                node=node.next[bit];
            }
            else node=node.next[1-bit];
        }
        return n^node.no;
      }
    }

    public int[] maximizeXor(int[] nums, int[][] queries) {
        int[] res=new int[queries.length];
        Arrays.fill(res,-1);
        Arrays.sort(nums);
        int[][] temp = new int[queries.length][3];
        for (int i = 0; i < queries.length; i++) {
            temp[i][0] = queries[i][0];
            temp[i][1] = queries[i][1];
            temp[i][2] = i;
        }

        Arrays.sort(temp, (a, b) -> {
            return a[1] - b[1];
        });
        Trie t=new Trie();
         int j=0;
        for(int i=0;i<temp.length;i++){
          while(j<nums.length && nums[j]<=temp[i][1]){
             t.insert(nums[j]);
              j++;
          }
         res[temp[i][2]]=t.traverseMaxXor(temp[i][0]);
        }
        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: nums = [0,1,2,3,4], queries = [[3,1],[1,3],[5,6]]

![3f dry1](svgs/3f_dry1.svg)

### Dry Run 2: nums = [5,2,4,6,6,3], queries = [[12,4],[8,1],[6,3]]

![3g dry2](svgs/3g_dry2.svg)

### Dry Run 3: nums = [1,3,2,5,4], queries = [[3,4],[5,2],[2,5],[3,1]]

![3h dry3](svgs/3h_dry3.svg)

## Edge Cases

### 1. M is smaller than every number

![3x none](svgs/3x_none.svg)

### 2. M = 0, and 0 is in nums

![3x zero](svgs/3x_zero.svg)

### 3. Nums[j] == m is allowed

![3x equal](svgs/3x_equal.svg)

### 4. Duplicate numbers

![3x dup](svgs/3x_dup.svg)

### 5. Two queries with the same m

![3x samem](svgs/3x_samem.svg)

### 6. X = 0: the biggest allowed number

![3x x0](svgs/3x_x0.svg)

## Time Complexity: `O(N log N + Q log Q + (N + Q) * 31)`

### Time complexity

![3i time](svgs/3i_time.svg)

## Space Complexity: `O(31 * N + Q)`

### Space complexity

![3j space](svgs/3j_space.svg)

## Extra: static array trie

```java
class Trie {
    // 10^5 numbers * 31 bits ≈ 3.1 million nodes max
    int[][] trie = new int[3100005][2]; 
    int nodesCount = 0;

    public void insert(int val) {
        int curr = 0; // 0 is always the Root
        for (int i = 30; i >= 0; i--) {
            int bit = (val >> i) & 1;
            if (trie[curr][bit] == 0) {
                // "Create" a new node by assigning the next available row index
                trie[curr][bit] = ++nodesCount;
            }
            curr = trie[curr][bit];
        }
    }

    public int getMaxXor(int val) {
        if (nodesCount == 0) return -1; // Trie is empty
        int curr = 0;
        int res = 0;
        for (int i = 30; i >= 0; i--) {
            int bit = (val >> i) & 1;
            int opposite = 1 - bit;
            
            // Greedily try to go to the opposite bit to maximize XOR (1)
            if (trie[curr][opposite] != 0) {
                res |= (1 << i);
                curr = trie[curr][opposite];
            } else {
                curr = trie[curr][bit];
            }
        }
        return res;
    }
}
```

### Trie as rows of an array

![3k static](svgs/3k_static.svg)

### Object trie or array trie?

![3l static compare](svgs/3l_static_compare.svg)

### Careful: int[3100005][2] in Java

![3m static memory](svgs/3m_static_memory.svg)

---

# Q4. Number of Distinct Substrings in a String

## Question

**Problem Statement:**
Given a string `s`, determine the number of **distinct substrings** (including the empty substring) of the given string.

A string `B` is a substring of a string `A` if `B` can be obtained by deleting several characters (possibly none) from the start of `A` and several characters (possibly none) from the end of `A`.

Two strings `X` and `Y` are considered different if there is at least one index `i` such that the character of `X` at index `i` is different from the character of `Y` at index `i` ($X[i] \neq Y[i]$).

**Example 1:**
**Input:** `s = "aba"`  
**Output:** `6`  
**Explanation:** The distinct substrings are: `""`, `"a"`, `"b"`, `"ab"`, `"ba"`, `"aba"`.

**Example 2:**
**Input:** `s = "abc"`  
**Output:** `7`  
**Explanation:** The distinct substrings are: `""`, `"a"`, `"b"`, `"c"`, `"ab"`, `"bc"`, `"abc"`.

**Constraints:**
- $1 \le s.length \le 10^3$
- `s` consists of only lowercase English letters.

## Explanation

### Every substring is a prefix of some suffix

![4a idea](svgs/4a_idea.svg)

### Brute force: put every substring in a set

![4b brute](svgs/4b_brute.svg)

## Code (C++)

```cpp
class Solution {
    class Trie {
       private:
        // Dynamic 2D vector: trie[nodeID][char 0-25] = nextNodeID
        vector<vector<int>> trie;

        int res;

       public:
        Trie() {
            res =0;
            createNode();
        }

        // Helper to add a new empty node and return its ID
        void createNode() {
            trie.push_back(vector<int>(26, -1));  // -1 means null
        }
        int insert(string word) {
            for (int i = 0; i < word.size(); i++) {
                int node = 0;
                for (int j = i; j < word.size(); j++) {
                    char c = word[j];
                    int idx = c - 'a';

                    // If path doesn't exist, create it
                    if (trie[node][idx] == -1) {
                        trie[node][idx] = trie.size();
                        res++;
                        createNode();
                    }

                    node = trie[node][idx];  // Move to child
                }
            }
            return res+1;
        }
    };

   public:
    int countDistinctSubstring(string s) {
        Trie t;
        return t.insert(s);
    }
};
```

## Detailed Dry Runs

### Dry Run 1: "aba"

![4c dry1](svgs/4c_dry1.svg)

### Dry Run 2: "abc"

![4d dry2](svgs/4d_dry2.svg)

### Dry Run 3: "abab"

![4e dry3](svgs/4e_dry3.svg)

### Dry Run 4: "banana"

![4f dry4](svgs/4f_dry4.svg)

## Edge Cases

### 1. Only one character

![4x one](svgs/4x_one.svg)

### 2. All the characters are the same: n + 1

![4x same](svgs/4x_same.svg)

### 3. All different: n (n + 1) / 2 + 1

![4x diff](svgs/4x_diff.svg)

### 4. A palindrome

![4x pal](svgs/4x_pal.svg)

## Time Complexity: `O(n^2)`

### Time complexity

![4g time](svgs/4g_time.svg)

## Space Complexity: `O(n^2)`

### Space complexity

![4h space](svgs/4h_space.svg)

---

# Old handwritten pages

Everything below is already covered above. Delete this section together with the jpg files.

![alt text](002_231121_163402(7).jpg) ![alt text](002_231121_163402(8).jpg) ![alt text](002_231121_163402(9).jpg) ![alt text](002_231121_163402(10).jpg) ![alt text](002_231121_163402(11).jpg) ![alt text](002_231121_163402(12).jpg) ![alt text](002_231121_163402(13).jpg) ![alt text](002_231121_163402(14).jpg) ![alt text](002_231121_163402(15).jpg) ![alt text](002_231121_163402(16).jpg) ![alt text](002_231121_163402(17).jpg) ![alt text](002_231121_163402(18).jpg) ![alt text](002_231121_163402(19).jpg) ![alt text](002_231121_163402(20).jpg) ![alt text](002_231121_163402(21).jpg) ![alt text](002_231121_163402(22).jpg) ![alt text](002_231121_163402(23).jpg) ![alt text](002_231121_163402(24).jpg) ![alt text](002_231121_163402(25).jpg) ![alt text](002_231121_163402(26).jpg) ![alt text](002_231121_163402(27).jpg) ![alt text](002_231121_163402(28).jpg) ![alt text](002_231121_163402(29).jpg) ![alt text](002_231121_163402(30).jpg) ![alt text](002_231121_163402(31).jpg) ![alt text](002_231121_163402(32).jpg) ![alt text](002_231121_163402(33).jpg) ![alt text](002_231121_163402(34).jpg) ![alt text](002_231121_163402(35).jpg) ![alt text](002_231121_163402(36).jpg) ![alt text](002_231121_163402(37).jpg) ![alt text](002_231121_163402(38).jpg) ![alt text](002_231121_163402(39).jpg) ![alt text](002_231121_163402(40).jpg) ![alt text](002_231121_163402(41).jpg) ![alt text](002_231121_163402(42).jpg) ![alt text](002_231121_163402(43).jpg)
