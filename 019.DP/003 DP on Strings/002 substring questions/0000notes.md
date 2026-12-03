# Q1. Uncrossed Lines (LeetCode 1035)

Link--> https://leetcode.com/problems/uncrossed-lines/

## Question

You are given two integer arrays `nums1` and `nums2`, written on two separate horizontal lines. You may draw a straight line connecting `nums1[i]` and `nums2[j]` such that `nums1[i] == nums2[j]` and the line does not intersect any other connecting line (not even at the endpoints: each number belongs to at most one line). Return the **maximum number of connecting lines** you can draw.

```text
Input:  nums1 = [1,4,2], nums2 = [1,2,4]
Output: 2
Explanation: the line 4 — 4 and the line 2 — 2 would cross, so only 2 lines.

Input:  nums1 = [2,5,1,2,5], nums2 = [10,5,2,1,5,2]
Output: 3

Input:  nums1 = [1,3,7,1,7,5], nums2 = [1,9,2,5,1]
Output: 2
```

### Constraints

- `1 <= nums1.length, nums2.length <= 500`
- `1 <= nums1[i], nums2[j] <= 2000`

## Explanation

Lines that do not cross join equal numbers in the **same order** on both arrays, which is exactly a common subsequence. So the answer is the LCS of the two arrays.

- Equal last numbers: draw the line, `1 + f(n-1, m-1)`.
- Not equal: drop the last number of one array, `max(f(n-1, m), f(n, m-1))`.
- Base case: an empty array, 0 lines.

#### Why it is LCS

![u1 idea](svgs/u1_idea.svg)

## Approach 1: Memoization

```java
class Solution {
    public int  maxUncrossesLines_memo(int[]arr1,int[]arr2,int n,int m,int[][]dp){
        if(n==0||m==0)
            return dp[n][m]=0;
        if(dp[n][m]!=-1) return dp[n][m];
        if(arr1[n-1]==arr2[m-1]){
            return dp[n][m]=maxUncrossesLines_memo(arr1,arr2,n-1,m-1,dp)+1;
        }
        else{
            int a1=maxUncrossesLines_memo(arr1,arr2,n-1,m,dp);
            int a2=maxUncrossesLines_memo(arr1,arr2,n,m-1,dp);
            return dp[n][m]=Math.max(a1,a2);
        }
    }
    public int maxUncrossedLines(int[] arr1, int[] arr2) {
        int n=arr1.length;
        int m=arr2.length;
        int[][]dp=new int[n+1][m+1];
        for(int[] d:dp){
            Arrays.fill(d,-1);
        }
        return maxUncrossesLines_memo(arr1,arr2,n,m,dp);
    }
}
```

#### Memoization dry run: [1, 4, 2] and [1, 2, 4]

![u2 memo](svgs/u2_memo.svg)

## Approach 2: Tabulation

The memo table is filled row by row, so a simple double loop works.

```java
class Solution {
    public int  maxUncrossesLines_tabu(int[]arr1,int[]arr2,int N,int M,int[][]dp){
        for(int n=0;n<=N;n++){
            for(int m=0;m<=M;m++){
                if(n==0||m==0){
                    dp[n][m]=0;
                    continue;
                }

                if(arr1[n-1]==arr2[m-1])
                    dp[n][m]=dp[n-1][m-1]+1;

                else
                    dp[n][m]=Math.max(dp[n-1][m],dp[n][m-1]);
            }
        }
        return dp[N][M];
    }
    public int maxUncrossedLines(int[] arr1, int[] arr2) {
        int n=arr1.length;
        int m=arr2.length;
        int[][]dp=new int[n+1][m+1];
        for(int[] d:dp){
            Arrays.fill(d,-1);
        }
        int res= maxUncrossesLines_tabu(arr1,arr2,n,m,dp);

        return res;
    }
}
```

#### Tabulation dry run: [2, 5, 1, 2, 5] and [10, 5, 2, 1, 5, 2]

![u3 tab](svgs/u3_tab.svg)

## Time and space complexity

#### Time and space complexity

![u4 tc](svgs/u4_tc.svg)

## Edge cases

![u edge cases](svgs/uedge_cases.svg)

---

# Q2. Print all index sets of a subsequence

## Question

Given strings `s1 = "geeksforgeeks"` and `s2 = "gks"`, print every set of indexes of `s1` at which `s2` appears as a subsequence.

```text
Output (indexes are collected from the back):
[12, 11, 8]
[12, 11, 0]
[12, 3, 0]
[4, 3, 0]
```

