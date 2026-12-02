# Minimum Cost to Cut a Stick (LeetCode 1547)

Link--> https://leetcode.com/problems/minimum-cost-to-cut-a-stick/

### Problem Description
Given a wooden stick of length `n` units. The stick is labeled from `0` to `n`. For example, a stick of length `7` has markings at `0, 1, 2, 3, 4, 5, 6, 7`.

You are given an integer array `cuts` where `cuts[i]` denotes a position at which you must perform a cut. You can perform the cuts in any order.

The cost of a single cut is the length of the stick you are currently cutting. When a stick is cut, it splits into two smaller sticks (the sum of their lengths equals the length of the stick before the cut). The total cost is the sum of costs for all cuts.

Your goal is to return the **minimum total cost** to perform all the required cuts.

---

### Examples

**Example 1:**
* **Input:** `n = 7`, `cuts = [1, 3, 4, 5]`
* **Output:** `16`
* **Explanation:**
    * If you cut in order `[1, 3, 4, 5]`:
        1. Cut at `1`: Stick length `7`, cost = `7`. Remaining sticks: `[0,1]` and `[1,7]`.
        2. Cut at `3`: Stick length `6` (the `[1,7]` piece), cost = `6`. Total = `13`.
        3. Cut at `4`: Stick length `4` (the `[3,7]` piece), cost = `4`. Total = `17`.
        4. Cut at `5`: Stick length `3` (the `[4,7]` piece), cost = `3`. Total = `20`.
    * If you rearrange the cuts to `[3, 5, 1, 4]`:
        1. Cut at `3`: Stick length `7`, cost = `7`. Sticks: `[0,3]`, `[3,7]`.
        2. Cut at `5`: Stick length `4` (the `[3,7]` piece), cost = `4`. Sticks: `[3,5]`, `[5,7]`.
        3. Cut at `1`: Stick length `3` (the `[0,3]` piece), cost = `3`. Sticks: `[0,1]`, `[1,3]`.
        4. Cut at `4`: Stick length `2` (the `[3,5]` piece), cost = `2`. Sticks: `[3,4]`, `[4,5]`.
        * **Total Cost:** `7 + 4 + 3 + 2 = 16`, which is the minimum.

**Example 2:**
* **Input:** `n = 9`, `cuts = [5, 6, 1, 4, 2]`
* **Output:** `22`

---

### Constraints
* `2 <= n <= 10^6`
* `1 <= cuts.length <= min(n - 1, 100)`
* `1 <= cuts[i] <= n - 1`
* All integers in `cuts` are **unique**.

---

---

## Explanation (animated)

### Cut order [1, 3, 4, 5]: cost 20

![1a order1](svgs/1a_order1.svg)

### Cut order [3, 5, 1, 4]: cost 16 (the minimum)

![1b order2](svgs/1b_order2.svg)

### Turn the stick into an array of cut points

![1c array](svgs/1c_array.svg)

### It is the same as Matrix Chain Multiplication

![1d same](svgs/1d_same.svg)

### Why sort, and why add 0 and n?

![1e why](svgs/1e_why.svg)

---

# Step 1: Recursion

```cpp
class Solution {
    int solve(int i, int j, vector<int>& cuts) {
        if (i + 1 == j) return 0;              // no cut point strictly between i and j
        int min_cost = 1e9;
        for (int k = i + 1; k < j; k++) {      // try every cut first
            int current_cost = (cuts[j] - cuts[i]) + solve(i, k, cuts) + solve(k, j, cuts);
            min_cost = min(min_cost, current_cost);
        }
        return min_cost;
    }
   public:
    int minCost(int n, vector<int>& cuts) {
        cuts.push_back(0);
        cuts.push_back(n);
        sort(cuts.begin(), cuts.end());
        return solve(0, cuts.size() - 1, cuts);
    }
};
```

### Recursion tree: n = 7, cuts = [1, 3, 4]  →  [0, 1, 3, 4, 7]

![2a tree](svgs/2a_tree.svg)

---

# Step 2: Memoization

## My first code (logic right, memory wrong)

