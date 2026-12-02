# Q. Russian Doll Envelopes (LeetCode 354)

Link--> https://leetcode.com/problems/russian-doll-envelopes/

## Question

You are given a 2D array of integers `envelopes` where `envelopes[i] = [w_i, h_i]` represents the width and the height of an envelope.

One envelope can fit into another if and only if **both** the width and height of one envelope are greater than the other envelope's width and height.

Return the maximum number of envelopes you can Russian doll (i.e., put one inside the other).

**Note:** You cannot rotate an envelope.

### Examples

```text
Input:  envelopes = [[5,4],[6,4],[6,7],[2,3]]
Output: 3
Explanation: [2,3] => [5,4] => [6,7].

Input:  envelopes = [[1,1],[1,1],[1,1]]
Output: 1
```

### Constraints

- `1 <= envelopes.length <= 10^5`
- `envelopes[i].length == 2`
- `1 <= w_i, h_i <= 10^5`

## Explanation

### The problem: put envelopes one inside another

![1a problem](svgs/1a_problem.svg)

### Step 1: sort by width

![1b sort](svgs/1b_sort.svg)

### Why height DESCENDING for the same width

![1d trap](svgs/1d_trap.svg)

## Code 1: sort by width + O(n²) LIS (Time Limit Exceeded)

```java
class Solution {
    public int maxEnvelopes(int[][] envelopes) {
        Arrays.sort(envelopes,(a,b)->{
            return a[0]-b[0];
        });
        int n=envelopes.length;
        int[] dp=new int [n];
        int maxEnvelope=1;
        for(int i=0;i<n;i++){
            dp[i]=1;
            for(int j=i-1;j>=0;j--){
                if(envelopes[j][0]<envelopes[i][0]&&envelopes[j][1]<envelopes[i][1]){
                    dp[i]=Math.max(dp[j]+1,dp[i]);
                }
            }
            maxEnvelope=Math.max(maxEnvelope,dp[i]);
        }
        return maxEnvelope;
    }
}
```

## Code 2: the same with a full comparator (lambda), still O(n²)

The comparator sorts by width, and by height when the widths are equal. Both codes are correct; only the time is too much for n = 10^5.

```java
class Solution {
    public int maxEnvelopes(int[][] envelopes) {
        Arrays.sort(envelopes,(a,b)->{
            if(a[0]!=b[0]) return a[0]-b[0];
            else return a[1]-b[1];
        });
        int n=envelopes.length;
        int[] dp=new int [n];
        int maxEnvelope=1;
        for(int i=0;i<n;i++){
            dp[i]=1;
            for(int j=i-1;j>=0;j--){
                if(envelopes[j][0]<envelopes[i][0]&&envelopes[j][1]<envelopes[i][1]){
                    dp[i]=Math.max(dp[j]+1,dp[i]);
                }
            }
            maxEnvelope=Math.max(maxEnvelope,dp[i]);
        }
        return maxEnvelope;
    }
}
```

## Code 3: O(n log n) (sort width ASC, height DESC, then LIS on heights)

```java
class Solution {
    public int maxEnvelopes(int[][] envelopes) {
        // width ascending; for the SAME width, height DESCENDING
        Arrays.sort(envelopes, (a, b) -> a[0] != b[0] ? a[0] - b[0] : b[1] - a[1]);

        // now it is just LIS (strictly increasing) on the heights, O(n log n)
        int[] temp = new int[envelopes.length];
        int len = 0;
        for (int[] e : envelopes) {
            int h = e[1];
            int lo = 0, hi = len;            // lower_bound: first temp[k] >= h
            while (lo < hi) {
                int mid = (lo + hi) / 2;
                if (temp[mid] < h) lo = mid + 1;
                else hi = mid;
            }
            temp[lo] = h;                    // replace, or append when lo == len
            if (lo == len) len++;
        }
        return len;
    }
}
```

## Dry runs

### Dry run 1 (O(n²) code): [[4,5],[4,6],[6,7],[2,3],[1,1],[1,1]]

![1c dp](svgs/1c_dp.svg)

### Dry run 2 (O(n log n)): 8 envelopes

![1e nlogn](svgs/1e_nlogn.svg)

## Edge cases

![1edge cases](svgs/1edge_cases.svg)

## Time and space complexity

![1t tc](svgs/1t_tc.svg)

---

# Q. Number of Longest Increasing Subsequence (LeetCode 673)

Link--> https://leetcode.com/problems/number-of-longest-increasing-subsequence/

## Question

