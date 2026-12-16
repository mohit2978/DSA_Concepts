# 1D DP — Medium Problems

Four questions:
1. LC 45 Jump Game II
2. LC 198 House Robber
3. LC 213 House Robber II (houses in a circle)
4. Maximum Sum of Non-Adjacent Elements

---

# Q1. LC 45 — Jump Game II (Medium)

Link: https://leetcode.com/problems/jump-game-ii/

### Problem description

You are given a **0-indexed** array of integers `nums` of length `n`. You are initially positioned at `nums[0]`.

Each element `nums[i]` represents the maximum length of a forward jump from index `i`. In other words, if you are at `nums[i]`, you can jump to any `nums[i + j]` where `0 <= j <= nums[i]` and `i + j < n`.

Return the **minimum number of jumps** to reach `nums[n - 1]`. The test cases are generated such that you can reach `nums[n - 1]`.

### Constraints

- `1 <= nums.length <= 10^4`
- `0 <= nums[i] <= 1000`
- It is guaranteed that you can reach `nums[n - 1]`.

### Examples

- **Example 1:** `nums = [2,3,1,1,4]` → `2`. Jump 1 step from index 0 to 1, then 3 steps to the last index.
- **Example 2:** `nums = [2,3,0,1,4]` → `2`

![Jump Game II: what it asks](svgs/jg_ask.svg)

### Java code — recursion

```java
class Solution {
    int solve(int[] nums, int n, int i) {
        if (i == n - 1) return 0;
        int ways = 10001;
        for (int j = 1; j <= nums[i]; j++) {

            if (i + j <= n - 1) {
                ways = Math.min(ways, solve(nums, n, i + j));
            }
        }
        return ways + 1;
    }

    public int jump(int[] nums) {
        return solve(nums, nums.length, 0);
    }
}
```

### Java code — memoization

```java
class Solution {
    int solve(int[] nums, int n, int i, int[] dp) {
        if (i == n - 1) return 0;
        if (dp[i] != -1) return dp[i];
        int ways = 10001;
        for (int j = 1; j <= nums[i]; j++) {

            if (i + j <= n - 1) {
                ways = Math.min(ways, solve(nums, n, i + j, dp));
            }
        }
        return dp[i] = ways + 1;
    }

    public int jump(int[] nums) {
        int[] dp = new int[nums.length];
        Arrays.fill(dp, -1);
        return solve(nums, nums.length, 0, dp);
    }
}
```

### The logic

- `solve(i)` = the fewest jumps from index `i` to the last index.
- Try every jump length `j = 1 … nums[i]` and keep the minimum: `solve(i) = 1 + min(solve(i + j))`.
- **Base case:** `solve(n - 1) = 0`, because it is already at the end.
- **Why `ways` starts at `10001`:** the answer is at most `n - 1 = 9999`, so 10001 works as infinity. A dead end (`nums[i] = 0`) returns `10002` and never wins the minimum.
- `solve(2)` and `solve(3)` are called again and again with the same index, so DP applies.

![The logic: try every jump, keep the minimum](svgs/jg_logic.svg)

### Dry run — memoization

![Jump Game II memoization dry run](svgs/jg_memo_dry.svg)

### Time and space complexity

`M` is the largest value in `nums`.

| Version | Time | Space | Why |
|---|---|---|---|
| Recursion | `O(2^n)` | `O(n)` stack | every path to the end is tried |
| Memoization | `O(n · M)` | `O(n)` dp + `O(n)` stack | `n` states, at most `M` jumps each, about `10^7` steps |

> **Note (tested):** both versions are correct. With Java's default stack, the memoized version gave a `StackOverflowError` on `10^4` ones, because the recursion goes `n` deep.

![Jump Game II edge cases](svgs/jgedge_cases.svg)

### What if we start from `n - 1`? (added)

Yes, it works. The DP is flipped:

| | Your version | Starting from `n - 1` |
|---|---|---|
| State | `solve(i)` = fewest jumps from `i` **to the end** | `solve(i)` = fewest jumps **from index 0** to `i` |
| Question at `i` | "where can I jump to?" (look forward) | "who can jump to me?" (look backward) |
| Choices | every `i + j`, `j = 1 … nums[i]` | every `k < i` with `k + nums[k] >= i` |
| Base case | `solve(n - 1) = 0` | `solve(0) = 0` |
| Answer | `solve(0)` | `solve(n - 1)` |

Both are correct, because a shortest path from `0` to `n - 1` read backwards is still a shortest path; only the direction of the question changes. In the flipped version, index `i` cannot see how far it can jump *to*; it has to scan all earlier indices and check which of them can reach it.

![What if we start from n - 1](svgs/jgb_flip.svg)

**Memoization, starting the call at `n - 1`:**

