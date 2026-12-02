# Q1. Coin Change: Permutations and Combinations

## Question

Given an array `coins` of distinct positive values and a `target`, print every way to make the target and return the number of ways. There are four versions:

1. **Permutation, infinite supply:** a coin can be used any number of times, and a different order is a different way.
2. **Combination, infinite supply:** a coin can be used any number of times, and the order does not matter.
3. **Permutation, single supply:** every coin can be used at most once, and the order matters.
4. **Combination, single supply:** every coin can be used at most once, and the order does not matter.

### Examples

```text
Input:  coins = {2, 3, 5, 7}, target = 10

Permutation, infinite supply  ->  16 ways:
2 2 2 2 2 | 2 2 3 3 | 2 3 2 3 | 2 3 3 2 | 2 3 5 | 2 5 3 | 3 2 2 3 | 3 2 3 2
3 2 5 | 3 3 2 2 | 3 5 2 | 3 7 | 5 2 3 | 5 3 2 | 5 5 | 7 3

Combination, infinite supply  ->  5 ways:   2 2 2 2 2 | 2 2 3 3 | 2 3 5 | 5 5 | 3 7
Permutation, single supply    ->  8 ways:   all orders of 2 3 5 (6) and of 3 7 (2)
Combination, single supply    ->  2 ways:   2 3 5 | 3 7
```

### Constraints

- All the coin values are distinct and positive
- `0 <= target`

## Explanation

### Permutation or combination?

![1a perm comb](svgs/1a_perm_comb.svg)

### Infinite supply or single supply?

![1b supply](svgs/1b_supply.svg)

### For-loop way: what changes between the four?

![1c forloop](svgs/1c_forloop.svg)

### Subsequence way (pick / not pick)

![1d subseq](svgs/1d_subseq.svg)

### Why does the base case return 1 and we add the answers?

![1e return1](svgs/1e_return1.svg)

## Way 1: for-loop (Java)

```java
    public static int coinChangePermutation_IN(int[] coins, int tar, String psf) {
        if (tar == 0) {
            System.out.println(psf);
            return 1;
        }

        int count = 0;
        for (int i = 0; i < coins.length; i++) {
            if (tar - coins[i] >= 0) {
                count += coinChangePermutation_IN(coins, tar - coins[i], psf + coins[i] + " ");
            }
        }

        return count;

    }

    public static int coinChangeCombination_IN(int[] coins, int tar, int idx, String psf) {
        if (tar == 0) {
            System.out.println(psf);
            return 1;
        }

        int count = 0;
        for (int i = idx; i < coins.length; i++) {
            if (tar - coins[i] >= 0) {
                count += coinChangeCombination_IN(coins, tar - coins[i], i, psf + coins[i] + " ");
            }
        }
        return count;
    }

    public static int coinChangePermutation_Sin(int[] coins, int tar, String psf) {
        if (tar == 0) {
            System.out.println(psf);
            return 1;
        }

        int count = 0;
        for (int i = 0; i < coins.length; i++) {
            if (coins[i] > 0 && tar - coins[i] >= 0) {
                int val = coins[i];
                coins[i] = -coins[i];
                count += coinChangePermutation_Sin(coins, tar - val, psf + val + " ");
                coins[i] = -coins[i];
            }
        }

        return count;
    }

    public static int coinChangeCombination_Sin(int[] coins, int tar, int idx, String psf) {
        if (tar == 0) {
            System.out.println(psf);
            return 1;
        }

        int count = 0;
        for (int i = idx; i < coins.length; i++) {
            if (tar - coins[i] >= 0) {
                count += coinChangeCombination_Sin(coins, tar - coins[i], i + 1, psf + coins[i] + " ");
            }
        }
        return count;
    }
```

## Detailed Dry Runs (for-loop)

### Dry Run 1: permutation, infinite supply, coins [2,3,5], target 7

![1f perm in](svgs/1f_perm_in.svg)

### Dry Run 2: combination, infinite supply, coins [2,3,5], target 7