Given an integer array `nums`, return the **number** of longest increasing subsequences. The sequence has to be **strictly** increasing.

```text
Input:  nums = [1,3,5,4,7]
Output: 2
Explanation: the two longest increasing subsequences are [1, 3, 4, 7] and [1, 3, 5, 7].

Input:  nums = [2,2,2,2,2]
Output: 5
Explanation: the LIS length is 1, and there are 5 subsequences of length 1.
```

### Constraints

- `1 <= nums.length <= 2000`
- `-10^6 <= nums[i] <= 10^6`

## Explanation

### Two arrays: len[] and count[]

![2a idea](svgs/2a_idea.svg)

### My wrong code: what went wrong

![2d wrong](svgs/2d_wrong.svg)

## Code (j from i-1 down)

```cpp

class Solution {
public:
    int numberOfLIS(vector<int> nums) {
        int n=nums.size();
        int res=1;
        vector<int> dp(n,1);
        vector<int>num(n,1);
        for(int i=1;i<n;i++){

            for(int j=i-1;j>=0;j--){
                if(nums[i]>nums[j]){
                    if(dp[j]+1>dp[i]){
                        dp[i]=dp[j]+1;
                        num[i]=num[j];
                    }else if(dp[j]+1==dp[i]){
                        num[i]+=num[j];
                    }
                }
            }

            res=max(dp[i],res);
        }
        int ans=0;
        for(int i=0;i<n;i++){
            if(dp[i]==res) ans+=num[i];
        }
        return ans;
    }
};

```

## Code (j from 0 up): the same answer

```cpp
class Solution {
public:
    int numberOfLIS(vector<int> nums) {
        int n=nums.size();
        int res=1;
        vector<int> dp(n,1);
        vector<int>num(n,1);
        for(int i=1;i<n;i++){

            for(int j=0;j<i;j++){
                if(nums[i]>nums[j]){
                    if(dp[j]+1>dp[i]){
                        dp[i]=dp[j]+1;
                        num[i]=num[j];
                    }else if(dp[j]+1==dp[i]){
                        num[i]+=num[j];
                    }
                }
            }

            res=max(dp[i],res);
        }
        int ans=0;
        for(int i=0;i<n;i++){
            if(dp[i]==res) ans+=num[i];
        }
        return ans;
    }
};

```

## Dry runs

### Dry run 1: nums = [1, 3, 5, 4, 7] (every i, j)

![2b dry small](svgs/2b_dry_small.svg)

### Dry run 2: the 18-number array (one frame per i)

![2c dry big](svgs/2c_dry_big.svg)

## Edge cases

![2edge cases](svgs/2edge_cases.svg)

## Time and space complexity

![2t tc](svgs/2t_tc.svg)

---

# C++ Binary Search Functions: `lower_bound` and `upper_bound`

Both functions are found in the `<algorithm>` header. They use binary search to find specific positions in a **sorted** range.

---

##  Core Logic Comparison

| Function | Condition | Description |
| :--- | :--- | :--- |
| **`std::lower_bound`** | `*it >= value` | Returns an iterator to the **first** element that is **not less** than the given value. |
| **`std::upper_bound`** | `*it > value` | Returns an iterator to the **first** element that is **strictly greater** than the given value. |

![b1 bounds](svgs/b1_bounds.svg)

Note: in older notes upper_bound was written as "greater than or equal". That is lower_bound; upper_bound is strictly greater.

---

# Understanding `std::size_t` (The Return Type of `.size()`)

### 1. What is it?
`std::size_t` is an **unsigned integer type**. It is defined by the C++ standard to be large enough to represent the size of the largest possible object your computer's architecture can create.

* **On a 64-bit system:** It is usually an `unsigned long long` (8 bytes).
* **On a 32-bit system:** It is usually an `unsigned int` (4 bytes).



---

### 2. Why is it Unsigned?
Because a string or a container cannot have a "negative" number of elements. Using an unsigned type allows the range of the number to be twice as large as a signed type of the same bit-width.

> **The Range:**
> If an `int` goes from -2,147,483,648 to 2,147,483,647...
> A `size_t` of the same size goes from **0 to 4,294,967,295**.

---

### 3. The "Danger Zone": Underflow

![s1 sizet](svgs/s1_sizet.svg)

Never subtract two sizes directly. Cast them first:

```cpp
 if(abs((int)s1.size()-(int)s2.size())>1) return false;
 ```

---

# Q. Longest String Chain (LeetCode 1048)

Link--> https://leetcode.com/problems/longest-string-chain/

