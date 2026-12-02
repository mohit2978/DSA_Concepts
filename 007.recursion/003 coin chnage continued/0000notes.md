# Introduction

### Recap: 8 recursion trees of coin change

![0a recap](svgs/0a_recap.svg)

### Points to remember

![0b points](svgs/0b_points.svg)

---

# Q1. Letter Combinations of a Phone Number (LeetCode 17)

Link--> https://leetcode.com/problems/letter-combinations-of-a-phone-number/

## Question

Given a string containing digits from `2-9` inclusive, return all possible letter combinations that the number could represent. Return the answer in **any order**.

A mapping of digits to letters (just like on the telephone buttons) is given below. Note that `1` does not map to any letters.

`2 → abc, 3 → def, 4 → ghi, 5 → jkl, 6 → mno, 7 → pqrs, 8 → tuv, 9 → wxyz`

### Examples

```text
Input:  digits = "23"
Output: ["ad","ae","af","bd","be","bf","cd","ce","cf"]

Input:  digits = ""
Output: []

Input:  digits = "2"
Output: ["a","b","c"]
```

### Constraints

- `0 <= digits.length <= 4`
- `digits[i]` is a digit in the range `['2', '9']`.

## Explanation

### The idea

![1c idea](svgs/1c_idea.svg)

## My code (Java, 8 ms)

```java
class Solution {
    public void helper(String digits,List<String> res,String[] noarr,String temp,int ind){
        if(ind==digits.length()){
            res.add(temp);
            return;
        }
        char ch=digits.charAt(ind);
        int dig=ch-'0';
        String str=noarr[dig];
        for(int i=0;i<str.length();i++){
            helper(digits,res,noarr,temp+str.charAt(i),ind+1);
        }
    }

    public List<String> letterCombinations(String digits) {
        String[] noarr={"","","abc","def","ghi","jkl","mno","pqrs","tuv","wxyz"};
        List<String> res=new ArrayList<>();
        if(digits.length()==0) return res;
        helper(digits,res,noarr,"",0);
        return res;
    }
}
```

## Sumeet Sir's code (Java)

```java
class Solution {
    private int letterCombinations(String digits, int idx, String[] codes, List<String> ans, String psf) {
        if (idx == digits.length()) {
            ans.add(psf);
            return 1;
        }

        int count = 0;
        int val = digits.charAt(idx) - '0';
        String code = codes[val];
        for (int i = 0; i < code.length(); i++) {
            count += letterCombinations(digits, idx + 1, codes, ans, psf + code.charAt(i));
        }

        return count;
    }

    public List<String> letterCombinations(String digits) {
        if (digits.length() == 0)
            return new ArrayList<>();

        String[] codes = { "", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz" };
        List<String> ans = new ArrayList<>();
        letterCombinations(digits, 0, codes, ans, "");

        return ans;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: digits = "23"

![1a dry1](svgs/1a_dry1.svg)

### Dry Run 2: digits = "7"

![1b dry2](svgs/1b_dry2.svg)

## Edge Cases

![1edge cases](svgs/1edge_cases.svg)

## Time Complexity (with the tree)

![1t tc](svgs/1t_tc.svg)

## Space Complexity

![1s space](svgs/1s_space.svg)

---

# Q2. Coin Change II (LeetCode 518)

Link--> https://leetcode.com/problems/coin-change-ii/

## Question

You are given an integer array `coins` representing coins of different denominations and an integer `amount` representing a total amount of money.

Return the number of combinations that make up that amount. If that amount of money cannot be made up by any combination of the coins, return `0`.

You may assume that you have an infinite number of each kind of coin. The answer is guaranteed to fit into a signed 32-bit integer.

### Examples

```text
Input:  amount = 5, coins = [1,2,5]
Output: 4
Explanation: there are four ways to make up the amount:
5 = 5
5 = 2 + 2 + 1
5 = 2 + 1 + 1 + 1
5 = 1 + 1 + 1 + 1 + 1

Input:  amount = 3, coins = [2]
Output: 0