![1g comb in](svgs/1g_comb_in.svg)

### Dry Run 3: combination, infinite supply, coins [2,3,5,7], target 10

![1h comb in 10](svgs/1h_comb_in_10.svg)

### Dry Run 4: combination, single supply, coins [2,3,5], target 7

![1i comb sin](svgs/1i_comb_sin.svg)

### Dry Run 5: permutation, single supply, coins [2,3,5], target 7

![1j perm sin](svgs/1j_perm_sin.svg)

### Dry Run 6: combination single supply, coins [2,3,5,7], target 10

![1k comb sin 10](svgs/1k_comb_sin_10.svg)

## Way 2: subsequence, pick or not pick (Java)

```java
    public static int coinChangePermutation_IN_Sub(int[] coins, int tar, int idx, String psf) {
        if (tar == 0 || idx == coins.length) {
            if (tar == 0) {
                System.out.println(psf);
                return 1;
            }
            return 0;
        }

        int count = 0;
        if (tar - coins[idx] >= 0)
            count += coinChangePermutation_IN_Sub(coins, tar - coins[idx], 0, psf + coins[idx] + " ");
        count += coinChangePermutation_IN_Sub(coins, tar, idx + 1, psf);

        return count;
    }

    public static int coinChangeCombination_IN_Sub(int[] coins, int tar, int idx, String psf) {
        if (tar == 0 || idx == coins.length) {
            if (tar == 0) {
                System.out.println(psf);
                return 1;
            }
            return 0;
        }

        int count = 0;
        if (tar - coins[idx] >= 0)
            count += coinChangeCombination_IN_Sub(coins, tar - coins[idx], idx, psf + coins[idx] + " ");
        count += coinChangeCombination_IN_Sub(coins, tar, idx + 1, psf);

        return count;
    }

    public static int coinChangeCombination_Sin_Sub(int[] coins, int tar, int idx, String psf) {
        if (tar == 0 || idx == coins.length) {
            if (tar == 0) {
                System.out.println(psf);
                return 1;
            }
            return 0;
        }

        int count = 0;

        if (tar - coins[idx] >= 0) {
            count += coinChangeCombination_Sin_Sub(coins, tar - coins[idx], idx + 1, psf + coins[idx] + " ");
        }
        count += coinChangeCombination_Sin_Sub(coins, tar, idx + 1, psf);

        return count;
    }

    public static int coinChangePermutation_Sin_Sub(int[] coins, int tar, int idx, String psf) {
        if (tar == 0 || idx == coins.length) {
            if (tar == 0) {
                System.out.println(psf);
                return 1;
            }
            return 0;
        }

        int count = 0;
        if (tar - coins[idx] >= 0) {
            int val = coins[idx];
            coins[idx] = -coins[idx];
            count += coinChangePermutation_IN_Sub(coins, tar - val, 0, psf + val + " ");
            coins[idx] = -coins[idx];
        }
        count += coinChangePermutation_IN_Sub(coins, tar, idx + 1, psf);

        return count;
    }
```

### Subsequence dry run 1: combination, infinite, coins [2,3,5], target 7

![1l sub comb in](svgs/1l_sub_comb_in.svg)

### Subsequence dry run 2: combination, single, coins [2,3,5], target 7

![1m sub comb sin](svgs/1m_sub_comb_sin.svg)

### Subsequence dry run 3: permutation, infinite, [2,3], target 5

![1n sub perm in](svgs/1n_sub_perm_in.svg)

### Subsequence dry run 4: permutation, single, [2,3], target 5

![1n2 sub perm sin](svgs/1n2_sub_perm_sin.svg)

### Subsequence dry run 5: permutation, single, [2,3,5], target 7

![1n3 sub perm sin7](svgs/1n3_sub_perm_sin7.svg)

## Both ways: same and different, time and space complexity

### For-loop way and subsequence way: what is the same?

![1n4 same](svgs/1n4_same.svg)

