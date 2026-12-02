# Q1. Palindrome Partitioning II (LeetCode 132): memo and tabulation

Link--> https://leetcode.com/problems/palindrome-partitioning-ii/

## Question

Given a string `s`, partition `s` such that every substring of the partition is a palindrome. Return the **minimum** cuts needed for a palindrome partitioning of `s`.

### Examples

```text
Input:  s = "aab"
Output: 1
Explanation: ["aa","b"] needs 1 cut.

Input:  s = "a"
Output: 0

Input:  s = "ab"
Output: 1
```

### Constraints

- `1 <= s.length <= 2000`
- `s` consists of lowercase English letters only.

## Explanation

### Why greedy fails: "aaaabbaa"

![1a greedy](svgs/1a_greedy.svg)

### Memo to tabulation

![1c tab](svgs/1c_tab.svg)

## Memoization (Java)

```java

public int minCut(String str) {
    int n = str.length();
    boolean[][] isPlaindrome = new boolean[n][n]; // Typo 'isPlaindrome' matches source

    // Fill Palindrome Table (Gap Strategy)
    for (int gap = 0; gap < n; gap++) {
        for (int i = 0, j = gap; j < n; i++, j++) {
            if (gap == 0)
                isPlaindrome[i][j] = true;
            else if (gap == 1)
                isPlaindrome[i][j] = str.charAt(i) == str.charAt(j);
            else
                isPlaindrome[i][j] = str.charAt(i) == str.charAt(j) && isPlaindrome[i + 1][j - 1];
        }
    }

    int[] dp = new int[n];
    Arrays.fill(dp, -1);
    
    // Call Memoization (or change to minCut_dp for Tabulation)
    return minCut_memo(str, 0, isPlaindrome, dp);
}

public int minCut_memo(String str, int si, boolean[][] isPlaindrome, int[] dp) {
    // Optimization: If the substring from 'si' to end is a palindrome, 0 cuts needed
    if (isPlaindrome[si][str.length() - 1])
        return dp[si] = 0;
    
    if (dp[si] != -1)
        return dp[si];

    int minAns = (int) 1e9;
    for (int cut = si; cut < str.length(); cut++) {
        // Only make a cut if the left part (si...cut) is a palindrome
        if (isPlaindrome[si][cut]) {
            minAns = Math.min(minAns, minCut_memo(str, cut + 1, isPlaindrome, dp) + 1);
        }
    }
    return dp[si] = minAns;
}


```

## Tabulation (Java)

```java
public int minCut_dp(String str, int SI, boolean[][] isPlaindrome, int[] dp) {
    // Loop backwards because dp[si] depends on dp[cut + 1] (future index)
    for (int si = str.length() - 1; si >= 0; si--) {
        
        // Optimization: If the substring from 'si' to end is a palindrome, 0 cuts needed
        if (isPlaindrome[si][str.length() - 1]) {
            dp[si] = 0;
            continue;
        }

        int minAns = (int) 1e9;
        // Try every possible cut
        for (int cut = si; cut < str.length(); cut++) {
            if (isPlaindrome[si][cut]) {
                minAns = Math.min(minAns, dp[cut + 1] + 1);
            }
        }
        dp[si] = minAns;
    }
    return dp[SI];
}
```

## Detailed Dry Runs

### Dry run (minCut_dp): "bbabccbadd"

![1b dry](svgs/1b_dry.svg)

## Edge Cases

![1edge cases](svgs/1edge_cases.svg)

## Time and Space Complexity

![1t tc](svgs/1t_tc.svg)

---

# Q2. Burst Balloons (LeetCode 312)

Link--> https://leetcode.com/problems/burst-balloons/

## Question

You are given `n` balloons, indexed from `0` to `n - 1`. Each balloon is painted with a number on it represented by an array `nums`. You are asked to burst all the balloons.

If you burst the `i`th balloon, you will get `nums[i - 1] * nums[i] * nums[i + 1]` coins. If `i - 1` or `i + 1` goes out of bounds of the array, then treat it as if there is a balloon with a `1` painted on it.

Return the maximum coins you can collect by bursting the balloons wisely.

### Examples

```text
Input:  nums = [3,1,5,8]
Output: 167
Explanation: nums = [3,1,5,8] --> [3,5,8] --> [3,8] --> [8] --> []
             coins = 3*1*5 + 3*5*8 + 1*3*8 + 1*8*1 = 167

Input:  nums = [1,5]
Output: 10
```

### Constraints

- `n == nums.length`
- `1 <= n <= 300`
- `0 <= nums[i] <= 100`

## Explanation

