# Q1. Longest Increasing Subsequence (LIS)

Link--> https://leetcode.com/problems/longest-increasing-subsequence/

## Question

Given an integer array `nums`, return the length of the longest **strictly increasing** subsequence (keep the order, you may skip elements).

```text
Input:  nums = [10,9,2,5,3,7,101,18]
Output: 4
Explanation: [2,3,7,101] is one longest increasing subsequence.

Input:  nums = [0,1,0,3,2,3]
Output: 4

Input:  nums = [7,7,7,7,7,7,7]
Output: 1
```

### Constraints

- `1 <= nums.length <= 2500` (follow-up: O(n log n))
- `-10^4 <= nums[i] <= 10^4`

## Explanation

### What is the LIS?

![1a what](svgs/1a_what.svg)

## O(n²) approach

Here `dp[i]` = length of the LIS that ends at index i. We already know dp for 0 .. i-1, and use them to find dp[i].

```cpp
class Solution {
public:
    int LIS(vector<int>& nums) {
        int n=nums.size();
        int res=1;
        vector<int> dp(n,1);
        for(int i=1;i<n;i++){

            for(int j=0;j<i;j++){
                if(nums[i]>nums[j]){
                    dp[i]=max(dp[i],dp[j]+1);
                }
            }

            res=max(dp[i],res);
        }

        return res;
    }    
};
```

or the standard way (j goes from i-1 down):

```cpp

class Solution {
public:
    int LIS(vector<int>& nums) {
        int n=nums.size();
        int res=1;
        vector<int> dp(n,1);
        for(int i=1;i<n;i++){

            for(int j=i-1;j>=0;j--){
                if(nums[i]>nums[j]){
                    dp[i]=max(dp[i],dp[j]+1);
                }
            }

            res=max(dp[i],res);
        }

        return res;
    }    
};

```

## O(n log n) approach

```cpp

class Solution {
public:
    int LIS(vector<int>& nums) {
        int n=nums.size();
        vector<int> temp;
        temp.push_back(nums[0]);
        for(int i=1; i < n; i++) {
            if(nums[i] > temp.back()) 
                temp.push_back(nums[i]); 
            else {
                int ind = lower_bound(temp.begin(), temp.end(), nums[i]) -temp.begin();
                temp[ind] = nums[i];
            }    
            
        }
        return temp.size();
    }    
};

```

`lower_bound(begin, end, x)` returns the first position whose value is `≥ x` (or `end` if every value is `< x`). The range must be sorted, and `temp` always is.

### Why temp is NOT the LIS itself

![1d temp not lis](svgs/1d_temp_not_lis.svg)

### Why replace with a SMALLER tail?

![1e smaller](svgs/1e_smaller.svg)

### lower_bound vs upper_bound

![1f bounds](svgs/1f_bounds.svg)

```cpp
int ind = lower_bound(temp.begin(), temp.end(), nums[i]) - temp.begin();
temp[ind] = nums[i];
```

### Uses of the temp technique

1. Russian Doll Envelopes: sort one dimension, LIS on the other.
2. Longest bitonic subsequence: LIS from both ends.
3. Minimum number of decreasing piles = length of the LIS (Dilworth).
4. Box stacking.
5. Minimum deletions to make an array sorted = n - LIS.

## Print the LIS (O(n²) with par[])

The O(n log n) way cannot print the LIS: `temp` does not keep the order.

```cpp

class Solution {
  public:
    vector<int> longestIncreasingSubsequence(vector<int>& nums) {
    int n=nums.size();
        int res=1;
        int resIdx=0;//should be zero for decreasing subsequence
        vector<int> dp(n,1);
        vector<int>par(n,0);
        for(int i=1;i<n;i++){
            par[i]=i;
            for(int j=i-1;j>=0;j--){
                if(nums[i]>nums[j]){
                    if(dp[j]+1>=dp[i]){
                        dp[i]=dp[j]+1;
                        par[i]=j;
                    }
                }
            }

            if(dp[i]>res){
                res=dp[i];
                resIdx=i;
            }
        }

        vector<int> resArr;

        int k=resIdx;

        while(par[k]!=k){
            resArr.push_back(nums[k]);
            k=par[k];
        }
         resArr.push_back(nums[k]);
        reverse(resArr.begin(),resArr.end());

        return resArr;
}
};

```

## Detailed dry runs

### Dry run 1: O(n²) dp on [10, 9, 2, 5, 3, 7, 101, 18]

![1b dp](svgs/1b_dp.svg)

### Dry run 2: O(n log n) with temp + lower_bound

![1c nlogn](svgs/1c_nlogn.svg)

### Dry run 3: print the LIS with par[]  (nums = [5, 4, 11, 1, 16, 8])

![1g print](svgs/1g_print.svg)

## Edge cases

![1edge cases](svgs/1edge_cases.svg)

## Time and space complexity

![1t tc](svgs/1t_tc.svg)