### For-loop way and subsequence way: what is different?

![1n5 diff](svgs/1n5_diff.svg)

### The same input, both trees: coins [2,3,5], target 7

![1n6 counts](svgs/1n6_counts.svg)

### Time complexity, for-loop way

![1n7 tc loop](svgs/1n7_tc_loop.svg)

### Time complexity, subsequence way

![1n8 tc sub](svgs/1n8_tc_sub.svg)

### Space complexity, both ways

![1n9 sc](svgs/1n9_sc.svg)

## Why two ways, and which problems use which way

### For-loop way: all subsets of [1,2,3]

![1z loop subsets](svgs/1z_loop_subsets.svg)

### Subsequence way: all subsets of [1,2,3]

![1z sub subsets](svgs/1z_sub_subsets.svg)

### Why are there two ways?

![1z why](svgs/1z_why.svg)

### Problems that use the for-loop way

![1z loop problems](svgs/1z_loop_problems.svg)

### Problems that use the subsequence way

![1z sub problems](svgs/1z_sub_problems.svg)

### Which way should I use?

![1z choose](svgs/1z_choose.svg)

## Bug in the permutation single supply (subsequence)

### Bug: permutation, single supply (subsequence)

![1o bug](svgs/1o_bug.svg)

Fixed version:

```java
    public static int coinChangePermutation_Sin_Sub(int[] coins, int tar, int idx, String psf) {
        if (tar == 0 || idx == coins.length) {
            if (tar == 0) {
                System.out.println(psf);
                return 1;
            }
            return 0;
        }

        int count = 0;
        if (coins[idx] > 0 && tar - coins[idx] >= 0) {
            int val = coins[idx];
            coins[idx] = -coins[idx];
            count += coinChangePermutation_Sin_Sub(coins, tar - val, 0, psf + val + " ");
            coins[idx] = -coins[idx];
        }
        count += coinChangePermutation_Sin_Sub(coins, tar, idx + 1, psf);

        return count;
    }
```

## Memoization

To change an exponential recursion into `O(N x T)`, store the answer of every state `(idx, target)` in a 2D array. If the recursion meets the same state again, it returns the stored answer at once.

```java

public static int coinChangeCombination_IN_Memo(int[] coins, int tar, int idx, int[][] dp) {
    // Base Case
    if (tar == 0) return 1;
    if (idx == coins.length) return 0;

    // 1. Check if already calculated
    if (dp[idx][tar] != -1) return dp[idx][tar];

    int count = 0;

    // 2. Inclusion (Pick): Stay at same idx for infinite supply
    if (tar - coins[idx] >= 0) {
        count += coinChangeCombination_IN_Memo(coins, tar - coins[idx], idx, dp);
    }

    // 3. Exclusion (Don't Pick): Move to next coin
    count += coinChangeCombination_IN_Memo(coins, tar, idx + 1, dp);

    // 4. Store and return
    return dp[idx][tar] = count;
}
```

### Memoization dry run: coins [2,3,5], target 7

![1w memo](svgs/1w_memo.svg)

### Memoization: why O(N x T)?

![1y memo tc](svgs/1y_memo_tc.svg)

## Edge Cases

![1edge cases](svgs/1edge_cases.svg)

## Time and Space Complexity

### Time complexity: why n^(t/x)?

![1t recurrence](svgs/1t_recurrence.svg)

### Time complexity of all eight

![1u all tc](svgs/1u_all_tc.svg)

### Why do both ways give the same 2^n for subsets?

![1v two n](svgs/1v_two_n.svg)

---

# Q2. Combination Sum (LeetCode 39)

Link--> https://leetcode.com/problems/combination-sum/

## Question

Provided with a goal integer `target` and an array of unique integer `candidates`, provide a list of all possible combinations of candidates in which the selected numbers add up to the target. The combinations can be returned in any order.

A candidate may be selected from the pool an infinite number of times. There are two distinct combinations if the frequency of at least one of the selected figures differs.