```java
class Solution {
    // solve(i) = the fewest jumps to get from index 0 to index i
    int solve(int[] nums, int i, int[] dp) {
        if (i == 0) return 0;
        if (dp[i] != -1) return dp[i];
        int best = 10001;
        for (int k = 0; k < i; k++) {
            if (k + nums[k] >= i) {          // from k we can land on i
                best = Math.min(best, solve(nums, k, dp));
            }
        }
        return dp[i] = best + 1;
    }

    public int jump(int[] nums) {
        int[] dp = new int[nums.length];
        Arrays.fill(dp, -1);
        return solve(nums, nums.length - 1, dp);
    }
}
```

**Tabulation (fill `dp` from left to right, since `dp[i]` needs smaller indices):**

```java
class Solution {
    public int jump(int[] nums) {
        int n = nums.length;
        int[] dp = new int[n];            // dp[i] = fewest jumps from 0 to i
        dp[0] = 0;
        for (int i = 1; i < n; i++) {
            dp[i] = 10001;
            for (int k = 0; k < i; k++) {
                if (k + nums[k] >= i) {   // from k we can land on i
                    dp[i] = Math.min(dp[i], dp[k] + 1);
                }
            }
        }
        return dp[n - 1];
    }
}
```

![Dry run: dp from 0 to i](svgs/jgb_dry.svg)

**Time and space complexity:**

| Version | Time | Space | Why |
|---|---|---|---|
| Memoization from `n - 1` | `O(n^2)` | `O(n)` dp + `O(n)` stack | each `i` scans every `k < i` |
| Tabulation | `O(n^2)` | `O(n)` | same scan, no recursion |

For `n = 10^4` that is about `5 · 10^7` checks, which is fast. The original direction costs `O(n · M)` instead, because `i` only looks at its own `nums[i]` targets; the flipped direction cannot do that, since it does not know in advance which `k` can reach `i`.

> **Tested:** both versions return the same answer as the original memoization on 1500 random arrays and the examples (`[2,3,1,1,4]` → 2, `[2,3,0,1,4]` → 2, `[2,3,1,1,2,4,2,0,1,1]` → 4). They also ran on `n = 10^4` arrays (all 1s, all 1000s, random) without errors. The memoized one still recurses up to `n` deep on all 1s; the tabulation has no recursion at all.

---

# Q2. LC 198 — House Robber (Medium)

### Problem description

A robber is targeting a street of houses. Each house has a specific amount of money stashed. Adjacent houses have connected security systems, and the police will be alerted if two adjacent houses are broken into on the same night.

Given an integer array `money`, where `money[i]` is the amount of money in the `(i+1)`-th house, return the **maximum amount of money** you can rob tonight without alerting the police.

### Constraints

- `1 <= money.length <= 10^5`
- `0 <= money[i] <= 1000`

### Examples

- **Example 1:** `money = [2, 1, 4, 9]` → `11`. Rob house 1 (2) and house 4 (9). Houses 1 and 3 give only 6.
- **Example 2:** `money = [1, 5, 2, 1, 6]` → `11`. Rob house 2 (5) and house 5 (6).

![House Robber: what it asks](svgs/hr_ask.svg)

### Java code — memoization

```java
class Solution {
    public int rob(int[] nums) {
        int[] memo = new int[nums.length];
        Arrays.fill(memo, -1); // -1 means "not yet calculated"
        return solve(nums.length - 1, nums, memo);
    }

    private int solve(int i, int[] nums, int[] memo) {
        // Base Case: If we go past the first house, we get 0 money
        if (i < 0) return 0;
        
        // Base Case: If we are at the first house, we must rob it
        if (i == 0) return nums[0];

        // Memoization Check: Have we solved this house before?
        if (memo[i] != -1) return memo[i];

        // Decision: 
        // 1. Rob house i: Add current money + jump to house i-2
        int pick = nums[i] + solve(i - 2, nums, memo);
        
        // 2. Skip house i: Move to house i-1
        int skip = solve(i - 1, nums, memo);

        // Store and return the best choice
        return memo[i] = Math.max(pick, skip);
    }
}
```

### Java code — two variables (space optimised)

```java
class Solution {
    public int rob(int[] nums) {
        int n = nums.length;
        if (n == 0) return 0;
        if (n == 1) return nums[0];

        int prev2 = 0;      // max money 2 houses ago (dp[i-2])
        int prev1 = 0;      // max money 1 house ago (dp[i-1])

        for (int money : nums) {
            // Choice: Rob this house (money + prev2) OR Skip it (prev1)
            int current = Math.max(money + prev2, prev1);
            
            // Move the "window" forward
            prev2 = prev1;
            prev1 = current;
        }

        return prev1;
    }
}
```

### The logic