## Explanation

Compare the last characters `s1[n-1]` and `s2[m-1]`:

- **Equal:** this index can be used, so add `n-1` and go to `(n-1, m-1)`. But `s2` can also appear somewhere else in `s1` without this index, so after coming back also try `(n-1, m)`.
- **Not equal:** skip `s1[n-1]`, go to `(n-1, m)`.
- **Base case:** `n == 0` or `m == 0`. Print only if all of `s2` was matched.

### First try: the result kept in a String

```java
public class Main {
    public static void printIndexes(String s1,String s2,int n,int m,String res){
        if(n==0||m==0){
            System.out.println(res+" ]");
            return;
        }
        if(s1.charAt(n-1)==s2.charAt(m-1)){
            int ind=n-1;
            printIndexes(s1,s2,n-1,m-1,res+" "+ind+",");
            printIndexes(s1,s2,n-1,m,res);
        }
        else printIndexes(s1,s2,n-1,m,res);

    }

    public static void main(String[] args) {
        String s1="geeksforgeeks";
        String s2="gks";
        int n=s1.length();
        int m=s2.length();
        printIndexes(s1,s2,n,m,"[");

    }
}
```

#### Why the String version prints too much

![p2 string](svgs/p2_string.svg)

### Correct code: ArrayList with backtracking

```java
import java.util.*;

public class Main {
    public static void printIndexes(String s1,String s2,int n,int m,ArrayList<Integer> al){
        if(n==0||m==0){
            if(al.size()==s2.length())
                System.out.println(al);
            return;
        }
        if(s1.charAt(n-1)==s2.charAt(m-1)){
            al.add(n-1);
            printIndexes(s1,s2,n-1,m-1,al);
            al.remove(al.size()-1);
            printIndexes(s1,s2,n-1,m,al);
        }
        else printIndexes(s1,s2,n-1,m,al);

    }

    public static void main(String[] args) {
        String s1="geeksforgeeks";
        String s2="gks";
        int n=s1.length();
        int m=s2.length();
        ArrayList<Integer> al = new ArrayList<Integer>();
        printIndexes(s1,s2,n,m,al);

    }
}
```

#### Dry run: indexes of "gks" in "geeksforgeeks" (ArrayList code)

![p1 dry](svgs/p1_dry.svg)

## Time and space complexity

#### Time and space complexity

![p3 tc](svgs/p3_tc.svg)

## Edge cases

![p edge cases](svgs/pedge_cases.svg)

---

# Q3. Distinct Subsequences (LeetCode 115)

Link--> https://leetcode.com/problems/distinct-subsequences/

## Question

Given two strings `s` and `t`, return the number of distinct subsequences of `s` which equal `t`. The answer fits in a 32-bit signed integer.

```text
Input:  s = "rabbbit", t = "rabbit"
Output: 3
Explanation: there are 3 ways to choose two of the three b's.

Input:  s = "babgbag", t = "bag"
Output: 5
```

### Constraints

- `1 <= s.length, t.length <= 1000`
- `s` and `t` consist of English letters.

## Explanation

- `s[n-1] == t[m-1]`: **use** it (`f(n-1, m-1)`) **or skip** it (`f(n-1, m)`), and add both counts.
- Not equal: it can only be skipped, `f(n-1, m)`.
- `m == 0`: `t` is fully matched, 1 way. `n == 0` (and `m > 0`): 0 ways. The order of these two checks matters.

#### What we count

![n1 idea](svgs/n1_idea.svg)

#### Why "m == 0" must be checked before "n == 0"

![n2 base](svgs/n2_base.svg)

## Approach 1: Memoization

```java
class Solution {
  int MOD=1000000007;
  public int numDistinct_memo(String s1, String s2, int n, int m, int[][] dp) {
    if (m == 0) {
      return dp[n][m] = 1;
    }
    if (n == 0) {
      return dp[n][m] = 0;
    }
    if (dp[n][m] != -1) return dp[n][m];
    if (s1.charAt(n - 1) == s2.charAt(m - 1)) {

      int a1 = numDistinct_memo(s1, s2, n - 1, m - 1, dp);
      int a2 = numDistinct_memo(s1, s2, n - 1, m, dp);
      return dp[n][m] = (a1 + a2)%MOD;
    } else return dp[n][m] = numDistinct_memo(s1, s2, n - 1, m, dp);
  }

  public int distinctSubsequences(String s1, String s2) {
    int n = s1.length();
    int m = s2.length();
    int[][] dp = new int[n + 1][m + 1];
    for (int[] d : dp) {
      Arrays.fill(d, -1);
    }

    int res = numDistinct_memo(s1, s2, n, m, dp);
    return res;
  }
}

```

