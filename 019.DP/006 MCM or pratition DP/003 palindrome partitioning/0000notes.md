# Q1. Brackets in Matrix Chain Multiplication

Link--> https://www.geeksforgeeks.org/problems/brackets-in-matrix-chain-multiplication1024/1

## Question

Given an array `p[]` of length `n` used to denote the dimensions of a series of matrices such that the dimension of the `i`th matrix is `p[i] * p[i+1]`. There are a total of `n-1` matrices. Find the most efficient way to multiply these matrices together and **print the brackets**, naming the matrices `A`, `B`, `C`, ...

### Examples

```text
Input:  n = 5, p = [1, 2, 3, 4, 5]
Output: (((AB)C)D)
Explanation: (1*2*3) + (1*3*4) + (1*4*5) = 6 + 12 + 20 = 38 multiplications.

Input:  n = 3, p = [3, 3, 3]
Output: (AB)
Explanation: 3*3*3 = 27.
```

### Constraints

- `2 <= n <= 26`
- `1 <= p[i] <= 500`
- Expected time O(n^3), space O(n^2)

## Explanation

### Same as MCM, but carry the string too

![1b idea](svgs/1b_idea.svg)

### Back engineering from the cost table

![1c back](svgs/1c_back.svg)

## Code (Java): dp of pairs (str, val)

```java
class Solution{
    static class pair{
        String str;
        long val;
        pair(String str,long val){
            this.str=str;
            this.val=val;
        }
    }
    public static pair mcm_dp(int[] arr, int SI, int EI, pair[][] dp,String str) {

        int n = arr.length;
        for (int gap = 1; gap < n; gap++) {
            for (int si = 0, ei = gap; ei < n; si++, ei++) {
                if (si + 1 == ei) {
                    dp[si][ei] = new pair(str.charAt(si)+"",0);
                    continue;
                }

                long minAns = (int) 1e9;
                pair res=new pair("",0);
                for (int cut = si + 1; cut < ei; cut++) {
                    pair lans = dp[si][cut];// mcm_memo(arr, si, cut, dp);
                    pair rans = dp[cut][ei];// mcm_memo(arr, cut, ei, dp);

                    long tres=lans.val + arr[si] * arr[cut] * arr[ei] + rans.val;

                    if(tres<minAns){
                        minAns=tres;
                        res.val=minAns;
                        res.str="("+lans.str+rans.str+")";
                    }
                }

                dp[si][ei] = res;
            }
        }

        return dp[SI][EI];
    }
    static String matrixChainOrder(int p[], int n){
        StringBuilder sb=new StringBuilder();
        int i=0;
        for(char ch='A';ch<'Z';ch++){
            if(i==n-1) break;
            sb.append(ch);
            i++;
        }
        pair[][] dp=new pair[n][n];
        return mcm_dp(p,0,n-1,dp,sb.toString()).str;
    }
}
```

## Detailed Dry Runs

### Dry run: p = [10, 20, 30, 40]  (cell = brackets / cost)

![1a dry](svgs/1a_dry.svg)

## Edge Cases

![1edge cases](svgs/1edge_cases.svg)

## Time and Space Complexity

![1t tc](svgs/1t_tc.svg)

---

# Q2. Minimum and Maximum values of an expression with * and +

Link--> https://www.geeksforgeeks.org/minimum-maximum-values-expression/

## Question

Given an expression which contains single-digit numbers and the two operators `+` and `*`, find the maximum and minimum value which can be obtained by evaluating this expression with different parenthesization.

### Examples

```text
Input:  expr = "1+2*3+4*5"
Output: Minimum Value = 27, Maximum Value = 105
Explanation:
Minimum evaluated value = 1 + (2*3) + (4*5) = 27
Maximum evaluated value = (1 + 2)*(3 + 4)*5 = 105
```

### Constraints

- numbers are single digits (0 .. 9)
- only `+` and `*`

## Explanation

### Why keep BOTH min and max?

![2b why](svgs/2b_why.svg)

### The cut: only on operators