The test cases are created so that, for the given input, there are fewer than 150 possible combinations that add up to the target. If there is no possible subsequence, return an empty list.

### Examples

```text
Input:  candidates = [2, 3, 5, 4], target = 7
Output: [ [2, 2, 3], [3, 4], [5, 2] ]
Explanation: 2 + 2 + 3 = 7 (2 is used two times),  5 + 2 = 7,  3 + 4 = 7.

Input:  candidates = [2], target = 1
Output: []
Explanation: There is no way to choose the candidates to sum up to the target.
```

### Constraints

- `1 <= candidates.length <= 30`
- `2 <= candidates[i] <= 40`
- All elements of `candidates` are distinct.
- `1 <= target <= 40`

## Explanation

It is coin change combination with infinite supply, written in the subsequence way. Instead of counting, every answer is saved in a list.

### Java: why new ArrayList<>(tres)?

![2b copy](svgs/2b_copy.svg)

## Code (Java)

```java
class Solution {
    private void solve(int[] arr, int i, List<List<Integer>> res, List<Integer> tres, int tar) {
        if (i == arr.length || tar == 0) {
            if (tar == 0) {
                res.add(new ArrayList<>(tres));   // copy, the list changes later
            }
            return;
        }
        if (tar >= arr[i]) {
            tres.add(arr[i]);
            solve(arr, i, res, tres, tar - arr[i]);
            tres.remove(tres.size() - 1);
        }
        solve(arr, i + 1, res, tres, tar);
    }

    public List<List<Integer>> combinationSum(int[] cand, int tar) {
        List<List<Integer>> res = new ArrayList<>();
        solve(cand, 0, res, new ArrayList<>(), tar);
        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run: candidates [2,3,5,4], target 7

![2a dry1](svgs/2a_dry1.svg)

## Edge Cases

![2edge cases](svgs/2edge_cases.svg)

## Time and Space Complexity

![2t complexity](svgs/2t_complexity.svg)

---

# Q3. Count Subsequences With Sum K

## Question

Given an array `nums` of positive integers and an integer `k`, count the subsequences (subsets) whose sum is exactly `k`.

### Examples

```text
Input:  nums = [1, 2, 3, 4, 5], k = 5
Output: 3
Explanation: [5], [1, 4] and [2, 3].

Input:  nums = [1, 2, 3], k = 3
Output: 2
Explanation: [3] and [1, 2].
```

### Constraints

- `1 <= nums.length <= 20`
- `1 <= nums[i] <= 100`
- `1 <= k <= 2000`

## Code (Java)

```java
class Solution {
    private int sumOfeachSubset(int[] nums, int n,int k,int i,int sum){
        if(i==n) return sum==k?1:0;
        if(sum==k) return 1;

        return sumOfeachSubset(nums,n,k,i+1,sum+nums[i])
        +sumOfeachSubset(nums,n,k,i+1,sum);

      
    }
    private int check (int[] nums, int n,int k){
          return  sumOfeachSubset(nums,n,k,0,0);
    }
    public int countSubsequenceWithTargetSum(int[] nums, int k) {
        return check(nums,nums.length,k);
    }
}

```

## Detailed Dry Runs

### Dry Run 1: nums [1,2,3], k = 3

![3a dry1](svgs/3a_dry1.svg)

### Dry Run 2: nums [2,3,5], k = 5

![3b dry2](svgs/3b_dry2.svg)

### Careful: the early return  if (sum == k) return 1

![3c zero](svgs/3c_zero.svg)

## Edge Cases

![3edge cases](svgs/3edge_cases.svg)

## Time and Space Complexity

![3t complexity](svgs/3t_complexity.svg)

---

# Q4. Check if There Is a Subsequence With Sum K

## Question

Given an array `nums` of positive integers and an integer `k`, return `true` if some subsequence (subset) has sum exactly `k`, otherwise `false`.

### Examples

```text
Input:  nums = [1, 2, 3, 4], k = 5
Output: true
Explanation: [1, 4] or [2, 3].