Input:  amount = 10, coins = [10]
Output: 1
```

### Constraints

- `1 <= coins.length <= 300`
- `1 <= coins[i] <= 5000`
- All the values of `coins` are **unique**.
- `0 <= amount <= 5000`

## Explanation

### It is coin change combination, infinite supply

![2c idea](svgs/2c_idea.svg)

### Why TLE?

![2d tle](svgs/2d_tle.svg)

## My code (subsequence way, Time Limit Exceeded)

```java
class Solution {
    public int coinchange_combination(int sum,int[] coins,int ind){
        if(ind==coins.length||sum==0){
            if(sum==0) return 1;
            return 0;
        }
        int count=0;
        if(sum-coins[ind]>=0)
            count+=coinchange_combination(sum-coins[ind],coins,ind);
        count+=coinchange_combination(sum,coins,ind+1);
        return count;
    }
    public int change(int sum, int[] coins) {
        if(sum==0)
            return 1;
        return coinchange_combination(sum,coins,0);
    }
}
```

## Sumeet Sir's code (for-loop way, also exponential)

```java
class Solution {
    private int change(int tar, int[] coins, int idx) {
        if (tar == 0)
            return 1;
        int count = 0;
        for (int i = idx; i < coins.length; i++) {
            if (tar - coins[i] >= 0)
                count += change(tar - coins[i], coins, i);
        }
        return count;
    }

    public int change(int amount, int[] coins) {
        return change(amount, coins, 0);
    }
}
```

## Detailed Dry Runs

### Dry Run 1 (for-loop): amount = 5, coins [1,2,5]

![2a dry1](svgs/2a_dry1.svg)

### Dry Run 2: amount = 3, coins [2]

![2b dry2](svgs/2b_dry2.svg)

## Edge Cases

![2edge cases](svgs/2edge_cases.svg)

## Time Complexity (with the tree)

![2t tc](svgs/2t_tc.svg)

## Space Complexity

![2s space](svgs/2s_space.svg)

---

# Q3. Coin Change (LeetCode 322)

Link--> https://leetcode.com/problems/coin-change/

## Question

You are given an integer array `coins` representing coins of different denominations and an integer `amount` representing a total amount of money.

Return the fewest number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return `-1`.

You may assume that you have an infinite number of each kind of coin.

### Examples

```text
Input:  coins = [1,2,5], amount = 11
Output: 3
Explanation: 11 = 5 + 5 + 1

Input:  coins = [2], amount = 3
Output: -1

Input:  coins = [1], amount = 0
Output: 0
```

### Constraints

- `1 <= coins.length <= 12`
- `1 <= coins[i] <= 2^31 - 1`
- `0 <= amount <= 10^4`

## Explanation

### The idea: minimum, not count

![3c idea](svgs/3c_idea.svg)

### Careful: INF + 1

![3d inf](svgs/3d_inf.svg)

## My code (subsequence way, Time Limit Exceeded)

```java
class Solution {
    public int coinchange_perm(int[] coins,int amount,int ind,int coincount){
        if(amount==0||ind==coins.length){
            if(amount==0) return coincount;
            return Integer.MAX_VALUE;
        }
        int r1=Integer.MAX_VALUE,r2=Integer.MAX_VALUE;
        if(amount-coins[ind]>=0)
            r1= coinchange_perm(coins,amount-coins[ind],ind,coincount+1);
        r2=coinchange_perm(coins,amount,ind+1,coincount);
        return Math.min(r1,r2);
    }
    public int coinChange(int[] coins, int amount) {
        if(amount==0) return 0;
        int res= coinchange_perm(coins,amount,0,0);
        return res!=Integer.MAX_VALUE?res:-1;
    }
}
```

## Sumeet Sir's code (for-loop way, also TLE)

```java
class Solution {
    private int coinChange_(int[] coins, int tar) {
        if (tar == 0)
            return 0;

        int minCoin = (int) 1e9;
        for (int coin : coins) {
            if (tar - coin >= 0)
                minCoin = Math.min(minCoin, coinChange_(coins, tar - coin) + 1);
        }

        return minCoin;
    }

