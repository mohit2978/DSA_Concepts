# Q1. 0/1 Knapsack

Link--> https://www.geeksforgeeks.org/problems/0-1-knapsack-problem0945/1

## Question

Given two integer arrays `val[0..N-1]` and `wt[0..N-1]` (values and weights of N items) and a knapsack capacity `W`, find the maximum total value of a subset of items whose total weight is at most `W`. An item cannot be broken: either pick the whole item or leave it (0/1 property).

```text
Input:  N = 3, W = 4, values = [1, 2, 3], weight = [4, 5, 1]
Output: 3

Input:  N = 3, W = 3, values = [1, 2, 3], weight = [4, 5, 6]
Output: 0
```

### Constraints

- `1 <= N, W <= 1000`
- `1 <= wt[i], v[i] <= 1000`
- Expected time O(N × W), space O(N × W)

## Explanation

For every item: **skip** it (`f(i-1, W)`) or, if it fits, **take** it (`val[i] + f(i-1, W - wt[i])`), and keep the max. Taking moves to `i - 1` because each item exists only once.

## Recursion

```cpp

#include <bits/stdc++.h>
using namespace std;

class Solution
{

    int solveKS(vector<int>& wt, vector<int>& val, int n, int W,int i){
        if(i<0 || W==0){
            return 0;
        }

        int v1=0;
        if(W>=wt[i]) v1=val[i]+solveKS(wt,val,n,W-wt[i],i-1);
        int v2=solveKS(wt,val,n,W,i-1);

        return max(v1,v2);

    }

public:
    int knapsack01(vector<int>& wt, vector<int>& val, int n, int W) {
        vector<vector<int>>dp(n,vector<int>(W+1,-1));
        return solveKS(wt,val,n,W,n-1);
    }

};
```

## Memoization

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution
{

    int solveKS(vector<int>& wt, vector<int>& val, int n, int W,int i,vector<vector<int>>&dp){
        if(i<0 || W==0){
            return 0;
        }
        if(dp[i][W]!=-1) return dp[i][W];

        int v1=0;
        if(W>=wt[i]) v1=val[i]+solveKS(wt,val,n,W-wt[i],i-1,dp);
        int v2=solveKS(wt,val,n,W,i-1,dp);

        return dp[i][W]=max(v1,v2);

    }

public:
    int knapsack01(vector<int>& wt, vector<int>& val, int n, int W) {
        vector<vector<int>>dp(n,vector<int>(W+1,-1));
        return solveKS(wt,val,n,W,n-1,dp);
    }

};
```

## Tabulation with an (n+1) × (W+1) table

The extra row 0 means "no items", so no manual base case is needed.

```cpp
#include <vector>
#include <algorithm>

using namespace std;

class Solution {
public:
    int knapsack01(vector<int>& wt, vector<int>& val, int n, int W) {
        
        // STEP 1: Pad the DP table with an extra row (n + 1).
        // dp[0][...] naturally represents 0 items = 0 value.
        vector<vector<int>> dp(n + 1, vector<int>(W + 1, 0));

        // NO MANUAL BASE CASE NEEDED!
        
        // STEP 2: Start our item loop from 1. 
        // 'i' represents the number of items we are allowed to consider.
        for (int i = 1; i <= n; i++) {
            for (int j = 0; j <= W; j++) {
                
                // Option 1: Exclude the current item
                int exclude = dp[i - 1][j];

                // Option 2: Include the current item
                int include = 0;
                
                // STEP 3: Adjust the index for wt and val arrays to 'i - 1'.
                if (j >= wt[i - 1]) {
                    // THE ONLY DIFFERENCE FROM UNBOUNDED KNAPSACK:
                    // We look back at dp[i - 1] instead of dp[i] because we 
                    // only have ONE copy of this item. Once we take it, 
                    // we must move to the previous subset of items.
                    include = val[i - 1] + dp[i - 1][j - wt[i - 1]];
                }

                dp[i][j] = max(include, exclude);
            }
        }

        // Return the bottom-right corner of the padded table
        return dp[n][W]; 
    }
};
```

#### 0/1 knapsack tabulation (W = 7)

![k1 tab](svgs/k1_tab.svg)

## Space optimization

`dp[i][j]` only reads the row above (`dp[i-1][j]` and `dp[i-1][j - wt]`), so one 1D row is enough. But the direction of the `j` loop matters:

### Naive 1D attempt: forward loop (wrong for 0/1)

```cpp
// WRONG for 0/1 knapsack
for (int i = 1; i <= n; i++) {
    for (int j = 0; j <= W; j++) {   // ← forward loop WRONG
        if (j >= wt[i-1])
            dp[j] = max(dp[j], val[i-1] + dp[j - wt[i-1]]);
    }
}
```

### Fix: reverse loop

```cpp
// CORRECT for 0/1 knapsack
for (int i = 1; i <= n; i++) {
    for (int j = W; j >= wt[i-1]; j--) {   // ← reverse loop ✅
        dp[j] = max(dp[j], val[i-1] + dp[j - wt[i-1]]);
    }
}
```

Going right to left, `dp[j - wt]` (on the left) is still the OLD value from the previous item, so the item is counted once. Going left to right it was already updated, so the same item is counted again: that is unbounded knapsack behaviour.

#### Space optimization: why the 1D loop must go right to left

![k2 1d](svgs/k2_1d.svg)

### The optimized code

```cpp
int knapsack01(vector<int>& wt, vector<int>& val, int n, int W) {

    // single 1D array instead of 2D
    vector<int> dp(W + 1, 0);

    for (int i = 1; i <= n; i++) {
        // traverse RIGHT TO LEFT — critical for 0/1 knapsack
        for (int j = W; j >= wt[i-1]; j--) {
            int exclude = dp[j];                          // don't take item i
            int include = val[i-1] + dp[j - wt[i-1]];   // take item i
            dp[j] = max(exclude, include);
        }
    }

    return dp[W];
}
```

### Unbounded knapsack uses the forward loop on purpose

```cpp
// Unbounded Knapsack — FORWARD loop intentional
for (int j = wt; j <= W; j++) {
    dp[j] = max(dp[j], val + dp[j - wt]);
}