![2c cut](svgs/2c_cut.svg)

## Code (Java): memoized, a pair (min, max) with the expressions

```java
public static class pair {
    int minValue = (int) 1e9;
    int maxValue = -(int) 1e9;

    String minExpression = "";
    String maxExpression = "";

    pair() {

    }

    pair(int minValue, int maxValue) {
        this.minValue = minValue;
        this.maxValue = maxValue;
    }

    pair(int minValue, int maxValue, String minExpression, String maxExpression) {
        this.minValue = minValue;
        this.maxValue = maxValue;
        this.minExpression = minExpression;
        this.maxExpression = maxExpression;
    }
}

public static int evaluate(int a, int b, char ch) {
    if (ch == '+')
        return a + b;
    else
        return a * b;
}

public static pair minMaxEvalutaion(String str, int si, int ei, pair[][] dp) {
    if (si == ei) {
        int val = str.charAt(si) - '0';
        return dp[si][ei] = new pair(val, val, val + "", val + "");
    }

    if (dp[si][ei] != null)
        return dp[si][ei];

    pair res = new pair();
    for (int cut = si + 1; cut < ei; cut += 2) {
        pair lans = minMaxEvalutaion(str, si, cut - 1, dp); // (si,i-1)
        pair rans = minMaxEvalutaion(str, cut + 1, ei, dp); // (i+1,ei)

        int minValue = evaluate(lans.minValue, rans.minValue, str.charAt(cut));
        int maxValue = evaluate(lans.maxValue, rans.maxValue, str.charAt(cut));

        // res.minValue = Math.min(res.minValue, minValue);
        // res.maxValue = Math.max(res.maxValue, maxValue);

        if (minValue < res.minValue) {
            res.minValue = minValue;
            res.minExpression = "(" + lans.minExpression + " " + str.charAt(cut) + " " + rans.minExpression + ")";
        }

        if (maxValue > res.maxValue) {
            res.maxValue = maxValue;
            res.maxExpression = "(" + lans.maxExpression + " " + str.charAt(cut) + " " + rans.maxExpression + ")";
        }

    }

    return dp[si][ei] = res;
}

public static void minMaxEvalutaion() {
    String str = "1+2*3+4*5";
    int n = str.length();
    pair[][] dp = new pair[n][n];

    pair res = minMaxEvalutaion(str, 0, n - 1, dp);
    System.out.println("Min Value: " + res.minValue + "\nMin Expression: " + res.minExpression);
    System.out.println("Max Value: " + res.maxValue + "\nMax Expression: " + res.maxExpression);

}
```

## Detailed Dry Runs

### Dry run: "1+2*3+4*5"  (cell = min / max)

![2a dry](svgs/2a_dry.svg)

## Edge Cases

![2edge cases](svgs/2edge_cases.svg)

## Time and Space Complexity

![2t tc](svgs/2t_tc.svg)

---

# Q3. Palindrome Partitioning (LeetCode 131)

Link--> https://leetcode.com/problems/palindrome-partitioning/

## Question

Given a string `s`, partition string `s` such that every substring of the partition is a palindrome. Return all possible palindrome partitions of string `s`.

### Examples

**Example 1**
```text
Input : s = "aabaa"
Output : [ [ "a", "a", "b", "a", "a"] , [ "a", "a", "b", "aa"] , [ "a", "aba", "a"] , [ "aa", "b", "a", "a"] , [ "aa", "b", "aa" ] , [ "aabaa" ] ]
Explanation : Above all are the possible ways in which the string can be partitioned so that each substring is a palindrome.
```
**Example 2**
```text
Input : s = "baa"
Output : [ [ "b", "a", "a"] , [ "b", "aa" ] ]
Explanation : Above all are the possible ways in which the string can be partitioned so that each substring is a palindrome.
```

### Constraints

- `1 <= s.length <= 16`
- `s` contains only lowercase English letters.

## Explanation

### The problem: every piece must be a palindrome

![3a problem](svgs/3a_problem.svg)

### Is it like MCM?

![3d mcm](svgs/3d_mcm.svg)