    public int coinChange(int[] coins, int tar) {
        int ans = coinChange_(coins, tar);
        return ans != (int) 1e9 ? ans : -1;
    }
}
```

## Detailed Dry Runs

### Dry Run 1 (for-loop): coins [2,3], amount 7

![3a dry1](svgs/3a_dry1.svg)

### Dry Run 2: coins [2], amount 3

![3b dry2](svgs/3b_dry2.svg)

## Edge Cases

![3edge cases](svgs/3edge_cases.svg)

## Time Complexity (with the tree)

![3t tc](svgs/3t_tc.svg)

## Space Complexity

![3s space](svgs/3s_space.svg)

---

# Q4. Combination Sum (LeetCode 39)

Link--> https://leetcode.com/problems/combination-sum/

## Question

Given an array of **distinct** integers `candidates` and a target integer `target`, return a list of all **unique combinations** of `candidates` where the chosen numbers sum to `target`. You may return the combinations in **any order**.

The **same** number may be chosen from `candidates` an **unlimited number of times**. Two combinations are unique if the frequency of at least one of the chosen numbers is different.

It is guaranteed that the number of unique combinations that sum up to `target` is less than `150` combinations for the given input.

### Examples

```text
Input:  candidates = [2,3,6,7], target = 7
Output: [[2,2,3],[7]]
Explanation: 2 and 3 are candidates, and 2 + 2 + 3 = 7. Note that 2 can be used multiple times.
             7 is a candidate, and 7 = 7. These are the only two combinations.

Input:  candidates = [2,3,5], target = 8
Output: [[2,2,2,2],[2,3,3],[3,5]]

Input:  candidates = [2], target = 1
Output: []
```

### Constraints

- `1 <= candidates.length <= 30`
- `2 <= candidates[i] <= 40`
- All elements of `candidates` are **distinct**.
- `1 <= target <= 40`

## Explanation

### Shallow copy or deep copy?

![4b copy](svgs/4b_copy.svg)

## My code (Java, 1 ms)

```java
class Solution {
    public void coinchange_combination(int[] candidates, int tar,int ind,List<List<Integer>> res,List<Integer>temp){
        if(tar==0||ind==candidates.length){
            if(tar==0)
            {
                res.add(new ArrayList<Integer>(temp));
            }
            return;
        }
        if(tar-candidates[ind]>=0){
            temp.add(candidates[ind]);
            coinchange_combination(candidates,tar-candidates[ind],ind,res,temp);
            temp.remove(temp.size()-1);
        }
        coinchange_combination(candidates,tar,ind+1,res,temp);
    }
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        List<List<Integer>> res=new ArrayList<>();
        List<Integer>temp=new ArrayList<>();
        coinchange_combination(candidates,target,0,res,temp);
        return res;
    }
}
```

## Sumeet Sir's code (for-loop way)

```java
class Solution {
    private int combinationSum(int[] arr, int tar, int idx, List<List<Integer>> ans, List<Integer> smallAns) {
        if (tar == 0) {
            List<Integer> base = new ArrayList<>(smallAns);
            ans.add(base);
            return 1;
        }

        int count = 0;
        for (int i = idx; i < arr.length; i++) {
            if (tar - arr[i] >= 0) {
                smallAns.add(arr[i]);
                count += combinationSum(arr, tar - arr[i], i, ans, smallAns);
                smallAns.remove(smallAns.size() - 1);
            }
        }
        return count;
    }