// reading UPDATED values = reusing same item ✅ for unbounded
```

- 0/1 knapsack: `j` from `W` down to `wt`.
- Unbounded knapsack: `j` from `wt` up to `W`.

## Time and space complexity

#### Time and space complexity

![k3 tc](svgs/k3_tc.svg)

## Edge cases

![k edge cases](svgs/kedge_cases.svg)

---

# Q2. Unbounded Knapsack (Knapsack with Duplicate Items)

Link--> https://www.geeksforgeeks.org/problems/knapsack-with-duplicate-items4201/1

## Question

Given N items with weights `wt[]` and values `val[]` and a knapsack with weight limit `W`, fill the knapsack to get the maximum profit. **Each item can be taken any number of times.**

```text
Input:  N = 2, W = 3, val = [1, 1], wt = [2, 1]
Output: 3
Explanation: pick the 2nd element three times.

Input:  N = 4, W = 8, val = [1, 4, 5, 7], wt = [1, 3, 4, 5]
Output: 11
Explanation: pick the 2nd and 4th elements.
```

### Constraints

- `1 <= N, W <= 1000`
- `1 <= val[i], wt[i] <= 100`

## Memoization

After taking an item, stay at the same index `i` (it may be taken again); do not move forward.

```cpp
class Solution
{
    int solveKS(vector<int>& wt, vector<int>& val, int n, int W,int i,vector<vector<int>>&dp){
        if(i<0 || W==0){
            return 0;
        }
        if(dp[i][W]!=-1) return dp[i][W];

        int v1=0;
        if(W>=wt[i]) v1=val[i]+solveKS(wt,val,n,W-wt[i],i,dp);
        int v2=solveKS(wt,val,n,W,i-1,dp);

        return dp[i][W]=max(v1,v2);

    }
    public:
   int unboundedKnapsack(vector<int>& wt, vector<int>& val, int n, int W) {
        vector<vector<int>>dp(n,vector<int>(W+1,-1));
        return solveKS(wt,val,n,W,n-1,dp);
       }
};

```

## Tabulation

This is the 0/1 (n+1)(W+1) tabulation with one change: `include` reads `dp[i][j - wt[i-1]]` (same row) instead of `dp[i-1][...]`.

```cpp
class Solution {
	public:
	int knapSack(vector<int>& val, vector<int>& wt, int W) {
		int n = wt.size();
		vector<vector<int>> dp(n + 1, vector<int>(W + 1, 0));
		
		// Fill the rest of the table
		for (int i = 1; i <= n; i++) {
			for (int j = 0; j <= W; j++) {
				
				// Option 1: Not taking the current item
				int exclude = dp[i - 1][j];
				
				// Option 2: Taking the current item (if capacity allows)
				int include = 0;
				if (j >= wt[i - 1]) {
					include = val[i - 1] + dp[i][j - wt[i - 1]];
				}
				
				dp[i][j] = max(include, exclude);
			}
		}
		
		return dp[n][W];
		
	}
};
```

#### Unbounded knapsack tabulation (W = 8)

![u1 tab](svgs/u1_tab.svg)

## Time and space complexity

#### Time and space complexity

![u2 tc](svgs/u2_tc.svg)

## Edge cases

![u edge cases](svgs/uedge_cases.svg)

---

# Q3. Subset Sum

Link--> https://www.geeksforgeeks.org/problems/subset-sum-problem-1611555638/1

## Question

Given an array of non-negative integers and a value `sum`, determine whether there is a subset with sum equal to `sum`.

```text
Input:  arr = [3, 34, 4, 12, 5, 2], sum = 9
Output: 1 (true)
Explanation: 4 + 3 + 2 = 9.

Input:  arr = [3, 34, 4, 12, 5, 2], sum = 30
Output: 0 (false)
```

### Constraints

- `1 <= N <= 100`
- `1 <= arr[i] <= 100`
- `1 <= sum <= 10^5`

## Recursion

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution{ 
    bool subsetSum(vector<int>&arr, int tar,int i){
        if(i==arr.size() || tar==0){
            return tar==0?true:false;
        }

        bool v1=false;
        bool v2=false;

        if(tar>=arr[i]) v1=subsetSum(arr,tar-arr[i],i+1);
        v2=subsetSum(arr,tar,i+1);

        return v1 |v2;

    }  
public:
    bool isSubsetSum(vector<int>arr, int target){

        return subsetSum(arr,target,0);
    }
};

```