#### Memoization dry run: s = "babgbag", t = "bag"

![n3 memo](svgs/n3_memo.svg)

## Approach 2: Tabulation

The table is filled row by row (no gap method needed): `dp[n][m]` reads only row `n-1`.

```java
class Solution {
    int MOD=1000000007;
  public int numDistinct_memo(String s1, String s2, int N, int M, int[][] dp) {
    for (int n = 0; n <= N; n++) {
      for (int m = 0; m <= M; m++) {
        if (m == 0) {
          dp[n][m] = 1;
          continue;
        }
        if (n == 0) {
          dp[n][m] = 0;
          continue;
        }

        if (s1.charAt(n - 1) == s2.charAt(m - 1)) {

          int a1 = dp[n - 1][m - 1];
          int a2 = dp[n - 1][m];
          dp[n][m] = (a1 + a2)%MOD;
        } else dp[n][m] = dp[n - 1][m];
      }
    }
    return dp[N][M];
  }

  public int distinctSubsequences(String s1, String s2) {
    int n = s1.length();
    int m = s2.length();
    int[][] dp = new int[n + 1][m + 1];
    for (int[] d : dp) {
      Arrays.fill(d, -1);
    }

    int res = numDistinct_memo(s1, s2, n, m, dp);

    return res;
  }
}

```

#### Tabulation dry run: s = "babgbag", t = "bag"

![n4 tab](svgs/n4_tab.svg)

## Time and space complexity

#### Time and space complexity

![n5 tc](svgs/n5_tc.svg)

## Edge cases

![n edge cases](svgs/nedge_cases.svg)

---

# Q4. Longest Palindromic Substring (LeetCode 5)

Link--> https://leetcode.com/problems/longest-palindromic-substring/

## Question

Given a string `s`, return the longest palindromic **substring** in `s`.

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

## Approach 1: Gap DP

A substring cannot skip characters, so a window `s[i..j]` is a palindrome only if `s[i] == s[j]` **and** the inner window `s[i+1..j-1]` is a palindrome. Store its length in `dp[i][j]` (0 = not a palindrome) and fill by gap. The answer can be in any cell, so keep the maximum while filling.

### Length only (Java)

```java
public int longestPlaindromicSubstring(String s) {
    int n = s.length(), ans = 0;
    int[][] dp = new int[n][n];
    for (int gap = 0; gap < n; gap++) {
        for (int i = 0, j = gap; j < n; i++, j++) {
            if (gap == 0)
                dp[i][j] = 1;
            else if (gap == 1 && s.charAt(i) == s.charAt(j))
                dp[i][j] = 2;
            else
                dp[i][j] = s.charAt(i) == s.charAt(j) && dp[i + 1][j - 1] > 0 ? dp[i + 1][j - 1] + 2 : 0;

            ans = Math.max(ans, dp[i][j]);
        }
    }

    return ans;
}
```

### Return the substring (C++): remember the start `si`

```cpp
class Solution {

public:
    string longestPalindrome(string s) {
        int n = s.length();
        int dp[n][n];
        int len = 0;
        int si = 0;
        int count = 0;
        for (int gap = 0; gap < n; gap++) {
            for (int i = 0, j = gap; j < n; i++, j++) {
                if (gap == 0)
                    dp[i][j] = 1;
                else if (gap == 1)
                    dp[i][j] = s[i] == s[j] ? 2 : 0;
                else
                    dp[i][j] = s[i] == s[j] && dp[i + 1][j - 1] != 0
                                   ? dp[i + 1][j - 1] + 2
                                   : 0;

                if (dp[i][j] > len) {
                    len = dp[i][j];
                    si = i;
                }
            }
        }

        return s.substr(si, len);
    }
};
```

#### Gap DP dry run: s = "abacab"

![l1 gap](svgs/l1_gap.svg)

## Approach 2: Expand around center (O(1) space)

Every palindrome has a center: one character (odd length) or the gap between two characters (even length). For each `i`, expand from `(i, i)` and from `(i, i+1)` while the ends match.

```java
class Solution {
    public int expand(String s,int L,int R){
        int l=L;
        int r=R;
        while(l>=0&&r<s.length()&&s.charAt(l)==s.charAt(r)){
            l--;
            r++;
        }
        return r-l-1;
    }
   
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
}
```