    public List<List<Integer>> combinationSum(int[] arr, int tar) {
        List<List<Integer>> ans = new ArrayList<>();
        List<Integer> smallAns = new ArrayList<>();
        combinationSum(arr, tar, 0, ans, smallAns);
        return ans;
    }
}
```

## Detailed Dry Runs

### Dry Run (my code): candidates [2,3,6,7], target 7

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

### The fix: prev (one value once per place)

![5d prev](svgs/5d_prev.svg)

## Wrong code 1: no sort

```java
class Solution {
    public void coinchange_combination(int[] candidates, int tar,int ind,List<List<Integer>> res,List<Integer>temp){
        if(tar==0||ind==candidates.length){
            if(tar==0)
            {
                res.add(new ArrayList<Integer>(temp));
            }
            return;
        }
        if(tar-candidates[ind]>=0){
            temp.add(candidates[ind]);
            coinchange_combination(candidates,tar-candidates[ind],ind+1,res,temp);
            temp.remove(temp.size()-1);
        }
        coinchange_combination(candidates,tar,ind+1,res,temp);
    }
    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        List<List<Integer>> res=new ArrayList<>();
        List<Integer>temp=new ArrayList<>();
        coinchange_combination(candidates,target,0,res,temp);
        return res;
    }
}
```

## Wrong code 2: with sort, still duplicates

```java
class Solution {
    public void coinchange_combination(int[] candidates, int tar,int ind,List<List<Integer>> res,List<Integer>temp){
        if(tar==0||ind==candidates.length){
            if(tar==0)
            {
                res.add(new ArrayList<Integer>(temp));
            }
            return;
        }
        if(tar-candidates[ind]>=0){
            temp.add(candidates[ind]);
            coinchange_combination(candidates,tar-candidates[ind],ind+1,res,temp);
            temp.remove(temp.size()-1);
        }
        coinchange_combination(candidates,tar,ind+1,res,temp);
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

### Wrong 1: no sort, single supply with ind + 1

![5b wrong1](svgs/5b_wrong1.svg)

### Wrong 2: sorted, but still duplicates

![5c wrong2](svgs/5c_wrong2.svg)

## Sumeet Sir's code (prev variable)

```java
class Solution {
    private int combinationSum2(int[] arr, int tar, int idx, List<List<Integer>> ans, List<Integer> smallAns) {
        if (tar == 0) {
            List<Integer> base = new ArrayList<>(smallAns);
            ans.add(base);
            return 1;
        }

        int count = 0, prev = -1;
        for (int i = idx; i < arr.length; i++) {
            if (prev != arr[i] && tar - arr[i] >= 0) {
                smallAns.add(arr[i]);
                count += combinationSum2(arr, tar - arr[i], i + 1, ans, smallAns);
                smallAns.remove(smallAns.size() - 1);
                prev = arr[i];
            }
        }
        return count;
    }

    public List<List<Integer>> combinationSum2(int[] arr, int tar) {
        Arrays.sort(arr);
        List<List<Integer>> ans = new ArrayList<>();
        List<Integer> smallAns = new ArrayList<>();
        combinationSum2(arr, tar, 0, ans, smallAns);
        return ans;
    }
}
```

## Another good solution (Java)

```java
class Solution {
    private void func(int ind, int sum, List<Integer> nums, int[] candidates, List<List<Integer>> ans) {
        if (sum == 0) {
            ans.add(new ArrayList<>(nums));
            return;
        }
        if (sum < 0 || ind == candidates.length) return;

        nums.add(candidates[ind]);                       // pick candidates[ind]
        func(ind + 1, sum - candidates[ind], nums, candidates, ans);
        nums.remove(nums.size() - 1);

        for (int i = ind + 1; i < candidates.length; i++) {   // not pick: jump to the next DIFFERENT value
            if (candidates[i] != candidates[ind]) {
                func(i, sum, nums, candidates, ans);
                break;
            }
        }
    }

    public List<List<Integer>> combinationSum2(int[] arr, int tar) {
        List<List<Integer>> ans = new ArrayList<>();
        Arrays.sort(arr);
        func(0, tar, new ArrayList<>(), arr, ans);
        return ans;
    }
}
```

## Detailed Dry Runs

### Dry Run (prev code): sorted [1,1,2,5,6,7,10], target 8

![5a dry1](svgs/5a_dry1.svg)

## Edge Cases

![5edge cases](svgs/5edge_cases.svg)

## Time Complexity (with the tree)

![5t tc](svgs/5t_tc.svg)

## Space Complexity

![5s space](svgs/5s_space.svg)

---

# Q6. Permutations (LeetCode 46)

Link--> https://leetcode.com/problems/permutations/

## Question

Given an array `nums` of distinct integers, return all the possible permutations. You can return the answer in **any order**.

### Examples

```text
Input:  nums = [1,2,3]
Output: [[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]

Input:  nums = [0,1]
Output: [[0,1],[1,0]]

Input:  nums = [1]
Output: [[1]]
```

### Constraints

- `1 <= nums.length <= 6`
- `-10 <= nums[i] <= 10`
- All the integers of `nums` are **unique**.

## Explanation

### Two ways to mark a used number

![6b mark](svgs/6b_mark.svg)

## My code (subsequence way, boolean array, 1 ms)

```java
class Solution {
    public void coinchange_permutation(int[]nums,int ind, List<Integer>temp,List<List<Integer>> res,boolean[] vis){
        if(ind==nums.length){
            if(temp.size()==nums.length){
                res.add(new ArrayList<Integer>(temp));
            }
            return;
        }
        if(vis[ind]==false){
            temp.add(nums[ind]);
            vis[ind]=true;
            coinchange_permutation(nums,0,temp,res,vis);
            vis[ind]=false;
            temp.remove(temp.size()-1);
        }
        coinchange_permutation(nums,ind+1,temp,res,vis);
    }
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> res=new ArrayList<>();
        List<Integer>temp=new ArrayList<>();
        boolean[] vis=new boolean[nums.length];
        coinchange_permutation(nums,0,temp,res,vis);
        return res;
    }
}
```

## Sumeet Sir's code (for-loop way, -11 marking)

```java
class Solution {
    public int permute(int[] nums, int ElementUsed, List<List<Integer>> ans, List<Integer> smallAns) {
        if (ElementUsed == nums.length) {
            List<Integer> base = new ArrayList<>(smallAns);
            ans.add(base);
            return 1;
        }

        int count = 0;
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] > -11) {
                int val = nums[i];
                nums[i] = -11; // used
                smallAns.add(val);

                count += permute(nums, ElementUsed + 1, ans, smallAns);

                nums[i] = val; // unused
                smallAns.remove(smallAns.size() - 1);
            }
        }
        return count;
    }

    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> ans = new ArrayList<>();
        permute(nums, 0, ans, new ArrayList<>());
        return ans;
    }
}
```

## Detailed Dry Runs

### Dry Run (for-loop, -11 marking): nums = [1,2,3]

![6a dry1](svgs/6a_dry1.svg)

## Edge Cases

![6edge cases](svgs/6edge_cases.svg)

## Time Complexity (with the tree)

![6t tc](svgs/6t_tc.svg)

## Space Complexity

![6s space](svgs/6s_space.svg)

---

# Q7. Permutations II (LeetCode 47)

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

### The idea: sort, and skip a repeated value at the same place

![7b idea](svgs/7b_idea.svg)

## Code (Java, new)

```java
class Solution {
    private void solve(int[] nums, boolean[] used, List<Integer> temp, List<List<Integer>> res) {
        if (temp.size() == nums.length) {
            res.add(new ArrayList<>(temp));
            return;
        }
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            // same value as the left neighbour, and that neighbour is not in temp now:
            // this value was already tried at this place, skip it
            if (i > 0 && nums[i] == nums[i - 1] && !used[i - 1]) continue;
            used[i] = true;
            temp.add(nums[i]);
            solve(nums, used, temp, res);
            temp.remove(temp.size() - 1);
            used[i] = false;
        }
    }

    public List<List<Integer>> permuteUnique(int[] nums) {
        Arrays.sort(nums);                 // equal values come together
        List<List<Integer>> res = new ArrayList<>();
        solve(nums, new boolean[nums.length], new ArrayList<>(), res);
        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run: nums = [1,1,2]

![7a dry1](svgs/7a_dry1.svg)

## Edge Cases

![7edge cases](svgs/7edge_cases.svg)

## Time Complexity (with the tree)

![7t tc](svgs/7t_tc.svg)

## Space Complexity

![7s space](svgs/7s_space.svg)

---

# Q8. Combination Sum III (LeetCode 216)

Link--> https://leetcode.com/problems/combination-sum-iii/

## Question

Determine all possible sets of **k** numbers that can be added together to equal **n**, while meeting the following requirements:

1. Only the numerals **1 through 9** can be used.
2. Each number can be used **at most once** in a single combination.

Return a list of every feasible combination. The combinations can be returned in any order, but the final list must not contain duplicate combinations.

### Examples

```text
Input:  k = 3, n = 7
Output: [[1, 2, 4]]
Explanation: 1 + 2 + 4 = 7. There are no other valid combinations using 3 numbers from 1-9.

Input:  k = 3, n = 9
Output: [[1, 2, 6], [1, 3, 5], [2, 3, 4]]
```

### Constraints

- `2 <= k <= 9`
- `1 <= n <= 60`

## Explanation

### Two ways, the same question

![8b ways](svgs/8b_ways.svg)

## Code: subsequence way (Java)

```java
class Solution {
    private void solve(int[] arr, int i, List<List<Integer>> res, List<Integer> tres, int tar, int lim) {
        if (i == arr.length || lim == 0) {
            if (tar == 0 && lim == 0) {
                res.add(new ArrayList<>(tres));
            }
            return;
        }
        if (tar >= arr[i]) {
            tres.add(arr[i]);
            solve(arr, i + 1, res, tres, tar - arr[i], lim - 1);
            tres.remove(tres.size() - 1);
        }
        solve(arr, i + 1, res, tres, tar, lim);
    }

    public List<List<Integer>> combinationSum3(int k, int n) {
        int[] cand = {1, 2, 3, 4, 5, 6, 7, 8, 9};
        List<List<Integer>> res = new ArrayList<>();
        solve(cand, 0, res, new ArrayList<>(), n, k);
        return res;
    }
}
```

## Code: for-loop way (Java)

```java
class Solution {
    private void func(int sum, int last, List<Integer> nums, int k, List<List<Integer>> ans) {
        if (sum == 0 && nums.size() == k) {
            ans.add(new ArrayList<>(nums));
            return;
        }

        if (sum <= 0 || nums.size() > k) return;

        for (int i = last; i <= 9; i++) {
            if (i <= sum) {
                nums.add(i);
                func(sum - i, i + 1, nums, k, ans);
                nums.remove(nums.size() - 1);
            } else {
                break;
            }
        }
    }

    public List<List<Integer>> combinationSum3(int k, int n) {
        List<List<Integer>> ans = new ArrayList<>();
        func(n, 1, new ArrayList<>(), k, ans);
        return ans;
    }
}
```

## Detailed Dry Runs

### Dry Run (for-loop code): k = 3, n = 7

![8a dry1](svgs/8a_dry1.svg)

## Edge Cases

![8edge cases](svgs/8edge_cases.svg)

## Time Complexity (with the tree)

![8t tc](svgs/8t_tc.svg)

## Space Complexity

![8s space](svgs/8s_space.svg)

---





![alt text](<003 Coin change continued _231126_234039(9).jpg>) ![alt text](<003 Coin change continued _231126_234039(10).jpg>) ![alt text](<003 Coin change continued _231126_234039(11).jpg>) ![alt text](<003 Coin change continued _231126_234039(12).jpg>) ![alt text](<003 Coin change continued _231126_234039(13).jpg>) ![alt text](<003 Coin change continued _231126_234039(14).jpg>) ![alt text](<003 Coin change continued _231126_234039(15).jpg>) ![alt text](<003 Coin change continued _231126_234039(16).jpg>) ![alt text](<003 Coin change continued _231126_234039(17).jpg>) ![alt text](<003 Coin change continued _231126_234039(18).jpg>) ![alt text](<003 Coin change continued _231126_234039(19).jpg>) ![alt text](<003 Coin change continued _231126_234039(20).jpg>) ![alt text](<003 Coin change continued _231126_234039(21).jpg>) ![alt text](<003 Coin change continued _231126_234039(22).jpg>) ![alt text](<003 Coin change continued _231126_234039(23).jpg>) ![alt text](<003 Coin change continued _231126_234039(24).jpg>) ![alt text](<003 Coin change continued _231126_234039(25).jpg>) ![alt text](<003 Coin change continued _231126_234039(26).jpg>) ![alt text](<003 Coin change continued _231126_234039(27).jpg>) ![alt text](<003 Coin change continued _231126_234039(28).jpg>) ![alt text](<003 Coin change continued _231126_234039(29).jpg>) ![alt text](<003 Coin change continued _231126_234039(30).jpg>)