## Memoization

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution{ 
    bool subsetSum(vector<int>&arr, int tar,int i,vector<vector<int>> &dp){
        if(i==arr.size() || tar==0){
            return dp[i][tar]=(tar==0?true:false);
        }

        if(dp[i][tar]!=-1) return dp[i][tar];
        bool v1=false;
        bool v2=false;

        if(tar>=arr[i]) v1=subsetSum(arr,tar-arr[i],i+1,dp);
        v2=subsetSum(arr,tar,i+1,dp);

        return dp[i][tar]=v1 |v2;

    }  
public:
    bool isSubsetSum(vector<int>arr, int target){
        vector<vector<int>> dp(arr.size()+1, vector<int>(target + 1, -1));
        return subsetSum(arr,target,0,dp);
    }
};
```

## Tabulation

Remember this tabulation: it is reused in many later problems.

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    bool func(int n, int target, vector<int> &arr) {
        vector<vector<bool>> dp(n, vector<bool>(target + 1, false));

        for (int i = 0; i < n; i++) {
            dp[i][0] = true;
        }

        if (arr[0] <= target) {
            dp[0][arr[0]] = true;
        }

        for (int ind = 1; ind < n; ind++) {
            for (int i = 1; i <= target; i++) {
                bool notTaken = dp[ind - 1][i];
                bool taken = false;
                if (arr[ind] <= i) {
                    taken = dp[ind - 1][i - arr[ind]];
                }
                dp[ind][i] = notTaken || taken;
            }
        }

        return dp[n - 1][target];
    }
public:
    int isSubsetSum(vector<int> arr, int target) {
        return func(arr.size(), target, arr);
    }
};

int main() {
    vector<int> arr = {1, 2, 3, 4};
    int target = 4;

    Solution sol;

    if (sol.isSubsetSum(arr, target))
        cout << "Subset with the given target found";
    else
        cout << "Subset with the given target not found";

    return 0;
}
```

#### Subset sum tabulation: arr = [1, 2, 3, 4], target = 4

![s1 tab](svgs/s1_tab.svg)

## Tabulation using the 0/1 knapsack (n+1)(sum+1) approach

```cpp
class Solution {
  public:
    bool isSubsetSum(vector<int>& arr, int sum) {
        int n = arr.size();
		vector<vector<bool>> dp(n + 1, vector<bool>(sum + 1, false));
		
		//base case as can make zero sum without selecting any elemeny
		for(int i=0;i<=n;i++) dp[i][0]=true;
		

		for (int i = 1; i <= n; i++) {
			for (int j = 0; j <= sum; j++) {
				
				// Option 1: Not taking the current item
				bool exclude = dp[i - 1][j];
				
				// Option 2: Taking the current item (if capacity allows)
				int include = 0;
				if (j >= arr[i - 1]) {
					include =  dp[i-1][j - arr[i - 1]];
				}
				
				dp[i][j] = include| exclude;
			}
		}
		
		return dp[n][sum];
        
    }
};
```

## Time and space complexity

#### Time and space complexity

![s2 tc](svgs/s2_tc.svg)

## Edge cases

![s edge cases](svgs/sedge_cases.svg)

---

# Q4. Count subsets with sum K (Perfect Sum)

Link--> https://www.geeksforgeeks.org/problems/perfect-sum-problem5633/1

## Question

Given an array `arr` of non-negative integers and a target `K`, count the subsets whose sum is `K` (answer modulo `10^9 + 7`).

```text
Input:  arr = [2, 3, 5, 6, 8, 10], K = 10
Output: 3
Explanation: {2, 8}, {10}, {2, 3, 5}.
```

## Code

```cpp
class Solution{
	int MOD=1e9+7;
	    int subsetSum(vector<int>&arr, int tar,int i,vector<vector<int>> &dp){
        if(i==arr.size() || tar==0){
            return dp[i][tar]=(tar==0?1:0);
        }

        if(dp[i][tar]!=-1) return dp[i][tar];
        int cnt=0;
        if(tar>=arr[i]) cnt=(cnt+subsetSum(arr,tar-arr[i],i+1,dp))%MOD;
        cnt=(cnt+subsetSum(arr,tar,i+1,dp))%MOD;

        return dp[i][tar]=cnt;

    }  
	public:
	int perfectSum(vector<int>&arr, int K){
   		vector<vector<int>> dp(arr.size()+1, vector<int>(K + 1, -1));
        return subsetSum(arr,K,0,dp);
	}
};

```

#### Memoization dry run: arr = [1, 2, 3], K = 3

![c1 memo](svgs/c1_memo.svg)

> **Bug found by testing:** with zeros in the array this code undercounts (357 of 3000 random tests with zeros were wrong), e.g. `[1, 0, 0]`, `K = 1` gives 1 instead of 4, because `tar == 0` stops the recursion before the zeros are seen. The fixed base case is in Q8 ("right code").

#### The zero trap in this code

![c2 zero](svgs/c2_zero.svg)

## Edge cases

![c edge cases](svgs/cedge_cases.svg)

---

# Q5. Partition Equal Subset Sum (LeetCode 416)

Link--> https://leetcode.com/problems/partition-equal-subset-sum/

## Question

Given a non-empty array `nums` of positive integers, find if it can be partitioned into two subsets with equal sums.

```text
Input:  nums = [1, 5, 11, 5]
Output: true
Explanation: [1, 5, 5] and [11].

Input:  nums = [1, 2, 3, 5]
Output: false
```

### Constraints

- `1 <= nums.length <= 200`
- `1 <= nums[i] <= 100`

## Explanation

`S1 + S2 = total` and `S1 = S2` → each part is `total / 2`. If the total is odd → false; otherwise run subset sum with target `total / 2`.

#### Equal partition = subset sum with target sum / 2

![e1 idea](svgs/e1_idea.svg)

