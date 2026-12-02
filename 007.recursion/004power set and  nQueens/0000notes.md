# Introduction

### Subsets = combinations

![0a subset](svgs/0a_subset.svg)

### Stack diagram or tree diagram?

![0b diagram](svgs/0b_diagram.svg)

---

# Q1. Subsets / Power Set (LeetCode 78)

Link--> https://leetcode.com/problems/subsets/

## Question

Given an integer array `nums` of **unique** elements, return all possible subsets (the power set).

The solution set **must not** contain duplicate subsets. Return the solution in **any order**.

### Examples

```text
Input:  nums = [1,2,3]
Output: [[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]

Input:  nums = [0]
Output: [[],[0]]
```

### Constraints

- `1 <= nums.length <= 10`
- `-10 <= nums[i] <= 10`
- All the numbers of `nums` are **unique**.

## Explanation

### Three ways, one answer

![1d ways](svgs/1d_ways.svg)

## Way 1: take / not take (Java)

```java
//Another way to generate power set one was by bits 
//both have same TC 
//can see in bits power set
class Solution {
    private void generatePowerSet(int[] a ,int n,List<List<Integer>> res, List<Integer>tres,int idx){
        if(idx==n){
            res.add(new ArrayList<>(tres));
            return;
        }
        tres.add(a[idx]);
        generatePowerSet(a,n,res,tres,idx+1);
        tres.remove(tres.size()-1);
        generatePowerSet(a,n,res,tres,idx+1);
    }
    public List<List<Integer>> powerSet(int[] nums) {
        List<List<Integer>> res=new ArrayList<>();
        List<Integer>tres=new ArrayList<>();
        generatePowerSet(nums,nums.length,res,tres,0);
        return res;
    }
}
```

## Way 2: for-loop way (Java, 0 ms)

```java
class Solution {
    public int helper(int[] nums, List<Integer>temp,List<List<Integer>>res,int ind){
        res.add(new ArrayList<>(temp));
        int count=0;
        for(int i=ind;i<nums.length;i++){
            temp.add(nums[i]);
            count+=helper(nums,temp,res,i+1);
            temp.remove(temp.size()-1);
        }
        return count;
    }
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>>res=new ArrayList<>();
        List<Integer>temp=new ArrayList<>();
        helper(nums,temp,res,0);
        return res;
    }
}
```

## Way 3: bits (Java)

```java
import java.util.*;
class Solution {
    public List<List<Integer>> powerSet(int[] nums) {
        int n=nums.length;
        List<List<Integer>> res = new ArrayList<>();
        int limit=(1<<n);//2 to power n no of susbsets

        for(int i=0;i<limit;i++){//iterating over 0 to 2^n
            List<Integer>subset=new ArrayList<>();
            for(int j=0;j<n;j++){//iterating over n bits as n bits for 2^n
                
                if((i &(1<<j))!=0){
                    subset.add(nums[j]);
                }
            }
            res.add(subset);
        }
     return res;
    }
    public static void main(String[] args) {
        int[] nums = {1,2,3,4};
        Solution sol = new Solution(); 
        List<List<Integer>>res=sol.powerSet(nums);
        System.out.println(res);
/*
Output:
[[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3], [4], [1, 4], [2, 4], [1, 2, 4], [3, 4], [1, 3, 4], [2, 3, 4], [1, 2, 3, 4]]
*/

    }
 
}
/*
tc->(n*(2^n)) two loops outer one of 2^n and inner one for n
sc->O((2^n)*n) 2^n subset and each size on avg we take as n for worst case
*/
/*
{1,2,3} n=3 so no of elements in set =2^n=8
000={}
001={3}
010={2}
011={2,3}
100={1}
101={1,3}
110={1,2}
111={1,2,3}

i loop iterates over 0 to <2^n

j loop over n bits as for subset of n number we need n bits to represent number between 
0 to 2^n

if bit is 1 then add that number else not
*/
```

## Detailed Dry Runs

### Dry Run 1 (take / not take): nums = [1,2,3]

![1a dry1](svgs/1a_dry1.svg)

### Dry Run 2 (for-loop way): nums = [1,2,3]

![1b dry2](svgs/1b_dry2.svg)