### Why "cut" = the balloon burst LAST

![2b last](svgs/2b_last.svg)

### Why (cut == si) ? 0 and (cut == ei) ? 0

![2c bounds](svgs/2c_bounds.svg)

## Memoization (Java)

```java

class Solution {
    public int maxCoins(int[] nums, int si, int ei, int[][] dp) {
        if (dp[si][ei] != -1)
            return dp[si][ei];

        int lval = si - 1 == -1 ? 1 : nums[si - 1];
        int rval = ei + 1 == nums.length ? 1 : nums[ei + 1];

        int maxAns = 0;
        for (int cut = si; cut <= ei; cut++) {
            int lans = (cut == si) ? 0 : maxCoins(nums, si, cut - 1, dp);
            int rans = (cut == ei) ? 0 : maxCoins(nums, cut + 1, ei, dp);

            maxAns = Math.max(maxAns, lans + lval * nums[cut] * rval + rans);
        }

        return dp[si][ei] = maxAns;

    }

    public int maxCoins(int[] nums) {
        int n = nums.length;
        int[][] dp = new int[n][n];
        for (int[] d : dp)
            Arrays.fill(d, -1);

        return maxCoins(nums, 0, n - 1, dp);
    }
}
```

## Tabulation (C++)

```cpp

class Solution {
int maxCoins(vector<int>& nums,vector<vector<int>> dp) {
         for(int gap=0;gap<nums.size();gap++){
            for(int si=0,ei=gap;ei<nums.size();si++,ei++){
                int lval = si - 1 == -1 ? 1 : nums[si - 1];
                int rval = ei + 1 == nums.size()? 1 : nums[ei + 1];
                int maxAns = 0;
                for(int cut=si;cut<=ei;cut++){
                    int lans=(cut==si)?0:dp[si][cut-1];
                    int rans=(cut==ei)?0:dp[cut+1][ei];
                    maxAns=max(maxAns,lans+rans+lval*nums[cut]*rval);
                }
                dp[si][ei]=maxAns;
            }
         }
        return dp[0][nums.size()-1];
    }

  
public:
    int maxCoins(vector<int>& nums) {
        int n=nums.size();
        vector<vector<int>> dp(n,vector<int>(n,-1));
        return maxCoins(nums,dp);
    }
};
```

## Detailed Dry Runs

### Tabulation dry run: nums = [3, 1, 5, 8]

![2a dry](svgs/2a_dry.svg)

## Edge Cases

![2edge cases](svgs/2edge_cases.svg)

## Time and Space Complexity

![2t tc](svgs/2t_tc.svg)

---

# Q3. Minimum Score Triangulation of Polygon (LeetCode 1039)

Link--> https://leetcode.com/problems/minimum-score-triangulation-of-polygon/

## Question

You have a convex `n`-sided polygon where each vertex has an integer value. You are given an integer array `values` where `values[i]` is the value of the `i`th vertex (clockwise order).

You will triangulate the polygon into `n - 2` triangles. For each triangle, the value of that triangle is the product of the values of its vertices, and the total score of the triangulation is the sum of these values over all `n - 2` triangles.

Return the smallest possible total score that you can achieve with some triangulation of the polygon.

### Examples

```text
Input:  values = [1,2,3]
Output: 6

Input:  values = [3,7,4,5]
Output: 144
Explanation: 3*7*5 + 4*5*7 = 245, or 3*4*5 + 3*4*7 = 144.  The minimum is 144.

Input:  values = [1,3,1,4,1,5]
Output: 13
```

### Constraints

- `n == values.length`
- `3 <= n <= 50`
- `1 <= values[i] <= 100`

## Explanation

### The idea: fix edge (si, ei), choose the third vertex

![3b idea](svgs/3b_idea.svg)

### It is MCM with a polygon

![3c mcm](svgs/3c_mcm.svg)

## Code (Java, memoization)

```java
// 1039
public int minScoreTriangulation(int[] arr, int si, int ei, int[][] dp) {
    if (ei - si <= 1) {
        return dp[si][ei] = 0;
    }

    if (dp[si][ei] != -1)
        return dp[si][ei];

    int minAns = (int) 1e9;
    for (int cut = si + 1; cut < ei; cut++) {
        int lans = minScoreTriangulation(arr, si, cut, dp);
        int rans = minScoreTriangulation(arr, cut, ei, dp);

        minAns = Math.min(minAns, lans + arr[si] * arr[cut] * arr[ei] + rans);
    }

    return dp[si][ei] = minAns;
}

public int minScoreTriangulation(int[] values) {
    int n = values.length;
    int[][] dp = new int[n][n];
    for (int[] d : dp)
        Arrays.fill(d, -1);

    return minScoreTriangulation(values, 0, n - 1, dp);
}
```