## Code

```cpp
class Solution {
    bool subsetSum(vector<int> &arr, int tar, int i, vector<vector<int>> &dp) {
        if (i == arr.size() || tar == 0) {
            return dp[i][tar] = (tar == 0 ? true : false);
        }

        if (dp[i][tar] != -1) return dp[i][tar];
        bool v1 = false;
        bool v2 = false;

        if (tar >= arr[i]) v1 = subsetSum(arr, tar - arr[i], i + 1, dp);
        v2 = subsetSum(arr, tar, i + 1, dp);

        return dp[i][tar] = v1 | v2;
    }

    bool isSubsetSum(vector<int> arr, int target) {
        vector<vector<int>> dp(arr.size() + 1, vector<int>(target + 1, -1));
        return subsetSum(arr, target, 0, dp);
    }

   public:
    bool equalPartition(int n, vector<int> arr) {
        int sum = accumulate(arr.begin(), arr.end(),0);
        if (sum % 2 == 1) return false;
        return isSubsetSum(arr,sum/2);
    }
};

```

## Memoization (Java, from the pages)

`idx` counts how many numbers are still allowed (1-based), so `idx == 0` means no numbers left.

```java
class Solution {

    static int isSubsetSum_memo(int N, int arr[], int tar,int[][] dp,int idx){
        if(tar==0||idx==0){
            if(tar==0) return dp[idx][tar]=1;
            return dp[idx][tar]=0;
        }
        if(dp[idx][tar]!=-1) return dp[idx][tar];
        int count=0;
        if(tar-arr[idx-1]>=0){
            count+=isSubsetSum_memo(N,arr,tar-arr[idx-1],dp,idx-1);
        }
        count+=isSubsetSum_memo(N,arr,tar,dp,idx-1);

        return dp[idx][tar]=count;

    }
    public boolean canPartition(int[] nums) {
        int sum=0;
        for(int el:nums){
            sum+=el;
        }
        if(sum%2!=0) return false;
        int[][]dp=new int[nums.length+1][sum+1];
        for(int[] d:dp){
            Arrays.fill(d,-1);
        }
        return isSubsetSum_memo(nums.length, nums,sum/2,dp,nums.length)!=0?true:false;
    }
}
```

## Tabulation (Java, from the pages)

Runs faster, even though it fills the whole dp table.

```java
static Boolean isSubsetSum(int N, int arr[], int sum){
    boolean[][]dp=new boolean[arr.length+1][sum+1];
    for(int idx=0;idx<=N;idx++){
        for(int tar=0;tar<=sum;tar++){
            if(tar==0||idx==0){
                if(tar==0)
                    dp[idx][tar]=true;
                else
                    dp[idx][tar]=false;
                continue;
            }

            boolean res=false;
            if(tar-arr[idx-1]>=0){
                res=res|dp[idx-1][tar-arr[idx-1]];
            }
            res=res|dp[idx-1][tar];

            dp[idx][tar]=res;
        }
    }

    return dp[N][sum];

}
public boolean canPartition(int[] nums) {
    int sum=0;
    for(int el:nums){
        sum+=el;
    }
    if(sum%2!=0) return false;

    return isSubsetSum(nums.length, nums,sum/2);
}
```

#### Tabulation dry run (Java code): nums = [1, 5, 11, 5], target 11

![e2 tab](svgs/e2_tab.svg)

---

# Q6. Partition to K Equal Sum Subsets (LeetCode 698)

Link--> https://leetcode.com/problems/partition-to-k-equal-sum-subsets/

## Question

Given an integer array `nums` and an integer `k`, return `true` if it is possible to divide this array into `k` non-empty subsets whose sums are all equal.

```text
Input:  nums = [4,3,2,3,5,2,1], k = 4
Output: true
Explanation: it can be divided into 4 subsets (5), (1, 4), (2, 3), (2, 3) with equal sums.

Input:  nums = [1,2,3,4], k = 3
Output: false
```

### Constraints

- `1 <= k <= nums.length <= 16`
- `1 <= nums[i] <= 10^4`
- The frequency of each element is in the range `[1, 4]`.

## Explanation

For 2 equal subsets: `S1 = S2 = S` and `S1 + S2 = sum`, so `S = sum / 2`. With `k` subsets: `k × S = sum`, so the **target of every subset is `sum / k`**.

It is not enough to find one subset with that sum and trust the rest: the choice of the first subset changes what is left (e.g. `{3, 7, 4, 2, 4, 2, 4, 2}`, `k = 4`, target 7). So every set is built with backtracking, and a used number must never be used again (a visited array, or negate the number).

Quick checks first: `sum % k != 0` or `max element > sum / k` → false.

#### What the question asks

![k1 idea](svgs/k1_idea.svg)

## My first code (wrong)

```java
class Solution {
    private boolean partition_subset(int[] arr,int sum){
        if(sum==0) return true;
        for(int i=0;i<arr.length;i++){
            if(arr[i]>0&&sum-arr[i]>=0){
                arr[i]=-arr[i];
                boolean res=partition_subset(arr,sum-arr[i]);
                if(res==false) arr[i]=-arr[i];
                else return true;
            }
        }
        return false;
    }
    public boolean canPartitionKSubsets(int[] nums, int k) {
        int sum=0;
        for(int el:nums){
            sum+=el;
        }
        if(sum%k!=0) return false;
        sum=sum/k;
        boolean res=true;
        for(int i=0;i<k;i++){
            res=res&partition_subset(nums,sum);
        }
        return res;
    }
}
```