### Dry Run 3 (bits way): nums = [1,2,3]

![1c dry3](svgs/1c_dry3.svg)

## Edge Cases

![1edge cases](svgs/1edge_cases.svg)

## Time Complexity (with the tree)

![1t tc](svgs/1t_tc.svg)

## Space Complexity

![1s space](svgs/1s_space.svg)

---

# Q2. Subset Sums

## Question

Given an array `nums` of `n` integers, return an array of the sum of all subsets of `nums`.

The output can be returned in any order.

### Examples

```text
Input:  nums = [2, 3]
Output: [0, 2, 3, 5]
Explanation: nothing taken = 0, only 2 = 2, only 3 = 3, both = 5.

Input:  nums = [5, 2, 1]
Output: [0, 1, 2, 3, 5, 6, 7, 8]
```

### Constraints

- Not given: the answer has 2^n sums, so n is small

## Explanation

### Sum instead of a list

![2c idea](svgs/2c_idea.svg)

## Code (Java)

```java
class Solution {
    private void generatePowerSet(int[] a ,int n, List<Integer>res,int idx,int sum){
        if(idx==n){
            res.add(sum);
            return;
        }
        generatePowerSet(a,n,res,idx+1,sum);
        sum+=a[idx];
        generatePowerSet(a,n,res,idx+1,sum);
        
    }
    public void  powerSet(int[] nums, List<Integer>res) {
  
        generatePowerSet(nums,nums.length,res,0,0);
        
    }
    public List<Integer> subsetSums(int[] nums) {
       List<Integer>res=new ArrayList<>();
       powerSet(nums,res);
       return res;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: nums = [2, 3]

![2a dry1](svgs/2a_dry1.svg)

### Dry Run 2: nums = [5, 2, 1]

![2b dry2](svgs/2b_dry2.svg)

## Edge Cases

![2edge cases](svgs/2edge_cases.svg)

## Time Complexity (with the tree)

![2t tc](svgs/2t_tc.svg)

## Space Complexity

![2s space](svgs/2s_space.svg)

---

# Q3. Subsets II: power set with duplicates (LeetCode 90)

Link--> https://leetcode.com/problems/subsets-ii/

## Question

Given an integer array `nums` that may contain duplicates, return all possible subsets (the power set).

The solution set **must not** contain duplicate subsets. Return the solution in **any order**.

### Examples

```text
Input:  nums = [1,2,2]
Output: [[],[1],[1,2],[1,2,2],[2],[2,2]]