---

# Q2. LDS and LIS: left-to-right vs right-to-left

## Longest Decreasing Subsequence (LDS)

### Approach 1: Left to Right

`dp[i]` = LDS that ends at i (we know 0 .. i-1).

```java

public class Solution {
    public static int LDS(int[] arr) {
        int size = arr.length;
        int[] dp = new int[size];
        int maxlen = 0;

        // Iterating Left to Right
        for (int i = 0; i < size; i++) {
            dp[i] = 1;
            for (int j = i - 1; j >= 0; j--) {
                if (arr[j] > arr[i]) {
                    dp[i] = Math.max(dp[j] + 1, dp[i]);
                }
            }
            maxlen = Math.max(maxlen, dp[i]);
        }
        return maxlen;
    }
}
```

### Approach 2: Right to Left

`dp[i]` = LDS that starts at i (we know i+1 .. n-1).

```java

public class Solution {
    public static int LDS(int[] arr) {
        int size = arr.length;
        int[] dp = new int[size];
        int maxlen = 0;
        
        // Iterating Right to Left
        for (int i = size - 1; i >= 0; i--) {
            dp[i] = 1; // Base case: every element is an LDS of length 1
            for (int j = i + 1; j < size; j++) {
                if (arr[j] < arr[i]) {
                    dp[i] = Math.max(dp[j] + 1, dp[i]);
                }
            }
            maxlen = Math.max(maxlen, dp[i]);
        }
        return maxlen;
    }
}

```

## Longest Increasing Subsequence (LIS)

### Approach 1: Left to Right

```java
import java.util.ArrayList;

public class Solution {
    public static int LIS(ArrayList<Integer> heights, int n) {
        int maxlen = 0;
        int[] dp = new int[n];
        
        for (int i = 0; i < n; i++) {
            dp[i] = 1;
            for (int j = i - 1; j >= 0; j--) {
                if (heights.get(j) < heights.get(i)) {
                    dp[i] = Math.max(1 + dp[j], dp[i]);
                }
            }
            maxlen = Math.max(dp[i], maxlen);
        }
        return maxlen;
    }
}

```

### Approach 2: Right to Left

```java
import java.util.ArrayList;

public class Solution {
    public static int LIS(ArrayList<Integer> heights, int n) {
        int maxlen = 0;
        int[] dp = new int[n];
        
        for (int i = n - 1; i >= 0; i--) {
            dp[i] = 1;
            for (int j = i + 1; j < n; j++) {
                if (heights.get(j) > heights.get(i)) {
                    dp[i] = Math.max(1 + dp[j], dp[i]);
                }
            }
            maxlen = Math.max(dp[i], maxlen);
        }
        return maxlen;
    }
}
```

## Explanation

### 4 ways, 4 meanings of dp[i]

![2e meanings](svgs/2e_meanings.svg)

## Dry runs

### LDS left → right: dp[i] = LDS ENDING at i

![2a lds ltr](svgs/2a_lds_ltr.svg)

### LDS right → left: dp[i] = LDS STARTING at i

![2b lds rtl](svgs/2b_lds_rtl.svg)

### LIS right → left: dp[i] = LIS STARTING at i

![2c lis rtl](svgs/2c_lis_rtl.svg)

## Edge cases

![2edge cases](svgs/2edge_cases.svg)

## Time and space complexity

![2t tc](svgs/2t_tc.svg)

---

# Q3. Longest Bitonic Subsequence

Link--> https://www.geeksforgeeks.org/problems/longest-bitonic-subsequence0824/1

## Question

Given an array of positive integers, find the maximum length of a **bitonic** subsequence: first strictly increasing, then strictly decreasing.

```text
Input:  nums = [1, 2, 5, 3, 2]
Output: 5
Explanation: {1, 2, 5} increasing and {3, 2} decreasing: length 5.

Input:  nums = [1, 11, 2, 10, 4, 5, 2, 1]
Output: 6
Explanation: {1, 2, 10, 4, 2, 1}.
```

### Constraints

- `1 <= length <= 200`
- `1 <= arr[i] <= 10^6`
- Expected O(n²) time, O(n) space

## Code

```cpp

class Solution {
    vector<int> dpLis;
    vector<int> dpLds;
    int LIS(vector<int>& nums) {
        int n=nums.size();
        int res=1;
        dpLis.resize(n,1);
        for(int i=1;i<n;i++){

            for(int j=i-1;j>=0;j--){
                if(nums[i]>nums[j]){
                    dpLis[i]=max(dpLis[i],dpLis[j]+1);
                }
            }

            res=max(dpLis[i],res);
        }

        return res;
    }    
    int LDS(vector<int>& nums) {
        int n=nums.size();
        int res=1;
        dpLds.resize(n,1);
        for(int i=n-1;i>=0;i--){

            for(int j=i+1;j<n;j++){
                if(nums[i]>nums[j]){
                    dpLds[i]=max(dpLds[i],dpLds[j]+1);
                }
            }

            res=max(dpLds[i],res);
        }

        return res;
    }   
  public:
    int LongestBitonicSequence(vector<int> nums) {
        LIS(nums);
        LDS(nums);
        int res=0;
        int n=nums.size();
        for(int i=0;i<n;i++){
            res=max(res,dpLis[i]+dpLds[i]-1);
        }
        return res;
    }
};


```