Bug: `arr[i]` is negated **before** `sum - arr[i]` is computed, so `sum - (-x) = sum + x`: the sum grows instead of shrinking. Fix: save `val = arr[i]` first.

## My second code (still wrong)

Now `val` is saved and the scan starts from `idx`, but each of the `k` sets is found separately and greedily: once set 1 is fixed it is never changed. On `[1,1,1,1,2,2,2,2]`, `k = 4` it makes `{1,1,1}`, then `{1,2}`, and gets stuck, but `{1,2}` four times is the answer.

```java
class Solution {
    private boolean partition_subset(int[] arr,int sum,int idx){
        if(sum==0) return true;
        for(int i=idx;i<arr.length;i++){
            if(arr[i]>0&&sum-arr[i]>=0){

                int val=arr[i];
                arr[i]=-arr[i];
                boolean res=partition_subset(arr,sum-val,i+1);
                if(res==false) arr[i]=val;
                else return true;
            }
        }

        return false;
    }
    public boolean canPartitionKSubsets(int[] nums, int k) {
        int sum=0;
        int maxel=0;
        for(int el:nums){
            sum+=el;
            maxel=Math.max(el,maxel);
        }
        if(sum%k!=0||maxel>sum/k) return false;
        sum=sum/k;
        boolean res=true;
        for(int i=0;i<k;i++){
            boolean tem=partition_subset(nums,sum,0);
            res=res&&tem;

        }
        return res;
    }
}
```

#### Why my greedy code fails

![k2 wrong](svgs/k2_wrong.svg)

## Sir's code (correct)

`sumSF` = sum of the current set so far. When `sumSF == tar` the current set is complete, so recurse with `k - 1`, starting again from index 0 with `sumSF = 0`. Only `k == 0` returns true.

```java
// 698
public boolean canPartitionKSubsets(int[] arr, int k, int idx, int sumSF, int tar, boolean[] vis) {
    if (k == 0)
        return true;
    if (sumSF > tar)
        return false;
    if (sumSF == tar) {
        return canPartitionKSubsets(arr, k - 1, 0, 0, tar, vis);
    }

    boolean res = false;
    for (int i = idx; i < arr.length; i++) {
        if (vis[i])
            continue;
        vis[i] = true;
        res = res || canPartitionKSubsets(arr, k, i + 1, sumSF + arr[i], tar, vis);
        vis[i] = false;
    }

    return res;

}

public boolean canPartitionKSubsets(int[] arr, int k) {
    int n = arr.length;
    int sum = 0;
    int maxEle = 0;
    for (int ele : arr) {
        sum += ele;
        maxEle = Math.max(maxEle, ele);
    }

    if (sum % k != 0 || maxEle > sum / k)
        return false;
    boolean[] vis = new boolean[n];

    return canPartitionKSubsets(arr, k, 0, 0, sum / k, vis);
}
```

## My modified code (accepted)

Same idea with my negation trick: `osum` (the original target) is passed along, because when `sum` reaches 0 the next set must start again with the full target, and that value would otherwise be lost. Sir counts up from 0 to the target; my code counts down from the target to 0.

```java
class Solution {
    private boolean partition_subset(int[] arr,int osum,int sum,int idx,int k){
        if(k==0) return true;
        if(sum==0) return partition_subset(arr,osum,osum,0,k-1);
        boolean res=false;
        for(int i=idx;i<arr.length;i++){
            if(arr[i]>0&&sum-arr[i]>=0){

                int val=arr[i];
                arr[i]=-arr[i];
                res=res||partition_subset(arr,osum,sum-val,i+1,k);
                arr[i]=val;

            }
        }

        return res;
    }
    public boolean canPartitionKSubsets(int[] nums, int k) {
        int sum=0;
        int maxel=0;
        for(int el:nums){
            sum+=el;
            maxel=Math.max(el,maxel);
        }
        if(sum%k!=0||maxel>sum/k) return false;
        sum=sum/k;
        return partition_subset(nums,sum,sum,0,k);
    }
}
```

#### Dry run of the accepted code: [2, 1, 1, 2, 3, 3], k = 3

![k3 dry](svgs/k3_dry.svg)

This was a different kind of recursion (backtracking over k sets). There are more ways to solve it, e.g. a bitmask DP, which come in a later level.

#### Checking the codes from the pages

![k4 check](svgs/k4_check.svg)

## Time and space complexity

#### Time and space complexity

![k5 tc](svgs/k5_tc.svg)

## Edge cases

![z edge cases](svgs/zedge_cases.svg)

---

# Q7. Partition a set into two subsets with minimum absolute sum difference

### Problem Statement
Given an array `arr` of `n` integers, partition the array into two subsets such that the absolute difference between their sums is minimized.

### Examples

**Example 1:**
```text
Input: arr = [1, 7, 14, 5]
Output: 1
Explanation: The array can be partitioned as [1, 7, 5] and [14], with an absolute difference of 1.
```
### Constraints
- $1 \leq n \cdot \text{sum of array elements} \leq 10^6$
- $0 < \text{arr}[i] \leq 10^4$

## Explanation

If one part has sum `s1`, the other has `total - s1`, so the difference is `total - 2 × s1`. Find every possible subset sum `s1 <= total / 2` and take the largest one.

#### Min difference: check every s1 from 0 to sum / 2

![m1 idea](svgs/m1_idea.svg)

## Code