### 1. Description
You are given an array of strings `words`. A word `s1` is a **predecessor** of word `s2` if and only if you can insert exactly one character anywhere in `s1` to make it equal to `s2`.

* For example, `"abc"` is a predecessor of `"abac"`, while `"cba"` is not a predecessor of `"bcad"`.

A **word chain** is a sequence of words `[word_1, word_2, ..., word_k]` where each `word_i` is a predecessor of `word_{i+1}` for all `1 <= i < k`. 

**Goal:** Return the length of the **longest possible word chain** that can be formed using words from the given list.

---

### 2. Constraints
* $1 \le words.length \le 1000$
* $1 \le words[i].length \le 16$
* `words[i]` only consists of lowercase English letters.

---
Example 1

Input: words = ["a", "ab", "abc", "abcd", "abcde"]

Output: 5

Explanation: The longest chain is ["a", "ab", "abc", "abcd", "abcde"].

Each word in the chain is formed by adding exactly one character to the previous word.

---

Example 2

Input: words = ["dog", "dogs", "dots", "dot", "d", "do"]

Output: 4

Explanation: The longest chain is ["d", "do", "dot", "dots"].

Each word is formed by inserting one character into the previous word.
---

### 3. Example Walkthrough
**Input:** `words = ["a", "b", "ba", "bca", "bda", "bdca"]`

1.  **"a"** -> **"ba"** -> **"bca"** -> **"bdca"** (Length 4)
2.  **"a"** -> **"ba"** -> **"bda"** -> **"bdca"** (Length 4)
3.  **"b"** -> **"ba"** -> **"bca"** -> **"bdca"** (Length 4)

**Output:** `4`

## Explanation

### It is LIS on words

![3a idea](svgs/3a_idea.svg)

### The predecessor check (two pointers)

![3b pred](svgs/3b_pred.svg)

## My first code (wrong)

```cpp
class Solution {
    bool isWordiSuccesorWordj(string &s1,string &s2){
        if(abs((int)s1.size()-(int)s2.size())>1) return false;
        int diff=0;
        int i=0;int j=0;
        while(i<s1.size()){
            if(s1[i]==s2[j]){
                i++;
                j++;
            }else{
                diff++;
                i++;
            }
        }
        return diff==1;
    }
public:
    int longestStringChain(vector<string>& wor) {
        sort(wor.begin(),wor.end());
        int n=wor.size();
        int res=1;
        vector<int> dp(n,1);
        for(int i=1;i<n;i++){

            for(int j=i-1;j>=0;j--){
                if(isWordiSuccesorWordj(wor[i],wor[j])==true){
                    dp[i]=max(dp[i],dp[j]+1);
                }
            }

            res=max(dp[i],res);
        }

        return res;
    }
};

 ```

### Bugs in my first code

![3d first bugs](svgs/3d_first_bugs.svg)

# Default Sort vs. Length Sort

### 1. Default Sort: `sort(wor.begin(), wor.end())`
- **Behavior:** Lexicographical order (Dictionary).
- **Comparison:** `s < t` compares characters.
- **Use Case:** Alphabetical listing or binary search readiness.

```cpp
vector<string> words = {"banana", "at", "apple", "dog"};
sort(words.begin(), words.end());
// Result: {"apple", "at", "banana", "dog"}
```

### 2. Custom Sort: `sort(wor.begin(), wor.end(), compare)`
- **Behavior:** Length-based order.
- **Comparison:** `s.size() < t.size()`.
- **Use Case:** Problems like **Word Ladders** or **Longest String Chain** where we must process shorter words before longer ones.

```cpp
bool static compare(string &s, string &t) {
    return s.size() < t.size();
}

vector<string> words = {"banana", "at", "apple", "dog"};
sort(words.begin(), words.end(), compare);
// Result: {"at", "dog", "apple", "banana"}
```

### 3. The `static` Keyword
In C++, `std::sort` requires a pointer to a function. A non-static member function has a hidden `this` pointer, which `std::sort` cannot handle. Declaring it `static` removes the `this` pointer requirement.

If your compare function is inside a class (like in LeetCode), it must be static.

Non-static: Belong to an instance of the class. std::sort doesn't know which object to use to call the function.

Static: Belong to the class itself. std::sort can call it directly like a regular global function.

## Accepted solution