## Detailed Dry Runs

### Dry run (memo): values = [1, 3, 1, 4, 1, 5]

![3a dry](svgs/3a_dry.svg)

## Edge Cases

![3edge cases](svgs/3edge_cases.svg)

## Time and Space Complexity

![3t tc](svgs/3t_tc.svg)

---

# Q4. Boolean Parenthesization (GfG)

Link--> https://www.geeksforgeeks.org/problems/boolean-parenthesization5610/1

## Question

Given a boolean expression `S` of length `N` with symbols `T` (true) and `F` (false) and operators `&` (AND), `|` (OR), `^` (XOR) between them, count the number of ways we can parenthesize the expression so that it evaluates to **true**. Return the answer modulo 1003.

### Examples

```text
Input:  N = 7, S = T|T&F^T
Output: 4
Explanation: ((T|T)&(F^T)), (T|(T&(F^T))), (((T|T)&F)^T) and (T|((T&F)^T)).

Input:  N = 5, S = T^F|F
Output: 2
Explanation: ((T^F)|F) and (T^(F|F)).
```

### Constraints

- `1 <= N <= 200`
- Expected time O(N^3), space O(N^2)

## Explanation

### Counting with the truth tables

![4b rules](svgs/4b_rules.svg)

### Modulo 1003 and (a - b) % mod

![4c mod](svgs/4c_mod.svg)

## Code (Java, memoization with a pair of counts)

```java
public static class pairBoolean {
    int trueWays = 0;
    int falseWays = 0;

    pairBoolean(int trueWays, int falseWays) {
        this.trueWays = trueWays;
        this.falseWays = falseWays;
    }
}

public static pairBoolean Evaluate(pairBoolean left, pairBoolean right, char operator) {
    int mod = 1003;
    int TotalWays = ((left.trueWays + left.falseWays) % mod * (right.trueWays + right.falseWays) % mod) % mod;

    pairBoolean ans = new pairBoolean(0, 0);
    if (operator == '&') {
        ans.trueWays = (left.trueWays * right.trueWays) % mod;
        ans.falseWays = (TotalWays - ans.trueWays + mod) % mod;
    } else if (operator == '|') {
        ans.falseWays = (left.falseWays * right.falseWays) % mod;
        ans.trueWays = (TotalWays - ans.falseWays + mod) % mod;
    } else {
        ans.trueWays = (left.falseWays * right.trueWays) % mod + (left.trueWays * right.falseWays) % mod;
        ans.falseWays = (TotalWays - ans.trueWays + mod) % mod;
    }

    return ans;
}

public static pairBoolean booleanPare(String str, int si, int ei, pairBoolean[][] dp) {
    if (si == ei) {
        char ch = str.charAt(si);
        return new pairBoolean(ch == 'T' ? 1 : 0, ch == 'F' ? 1 : 0);
    }

    if (dp[si][ei] != null)
        return dp[si][ei];

    pairBoolean myAns = new pairBoolean(0, 0);
    for (int cut = si + 1; cut < ei; cut += 2) {
        char operator = str.charAt(cut);
        pairBoolean lans = booleanPare(str, si, cut - 1, dp);
        pairBoolean rans = booleanPare(str, cut + 1, ei, dp);

        pairBoolean recAns = Evaluate(lans, rans, operator);
        myAns.trueWays = (myAns.trueWays + recAns.trueWays) % 1003;
        myAns.falseWays = (myAns.falseWays + recAns.falseWays) % 1003;
    }

    return dp[si][ei] = myAns;
}

static int countWays(int N, String S) {
    pairBoolean[][] dp = new pairBoolean[N][N];
    pairBoolean ans = booleanPare(S, 0, N - 1, dp);

    return ans.trueWays;
}
```

## Detailed Dry Runs

### Dry run (memo): "T|T&F^T"

![4a dry](svgs/4a_dry.svg)

## Edge Cases

![4edge cases](svgs/4edge_cases.svg)

## Time and Space Complexity

![4t tc](svgs/4t_tc.svg)

---

# Handwritten pages

![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402.jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(1).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(2).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(3).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(4).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(5).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(6).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(7).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(8).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(9).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(10).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(11).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(12).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(13).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(14).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(15).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(16).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(17).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(18).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(19).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(20).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(21).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(22).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(23).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(24).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(25).jpg>) ![alt text](<012cutset burstbaloon polygon bool parenthization_231121_163402(26).jpg>)