```cpp
class Solution {
    bool subsetSum(vector<int> &arr, int tar, int i, vector<vector<int>> &dp) {
        if (i == arr.size() || tar == 0) {
            return dp[i][tar] = (tar == 0 ? true : false);
        }

        if (dp[i][tar] != -1) return dp[i][tar];
        bool v1 = false;
        bool v2 = false;

        if (tar >= arr[i]) v1 = subsetSum(arr, tar - arr[i], i + 1, dp);
        v2 = subsetSum(arr, tar, i + 1, dp);

        return dp[i][tar] = v1 | v2;
    }

    int isSubsetSum(vector<int> arr, int target) {
        vector<vector<int>> dp(arr.size() + 1, vector<int>(target + 1, -1));
        for (int i = 0; i <= target / 2; i++) {
            subsetSum(arr, i, 0, dp);
        }
        int ans = 1e9;
        for (int i = 0; i <= target / 2; i++) {
            if (dp[0][i] == true) ans = min(target - 2 * i, ans);
        }
        return ans;
    }

   public:
    int minDifference(vector<int> &arr, int n) {
        int sum = accumulate(arr.begin(), arr.end(), 0);
        return isSubsetSum(arr, sum);
    }
};

```

### Why call subsetSum for every i?

Top-down DP is lazy: one call `subsetSum(arr, sum, 0, dp)` only fills the states on its own path, so many cells stay `-1` (never asked) even when that sum is possible. Calling it for every `i` from 0 to sum/2 makes sure every needed cell is filled.

```cpp
 for (int i = 0; i <= target / 2; i++) {
            subsetSum(arr, i, 0, dp);
        }
```

A cleaner version checks the return value directly:

```cpp

int isSubsetSum(vector<int> arr, int target) {
    // Initialize DP table with -1
    // Size is [N+1][Sum+1]
    vector<vector<int>> dp(arr.size() + 1, vector<int>(target + 1, -1));
    
    int minDiff = 1e9;

    // Loop through all possible sums from 0 to Sum/2
    for (int i = 0; i <= target / 2; i++) {
        // DIRECTLY check if this sum 'i' is possible
        if (subsetSum(arr, i, 0, dp) == true) {
            // If possible, calculate the difference
            int s1 = i;
            int s2 = target - i;
            minDiff = min(minDiff, abs(s2 - s1));
        }
    }
    return minDiff;
}
```

#### Why call subsetSum for every i (lazy memoization)

![m2 lazy](svgs/m2_lazy.svg)

## Edge cases

![m edge cases](svgs/medge_cases.svg)

---

# Q8. Count partitions with given difference

### Problem Statement
Given an array `arr` of `n` integers and an integer `diff`, count the number of ways to partition the array into two subsets $S_1$ and $S_2$ such that:

$$|S_1 - S_2| = \text{diff} \quad \text{and} \quad S_1 \geq S_2$$

Where $|S_1|$ and $|S_2|$ are the sum of subsets $S_1$ and $S_2$ respectively.

Return the result modulo $10^9 + 7$.

**Note:** A partition means that the union of $S_1$ and $S_2$ is the original array, and no element is left out or used twice — every element of the array belongs to exactly one of the two subsets.

---

### Examples

**Example 1**
```text
Input: arr = [1, 1, 2, 3], diff = 1
Output: 3
Explanation: The subsets are:
- [1, 2] and [1, 3]
- [1, 3] and [1, 2]
- [1, 1, 2] and [3]
```
### Example 2
```text
Input: arr = [1, 2, 3, 4], diff = 2
Output: 2
Explanation: The subsets are:
- [1, 3] and [2, 4]
- [1, 2, 3] and [4]
```
### Constraints
- $1 \leq n \leq 200$
- $0 \leq d \leq 10^4$
- $0 \leq \text{arr}[i] \leq 50$

## Explanation

`S1 - S2 = diff` and `S1 + S2 = sum` → `S1 = (sum + diff) / 2`. So count the subsets with sum `(sum + diff) / 2`.

#### Count partitions = count subsets with sum (sum + diff) / 2

![p1 idea](svgs/p1_idea.svg)

## Wrong code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
    int MOD=1e9+7;
      int subsetSum(vector<int>&arr, int tar,int i,vector<vector<int>> &dp){
        if(i==arr.size() || tar==0){
            return dp[i][tar]=(tar==0?1:0);
        }

        if(dp[i][tar]!=-1) return dp[i][tar];
        int cnt=0;
        if(tar>=arr[i]) cnt=(cnt+subsetSum(arr,tar-arr[i],i+1,dp))%MOD;
        cnt=(cnt+subsetSum(arr,tar,i+1,dp))%MOD;

        return dp[i][tar]=cnt;

    }  
  int perfectSum(vector<int>&arr, int K){
      vector<vector<int>> dp(arr.size()+1, vector<int>(K + 1, -1));
        return subsetSum(arr,K,0,dp);
  }
  public:
   int countPartitions(int n, int diff, vector<int>& arr) {
        int sum=accumulate(arr.begin(),arr.end(),0);
        int tar=(sum+diff)/2;
        return perfectSum(arr,tar);
    }
};
```

### The 2 bugs

1. **Zeros:** the base case stops at `tar == 0`, so zeros after that point are never counted (each zero can be in either part and doubles the count). Fix: stop only at `i == arr.size()`.
2. **Odd sum:** `(sum + diff) / 2` truncates. If `(sum + diff)` is odd (or `diff > sum`), the answer is 0.

## Right code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
  	int MOD=1e9+7;
	    int subsetSum(vector<int>&arr, int tar,int i,vector<vector<int>> &dp){
        if(i==arr.size() ){
            return dp[i][tar]=(tar==0?1:0);
        }

        if(dp[i][tar]!=-1) return dp[i][tar];
        int cnt=0;
        if(tar>=arr[i]) cnt=(cnt+subsetSum(arr,tar-arr[i],i+1,dp))%MOD;
        cnt=(cnt+subsetSum(arr,tar,i+1,dp))%MOD;

        return dp[i][tar]=cnt;

    }  
	int perfectSum(vector<int>&arr, int K){
   		vector<vector<int>> dp(arr.size()+1, vector<int>(K + 1, -1));
        return subsetSum(arr,K,0,dp);
	}
  public:
   int countPartitions(int n, int diff, vector<int>& arr) {
        int sum=accumulate(arr.begin(),arr.end(),0);
        if ((sum + diff) % 2 != 0 || diff > sum) return 0;
        int tar=(sum+diff)/2;
        return perfectSum(arr,tar);
    }
};
```