## Code: backtracking

```cpp
class Solution {
   public:
    vector<vector<string>> partition(string s) {
        vector<vector<string>> res;
        vector<string> path;
        dfs(0, s, path, res);
        return res;
    }

    void dfs(int index, string s, vector<string> &path,
             vector<vector<string>> &res) {
        if (index == s.size()) {
            res.push_back(path);
            return;
        }
        for (int i = index; i < s.size(); ++i) {
            if (isPalindrome(s, index, i)) {
                path.push_back(s.substr(index, i - index + 1));
                dfs(i + 1, s, path, res);
                path.pop_back();
            }
        }
    }

    bool isPalindrome(string s, int start, int end) {
        while (start <= end) {
            // If characters do not match, it's not a palindrome
            if (s[start++] != s[end--]) return false;
        }
        return true;  // Otherwise, it's a palindrome
    }
};
```

## Code: DP table + backtracking

```cpp
class Solution {
public:
    vector<vector<string>> partition(string s) {
        int n = s.size();
        // 1. DP Phase (The "MCM-style" Precomputation)
        // dp[i][j] will be true if s[i...j] is a palindrome
        vector<vector<bool>> dp(n, vector<bool>(n, false));
        for (int i = n - 1; i >= 0; i--) {
            for (int j = i; j < n; j++) {
                if (s[i] == s[j]) {
                    // If length is 1 or 2, it's a palindrome.
                    // Otherwise, check the inner substring (dp[i+1][j-1])
                    if (j - i < 2 || dp[i + 1][j - 1]) {
                        dp[i][j] = true;
                    }
                }
            }
        }

        // 2. Backtracking Phase
        vector<vector<string>> res;
        vector<string> path;
        dfs(0, s, path, res, dp);
        return res;
    }

    void dfs(int index, string &s, vector<string> &path, 
             vector<vector<string>> &res, vector<vector<bool>> &dp) {
        if (index == s.size()) {
            res.push_back(path);
            return;
        }
        
        for (int i = index; i < s.size(); ++i) {
            // OPTIMIZATION: O(1) Check instead of O(N) loop
            if (dp[index][i]) { 
                path.push_back(s.substr(index, i - index + 1));
                dfs(i + 1, s, path, res, dp);
                path.pop_back();
            }
        }
    }
};
```

## Detailed Dry Runs

### Dry run 1 (backtracking): "aabaa"

![3b tree](svgs/3b_tree.svg)

### Dry run 2: the palindrome table for "aabaa"

![3c table](svgs/3c_table.svg)

## Edge Cases

![3edge cases](svgs/3edge_cases.svg)

## Time and Space Complexity

![3t tc](svgs/3t_tc.svg)

---

# Q4. Longest Palindromic Substring (LeetCode 5)  +  count palindromic substrings

Link--> https://leetcode.com/problems/longest-palindromic-substring/

## Question

Given a string `s`, return the longest palindromic substring in `s`.

### Examples

```text
Input:  s = "babad"
Output: "bab"
Explanation: "aba" is also a valid answer.

Input:  s = "cbbd"
Output: "bb"
```

### Constraints

- `1 <= s.length <= 1000`
- `s` consists of only digits and English letters.

## Explanation

### One table, four answers

![4c uses](svgs/4c_uses.svg)

## Code 1: expand around center (Java, O(1) space)

```java
class Solution {
    public String longestPalindrome(String s) {
        if(s.length()==0) return "";
        if(s.length()==1) return s;
        int start=0;
        int end=0;
        for(int i=0;i<s.length();i++){
            int l1=expand(s,i,i);
            int l2=expand(s,i,i+1);
            int len=Math.max(l1,l2);
            if(len>end-start){
                start=i-(len-1)/2;
                end=i+len/2;
            }
        }
        return s.substring(start,end+1);
    }
    public int expand(String s,int L,int R){
        int l=L;
        int r=R;
        while(l>=0&&r<s.length()&&s.charAt(l)==s.charAt(r)){
            l--;
            r++;
        }
        return r-l-1;
    }
}
```