```cpp
class Solution {
    bool static compare(string &s, string &t) {
        return s.size() < t.size();
    }
    bool isWordiSuccesorWordj(string &s1,string &s2){
        if(s1.size()!=s2.size()+1) return false;
        int i=0;int j=0;
        while(i<s1.size()){
            if(s1[i]==s2[j]){
                i++;
                j++;
            }else{
                i++;
            }
        }
        if(i == s1.size() && j == s2.size()) return true;
        return false; // Return false otherwise
    }
public:
    int longestStringChain(vector<string>& wor) {
        sort(wor.begin(),wor.end(),compare);
        int n=wor.size();
        int res=1;
        vector<int> dp(n,1);
        for(int i=1;i<n;i++){

            for(int j=i-1;j>=0;j--){
                if(isWordiSuccesorWordj(wor[i],wor[j])==true){
                    dp[i]=max(dp[i],dp[j]+1);
                }
            }

            res=max(dp[i],res);
        }

        return res;
    }
};

```

## Dry run

![3c dp](svgs/3c_dp.svg)

## Edge cases

![3edge cases](svgs/3edge_cases.svg)

## Time and space complexity

![3t tc](svgs/3t_tc.svg)

---

# Q. Largest Divisible Subset

Link--> https://leetcode.com/problems/largest-divisible-subset/

### Problem Statement
Given an array `nums` of positive integers, the task is to find the largest subset such that every pair `(a, b)` of elements in the subset satisfies `a % b == 0` or `b % a == 0`.

Return the subset in any order. If there are multiple solutions, return any one of them.

**Note:** As there can be multiple correct answers, the compiler returns 1 if the answer is valid, else 0.

### Examples

**Example 1**
```text
Input: nums = [3, 5, 10, 20]
Output: [5, 10, 20]
Explanation: The subset [5, 10, 20] satisfies the divisibility condition: 10 % 5 == 0 and 20 % 10 == 0.
```
**Example 2**
```text
Input: nums = [16, 8, 2, 4, 32]
Output: [2, 4, 8, 16, 32]
Explanation: The entire array forms a divisible subset since 32 % 16 == 0, 16 % 8 == 0, and so on.
```

### Constraints
- $1 \leq \text{nums.length} \leq 10^3$
- $1 \leq \text{nums}[i] \leq 10^6$

## Explanation

### Why sort, and why "divides the last one" is enough

![4a idea](svgs/4a_idea.svg)

### Why no O(n log n) like LIS?

![4d no nlogn](svgs/4d_no_nlogn.svg)

## My solution (O(n²))

```cpp
class Solution {
    void display(vector<int> &ans) {
        for (int el : ans) {
            cout << el << " ";
        }
    }

   public:
    vector<int> largestDivisibleSubset(vector<int> nums) {
        int n = nums.size();
        int idx = 0;
        sort(nums.begin(), nums.end());
        int res = 1;
        vector<vector<int>> dp(n, vector<int>(2, 0));
        dp[0][0] = 1;
        for (int i = 1; i < n; i++) {
            dp[i][0] = 1;
            dp[i][1] = i;
            for (int j = i - 1; j >= 0; j--) {
                if (nums[i] % nums[j] == 0) {
                    if (dp[j][0] + 1 > dp[i][0]) {
                        dp[i][0] = dp[j][0] + 1;
                        dp[i][1] = j;
                    }
                }
            }

            if (dp[i][0] > res) {
                res = dp[i][0];
                idx = i;
            }
        }
        int i = idx;
        vector<int> ans;
        while (dp[i][1] != i) {
            ans.push_back(nums[i]);
            i = dp[i][1];
        }
        ans.push_back(nums[i]);
        return ans;
    }
};

```

## Same idea with two 1D arrays (better cache use)

```cpp
vector<int> largestDivisibleSubset(vector<int>& nums) { // Pass by reference to avoid copy
    int n = nums.size();
    if (n == 0) return {};
    sort(nums.begin(), nums.end());
    
    // Optimization: Two 1D arrays instead of one 2D array
    vector<int> count(n, 1); 
    vector<int> prev(n);
    
    int maxLen = 1, maxIdx = 0;

    for (int i = 0; i < n; i++) {
        prev[i] = i; // Initialize parent to self
        for (int j = 0; j < i; j++) {
            if (nums[i] % nums[j] == 0 && count[j] + 1 > count[i]) {
                count[i] = count[j] + 1;
                prev[i] = j;
            }
        }
        
        if (count[i] > maxLen) {
            maxLen = count[i];
            maxIdx = i;
        }
    }

    vector<int> ans;
    while (prev[maxIdx] != maxIdx) {
        ans.push_back(nums[maxIdx]);
        maxIdx = prev[maxIdx];
    }
    ans.push_back(nums[maxIdx]); // Push the last element (root)
    return ans;
}
```