## Edge cases

![p edge cases](svgs/pedge_cases.svg)

---

# Q9. Target Sum (LeetCode 494)

Link--> https://leetcode.com/problems/target-sum/

## Question

Given an integer array `nums` and an integer `target`, put `+` or `-` before every number and concatenate them into an expression. Return the number of expressions that evaluate to `target`.

```text
Input:  nums = [1, 1, 1, 1, 1], target = 3
Output: 5
Explanation: -1 + 1 + 1 + 1 + 1 = 3, and the "-" can be on any of the 5 ones.

Input:  nums = [1], target = 1
Output: 1
```

### Constraints

- `1 <= nums.length <= 20`
- `0 <= nums[i] <= 1000`
- `0 <= sum(nums[i]) <= 1000`
- `-1000 <= target <= 1000`

## Explanation

The `+` numbers form a group P and the `-` numbers a group N: `P - N = target`, `P + N = sum`. This is exactly Q8 with `diff = target`.

#### Target sum = count partitions with difference target

![t1 idea](svgs/t1_idea.svg)

## Code

```cpp
class Solution {
  	int MOD=1e9+7;
	    int subsetSum(vector<int>&arr, int tar,int i,vector<vector<int>> &dp){
        if(i==arr.size() ){
            return dp[i][tar]=(tar==0?1:0);
        }

        if(dp[i][tar]!=-1) return dp[i][tar];
        int cnt=0;
        if(tar>=arr[i]) cnt=(cnt+subsetSum(arr,tar-arr[i],i+1,dp))%MOD;
        cnt=(cnt+subsetSum(arr,tar,i+1,dp))%MOD;

        return dp[i][tar]=cnt;

    }  
	int perfectSum(vector<int>&arr, int K){
   		vector<vector<int>> dp(arr.size()+1, vector<int>(K + 1, -1));
        return subsetSum(arr,K,0,dp);
	}

   int countPartitions( int diff, vector<int>& arr) {
        int sum=accumulate(arr.begin(),arr.end(),0);
        if ((sum + diff) % 2 != 0 || diff > sum) return 0;
        int tar=(sum+diff)/2;
        return perfectSum(arr,tar);
    } 
  public:
  int targetSum(int n, int target, vector<int>& arr) {
       return countPartitions(target,arr);
 }
};

```

### The negative target crash

If `target` is negative, `(sum + target) / 2` can be negative and `vector<int>(tar + 1)` fails. Return 0 when `abs(target) > sum` before building the table.

## Edge cases

![t edge cases](svgs/tedge_cases.svg)

---

# Q10. Minimum Coins (LeetCode 322)

### **Problem Statement**
Given an integer array of `coins` representing coins of different denominations and an integer `amount` representing a total amount of money.

Return the **fewest number of coins** that are needed to make up that amount.

If that amount of money cannot be made up by any combination of the coins, return `-1`.

**Note:** You may assume that you have an infinite number of each kind of coin.

---

### **Examples**

**Example 1**
```text
Input: coins = [1, 2, 5], amount = 11
Output: 3
Explanation: 11 = 5 + 5 + 1. We need 3 coins to make up the amount 11.
```
### Example 2
```text
Input: coins = [2, 5], amount = 3
Output: -1
Explanation: It's not possible to make amount 3 with coins 2 and 5.
Since we can't combine the coin 2 and 5 to make the amount 3, the output is -1.
```
### Constraints
- $1 \leq n \leq 100$
- $1 \leq \text{coins}[i], \text{amount} \leq 10^3$

## Code (subset-sum style, coins reused: stay at i after taking one)

```cpp
class Solution {
    int subsetSum(vector<int>& arr, int tar, int i, vector<vector<int>>& dp) {
        if (i == arr.size() || tar == 0) {
            return dp[i][tar] = (tar == 0 ? 0 : 1e4);
        }

        if (dp[i][tar] != 1e4) return dp[i][tar];
        int cnt1 = 1e4,cnt2=1e4;
        if (tar >= arr[i])
            cnt1 =  subsetSum(arr, tar - arr[i], i , dp)+1;
        cnt2 =  subsetSum(arr, tar, i + 1, dp);

        return dp[i][tar] = min(cnt1,cnt2) ;
    }
    int perfectSum(vector<int>& arr, int K) {
        vector<vector<int>> dp(arr.size() + 1, vector<int>(K + 1, 1e4));
        return subsetSum(arr, K, 0, dp);
    }

   public:
    int MinimumCoins(vector<int>& coins, int amount) {
		int val=perfectSum(coins,amount);
		return (val==1e4)?-1 :val;
	}
};
```