## Code 2: gap DP (Java), also counts all palindromic substrings

```java
class Solution {
    public String longestPalindrome(String str) {
        int n = str.length();
        int[][] dp = new int[n][n];
        int len = 0;
        int si = 0;
        int count = 0;
        for (int gap = 0; gap < n; gap++) {
            for (int i = 0, j = gap; j < n; i++, j++) {
                if (gap == 0)
                    dp[i][j] = 1;
                else if (gap == 1)
                    dp[i][j] = str.charAt(i) == str.charAt(j) ? 2 : 0;
                else
                    dp[i][j] = str.charAt(i) == str.charAt(j) && dp[i + 1][j - 1] != 0 ? dp[i + 1][j - 1] + 2 : 0;

                if (dp[i][j] > len) {
                    len = dp[i][j];
                    si = i;
                }

                if (dp[i][j] != 0)
                    count++;
            }
        }

        return str.substring(si, si + len);
    }
}
```

## Detailed Dry Runs

### Dry run 1 (gap DP): "abbaeae"

![4a dp](svgs/4a_dp.svg)

### Dry run 2 (expand around center): "abbaeae"

![4b expand](svgs/4b_expand.svg)

## Edge Cases

![4edge cases](svgs/4edge_cases.svg)

## Time and Space Complexity

![4t tc](svgs/4t_tc.svg)

---

# Q5. Palindrome Partitioning II (LeetCode 132)

Link--> https://leetcode.com/problems/palindrome-partitioning-ii/

## Question

Given a string `s`, partition `s` such that every substring of the partition is a palindrome.

Return the **minimum** cuts needed for a palindrome partitioning of `s`.

### Examples

```text
Input:  s = "aab"
Output: 1
Explanation: the palindrome partitioning ["aa","b"] could be produced using 1 cut.

Input:  s = "a"
Output: 0

Input:  s = "ab"
Output: 1
```

### Constraints

- `1 <= s.length <= 2000`
- `s` consists of lowercase English letters only.

## Explanation

### Why not MCM-style dp[i][j] here?

![5b why](svgs/5b_why.svg)

## Code (Java): palindrome table + 1D cuts dp

```java
class Solution {
    public int minCut(String s) {
        int n = s.length();
        // 1. isPal[i][j]: is s[i..j] a palindrome?  (gap method, O(n^2))
        boolean[][] isPal = new boolean[n][n];
        for (int gap = 0; gap < n; gap++) {
            for (int i = 0, j = gap; j < n; i++, j++) {
                if (gap == 0) isPal[i][j] = true;
                else if (gap == 1) isPal[i][j] = s.charAt(i) == s.charAt(j);
                else isPal[i][j] = s.charAt(i) == s.charAt(j) && isPal[i + 1][j - 1];
            }
        }
        // 2. cuts[j]: minimum cuts for the prefix s[0..j]
        int[] cuts = new int[n];
        for (int j = 0; j < n; j++) {
            if (isPal[0][j]) {            // the whole prefix is one palindrome
                cuts[j] = 0;
                continue;
            }
            cuts[j] = j;                  // worst case: cut before every char
            for (int i = 1; i <= j; i++) {
                if (isPal[i][j])          // last piece s[i..j], cut just before i
                    cuts[j] = Math.min(cuts[j], cuts[i - 1] + 1);
            }
        }
        return cuts[n - 1];
    }
}
```

## Detailed Dry Runs

### Dry run: "aabbc"  (cuts array)

![5a dry](svgs/5a_dry.svg)

## Edge Cases

![5edge cases](svgs/5edge_cases.svg)

## Time and Space Complexity

![5t tc](svgs/5t_tc.svg)

---

# Handwritten pages

![alt text](<011cut set 1(mcm)_240423_102712.jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(1).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(2).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(3).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(4).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(5).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(6).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(7).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(8).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(9).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(10).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(11).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(12).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(13).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(14).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(15).jpg>) ![alt text](<011cut set 1(mcm)_240423_102712(16).jpg>)