## O(N √V) approach (look at divisors instead of all j)

Use it when N is large but values are small (`N = 10^5`, `V <= 10^6`). For `N <= 2000` with huge values, O(n²) is better.

```cpp
#include <vector>
#include <algorithm>
#include <unordered_map>

using namespace std;

class Solution {
public:
    vector<int> largestDivisibleSubset(vector<int>& nums) {
        // 1. Sort is mandatory so we process smaller divisors first
        sort(nums.begin(), nums.end());
        
        // dp[val] = Length of largest subset ending with value 'val'
        unordered_map<int, int> dp;
        // parent[val] = The value that comes before 'val' in the chain
        unordered_map<int, int> parent;
        
        int maxLen = 0;
        int maxVal = -1;
        
        for (int x : nums) {
            dp[x] = 1;       // Base case: element itself
            parent[x] = -1;  // No parent initially
            
            // 2. Iterate all divisors of x up to sqrt(x)
            for (int d = 1; d * d <= x; ++d) {
                if (x % d == 0) {
                    // Check divisor 'd'
                    if (dp.count(d) && dp[d] + 1 > dp[x]) {
                        dp[x] = dp[d] + 1;
                        parent[x] = d;
                    }
                    
                    // Check divisor 'x/d' (the pair of d)
                    int d2 = x / d;
                    if (d2 != d && dp.count(d2) && dp[d2] + 1 > dp[x]) {
                        dp[x] = dp[d2] + 1;
                        parent[x] = d2;
                    }
                }
            }
            
            // Track the global maximum
            if (dp[x] > maxLen) {
                maxLen = dp[x];
                maxVal = x;
            }
        }
        
        // 3. Reconstruct the path using the parent map
        vector<int> ans;
        while (maxVal != -1) {
            ans.push_back(maxVal);
            maxVal = parent[maxVal];
        }
        
        return ans;
    }
};
```

> **Bug in this code (found by testing):** for `d = 1`, `d2 = x / 1 = x`, and `dp[x]` was just set to 1, so `parent[x] = x` and the reconstruction `while` loop never ends (it runs out of memory). The same happens for `x = 1` with `d = 1`. Fix: change the two checks to `if (d != x && dp.count(d) && ...)` and `if (d2 != d && d2 != x && dp.count(d2) && ...)`. With this fix it matched brute force on 3000 random tests.

## Dry runs

### Dry run (O(n²)) with the parent array

![4b dp](svgs/4b_dp.svg)

### O(N √V) idea, and the bug

![4c sqrt](svgs/4c_sqrt.svg)

## Edge cases

![4edge cases](svgs/4edge_cases.svg)

## Time and space complexity

![4t tc](svgs/4t_tc.svg)

---

# Q. Minimum Number of Deletions to Make a Sorted Sequence

Link--> https://www.geeksforgeeks.org/problems/minimum-number-of-deletions-to-make-a-sorted-sequence3248/1

## Question

Given an array `arr` of size N, remove the minimum number of elements so that the remaining elements, in the same order, form an **increasing** sorted sequence.

```text
Input:  N = 5, arr = [5, 6, 1, 7, 4]
Output: 2
Explanation: remove 1 and 4; the rest 5 6 7 is sorted.
```

## Idea

The elements we KEEP must be an increasing subsequence, and we want to keep as many as possible: that is the LIS. So **answer = n - LIS(arr)** (use the O(n²) or O(n log n) LIS from the previous notes).

![5a mindel](svgs/5a_mindel.svg)

---

# Handwritten pages

![alt text](<007 LIS_231121_163402.jpg>) ![alt text](<007 LIS_231121_163402(1).jpg>) ![alt text](<007 LIS_231121_163402(2).jpg>) ![alt text](<007 LIS_231121_163402(3).jpg>) ![alt text](<007 LIS_231121_163402(4).jpg>) ![alt text](<007 LIS_231121_163402(5).jpg>) ![alt text](<007 LIS_231121_163402(6).jpg>) ![alt text](<007 LIS_231121_163402(7).jpg>) ![alt text](<007 LIS_231121_163402(8).jpg>) ![alt text](<007 LIS_231121_163402(9).jpg>) ![alt text](<007 LIS_231121_163402(10).jpg>) ![alt text](<007 LIS_231121_163402(11).jpg>) ![alt text](<007 LIS_231121_163402(12).jpg>) ![alt text](<007 LIS_231121_163402(13).jpg>) ![alt text](<007 LIS_231121_163402(14).jpg>) ![alt text](<007 LIS_231121_163402(15).jpg>)