### The expand function

When the loop stops, `l` and `r` have gone one step too far, so the palindrome is `[l+1, r-1]` and its length is `(r-1) - (l+1) + 1 = r - l - 1`. Starting from `(i, i)` it grows 1 → 3 → 5 (always odd); from `(i, i+1)` it grows 0 or 2 → 4 → 6 (always even). If `s[i] != s[i+1]`, it returns `(i+1) - i - 1 = 0`.

```java
public int expand(String s, int L, int R) {
    int l = L;
    int r = R;

    while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) {
        l--;    // expand left
        r++;    // expand right
    }

    return r - l - 1;   // length of palindrome found
}
```

#### Expand around center: odd "racecar", even "abba"

![l2 expand](svgs/l2_expand.svg)

#### Full expand-around-center run on "babad"

![l3 center](svgs/l3_center.svg)

### Why start = i - (len-1)/2 and end = i + len/2

For an even palindrome, `i` is the **left** of the two centers, so the right side has one more character. For an odd one, `(len-1)/2 == len/2`, so the same two formulas work for both.

```java
if (len > end - start) {
    start = i - (len - 1) / 2;
    end   = i + len / 2;
}
```

#### Why start = i - (len-1)/2 and end = i + len/2

![l4 formula](svgs/l4_formula.svg)

### C++ version

```cpp
class Solution {
    int expand(string& s, int l, int r) {
        while (l >= 0 && r < s.size() && s[l] == s[r]) {
            l--;
            r++;
        }
        return r - l - 1;
    }

public:
    string longestPalindrome(string s) {
        if (s.size() == 0) return "";
        if (s.size() == 1) return s;

        int start = 0, end = 0;

        for (int i = 0; i < s.size(); i++) {
            int l1 = expand(s, i, i);       // odd length
            int l2 = expand(s, i, i + 1);   // even length
            int len = max(l1, l2);

            if (len > end - start) {
                start = i - (len - 1) / 2;
                end   = i + len / 2;
            }
        }

        return s.substr(start, end - start + 1);
    }
};
```

### One difference from Java

```java
// Java
s.substring(start, end + 1)   // end+1 because exclusive
```

```cpp
// C++
s.substr(start, end - start + 1)
//              ↑ second param is LENGTH not end index
```

Java `substring(start, end)` takes an exclusive end index; C++ `substr(start, length)` takes a length, so `length = end - start + 1`. In C++ the string is passed as `string&` so it is not copied on every `expand` call.

## Time and space complexity

#### Time and space complexity

![l5 tc](svgs/l5_tc.svg)

## Edge cases

![l edge cases](svgs/ledge_cases.svg)

---

# Q5. Longest Common Substring

Link--> https://www.geeksforgeeks.org/problems/longest-common-substring1452/1

## Question

Given two strings, find the length of the longest **common substring** (contiguous).

```text
Input:  S1 = "ABCDGH", S2 = "ACDGHR"
Output: 4
Explanation: the longest common substring is "CDGH".

Input:  S1 = "ABC", S2 = "ACB"
Output: 1
Explanation: "A", "B" and "C" all have length 1.
```

### Constraints

- `1 <= |S1|, |S2| <= 1000`
- Expected time O(n × m), expected auxiliary space O(n × m).

## Explanation

`dp[i][j]` = length of the common substring that **ends** at `s1[i-1]` and `s2[j-1]`. Equal characters extend the diagonal: `1 + dp[i-1][j-1]`. A mismatch breaks the substring, so the cell stays 0 (no `max` like in LCS). The answer is the largest cell, not `dp[n][m]`.

## Code (C++)

```cpp
class Solution{
    int func(string& s1, string& s2, int N, int M, vector<vector<int>>& dp) {
    int mxlen=0;

    for(int ind1=1;ind1<=N;ind1++){
      for(int ind2=1;ind2<=M;ind2++){
          if(s1[ind1-1]==s2[ind2-1]){
             dp[ind1][ind2]=1+dp[ind1-1][ind2 -1];
             mxlen=max(mxlen,dp[ind1][ind2]);
             }
      
      }
    }
      return mxlen;
   }
    public: 
    int longestCommonSubstr (string str1, string str2){
        int n = str1.size();
        int m = str2.size();

        vector<vector<int>> dp(n+1, vector<int>(m+1,0));
        //Return the result
        return func(str1, str2, n , m, dp);  
    }
};

```