Input:  nums = [2, 4], k = 5
Output: false
```

### Constraints

- `1 <= nums.length <= 20`
- `1 <= nums[i] <= 100`
- `1 <= k <= 2000`

## Explanation

### | or || ?

![4c or](svgs/4c_or.svg)

### Two Java codes

![4d codes](svgs/4d_codes.svg)

## Code 1 (Java)

```java
class Solution {
    private boolean sumOfeachSubset(int[] nums, int n,int k,int i,int sum){
        if(i==n) return sum==k;
        if(sum==k) return true;

        boolean v1=sumOfeachSubset(nums,n,k,i+1,sum+nums[i]);
        if(v1==true) return true;
        boolean v2=sumOfeachSubset(nums,n,k,i+1,sum);
        if(v2==true) return true;

         return false;  
    }
    private boolean check (int[] nums, int n,int k){
          return  sumOfeachSubset(nums,n,k,0,0);
    }
    public boolean checkSubsequenceSum(int[] nums, int k) {
         return check (nums,nums.length,k);
    }
}
```

## Code 2 (Java)

```java
class Solution {
    /*
    Time Complexity O(2n) - Each item has two choices (include or exclude), leading to an exponential number of combinations.

    Space Complexity: O(n) - The maximum depth of the recursive call stack is equal to the number of items.
    */
    public boolean solve(int i, int n, int[] arr, int k) {

        if (k == 0) {
            return true;
        }

        if (k < 0) {
            return false;
        }

        if (i == n) {
            return k == 0;
        }

        return solve(i + 1, n, arr, k - arr[i]) || solve(i + 1, n, arr, k);
    }

    // This method initiates the recursive process
    public boolean checkSubsequenceSum(int[] nums, int target) {
        int n = nums.length; 
        return solve(0, n, nums, target); 
    }

    // Main method to test the solution
    public static void main(String[] args) {
        Solution sol = new Solution();
        int[] nums = {1, 2, 3, 4};
        int target = 5;
        System.out.println(sol.checkSubsequenceSum(nums, target)); // Expected output: true
    }
}

```

## Detailed Dry Runs

### Dry Run 1: nums [1,2,3,4], k = 5 (first Java code)

![4a dry1](svgs/4a_dry1.svg)

### Dry Run 2: nums [2,4], k = 5

![4b dry2](svgs/4b_dry2.svg)

## Edge Cases

![4edge cases](svgs/4edge_cases.svg)

## Time and Space Complexity

![4t complexity](svgs/4t_complexity.svg)

---

# Handwritten pages

![alt text](<002coin change_231126_233809.jpg>) ![alt text](<002coin change_231126_233809(1).jpg>) ![alt text](<002coin change_231126_233809(2).jpg>) ![alt text](<002coin change_231126_233809(3).jpg>) ![alt text](<002coin change_231126_233809(4).jpg>) ![alt text](<002coin change_231126_233809(5).jpg>) ![alt text](<002coin change_231126_233809(6).jpg>) ![alt text](<002coin change_231126_233809(7).jpg>) ![alt text](<002coin change_231126_233809(8).jpg>) ![alt text](<002coin change_231126_233809(9).jpg>) ![alt text](<002coin change_231126_233809(10).jpg>) ![alt text](<002coin change_231126_233809(11).jpg>) ![alt text](<002coin change_231126_233809(12).jpg>) ![alt text](<002coin change_231126_233809(13).jpg>) ![alt text](<002coin change_231126_233809(14).jpg>) ![alt text](<002coin change_231126_233809(15).jpg>) ![alt text](<002coin change_231126_233809(16).jpg>) ![alt text](<002coin change_231126_233809(17).jpg>) ![alt text](<002coin change_231126_233809(18).jpg>) ![alt text](<002coin change_231126_233809(19).jpg>) ![alt text](<002coin change_231126_233809(20).jpg>) ![alt text](<002coin change_231126_233809(21).jpg>)