## Dry run

### Dry run: nums = [1, 11, 2, 10, 4, 5, 2, 1]

![3a bitonic](svgs/3a_bitonic.svg)

## Edge cases

![3edge cases](svgs/3edge_cases.svg)

## Time and space complexity

![3t tc](svgs/3t_tc.svg)

---

# Q4. Maximum Sum Increasing Subsequence

Link--> https://www.geeksforgeeks.org/problems/maximum-sum-increasing-subsequence4749/1

## Question

Given an array of `n` positive integers, find the **sum** of the maximum-sum subsequence whose elements are in strictly increasing order.

```text
Input:  N = 5, arr = [1, 101, 2, 3, 100]
Output: 106
Explanation: {1, 2, 3, 100}.

Input:  N = 3, arr = [1, 2, 3]
Output: 6
```

### Constraints

- `1 <= N <= 10^3`
- `1 <= arr[i] <= 10^5`

## Code (Java)

```java
class Solution
{
    public int maxSumIS(int arr[], int n)
    {
        int[] dp=new int[n];
        int maxSum = 0;
        int size=arr.length;
        for(int idx=0;idx<size;idx++){
            dp[idx]=arr[idx];
            for(int i=idx-1;i>=0;i--){

                if(arr[i]<arr[idx]){
                    dp[idx]=Math.max(dp[i]+arr[idx],dp[idx]);
                }
            }
            maxSum = Math.max(maxSum, dp[idx]);
        }
        return maxSum;
    }
}
```

## Dry run

### Dry run: arr = [1, 101, 2, 3, 100]

![4a msis](svgs/4a_msis.svg)

## Edge cases

![4edge cases](svgs/4edge_cases.svg)

## Time and space complexity

![4t tc](svgs/4t_tc.svg)

---

# Q5. Maximum Sum Bitonic Subsequence

Link--> https://www.geeksforgeeks.org/problems/maximum-sum-bitonic-subsequence1857/1

## Question

Given an array `arr[]` of N integers, a subsequence is **bitonic** if it is first increasing and then decreasing. Find the maximum **sum** of a bitonic subsequence.

```text
Input:  N = 9, arr = [1, 15, 51, 45, 33, 100, 12, 18, 9]
Output: 194
Explanation: 1 + 15 + 51 + 100 + 18 + 9 = 194.

Input:  N = 6, arr = [80, 60, 30, 40, 20, 10]
Output: 210
Explanation: the strictly decreasing 80, 60, 40, 20, 10.
```

### Constraints

- `1 <= N <= 10^3`
- `1 <= arr[i] <= 10^5`

## Code (Java)

```java
class Compute {
    // longest increasing max sum ending at idx
    static int LIS_DP( int arr[],int[] dp)
    {
        int maxLen = 0;
        int size=arr.length;
        for(int idx=0;idx<size;idx++){
            dp[idx]=arr[idx];
            for(int i=idx-1;i>=0;i--){

                if(arr[i]<arr[idx]){
                    dp[idx]=Math.max(dp[i]+arr[idx],dp[idx]);
                }
            }
            maxLen = Math.max(maxLen, dp[idx]);
        }
        return maxLen;
    }

    // longest decreasing max sum starting at idx
    static int LDS_DP( int arr[],int[] dp)
    {
        int maxLen = 0;
        int size=arr.length;
        for(int idx=size-1;idx>=0;idx--){
            dp[idx]=arr[idx];
            for(int i=idx+1;i<size;i++){

                if(arr[i]<arr[idx]){
                    dp[idx]=Math.max(dp[i]+arr[idx],dp[idx]);
                }
            }
            maxLen = Math.max(maxLen, dp[idx]);
        }

        return maxLen;
    }

    public static int maxSumBS(int nums[], int n)
    {
        int[] LIS = new int[n];
        int[] LDS = new int[n];

        LIS_DP(nums, LIS);
        LDS_DP(nums, LDS);

        int maxLen = 0;
        for (int i = 0; i < n; i++) {
            maxLen = Math.max(maxLen, LIS[i] + LDS[i] - nums[i]);   // nums[i] is counted in both
        }
        return maxLen;
    }
}
```

## Dry run

### Dry run: arr = [1, 15, 51, 45, 33, 100, 12, 18, 9]

![5a msbs](svgs/5a_msbs.svg)

## Edge cases

![5edge cases](svgs/5edge_cases.svg)

## Time and space complexity

![5t tc](svgs/5t_tc.svg)