## Code (Java) with the ending index

The `else` is not written because a Java `int[][]` starts filled with 0. `endingIndex` remembers where the best substring ends, so the string itself can be returned:

```java
class Solution{
    int longestCommonSubstr(String X, String Y, int m, int n){
        int maxlen = 0;
        int endingIndex = m;

        int[][] dp = new int[m + 1][n + 1];
        for (int i = 1; i <= m; i++)
        {
            for (int j = 1; j <= n; j++)
            {
                if (X.charAt(i - 1) == Y.charAt(j - 1))
                {
                    dp[i][j] = dp[i - 1][j - 1] + 1;
                    if (dp[i][j] > maxlen)
                    {
                        maxlen = dp[i][j];
                        endingIndex = i;
                    }
                }
            }
        }

        return maxlen;
    }
}
```

```java
// return longest common substring having length `maxlen`
return X.substring(endingIndex - maxlen, endingIndex);
```

#### Tabulation dry run: "ABCDGH" and "ACDGHR"

![c1 tab](svgs/c1_tab.svg)

## Compare with Longest Common Subsequence

The substring code is the LCS code with the `else` removed, the loops starting from 1, and the answer taken as the maximum cell (it is not in `dp[n][m]`).

```cpp
class Solution {
   int func(string& s1, string& s2, int N, int M, vector<vector<int>>& dp) {

    for(int ind1=0;ind1<=N;ind1++){
      for(int ind2=0;ind2<=M;ind2++){
          if(ind1==0||ind2==0){
            dp[ind1][ind2]=0;
            continue;
          }
          if(s1[ind1-1]==s2[ind2-1]) dp[ind1][ind2]=1+dp[ind1-1][ind2 -1];
          else dp[ind1][ind2]=max(dp[ind1][ ind2 -1],dp[ ind1-1][ ind2]);
      }
    }
      return dp[N][M];
   }
  public:
    int lcs(string str1, string str2) {
        int n = str1.size();
        int m = str2.size();

        vector<vector<int>> dp(n+1, vector<int>(m+1, -1));
        //Return the result
        return func(str1, str2, n , m, dp);
    }
};

```

#### LCS (subsequence) vs longest common SUBSTRING

![c2 vs](svgs/c2_vs.svg)

## Time and space complexity

#### Time and space complexity

![c3 tc](svgs/c3_tc.svg)

## Edge cases

![c edge cases](svgs/cedge_cases.svg)

---

# Q6. Count subsequences of type a^i b^j c^k

Link--> https://www.geeksforgeeks.org/problems/count-subsequences-of-type-ai-bj-ck4425/1

## Question

Given a string `S`, count the subsequences of the form `a^i b^j c^k` with `i >= 1`, `j >= 1`, `k >= 1`. Two subsequences are different if their sets of indexes are different. Return the answer modulo `10^9 + 7`.

```text
Input:  S = "abbc"
Output: 3
Explanation: abc, abc and abbc.

Input:  S = "abcabc"
Output: 7
Explanation: abc, abc, abbc, aabc, abcc, abc and abc.
```

### Constraints

- `1 <= |S| <= 10^5`
- Expected time O(|S|), expected auxiliary space O(1).

## What the question asks

A **subsequence** keeps the order of the characters but may skip some. A valid one must be some `a`s, then some `b`s, then some `c`s, with at least one of each (`abc`, `aabc`, `abbc`, `abcc`, ...). Two subsequences that spell the same string but use **different indexes** are counted separately.

#### What the question asks: S = "abbc"

![a0 asks](svgs/a0_asks.svg)

#### What the question asks: S = "abcabc"

![a0 asks2](svgs/a0_asks2.svg)

## Explanation

Not a table DP, but the same thinking. Keep three counts: `a` = subsequences `a+`, `b` = `a+b+`, `c` = `a+b+c+` seen so far. A new character can be skipped, added to every subsequence of its own kind, or start one / follow the previous kind.

#### Each new character: skip, extend, or start

![a2 why](svgs/a2_why.svg)

## Code

```java
public int fun(String s) {
    int aCount = 0, bCount = 0, cCount = 0;

    for (int i = 0; i < s.length(); i++) {
        char ch = s.charAt(i);
        if (ch == 'a') {
            aCount = aCount + (1 + aCount);
        } else if (ch == 'b') {
            bCount = bCount + (aCount + bCount);
        } else {
            cCount = cCount + (bCount + cCount);
        }
    }

    return cCount;
}
```