```cpp
class Solution {
	int solve(int si,int ei, vector<int>& cuts,vector<vector<int>> & dp){
		if(si+1==ei) return dp[si][ei]=0;
		if(dp[si][ei]!=-1) return dp[si][ei];
		int ans=1e8; 
		for(int i=0;i<cuts.size();i++){
			
			if(cuts[i]>0 && cuts[i]>si&& cuts[i]<ei){
				cuts[i]=-cuts[i];
				int tans=ei-si;
				int v1=solve(si,-cuts[i],cuts,dp);
				int v2=solve(-cuts[i],ei,cuts,dp);
				tans+=(v1==1e8)?0:v1;
				tans+=(v2==1e8)?0:v2;
				cuts[i]=-cuts[i];
				ans=min(tans,ans);
			}
			
		}
		return dp[si][ei]=ans;
	}
	public:
		int minCost(int n, vector<int>& cuts){
			vector<vector<int>> dp(n+1,vector<int>(n+1,-1));
            return solve(0,n,cuts,dp);
		}
};
```

Why it fails:

```cpp
vector<vector<int>> dp(n + 1, vector<int>(n + 1, -1));
```

The dp is indexed by stick POSITIONS (up to 10^6), so it needs 10^12 cells. The fix is to index by the position of the cut in the sorted cuts array (coordinate compression):

## Memoized code (index dp)

```cpp
class Solution {
int solve(int i, int j, vector<int>& cuts, vector<vector<int>>& dp) {
        // Base Case: No space for a cut between index i and j
        if (i + 1 == j) return 0;
        
        if (dp[i][j] != -1) return dp[i][j];

        int min_cost = 1e9;
        
        // Try every cut 'k' that exists between the boundaries i and j
        for (int k = i + 1; k < j; k++) {
            int current_cost = (cuts[j] - cuts[i]) // Cost of the current cut
                               + solve(i, k, cuts, dp) 
                               + solve(k, j, cuts, dp);
            min_cost = min(min_cost, current_cost);
        }

        return dp[i][j] = min_cost;
    }
	public:
		int minCost(int n, vector<int>& cuts){
// 1. Add boundaries
        cuts.push_back(0);
        cuts.push_back(n);
        
        // 2. Sort so sub-problems are predictable
        sort(cuts.begin(), cuts.end());
        
        int m = cuts.size();
        // 3. DP size is now based on the number of cut points (max 102)
        // instead of the stick length (10^6)
        vector<vector<int>> dp(m, vector<int>(m, -1));
        
        return solve(0, m - 1, cuts, dp);
		}
};
```

### Memoized tree: the same input

![3a tree](svgs/3a_tree.svg)

### How the memo table fills: n = 7, cuts = [1, 3, 4, 5]

![3b fill](svgs/3b_fill.svg)

---

# Step 3: Tabulation (gap method)

Same as MCM: dp[i][j] needs dp[i][k] and dp[k][j], two SHORTER pieces, so fill by gap (diagonal by diagonal).

```cpp
class Solution {
    int solve(int I, int J, vector<int>& cuts, vector<vector<int>>& dp) {
        for (int gap = 1; gap < cuts.size(); gap++) {
            for (int i = I, j = gap; j < cuts.size(); i++, j++) {
                if (i + 1 == j) {
                    dp[i][j] = 0;
                    continue;
                }
                int min_cost = 1e9;
                for (int k = i + 1; k < j; k++) {
                    int current_cost =
                        (cuts[j] - cuts[i]) + dp[i][k] + dp[k][j];
                    min_cost = min(min_cost, current_cost);
                }
                dp[i][j] = min_cost;
            }
        }

    return dp[I][J];
    }

   public:
    int minCost(int n, vector<int>& cuts) {
        // 1. Add boundaries
        cuts.push_back(0);
        cuts.push_back(n);

        // 2. Sort so sub-problems are predictable
        sort(cuts.begin(), cuts.end());

        int m = cuts.size();
        // 3. DP size is now based on the number of cut points (max 102)
        // instead of the stick length (10^6)
        vector<vector<int>> dp(m, vector<int>(m, 0));

        return solve(0, m - 1, cuts, dp);
    }
};
```

## Detailed dry run

### Tabulation dry run (gap code): n = 7, cuts = [1, 3, 4, 5]

![4a dry](svgs/4a_dry.svg)

### Example 2: n = 9, cuts = [5, 6, 1, 4, 2]  →  [0, 1, 2, 4, 5, 6, 9]

![4b ex2](svgs/4b_ex2.svg)

---

## Time and Space Complexity

![4t tc](svgs/4t_tc.svg)

## Edge Cases

![4edge cases](svgs/4edge_cases.svg)