At every house `i` there are two choices:
1. **Rob it:** house `i - 1` is not allowed, so the total is `money[i] + dp[i-2]`.
2. **Skip it:** the total is `dp[i-1]`.

`dp[i] = max(money[i] + dp[i-2], dp[i-1])`

![The logic: rob it, or skip it](svgs/hr_logic.svg)

### Dry run — memoization

![House Robber memoization dry run](svgs/hr_memo_dry.svg)

### Dry run — two variables

`dp[i]` only reads the two cells before it, so `prev2` (`dp[i-2]`) and `prev1` (`dp[i-1]`) are enough. After each house, `prev2 = prev1` and `prev1 = current`.

![House Robber two-variable dry run](svgs/hr_opt_dry.svg)

### Time and space complexity

| Version | Time | Space |
|---|---|---|
| Memoization | `O(n)` | `O(n)` memo + `O(n)` stack |
| Two variables | `O(n)` | `O(1)` |

> **Note (tested):** both are correct. At `n = 10^5` the memoized version gave a `StackOverflowError` with Java's default stack, so use two variables there.

![House Robber edge cases](svgs/hredge_cases.svg)

---

# Q3. LC 213 — House Robber II (Medium)

### Problem description

The same as House Robber, but all the houses are arranged in a **circle**. That means the first house is the neighbour of the last one. Given an integer array `nums` with the money of each house, return the **maximum amount of money** you can rob tonight without alerting the police.

### Constraints

- `1 <= nums.length <= 100`
- `0 <= nums[i] <= 1000`

### Examples

- **Example 1:** `nums = [2,3,2]` → `3`. Houses 1 and 3 cannot both be robbed, because they are neighbours.
- **Example 2:** `nums = [1,2,3,1]` → `4`. Rob house 1 (1) and house 3 (3).
- **Example 3:** `nums = [1,2,3]` → `3`

![House Robber II: what it asks](svgs/h2_ask.svg)

### Java code — memoization

```java
class Solution {
    public int rob(int[] nums) {
        int n = nums.length;
        if (n == 1) return nums[0];

        // Memo tables for two different scenarios
        int[] memo1 = new int[n];
        int[] memo2 = new int[n];
        Arrays.fill(memo1, -1);
        Arrays.fill(memo2, -1);

        // Scenario 1: Consider houses from index 0 to n-2 (Skip Last)
        int planA = solve(n - 2, 0, nums, memo1);
        
        // Scenario 2: Consider houses from index 1 to n-1 (Skip First)
        int planB = solve(n - 1, 1, nums, memo2);

        return Math.max(planA, planB);
    }

    private int solve(int i, int startLimit, int[] nums, int[] memo) {
        // Base Case: If we hit the boundary of our current slice
        if (i < startLimit) return 0;
        if (i == startLimit) return nums[i];

        if (memo[i] != -1) return memo[i];

        int pick = nums[i] + solve(i - 2, startLimit, nums, memo);
        int skip = solve(i - 1, startLimit, nums, memo);

        return memo[i] = Math.max(pick, skip);
    }
}
```

### Java code — tabulation

```java
class Solution {
    // Solves the straight-line problem using tabulation
    private int func(int[] nums) {
        int ind = nums.length;
        int[] dp = new int[ind];

        // Base case
        dp[0] = nums[0];

        for (int i = 1; i < ind; i++) {

            // Either pick the current element or do not pick it
            int pick = nums[i];
            if (i > 1)
                pick += dp[i - 2];
            int nonPick = dp[i - 1];

            // Store the maximum value in the dp array
            dp[i] = Math.max(pick, nonPick);
        }

        // The last element of the dp array is the maximum sum
        return dp[ind - 1];
    }

    public int houseRobber(int[] money) {
        int n = money.length;

        // If there is only one house, return its money
        if (n == 1)
            return money[0];

        int[] arr1 = new int[n - 1];
        int[] arr2 = new int[n - 1];

        for (int i = 0; i < n; i++) {
            // arr1 = every element except the last one
            if (i != n - 1) arr1[i] = money[i];

            // arr2 = every element except the first one
            if (i != 0) arr2[i - 1] = money[i];
        }
        int ans1 = func(arr1);
        int ans2 = func(arr2);

        return Math.max(ans1, ans2);
    }
}
```

### Java code — two variables (space optimised)

```java
class Solution {
    public int rob(int[] nums) {
        int n = nums.length;
        if (n == 1) return nums[0];

        // Scenario 1: Ignore the first house, consider houses [1...n-1]
        int planA = solveLinear(nums, 1, n - 1);
        
        // Scenario 2: Ignore the last house, consider houses [0...n-2]
        int planB = solveLinear(nums, 0, n - 2);

        return Math.max(planA, planB);
    }

    // Helper function (House Robber I logic)
    private int solveLinear(int[] nums, int start, int end) {
        int prev2 = 0;
        int prev1 = 0;

        for (int i = start; i <= end; i++) {
            int current = Math.max(nums[i] + prev2, prev1);
            prev2 = prev1;
            prev1 = current;
        }
        return prev1;
    }
}
```