With `long` and modulo (submitted):

```java
class Solution
{
    public int fun(String s)
    {
        long a=0;
        long b=0;
        long c=0;
        int mod=(int)1e9+7;
        for(int i=0;i<s.length();i++){
            if(s.charAt(i)=='a')
                a=(a+a+1)%mod;
            else if(s.charAt(i)=='b')
                b=(b+b+a)%mod;
            else
                c=(c+c+b)%mod;
        }
        return (int)c;
    }
}
```

#### Dry run: s = "abcabc"

![a1 dry](svgs/a1_dry.svg)

## Time and space complexity

#### Time and space complexity

![a3 tc](svgs/a3_tc.svg)

## Edge cases

![a edge cases](svgs/aedge_cases.svg)

---

# Q7. Shortest Common Supersequence (LeetCode 1092)

Link--> https://leetcode.com/problems/shortest-common-supersequence/

Given two strings `str1` and `str2`, return the shortest string that has both `str1` and `str2` as **subsequences**. If there are multiple valid strings, return **any** of them.

A string `s` is a **subsequence** of string `t` if deleting some number of characters from `t` (possibly `0`) results in the string `s`.

### Example 1:

**Input:** str1 = "abac", str2 = "cab"  
**Output:** "cabac"  
**Explanation:** `str1` = "abac" is a subsequence of "cabac" because we can delete the first "c".  
`str2` = "cab" is a subsequence of "cabac" because we can delete the last "ac".  
The answer provided is the shortest such string that satisfies these properties.

### Example 2:

**Input:** str1 = "aaaaaaaa", str2 = "aaaaaaaa"  
**Output:** "aaaaaaaa"  

### Constraints:

* `1 <= str1.length, str2.length <= 1000`
* `str1` and `str2` consist of lowercase English letters.

## Explanation

Build the LCS table, then walk back from `dp[n][m]`. A common character (diagonal) is written once; otherwise take the character from the side that keeps the larger LCS. Add what is left of either string at the end, then reverse.

## Code

```cpp
class Solution{
public:
    //Function to fund the shortest common supersequence
    string shortestCommonSupersequence(string str1, string str2) {
        int n = str1.size();
        int m = str2.size();

        // Create a DP table with dimensions (n+1) x (m+1) initialized to 0
        vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));

        // Initialize the first row and column of the DP table
        for (int i = 0; i <= n; i++) {
            dp[i][0] = 0;
        }
        for (int i = 0; i <= m; i++) {
            dp[0][i] = 0;
        }

        // Fill the DP table
        for (int ind1 = 1; ind1 <= n; ind1++) {
            for (int ind2 = 1; ind2 <= m; ind2++) {
                if (str1[ind1 - 1] == str2[ind2 - 1])
                    dp[ind1][ind2] = 1 + dp[ind1 - 1][ind2 - 1]; 
                else
                    dp[ind1][ind2] = max(dp[ind1 - 1][ind2], dp[ind1][ind2 - 1]); 
            }
        }

        // Reconstruct the shortest supersequence from the DP table
        int len = dp[n][m];
        int i = n;
        int j = m;

        int index = len - 1;
        string ans = "";

        // Build the shortest supersequence by backtracking
        while (i > 0 && j > 0) {
            if (str1[i - 1] == str2[j - 1]) {
                ans += str1[i - 1]; 
                index--;
                i--;
                j--;
            } else if (dp[i - 1][j] > dp[i][j - 1]) {
                ans += str1[i - 1]; 
                i--;
            } else {
                ans += str2[j - 1]; 
                j--;
            }
        }

        // Add remaining characters from str1 or str2
        while (i > 0) {
            ans += str1[i - 1];
            i--;
        }
        while (j > 0) {
            ans += str2[j - 1];
            j--;
        }

        // Reverse the result since we built it backwards
        reverse(ans.begin(), ans.end());
        return ans;
    }
};
```

#### Step 1: LCS table for "abac" and "cab"

![s1 tab](svgs/s1_tab.svg)

#### Step 2: walk back through dp and build the answer

![s2 back](svgs/s2_back.svg)

## Length only

If only the length is needed: `s1.size() + s2.size() - lcs[s1.size()][s2.size()]`.

#### Length only:  n + m - LCS

![s3 len](svgs/s3_len.svg)

## Time and space complexity

#### Time and space complexity

![s4 tc](svgs/s4_tc.svg)

## Edge cases

![s edge cases](svgs/sedge_cases.svg)