#### Memoization dry run: coins = [1, 2, 5], amount = 7

![q1 memo](svgs/q1_memo.svg)

#### Min coins vs number of ways (LC 518)

![q2 vs](svgs/q2_vs.svg)

## Edge cases

![q edge cases](svgs/qedge_cases.svg)

---

# Q11. Coin Change II (LeetCode 518)

Link--> https://leetcode.com/problems/coin-change-ii/

## Question

Given coins of different denominations (unlimited supply) and an amount, return the number of **combinations** that make up that amount.

```text
Input:  amount = 5, coins = [1, 2, 5]
Output: 4
Explanation: 5 = 5, 2 + 2 + 1, 2 + 1 + 1 + 1, 1 + 1 + 1 + 1 + 1.
```

#### Coin change II: what we count

![w1 idea](svgs/w1_idea.svg)

## Code

```cpp
class Solution {
    int MOD = 1e9 + 7;
    int subsetSum(vector<int>& arr, int tar, int i, vector<vector<int>>& dp) {
        if (i == arr.size() || tar == 0) {
            return dp[i][tar] = (tar == 0 ? 1 : 0);
        }

        if (dp[i][tar] != -1) return dp[i][tar];
        int cnt = 0;
        if (tar >= arr[i])
            cnt = (cnt + subsetSum(arr, tar - arr[i], i, dp)) % MOD;
        cnt = (cnt + subsetSum(arr, tar, i + 1, dp)) % MOD;

        return dp[i][tar] = cnt;
    }
    int perfectSum(vector<int>& arr, int K) {
        vector<vector<int>> dp(arr.size() + 1, vector<int>(K + 1, -1));
        return subsetSum(arr, K, 0, dp);
    }

   public:
    int count(vector<int>& coins, int N, int amount) {
        int val = perfectSum(coins, amount);
        return val;
    }
};

```

## Edge cases

![w edge cases](svgs/wedge_cases.svg)

---

# Q12. Rod Cutting

Link--> https://www.geeksforgeeks.org/problems/rod-cutting0840/1

## Question

Given a rod of length `N` inches and an array `price[]` where `price[i]` is the price of a piece of length `i + 1`, find the maximum value obtainable by cutting up the rod and selling the pieces.

```text
Input:  N = 8, price = [1, 5, 8, 9, 10, 17, 17, 20]
Output: 22
Explanation: cut into pieces of length 2 and 6: 5 + 17 = 22.

Input:  N = 8, price = [3, 5, 8, 9, 10, 17, 17, 20]
Output: 24
Explanation: 8 pieces of length 1: 8 × 3 = 24.
```

### Constraints

- `1 <= N <= 1000`
- `1 <= price[i] <= 10^5`
- Expected time O(N²), space O(N)

## What the question wants

#### What the question asks: cut the rod, sell the pieces

![r1 rod](svgs/r1_rod.svg)

#### All the ways to cut a rod of length 4

![r2 ways](svgs/r2_ways.svg)

It is unbounded knapsack: a piece length is the item weight, its price is the value, the rod length is the capacity, and a length can be used again and again.

## Memoization (Java) with a cuts[] array

`cuts[i] = i + 1` is the length of piece `i`.

```java
class Solution {
  static int ks_memo(int[] price, int[] cuts, int n, int size, int[][] dp) {
    if (n == 0 || size == 0) {
      return dp[n][size] = 0;
    }
    if (dp[n][size] != -1) return dp[n][size];
    int max = (int) -1e8;
    if (n - cuts[size - 1] >= 0) {
      max = Math.max(max, ks_memo(price, cuts, n - cuts[size - 1], size, dp) + price[size - 1]);
    }
    max = Math.max(max, ks_memo(price, cuts, n, size - 1, dp));
    return dp[n][size] = max;
  }

  public int RodCutting(int price[], int size) {
    int n = price.length;
    int[] cuts = new int[n];
    int val = 1;
    for (int i = 0; i < n; i++) {
      cuts[i] = val;
      val++;
    }
    int[][] dp = new int[n + 1][size + 1];
    for (int[] d : dp) {
      Arrays.fill(d, -1);
    }
    return ks_memo(price, cuts, n, size, dp);
  }
}

```

## Tabulation with (n+1)(n+1): no cuts[] needed

The row index `i` itself is the piece length, so `cuts[]` is not needed (the problem later stopped passing `size`).

```cpp
class Solution {
  public:
    int cutRod(vector<int> &price) {
        int n = price.size();
		vector<vector<int>> dp(n + 1, vector<int>(n + 1, 0));
		
		// Fill the rest of the table
		for (int i = 1; i <= n; i++) {
			for (int j = 0; j <= n; j++) {
				
				// Option 1: Not taking the current item
				int exclude = dp[i - 1][j];
				
				// Option 2: Taking the current item (if capacity allows)
				int include = 0;
				if (j >= i) {
					include = price[i - 1] + dp[i][j - i];
				}
				
				dp[i][j] = max(include, exclude);
			}
		}
		
		return dp[n][n];
        
    }
};
```

#### Tabulation dry run: price = [1, 5, 8, 9], N = 4

![r3 tab](svgs/r3_tab.svg)

## Time and space complexity

#### Time and space complexity

![r4 tc](svgs/r4_tc.svg)

## Edge cases

![r edge cases](svgs/redge_cases.svg)