### The logic

The first and the last house can never both be robbed, so at least one of them is left out. Run House Robber I twice:
1. houses `0` to `n-2` (leave out the last house);
2. houses `1` to `n-1` (leave out the first house).

The answer is the `max` of the two results. `n == 1` is handled separately, because both ranges would be empty.

![The logic: break the circle into two lines](svgs/h2_logic.svg)

### Dry run — memoization

![House Robber II memoization dry run](svgs/h2_memo_dry.svg)

### Dry run — tabulation

![House Robber II tabulation dry run](svgs/h2_tab_dry.svg)

### Dry run — two variables

![House Robber II two-variable dry run](svgs/h2_opt_dry.svg)

### Time and space complexity

| Version | Time | Space |
|---|---|---|
| Memoization | `O(n)`, two runs | `O(n)` two memo tables + `O(n)` stack |
| Tabulation | `O(n)`, two runs | `O(n)` for `arr1`, `arr2` and `dp` |
| Two variables | `O(n)`, two runs | `O(1)` |

![House Robber II edge cases](svgs/h2edge_cases.svg)

---

# Q4. Maximum Sum of Non-Adjacent Elements

### Problem description

Given an array of `N` positive integers, find the maximum sum of a subsequence such that no two elements of the subsequence are adjacent in the array.

### Constraints

- `1 <= N <= 10^5`
- `1 <= nums[i] <= 10^9`

### Examples

- **Example 1:** `nums = [2, 1, 4, 9]` → `11`. `[2, 4]` gives 6, `[1, 9]` gives 10 and `[2, 9]` gives 11.
- **Example 2:** `nums = [1, 2, 3, 1, 3, 5, 8, 1, 9]` → `24`. Pick `[1, 3, 3, 8, 9]`.

![Maximum sum of non-adjacent elements: what it asks](svgs/ns_ask.svg)

### Java code — memoization

```java
class Solution {
    private int func(int ind, int[] arr, int[] dp) {
        // Base cases
        if (ind == 0)
            return arr[ind];
        if (ind < 0)
            return 0;

        if (dp[ind] != -1) {
            return dp[ind];
        }
        // Choosing the current element
        int pick = arr[ind] + func(ind - 2, arr, dp);

        // Skipping the current element
        int nonPick = 0 + func(ind - 1, arr, dp);

        // Store the result in the dp array and return the maximum
        return dp[ind] = Math.max(pick, nonPick);
    }

    public int nonAdjacent(int[] nums) {
        int ind = nums.length - 1;

        // Fill the dp array with -1
        int[] dp = new int[ind + 1];
        Arrays.fill(dp, -1);

        return func(ind, nums, dp);
    }
}
```

### Java code — two variables (space optimised)

```java
public int maximumNonAdjacentSum(int[] nums) {
    int n = nums.length;
    int prev = nums[0];
    int prev2 = 0;
    
    for (int i = 1; i < n; i++) {
        int pick = nums[i] + prev2;
        int nonPick = 0 + prev;
        
        int curi = Math.max(pick, nonPick);
        prev2 = prev;
        prev = curi;
    }
    return prev;
}
```

### The logic

At every index `i` there are two choices:
1. **Pick it:** `nums[i]` + the best sum up to `i-2`, because `i-1` cannot be picked.
2. **Do not pick it:** the best sum up to `i-1`.

This is **exactly House Robber I**: "non-adjacent elements" means the same as "not robbing adjacent houses".

![The logic: pick or non-pick](svgs/ns_logic.svg)

### Dry run — memoization

![Non-adjacent sum memoization dry run](svgs/ns_memo_dry.svg)

### Dry run — two variables

![Non-adjacent sum two-variable dry run on Example 2](svgs/ns_opt_dry.svg)

### Time and space complexity

| Version | Time | Space |
|---|---|---|
| Memoization | `O(n)` | `O(n)` dp + `O(n)` stack |
| Two variables | `O(n)` | `O(1)` |

> **Notes (tested):**
> - Both are correct while the sum fits in an `int`. With `nums[i]` up to `10^9` it can overflow: five values of `10^9` return `2000000000` instead of `3000000000`. For these constraints, use `long` for `pick`, `nonPick`, `prev`, `prev2` (or `dp`) and the return value.
> - At `N = 10^5` the memoized version gave a `StackOverflowError` with Java's default stack.

![Non-adjacent sum edge cases](svgs/nsedge_cases.svg)