Input:  nums = [0]
Output: [[],[0]]
```

### Constraints

- `1 <= nums.length <= 10`
- `-10 <= nums[i] <= 10`

## Explanation

### Why duplicates come, and the two fixes

![3c why](svgs/3c_why.svg)

## Way 1: take, or skip ALL copies (Java)

```java
class Solution {
    void solve(int[] arr, int i, List<List<Integer>> res, List<Integer> tres) {
        if (i == arr.length) {
            res.add(new ArrayList<>(tres));
            return;
        }
        tres.add(arr[i]);
        solve(arr, i + 1, res, tres);
        tres.remove(tres.size() - 1);
        int j = i + 1;
        for (; j < arr.length && arr[j] == arr[i]; j++) {
        }
        solve(arr, j, res, tres);
    }
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        List<List<Integer>> res = new ArrayList<>();
        List<Integer> tres = new ArrayList<>();
        Arrays.sort(nums);
        solve(nums, 0, res, tres);
        return res;
    }
}
```

## Way 2: for-loop + prev (Java, 2 ms)

```java
class Solution {
    public int helper(int[] nums, List<Integer>temp,List<List<Integer>>res,int ind){
        res.add(new ArrayList<>(temp));
        int count=0;
        int prev=-11;
        for(int i=ind;i<nums.length;i++){
            if(nums[i]!=prev){
                temp.add(nums[i]);
                count+=helper(nums,temp,res,i+1);
                temp.remove(temp.size()-1);
                prev=nums[i];
            }
        }
        return count;
    }
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>>res=new ArrayList<>();
        List<Integer>temp=new ArrayList<>();
        helper(nums,temp,res,0);
        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run 1 (take / skip all copies): [1,2,2]

![3a dry1](svgs/3a_dry1.svg)

### Dry Run 2 (for-loop + prev): [1,2,2]

![3b dry2](svgs/3b_dry2.svg)

## Edge Cases

![3edge cases](svgs/3edge_cases.svg)

## Time Complexity (with the tree)

![3t tc](svgs/3t_tc.svg)

## Space Complexity

![3s space](svgs/3s_space.svg)

---

# Q4. Permutations II (LeetCode 47)

Link--> https://leetcode.com/problems/permutations-ii/

## Question

Given a collection of numbers, `nums`, that might contain duplicates, return all possible unique permutations **in any order**.

### Examples

```text
Input:  nums = [1,1,2]
Output: [[1,1,2],[1,2,1],[2,1,1]]

Input:  nums = [1,2,3]
Output: [[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]
```

### Constraints

- `1 <= nums.length <= 8`
- `-10 <= nums[i] <= 10`

## Explanation

### Two markers: -11 and prev = -12

![4b idea](svgs/4b_idea.svg)

## Code: -11 marking + prev (Java, 1 ms)

```java
class Solution {
    public int permute(int[] nums,int element_used,List<Integer>tmp,List<List<Integer>>res){
        if(element_used==nums.length){
            res.add(new ArrayList(tmp));
            return 1;
        }
        int count=0;
        int prev=-12;
        for(int i=0;i<nums.length;i++){
            if(prev!=nums[i]&&nums[i]!=-11){
                tmp.add(nums[i]);
                int val=nums[i];
                nums[i]=-11;
                count+=permute(nums,element_used+1,tmp,res);
                nums[i]=val;
                tmp.remove(tmp.size()-1);
                prev=nums[i];
            }
        }
        return 0;
    }
    public List<List<Integer>> permuteUnique(int[] nums) {
        List<List<Integer>>res=new ArrayList<>();
        List<Integer>tmp=new ArrayList<Integer>();
        Arrays.sort(nums);
        permute(nums,0,tmp,res);
        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run: nums = [1,1,2]  (sorted)

![4a dry1](svgs/4a_dry1.svg)

## Edge Cases

![4edge cases](svgs/4edge_cases.svg)

## Time Complexity (with the tree)

![4t tc](svgs/4t_tc.svg)

## Space Complexity

![4s space](svgs/4s_space.svg)

---

# Q5. Combination Sum II (LeetCode 40)

Link--> https://leetcode.com/problems/combination-sum-ii/

## Question

Given a collection of candidate numbers (`candidates`) and a target number (`target`), find all unique combinations in `candidates` where the candidate numbers sum to `target`.

Each number in `candidates` may only be used **once** in the combination.

**Note:** The solution set must not contain duplicate combinations.

### Examples

```text
Input:  candidates = [10,1,2,7,6,1,5], target = 8
Output: [[1,1,6],[1,2,5],[1,7],[2,6]]

Input:  candidates = [2,5,2,1,2], target = 5
Output: [[1,2,2],[5]]
```

### Constraints

- `1 <= candidates.length <= 100`
- `1 <= candidates[i] <= 50`
- `1 <= target <= 30`

## Explanation

### From wrong to right

![5b steps](svgs/5b_steps.svg)

## Code: sort + prev (Java, 4 ms)

```java
class Solution {
    public void coinchange_combination(int[] candidates, int tar,int ind,List<List<Integer>> res,List<Integer>temp){
        if(tar==0){
            res.add(new ArrayList<Integer>(temp));
            return;
        }
        int prev=-1;
        for(int i=ind;i<candidates.length;i++){
            if(prev!=candidates[i]&&tar-candidates[i]>=0){
                temp.add(candidates[i]);
                coinchange_combination(candidates,tar-candidates[i],i+1,res,temp);
                temp.remove(temp.size()-1);
                prev=candidates[i];
            }
        }
    }
    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        Arrays.sort(candidates);
        List<List<Integer>> res=new ArrayList<>();
        List<Integer>temp=new ArrayList<>();
        coinchange_combination(candidates,target,0,res,temp);
        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run: [2,5,2,1,2] sorted = [1,2,2,2,5], target 5

![5a dry1](svgs/5a_dry1.svg)

## Edge Cases

![5edge cases](svgs/5edge_cases.svg)

## Time Complexity (with the tree)

![5t tc](svgs/5t_tc.svg)

## Space Complexity

![5s space](svgs/5s_space.svg)

---

# Q6. Queens in boxes: combination (1D)

## Question

There are `n` boxes in a row and `tnq` identical queens. Print every way to place the queens in the boxes (at most one queen per box), and return the number of ways.

The queens are the same, so only **which boxes** are used matters.

### Examples

```text
Input:  6 boxes, 3 queens
Output: b0q0 b1q1 b2q2,  b0q0 b1q1 b3q2,  ...,  b3q0 b4q1 b5q2
        20
```

### Constraints

- `0 <= tnq <= n`

## Explanation

### Queens in boxes = coin change combination (single coin)

![6c idea](svgs/6c_idea.svg)

## Code (Java)

```java
public class Main {
    // tnq : total no of queens, qpsf : queen placed so far
    public static int queenCombination(boolean[] boxes, int tnq, int bno, int qpsf, String psf) {
        if (qpsf == tnq) {
            System.out.println(psf);
            return 1;
        }
        int count = 0;
        for (int bidx = bno; bidx < boxes.length; bidx++) {
            count += queenCombination(boxes, tnq, bidx + 1, qpsf + 1, psf + "b" + bidx + "q" + qpsf + " ");
        }
        return count;
    }
    public static void main(String... args) {
        boolean[] boxes = new boolean[6];
        System.out.println(queenCombination(boxes, 3, 0, 0, ""));   // 20
    }
}
```

## Detailed Dry Runs

### Dry Run 1: 4 boxes, 2 queens (combination)

![6a dry1](svgs/6a_dry1.svg)

### Dry Run 2: 6 boxes, 3 queens: all 20 ways

![6b dry2](svgs/6b_dry2.svg)

## Edge Cases

![6edge cases](svgs/6edge_cases.svg)

## Time Complexity (with the tree)

![6t tc](svgs/6t_tc.svg)

## Space Complexity

![6s space](svgs/6s_space.svg)

---

# Q7. Queens in boxes: permutation (1D)

## Question

There are `n` boxes in a row and `tnq` **different** queens (q0, q1, q2, ...). Print every way to place them (at most one queen per box), and return the number of ways.

### Examples

```text
Input:  4 boxes, 3 queens
Output: b0q0 b1q1 b2q2,  b0q0 b1q1 b3q2,  b0q0 b2q1 b1q2,  ...
        24
```

### Constraints

- `0 <= tnq <= n`

## Explanation

### Combination vs permutation

![7b vs](svgs/7b_vs.svg)

## My code (Java)

```java
public static int queenPerm1D(boolean[] boxes, int tnq, int bno, int qpsf, String psf) {
    if (qpsf == tnq) {
        System.out.println(psf);
        return 1;
    }
    int count = 0;
    for (int bidx = 0; bidx < boxes.length; bidx++) {
        if(boxes[bidx]==false){
            boxes[bidx]=true;
            count += queenPerm1D(boxes, tnq, bidx + 1, qpsf + 1, psf + "b" + bidx + "q" + qpsf + " ");
            boxes[bidx]=false;
        }
    }
    return count;
}
// main:  boolean[] boxes = new boolean[4];
//        System.out.println(queenPerm1D(boxes, 3, 0, 0, ""));   // 24
```

## Sir's code (Java, no bno needed)

```java
public static int queenPermutation1D(boolean[] boxes, int tnq, int qpsf, String psf) {
    if (qpsf == tnq) {
        System.out.println(psf);
        return 1;
    }
    int count = 0;
    for (int bidx = 0; bidx < boxes.length; bidx++) {
        if (!boxes[bidx]) {
            boxes[bidx] = true;
            count += queenPermutation1D(boxes, tnq, qpsf + 1, psf + "b" + bidx + "q" + qpsf + " ");
            boxes[bidx] = false;
        }
    }
    return count;
}
```

## Detailed Dry Runs

### Dry Run: 3 boxes, 2 queens (permutation)

![7a dry1](svgs/7a_dry1.svg)

## Edge Cases

![7edge cases](svgs/7edge_cases.svg)

## Time Complexity (with the tree)

![7t tc](svgs/7t_tc.svg)

## Space Complexity

![7s space](svgs/7s_space.svg)

---

# Q8. Queens on a 2D board: combination and permutation

## Question

Place `tnq` queens on an `n x n` board (at most one queen per cell). Count the ways as a combination (queens are the same) and as a permutation (queens are different). There is no attack rule yet.

### Examples

```text
Input:  4 x 4 board, 4 queens (combination)
Output: (0,0) (0,1) (0,2) (0,3),  (0,0) (0,1) (0,2) (1,0),  ...
        1820

Input:  3 x 3 board, 3 queens (permutation)
Output: 504
```

### Constraints

- `0 <= tnq <= n x n`

## Explanation

### Turning a 2D board into 1D: / for row, % for column

![8a bidx](svgs/8a_bidx.svg)

### Results on boards

![8c counts](svgs/8c_counts.svg)

## Combination 2D (Java)

```java
public class MyClass {
    public static int queenCombination2D(boolean[][] boxes, int tnq, int bno, String psf) {
        if (tnq == 0) {
            System.out.println(psf);
            return 1;
        }
        int count = 0, n = boxes.length;
        for (int bidx = bno; bidx < n * n; bidx++) {
            int r = bidx / n, c = bidx % n;
            count += queenCombination2D(boxes, tnq - 1, bidx + 1, psf + "(" + r + "," + c + ") ");
        }
        return count;
    }
    public static void main(String args[]) {
        boolean[][] boxes = new boolean[4][4];
        System.out.println(queenCombination2D(boxes, 4, 0, ""));   // 1820
    }
}
```

## Permutation 2D: my code, two loops (Java)

```java
public static int queenPerm2D(boolean[][] boxes, int tnq, int qpsf, String psf) {
    if (qpsf == tnq) {
        //System.out.println(psf);
        return 1;
    }
    int count = 0;
    for (int bridx=0; bridx < boxes.length; bridx++) {
        for (int bcidx=0; bcidx < boxes[0].length; bcidx++) {
            if(boxes[bridx][bcidx]==false){
                boxes[bridx][bcidx]=true;
                count += queenPerm2D(boxes, tnq, qpsf + 1, psf + "[" + bridx +","+bcidx+"]"+ "q" + qpsf + " ");
                boxes[bridx][bcidx]=false;
            }
        }
    }
    return count;
}
// main:  boolean[][] boxes = new boolean[3][3];
//        System.out.println(queenPerm2D(boxes, 3, 0, ""));   // 504
```

## Permutation 2D: Sir's code, one bidx loop (Java)

```java
public static int queenPerm2D(boolean[][] boxes, int tnq, int bno, String psf) {
    if (tnq == 0) {
        //System.out.println(psf);
        return 1;
    }
    int count = 0, n = boxes.length;
    for (int bidx = 0; bidx < n * n; bidx++) {
        int r = bidx / n, c = bidx % n;
        if(!boxes[r][c]){
            boxes[r][c]=true;
            count += queenPerm2D(boxes, tnq - 1, bidx + 1, psf + "(" + r + "," + c + ") ");
            boxes[r][c]=false;
        }
    }
    return count;
}
// main:  boolean[][] boxes = new boolean[3][3];
//        System.out.println(queenPerm2D(boxes, 3, 0, ""));   // 504
```

## Detailed Dry Runs

### Dry Run: 2 x 2 board, 2 queens (combination)

![8b dry1](svgs/8b_dry1.svg)

## Edge Cases

![8edge cases](svgs/8edge_cases.svg)

## Time Complexity (with the tree)

![8t tc](svgs/8t_tc.svg)

## Space Complexity

![8s space](svgs/8s_space.svg)

---

# Combination vs Permutation: how the queens move

In every picture below, the **left** side is the combination code and the **right** side is the permutation code, at the same moment of the dry run.

## 1D boxes

### Queen movement in 1D: 4 boxes, 2 queens

![c1 oneD](svgs/c1_oneD.svg)

### Same boxes, different queen order

![c2 orders](svgs/c2_orders.svg)

### Dry run tree, combination: 3 boxes, 2 queens

![c6 tree comb](svgs/c6_tree_comb.svg)

### Dry run tree, permutation: 3 boxes, 2 queens

![c7 tree perm](svgs/c7_tree_perm.svg)

## 2D board (N-Queens, n = 4)

### N-Queens (n = 4): where does the next queen look?

![c3 look](svgs/c3_look.svg)

### One solution, 24 orders: why 2 becomes 48

![c4 orders](svgs/c4_orders.svg)

### Combination vs permutation: the whole difference

![c5 summary](svgs/c5_summary.svg)

---

# Q9. N-Queens (LeetCode 51)

Link--> https://leetcode.com/problems/n-queens/

## Question

The **n-queens** puzzle is the problem of placing `n` queens on an `n x n` chessboard such that no two queens attack each other. A queen attacks in all 8 directions.

Given an integer `n`, return all distinct solutions to the n-queens puzzle. You may return the answer in **any order**.

Each solution contains a distinct board configuration of the n-queens' placement, where `'Q'` and `'.'` both indicate a queen and an empty space, respectively.

### Examples

```text
Input:  n = 4
Output: [[".Q..","...Q","Q...","..Q."],["..Q.","Q...","...Q",".Q.."]]
Explanation: there exist two distinct solutions to the 4-queens puzzle.

Input:  n = 1
Output: [["Q"]]
```

### Constraints

- `1 <= n <= 9`

## Explanation

### IsSafeToPlaceQueen: look in all 8 directions

![9a safe](svgs/9a_safe.svg)

### Combination way vs permutation way

![9c perm](svgs/9c_perm.svg)

## Code: queen combination + isSafe (Java)

```java
import java.util.*;
public class nQueens {
     public static boolean isSafeToPlaceQueen(boolean[][] boxes, int r, int c) {
        int[][] dir = { { 0, -1 }, { -1, -1 }, { -1, 0 }, { -1, 1 }, { 0, 1 }, { 1, 1 }, { 1, 0 }, { 1, -1 } };
        int n = boxes.length;
        for (int d = 0; d < dir.length; d++) {
            for (int rad = 1; rad <= n; rad++) {
                int x = r + rad * dir[d][0];
                int y = c + rad * dir[d][1];

                if (x >= 0 && y >= 0 && x < n && y < n) {
                    if (boxes[x][y])
                        return false;
                }
                else 
                   break;
            }
        }
        return true;
    }
     public static int nqueen_01(boolean[][] boxes, int tnq, int bno, List<String>temp, List<List<String>>res ) {
        if (tnq == 0) {
           res.add(new ArrayList<>(temp));
            return 1;
        }
        int count = 0, n = boxes.length;
        for (int bidx = bno; bidx < n * n; bidx++) {
            int r = bidx / n, c = bidx % n;
            if (isSafeToPlaceQueen(boxes, r, c)) {
                boxes[r][c] = true;
                StringBuilder sb=new StringBuilder();
                for(int i=0;i<n;i++){
                    if(i==c) sb.append("Q");
                    else sb.append(".");
                }
                temp.add(sb.toString());
                count += nqueen_01(boxes, tnq - 1, bidx + 1, temp,res);
                temp.remove(temp.size()-1);
                boxes[r][c] = false;
            }
        }
           return count;
       }
    public List<List<String>> solveNQueens(int n) {
        boolean[][] boxes=new boolean[n][n];
        List<List<String>>res=new ArrayList<>();
        List<String>temp=new ArrayList<>();
        nqueen_01(boxes,n,0,temp,res);
        return res;
    }
    public static void main(String[] args){
        nQueens  sol=new nQueens ();
        List<List<String>> val=sol.solveNQueens(4);
        System.out.println("total combination : "+val);
        //total combination : [[.Q.., ...Q, Q..., ..Q.], [..Q., Q..., ...Q, .Q..]]
    }
}
/*
Leetcode 51
Input: n = 4
Output: [[".Q..","...Q","Q...","..Q."],["..Q.","Q...","...Q",".Q.."]]
*/
```

## Permutation version (prints 48 for n = 4)

```java
public static int nqueen_02(boolean[][] boxes, int tnq, int bno, String psf) {
    if (tnq == 0) {
        System.out.println(psf);
        return 1;
    }
    int count = 0, n = boxes.length;
    for (int bidx = 0; bidx < n * n; bidx++) {
        int r = bidx / n, c = bidx % n;
        if (!boxes[r][c]&&isSafeToPlaceQueen(boxes, r, c)) {
            boxes[r][c] = true;
            count += nqueen_02(boxes, tnq - 1, bidx + 1, psf + "(" + r + "," + c + ") ");
            boxes[r][c] = false;
        }
    }
    return count;
}
// main:  boolean[][] boxes = new boolean[4][4];
//        System.out.println(nqueen_02(boxes, 4, 0, ""));   // 48
```

## Detailed Dry Runs

### Dry Run: n = 4 (every place and every backtrack)

![9b dry1](svgs/9b_dry1.svg)

## Edge Cases

![9edge cases](svgs/9edge_cases.svg)

## Time Complexity (with the tree)

![9t tc](svgs/9t_tc.svg)

## Space Complexity

![9s space](svgs/9s_space.svg)

---

# Q10. N-Queens II (LeetCode 52)

Link--> https://leetcode.com/problems/n-queens-ii/

## Question

The **n-queens** puzzle is the problem of placing `n` queens on an `n x n` chessboard such that no two queens attack each other.

Given an integer `n`, return the number of distinct solutions to the n-queens puzzle.

### Examples

```text
Input:  n = 4
Output: 2

Input:  n = 1
Output: 1
```

### Constraints

- `1 <= n <= 9`

## Explanation

### Only count: return 1 at the base case

![10a idea](svgs/10a_idea.svg)

## Code (Java)

```java
import java.util.*;
public class nQueens2 {
    public static boolean isSafeToPlaceQueen(boolean[][] boxes, int r, int c) {
        int[][] dir = { { 0, -1 }, { -1, -1 }, { -1, 0 }, { -1, 1 }, { 0, 1 }, { 1, 1 }, { 1, 0 }, { 1, -1 } };
        int n = boxes.length;
        for (int d = 0; d < dir.length; d++) {
            for (int rad = 1; rad <= n; rad++) {
                int x = r + rad * dir[d][0];
                int y = c + rad * dir[d][1];

                if (x >= 0 && y >= 0 && x < n && y < n) {
                    if (boxes[x][y])
                        return false;
                }
                else 
                   break;
            }
        }
        return true;
    }
    public static int nqueen_01(boolean[][] boxes, int tnq, int bno ) {
        if (tnq == 0) {
          
            return 1;
        }
        int count = 0, n = boxes.length;
        for (int bidx = bno; bidx < n * n; bidx++) {
            int r = bidx / n, c = bidx % n;
            if (isSafeToPlaceQueen(boxes, r, c)) {
                boxes[r][c] = true;
                count += nqueen_01(boxes, tnq - 1, bidx + 1);
               
                boxes[r][c] = false;
            }
        }
           return count;
       }
    public int totalNQueens(int n) {
        boolean[][] boxes=new boolean[n][n];
        return nqueen_01(boxes,n,0);
       
    }

    public static void main(String[] args){
        nQueens2 sol=new nQueens2();
        int val=sol.totalNQueens(4);
        System.out.println("total combination : "+val);
        //total combination : 2
    }
}
```

## Detailed Dry Runs

### Dry Run: totalNQueens(n) for n = 1 .. 9

![10b dry](svgs/10b_dry.svg)

## Edge Cases

![10edge cases](svgs/10edge_cases.svg)

## Time Complexity (with the tree)

![10t tc](svgs/10t_tc.svg)

## Space Complexity

![10s space](svgs/10s_space.svg)

---

# Handwritten pages

![alt text](<004 30-4-2022 n queen_231229_115513.jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(1).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(2).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(3).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(4).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(5).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(6).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(7).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(8).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(9).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(10).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(11).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(12).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(13).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(14).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(15).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(16).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(17).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(18).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(19).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(20).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(21).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(22).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(23).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(24).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(25).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(26).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(27).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(28).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(29).jpg>) ![alt text](<004 30-4-2022 n queen_231229_115513(30).jpg>)
