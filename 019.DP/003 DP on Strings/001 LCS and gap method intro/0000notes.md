# The Gap Method (Interval DP)

## What it is

In **interval DP** the state `dp[i][j]` is the answer for the **window** `s[i..j]` of **one** string or array (`i` = start, `j` = end). A window can only be solved after the smaller windows inside it are solved.

The **gap method** fills the table in order of window size: `gap = j - i = 0` (length 1, the main diagonal), then `gap = 1` (length 2), then `gap = 2`, and so on until `gap = n - 1`, the top-right cell `dp[0][n-1]`, which is the answer.

| Gap | Window length | Windows (i to j) |
| :--- | :--- | :--- |
| **0** | 1 character | `[0,0], [1,1], [2,2]` |
| **1** | 2 characters | `[0,1], [1,2], [2,3]` |
| **2** | 3 characters | `[0,2], [1,3], [2,4]` |

#### Gap method: fill diagonal by diagonal (cell = the window s[i..j])

![a1 gap fill](svgs/a1_gap_fill.svg)

## Why not the normal row-by-row order?

A window `[i, j]` needs smaller windows such as `[i+1, j-1]`, `[i+1, j]` and `[i, j-1]`. They are in rows **below** row `i`, so filling row 0 first reads cells that are not ready yet.

#### Why row 0 first does NOT work here

![a2 row fails](svgs/a2_row_fails.svg)

## How to decide from the memoized code

Turn every recursive call of the memo function into an arrow on the dp grid. The fill order must compute the start of every arrow before its end. If every call makes the **window shorter**, filling by window length (gap) is always correct.

#### How to decide from the memo code: draw the calls as arrows

![a3 decide](svgs/a3_decide.svg)

#### Checklist: read the memoized code, then pick the fill order

![a4 checklist](svgs/a4_checklist.svg)

### Typical gap-method problems

- **Palindromes:** longest palindromic subsequence / substring, minimum insertions to make a palindrome (depend on `[i+1, j-1]`).
- **Games taking from either end:** Predict the Winner, Stone Game (depend on `[i+1, j]` and `[i, j-1]`).
- **Split at k:** Matrix Chain Multiplication, Burst Balloons, Optimal BST (depend on `[i, k]` and `[k+1, j]`).

> Filling rows from the bottom (`i = n-1` down to `0`, `j` from `i` up) also works for these problems, because the arrows only point down and left. The gap order works for every interval recurrence and matches "smaller window first", so it is the standard choice.

### Gap loop template

```cpp
for (int gap = 0; gap < n; gap++) {             // Gap size increases (0, 1, 2...)
    for (int i = 0, j = gap; j < n; i++, j++) { // Slide the window of size 'gap'
        if (gap == 0) {
            dp[i][j] = ...; // Base case: ranges of length 1
        } else {
            // Logic using already computed inner states:
            // dp[i+1][j], dp[i][j-1], or dp[i+1][j-1]
        }
    }
}
```

---

# Q1. Longest Palindromic Subsequence (LeetCode 516)

Link--> https://leetcode.com/problems/longest-palindromic-subsequence/

## Question

Given a string `s`, find the length of the longest **palindromic subsequence** in `s`. A subsequence keeps the order of characters but may skip some.

```text
Input:  s = "bbbab"
Output: 4
Explanation: one possible longest palindromic subsequence is "bbbb".

Input:  s = "cbbd"
Output: 2
Explanation: one possible longest palindromic subsequence is "bb".
```

### Constraints

- `1 <= s.length <= 1000`
- `s` consists only of lowercase English letters.

## Explanation

#### The two cases of LPS on the window s[i..j]

![b1 idea](svgs/b1_idea.svg)

## Approach 1: Recursion

The plain recursion is the memo code below **without the dp lines**: `lps(i, j)` calls `lps(i+1, j-1)` on a match, else `lps(i+1, j)` and `lps(i, j-1)`.

#### Recursion tree: s = "abcd" (all mismatches = worst case)

![b2 tree](svgs/b2_tree.svg)

#### Recursion: time and space

![b3 rec tc](svgs/b3_rec_tc.svg)

## Approach 2: Memoization

### Java

```java

class Solution {
    public int lps(String s,int i,int j,int[][]dp){
        if(i>j||i==j){
            return dp[i][j]=(i>j)?0:1;
        }
        if(dp[i][j]!=0) return dp[i][j];
        if(s.charAt(i)==s.charAt(j))
            dp[i][j]=lps(s,i+1,j-1,dp)+2;
        else
            dp[i][j]=Math.max(lps(s,i+1,j,dp),lps(s,i,j-1,dp));
        
        return dp[i][j];
    }
    public int longestPalindromeSubseq(String s) {
        int n=s.length();
        int[][] dp=new int[n][n];
        return lps(s,0,n-1,dp);
    }
}

```

### C++

```cpp

class Solution{
  int lps(string s,int i,int j,vector<vector<int>> &dp){
        if(i>j||i==j){
            return dp[i][j]=(i>j)?0:1;
        }
        if(dp[i][j]!=-1) return dp[i][j];
        if(s[i]==s[j])
            dp[i][j]=lps(s,i+1,j-1,dp)+2;
        else
            dp[i][j]=max(lps(s,i+1,j,dp),lps(s,i,j-1,dp));
        
        return dp[i][j];
    }
  public: 
  int longestPalinSubseq(string s) {
             int n = s.size();

        vector<vector<int>> dp(n, vector<int>(n, -1));
        //Return the result
        return lps(s,0 , n-1, dp);      
    }
};

```

#### Memoized recursion tree: s = "abcd"

![b4 memo tree](svgs/b4_memo_tree.svg)

#### Memoization: how dp fills on s = "acbdab"

![b5 memo fill](svgs/b5_memo_fill.svg)

#### Memoization: time and space

![b6 memo tc](svgs/b6_memo_tc.svg)

## Approach 3: Tabulation (gap method)

The memo calls are `lps(i+1, j-1)`, `lps(i+1, j)`, `lps(i, j-1)`: every call is a shorter window of the same string, so we fill by gap.

```java

class Solution {
    public int longestPalindromeSubseq(String s) {
        int n = s.length();
        int[][] dp = new int[n][n];

        // g is the gap between i and j (distance)
        for (int g = 0; g < n; g++) {
            // i is start, j is end. j = i + g
            for (int i = 0, j = g; j < n; i++, j++) {
                
                // Base Case: Gap 0 (Length 1 string)
                if (g == 0) {
                    dp[i][j] = 1;
                } 
                // Base Case: Gap 1 (Length 2 string)
                else if (g == 1) {
                    dp[i][j] = (s.charAt(i) == s.charAt(j)) ? 2 : 1;
                } 
                // General Case: Substrings of length 3 or more
                else {
                    if (s.charAt(i) == s.charAt(j)) {
                        // Look at the inner substring: dp[i+1][j-1]
                        dp[i][j] = 2 + dp[i + 1][j - 1];
                    } else {
                        // Max of excluding either the first or last character
                        dp[i][j] = Math.max(dp[i + 1][j], dp[i][j - 1]);
                    }
                }
            }
        }
        // Result is for the full string: from index 0 to n-1
        return dp[0][n - 1];
    }
}
```

#### Tabulation (gap method) on s = "acbdab"

![b7 tab](svgs/b7_tab.svg)

#### Tabulation: time and space

![b8 tab tc](svgs/b8_tab_tc.svg)

## Edge cases

![b edge cases](svgs/bedge_cases.svg)

---

# Q2. Longest Common Subsequence (LeetCode 1143)

Link--> https://leetcode.com/problems/longest-common-subsequence/

## Question

Given two strings `text1` and `text2`, return the length of their longest **common subsequence**. If there is none, return 0.

```text
Input:  text1 = "abcde", text2 = "ace"
Output: 3
Explanation: the longest common subsequence is "ace".

Input:  text1 = "abc", text2 = "abc"
Output: 3

Input:  text1 = "abc", text2 = "def"
Output: 0
```

### Constraints

- `1 <= text1.length, text2.length <= 1000`
- Both strings consist only of lowercase English letters.

## Explanation

For the shifted table, `dp[i][j]` = LCS of the first `i` characters of `S1` and the first `j` characters of `S2`:

$$
dp[i][j] = 
\begin{cases} 
0 & \text{if } i=0 \text{ or } j=0 \\
1 + dp[i-1][j-1] & \text{if } S1[i-1] = S2[j-1] \\
\max(dp[i-1][j], dp[i][j-1]) & \text{if } S1[i-1] \neq S2[j-1] 
\end{cases}
$$

> **Note on Redundancy:** We do not include $dp[i-1][j-1]$ in the `max()` because $dp[i-1][j]$ and $dp[i][j-1]$ already consider that diagonal value in their own calculations.

#### LCS: compare the LAST characters

![c1 idea](svgs/c1_idea.svg)

## Approach 1: Recursion

The plain recursion is the memo code below without the dp lines.

#### Recursion tree: s1 = "abc", s2 = "db"

![c2 tree](svgs/c2_tree.svg)

#### Recursion: time and space

![c3 rec tc](svgs/c3_rec_tc.svg)

## Approach 2: Memoization

```cpp
class Solution {
   int func(string& s1, string& s2, int ind1, int ind2, vector<vector<int>>& dp) {

    if (ind1 < 0 || ind2 < 0) return 0;
    if (dp[ind1][ind2] != -1) return dp[ind1][ind2];
    if(s1[ind1]==s2[ind2]) 
      return dp[ind1][ind2]=1+func(s1, s2, ind1-1, ind2 -1, dp);
    else 
      return dp[ind1][ind2]=max(func(s1, s2, ind1, ind2 -1, dp),func(s1, s2, ind1-1, ind2, dp));
   }
  public:
    int lcs(string str1, string str2) {
        int n = str1.size();
        int m = str2.size();

        vector<vector<int>> dp(n, vector<int>(m, -1));
        //Return the result
        return func(str1, str2, n - 1, m - 1, dp);
    }
};

```

#### Memoization: how dp fills (s1 = "abcde", s2 = "ace")

![c4 memo fill](svgs/c4_memo_fill.svg)

#### Memoization: time and space

![c5 memo tc](svgs/c5_memo_tc.svg)

## Approach 3: Tabulation

### First try (wrong): same indices as the memo

This version reads `dp[ind1-1][ind2-1]` when `ind1` or `ind2` is 0, which is index -1: out of bounds.

```cpp
class Solution {
   int func(string& s1, string& s2, int Nm1, int Mm1, vector<vector<int>>& dp) {

    for(int ind1=0;ind1<=Nm1;ind1++){
      for(int ind2=0;ind2<=Mm1;ind2++){
          if(s1[ind1]==s2[ind2]) dp[ind1][ind2]=1+dp[ind1-1][ind2 -1];
          else dp[ind1][ind2]=max(dp[ind1][ ind2 -1],dp[ ind1-1][ ind2]);
      }
    }
      return dp[Nm1][Mm1];
   }
  public:
    int lcs(string str1, string str2) {
        int n = str1.size();
        int m = str2.size();

        vector<vector<int>> dp(n, vector<int>(m, -1));
        //Return the result
        return func(str1, str2, n - 1, m - 1, dp);
    }
};


```

#### Why the first tabulation breaks, and the index shift

![c6 wrong tab](svgs/c6_wrong_tab.svg)

### Correct version: dp of size (n+1) × (m+1)

Shift every index by one. Row 0 and column 0 stand for the empty string (value 0), so the `< 0` check of the recursion is not needed anymore. The calls `f(i-1, j-1)`, `f(i, j-1)`, `f(i-1, j)` work on prefixes of **two different strings**, so this is **not** gap method: fill row by row.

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

#### Tabulation (index shift) on s1 = "abcde", s2 = "ace"

![c7 tab](svgs/c7_tab.svg)

#### Tabulation: time and space

![c8 tab tc](svgs/c8_tab_tc.svg)

## Edge cases

![c edge cases](svgs/cedge_cases.svg)

---

# Q3. LCS of 3 Strings

Link--> https://www.geeksforgeeks.org/problems/lcs-of-three-strings0028/1

## Question

Given three strings `s1`, `s2` and `s3`, find the length of the longest subsequence that is common to **all three**.

```text
Input:  s1 = "geeks", s2 = "geeksfor", s3 = "geeksforgeeks"
Output: 5
Explanation: "geeks" is common to all three.

Input:  s1 = "abcd", s2 = "efgh", s3 = "ijkl"
Output: 0
```

### Constraints

- `1 <= s1.length, s2.length, s3.length <= 100`

## Code (tabulation)

Same as LCS, with one more index: a match needs all three characters equal (go diagonal in all three), otherwise drop one character from one of the strings.

```cpp
class Solution {
  public:
    int lcsOf3(string& s1, string& s2, string& s3) {
        int n = s1.size();
        int m = s2.size();
        int o = s3.size();

        // Create a 3D DP table initialized to 0
        // Size: (n+1) x (m+1) x (o+1)
        vector<vector<vector<int>>> dp(n + 1, vector<vector<int>>(m + 1, vector<int>(o + 1, 0)));

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                for (int k = 1; k <= o; k++) {
                    
                    if (s1[i-1] == s2[j-1] && s2[j-1] == s3[k-1]) {
                        dp[i][j][k] = 1 + dp[i-1][j-1][k-1];
                    } else {
                        // Take max of moving back in any one of the 3 directions
                        dp[i][j][k] = max({dp[i-1][j][k], 
                                           dp[i][j-1][k], 
                                           dp[i][j][k-1]});
                    }
                }
            }
        }
        return dp[n][m][o];
        
    }
};


```

## Dry run

#### Dry run: s1 = "abc", s2 = "ac", s3 = "bc" (one layer at a time)

![d1 dry](svgs/d1_dry.svg)

## Time and space complexity

#### Time and space complexity

![d2 tc](svgs/d2_tc.svg)

## Edge cases

![d edge cases](svgs/dedge_cases.svg)

---

# Q4. Edit Distance (LeetCode 72)

Link--> https://leetcode.com/problems/edit-distance/

## Question

Given two strings `word1` and `word2`, return the minimum number of operations to convert `word1` into `word2`. Allowed operations: **insert** a character, **delete** a character, **replace** a character.

```text
Input:  word1 = "horse", word2 = "ros"
Output: 3
Explanation: horse → rorse (replace h with r) → rose (remove r) → ros (remove e)

Input:  word1 = "intention", word2 = "execution"
Output: 5
```

### Constraints

- `0 <= word1.length, word2.length <= 500`
- Both strings consist of lowercase English letters.

## What edit distance means

The **edit distance** between two words is the **smallest number of single-character edits** needed to turn `word1` into `word2`. We only ever change `word1`; `word2` is the fixed target. Each edit costs 1:

- **Insert:** put one new character at any position. The word gets 1 longer (`"cat"` → `"cart"`).
- **Delete:** remove one character. The word gets 1 shorter (`"cart"` → `"cat"`).
- **Replace:** change one character into a different one. The length stays the same (`"cat"` → `"bat"`).

#### What insert, delete and replace do

![e0a ops](svgs/e0a_ops.svg)

Many sequences of edits reach `word2`. The edit distance is the shortest one:

#### Example: "horse" → "ros" step by step

![e0b horse](svgs/e0b_horse.svg)

#### Each operation = one neighbour cell in dp

The dp looks only at the **last characters** of the two prefixes. Each operation fixes the last position in a different way and leaves a smaller problem, which is a neighbour cell:

| Operation | What happens to the strings | Smaller problem left |
| :--- | :--- | :--- |
| match (last chars equal) | nothing to do | `dp[i-1][j-1]` (free) |
| replace | last char of `s1` becomes last char of `s2`, both are done | `dp[i-1][j-1] + 1` (diagonal) |
| delete | throw away the last char of `s1`, `s2` still needs all `j` chars | `dp[i-1][j] + 1` (up) |
| insert | add `s2`'s last char at the end of `s1`, that char of `s2` is done | `dp[i][j-1] + 1` (left) |

![e0c moves](svgs/e0c_moves.svg)

## Explanation

`dp[i][j]` = minimum operations to turn the first `i` chars of `s1` into the first `j` chars of `s2`. Row 0 = insert `j` characters, column 0 = delete `i` characters. On a match the cell copies the diagonal. On a mismatch it is `1 + min(diagonal (replace), up (delete), left (insert))`.

#### One cell in detail: replace, delete, insert

![e1 cell](svgs/e1_cell.svg)

## Code (tabulation)

```cpp
class Solution {
    int func(string& s1, string& s2, int N, int M, vector<vector<int>>& dp) {

    for(int ind1=0;ind1<=N;ind1++){
      for(int ind2=0;ind2<=M;ind2++){
          if(ind1==0||ind2==0){
            dp[ind1][ind2]=(ind1==0)?ind2:ind1;
            continue;
          }
          if(s1[ind1-1]==s2[ind2-1]) 
              dp[ind1][ind2]=dp[ind1-1][ind2 -1];
          else 
          dp[ind1][ind2]=1+min({dp[ind1][ ind2 -1],dp[ ind1-1][ ind2],dp[ind1-1][ind2 -1]});
      }
    }
      return dp[N][M];
   }
  public:
    int editDistance(string str1, string str2) {
        int n = str1.size();
        int m = str2.size();

        vector<vector<int>> dp(n+1, vector<int>(m+1, -1));
        //Return the result
        return func(str1, str2, n , m, dp);
    }
};


```

## Dry run

#### Tabulation dry run: "abcd" → "aec"

![e2 tab](svgs/e2_tab.svg)

## Time and space complexity

#### Time and space complexity

![e3 tc](svgs/e3_tc.svg)

## Edge cases

![e edge cases](svgs/eedge_cases.svg)

# Q5. One Edit Distance (LeetCode 161)

Link--> https://leetcode.com/problems/one-edit-distance/

## Question

Given two strings `s` and `t`, return `true` if they are both **one edit distance apart**, otherwise return `false`. A string `s` is one distance apart from `t` if you can:

- insert **exactly one** character into `s` to get `t`,
- delete **exactly one** character from `s` to get `t`, or
- replace **exactly one** character of `s` with **a different character** to get `t`.

```text
Input:  s = "ab", t = "acb"
Output: true
Explanation: we can insert 'c' into s to get t.

Input:  s = "", t = ""
Output: false
Explanation: we cannot get t from s by only one step.
```

### Constraints

- `0 <= s.length, t.length <= 10^4`
- `s` and `t` consist of lowercase letters, uppercase letters, and digits.

## Approach 1: Edit distance, then check `res == 1`

Compute the full edit distance with memoization (same recursion as Q4) and return whether it is exactly 1. `n` and `m` are lengths, so the last characters are `s1[n-1]` and `s2[m-1]`.

```java
class Solution {
    public int minDist_memo(String s1, String s2,int n,int m,int[][] dp){
        if(n==0||m==0){
            return dp[n][m]=(n==0)?m:n;
        }
        if(dp[n][m]!=-1) return dp[n][m];
        if(s1.charAt(n-1)==s2.charAt(m-1)){
            return dp[n][m]=minDist_memo(s1,s2,n-1,m-1,dp);
        }
        else{
            int a1=minDist_memo(s1,s2,n-1,m-1,dp);
            int a2=minDist_memo(s1,s2,n,m-1,dp);
            int a3=minDist_memo(s1,s2,n-1,m,dp);

            return dp[n][m]=Math.min(a1,Math.min(a2,a3))+1;
        }
    }
    public boolean isOneEditDistance(String s1, String s2) {
        int n=s1.length();
        int m=s2.length();
        int[][] dp=new int[n+1][m+1];
        for(int[] arr:dp){
            Arrays.fill(arr,-1);
        }
        int res= minDist_memo(s1,s2,n,m,dp);
        if(res==1) return true;
        else return false;
    }
}
```

#### Approach 1 dry run: edit distance memo on "ab" → "acb"

![o1 memo](svgs/o1_memo.svg)

## Approach 2: One pass, O(N)

We do not need the exact distance, only "is it exactly 1?":

1. Make `s` the shorter string. If the lengths differ by more than 1, return `false`.
2. Walk with `i` while `s[i] == t[i]`.
3. At the first difference: same length → it must be a **replace**, so the rest `s[i+1..]` and `t[i+1..]` must be equal. `t` longer → it must be an **insert** of `t[i]`, so `s[i..]` must equal `t[i+1..]`.
4. No difference at all → true only if `t` has exactly one extra character at the end (equal strings are 0 edits, not 1).

```java
class Solution {
  public boolean isOneEditDistance(String s, String t) {
    int ns = s.length();
    int nt = t.length();

    // Ensure that s is shorter than t.
    if (ns > nt)
      return isOneEditDistance(t, s);

    // The strings are NOT one edit away distance
    // if the length diff is more than 1.
    if (nt - ns > 1)
      return false;

    for (int i = 0; i < ns; i++)
      if (s.charAt(i) != t.charAt(i))
        // if strings have the same length
        if (ns == nt)
          return s.substring(i + 1).equals(t.substring(i + 1));
        // if strings have different lengths
        else
          return s.substring(i).equals(t.substring(i + 1));

    // If there is no diffs on ns distance
    // the strings are one edit away only if
    // t has one more character.
    return (ns + 1 == nt);
  }
}
```

## Dry runs (one pass)

#### O(N) scan:  "ab" vs "acb"

![o2a insert](svgs/o2a_insert.svg)

#### O(N) scan:  "abcd" vs "abxd"

![o2b replace](svgs/o2b_replace.svg)

#### O(N) scan:  "abc" vs "abc"

![o2c false](svgs/o2c_false.svg)

#### O(N) scan:  "ab" vs "abcd"

![o2d far](svgs/o2d_far.svg)

## Time and space complexity

#### Time and space complexity

![o3 tc](svgs/o3_tc.svg)

## Edge cases

![o edge cases](svgs/oedge_cases.svg)

---

# Q6. Delete Operation for Two Strings (LeetCode 583)

Link--> https://leetcode.com/problems/delete-operation-for-two-strings/

## Question

Given two strings `word1` and `word2`, return the minimum number of **steps** required to make `word1` and `word2` the same. In one step, you can delete exactly one character in **either** string.

```text
Input:  word1 = "sea", word2 = "eat"
Output: 2
Explanation: one step to make "sea" into "ea" and another step to make "eat" into "ea".

Input:  word1 = "leetcode", word2 = "etco"
Output: 4
```

### Constraints

- `1 <= word1.length, word2.length <= 500`
- `word1` and `word2` consist of only lowercase English letters.

## Explanation

#### What the question asks:  "sea" and "eat"

![w1 idea](svgs/w1_idea.svg)

## Approach 1: Memoization (deletions only)

- **Base case:** if `s1` is empty, every char of `s2` must be deleted: `s2.length()` steps. If `s2` is empty, delete all of `s1`: `s1.length()` steps.
- **Last chars equal:** keep both, solve `(n-1, m-1)`.
- **Not equal:** we do not know which side to delete from, so try both: `min(f(n, m-1), f(n-1, m)) + 1`.

```java
class Solution {
    public int minDist_memo(String s1, String s2,int n,int m,int[][] dp){
        if(n==0||m==0){
            return dp[n][m]=(n==0)?m:n;
        }
        if(dp[n][m]!=-1) return dp[n][m];
        if(s1.charAt(n-1)==s2.charAt(m-1))
            return      dp[n][m]=minDist_memo(s1,s2,n-1,m-1,dp);
        else{
            int a1=minDist_memo(s1,s2,n,m-1,dp);
            int a2=minDist_memo(s1,s2,n-1,m,dp);
            return dp[n][m]=Math.min(a1,a2)+1;
        }
    }
    public int minDistance(String s1, String s2) {
        int n=s1.length();
        int m=s2.length();
        int[][] dp=new int[n+1][m+1];
        for(int[]d:dp){
            Arrays.fill(d,-1);
        }
        return minDist_memo(s1,s2,n,m,dp);
    }
}
```

#### Approach 1 dry run (memo):  "sea" and "eat"

![w2 memo](svgs/w2_memo.svg)

## Approach 2: Using LCS

Find the LCS of the two strings. Every character that is not in the LCS must be deleted from its string, so the answer is `n + m - 2 × LCS`. This is faster in practice than approach 1.

```java
class Solution {
    public int lcs(String s1,String s2,int n,int m,int[][]dp){
        if(n==0||m==0){
            return dp[n][m]=0;
        }
        if(dp[n][m]!=-1) return dp[n][m];
        if(s1.charAt(n-1)==s2.charAt(m-1))
            dp[n][m]=lcs(s1,s2,n-1,m-1,dp)+1;
        else
            dp[n][m]=Math.max(lcs(s1,s2,n-1,m,dp),lcs(s1,s2,n,m-1,dp));

        return dp[n][m];
    }

    public int minDistance(String s1, String s2) {
        int n=s1.length();
        int m=s2.length();
        int[][] dp=new int[n+1][m+1];
        for(int[]d:dp){
            Arrays.fill(d,-1);
        }
        int res=lcs(s1,s2,n,m,dp);
        return n+m-2*res;
    }
}
```

#### Approach 2: answer = n + m - 2 × LCS

![w3 lcs](svgs/w3_lcs.svg)

## Follow-up: different costs

If insert costs `c1`, delete costs `c2` and replace costs `c3`, the same recursion works with the costs added:

#### Follow-up: different cost for each operation

![w4 costs](svgs/w4_costs.svg)

## Time and space complexity

#### Time and space complexity

![w5 tc](svgs/w5_tc.svg)

## Edge cases

![w edge cases](svgs/wedge_cases.svg)

---

# Q7. Minimum Number of Deletions and Insertions

Link--> https://www.geeksforgeeks.org/problems/minimum-number-of-deletions-and-insertions0209/1

## Question

Given two strings `s1` and `s2`, find the minimum number of operations to convert `s1` into `s2`, where an operation is **inserting** or **deleting** one character.

```text
Input:  s1 = "heap", s2 = "pea"
Output: 3
Explanation: delete h and p, then insert p at the front.

Input:  s1 = "geeksforgeeks", s2 = "geeks"
Output: 8
Explanation: delete 8 characters.
```

### Constraints

- `1 <= s1.length, s2.length <= 1000`

## Explanation

Edit distance **without** the replace option, so the diagonal is used only on a match.

#### Why it equals n + m - 2 × LCS

![f2 lcs](svgs/f2_lcs.svg)

## Code (tabulation)

```cpp
class Solution {
    int func(string& s1, string& s2, int N, int M, vector<vector<int>>& dp) {
        for (int ind1 = 0; ind1 <= N; ind1++) {
            for (int ind2 = 0; ind2 <= M; ind2++) {
                if (ind1 == 0 || ind2 == 0) {
                    dp[ind1][ind2] = (ind1 == 0) ? ind2 : ind1;
                    continue;
                }
                if (s1[ind1 - 1] == s2[ind2 - 1])
                    dp[ind1][ind2] = dp[ind1 - 1][ind2 - 1];
                else
                    dp[ind1][ind2] =
                        1 + min({dp[ind1][ind2 - 1], dp[ind1 - 1][ind2]});
            }
        }
        return dp[N][M];
    }

   public:
    int minOperations(string str1, string str2) {
        int n = str1.size();
        int m = str2.size();

        vector<vector<int>> dp(n + 1, vector<int>(m + 1, -1));
        // Return the result
        int val = func(str1, str2, n, m, dp);
       return val;
    }
};
```

## Dry run

#### Tabulation dry run: "heap" → "pea"

![f1 tab](svgs/f1_tab.svg)

## Time and space complexity

#### Time and space complexity

![f3 tc](svgs/f3_tc.svg)

## Edge cases

![f edge cases](svgs/fedge_cases.svg)

---

# Comparison: Sliding Window vs. Interval DP

While both **Interval DP** and **Sliding Window** involve looking at "ranges" or "segments" of data, they are fundamentally different tools used for different categories of problems.

The simplest way to distinguish them: **Sliding Window** is for finding a "good" segment, while **Interval DP** is for finding the "best" way to combine or break down segments.

---

### 1. Key Differences at a Glance

| Feature | Sliding Window | Interval DP (Gap Method) |
| :--- | :--- | :--- |
| **Goal** | Find a contiguous subarray that meets a specific condition (sum, unique chars). | Find the optimal result for a range by merging smaller sub-ranges. |
| **Pointer Movement** | Linear ($i$ and $j$ move forward based on a condition). | Diagonal (window expands from size 1 up to $N$). |
| **Time Complexity** | $O(N)$ — Very efficient. | $O(N^2)$ or $O(N^3)$ — Much slower. |
| **Dependencies** | No dependency on sub-segments; just add or remove elements as you slide. | Large ranges **must** wait for smaller "inner" ranges to be solved first. |

---

### 2. When to use Sliding Window
Use this when you are looking for a **contiguous** block that satisfies a constraint. You expand the window (move `j`) until you break the rule, then shrink it (move `i`) until the rule is satisfied again.

**Classic Examples:**
* Longest Subarray with sum $\le K$.
* Smallest window containing all characters of another string.
* Maximum sum of $K$ consecutive elements.



#### Sliding window: expand j, shrink i

![s1 sliding](svgs/s1_sliding.svg)

---

### 3. When to use Interval DP
Use this when the problem asks for an **optimal value** (Min, Max, or Total count) for a range $[i, j]$, and the solution for that range depends on the results of smaller intervals inside it (like $[i+1, j-1]$) or by splitting it into two pieces $[i, k]$ and $[k+1, j]$.

**Classic Examples:**
* **Longest Palindromic Subsequence:** Depends on the inner range $[i+1, j-1]$.
* **Matrix Chain Multiplication:** Depends on splitting the range $[i, j]$ at every possible $k$.
* **Burst Balloons:** The value of the last balloon depends on what happened in the sub-intervals before it.



#### Pointer movement: linear vs diagonal

![s2 compare](svgs/s2_compare.svg)

---

### 4. Comparison of "State"

**Sliding Window State:**
We typically do not store a table. We maintain a running variable (like `currentSum` or a `HashMap`) as we slide across the array.
* **Memory:** Usually $O(1)$ or $O(K)$.

**Interval DP State:**
We store a 2D table `dp[i][j]` where every possible pair of $i$ and $j$ represents the "best" answer for that specific range.
* **Memory:** $O(N^2)$.

---

### 5. Summary

* **Sliding Window:** * **Philosophy:** "Expansion and Contraction."
    * **Order:** Two pointers move from index $0$ to $n$.
    * **Use Case:** Finding a specific segment.
* **Interval DP:** * **Philosophy:** "Inside-Out / Merging."
    * **Order:** Gap Method (Diagonal). Solve for length 1, then 2, then 3...
    * **Use Case:** Optimizing a range based on its sub-parts.



---

### Why you can't use Sliding Window for Palindromic Subsequence
In a **Subsequence**, the characters do not have to be next to each other. Sliding window only looks at contiguous blocks (Substrings). Because a subsequence can "skip" over characters, you need to store the results of all previous sub-ranges to decide if the current characters at $i$ and $j$ can be added to an existing sequence.

#### Why sliding window cannot solve a subsequence problem

![s3 subseq](svgs/s3_subseq.svg)

---

# The "One Entity" Rule of Interval DP

**Interval DP is defined by boundaries ($i$ and $j$) within a single object.** In problems like **LCS**, the indices $i$ and $j$ refer to two completely different strings. In **Interval DP**, both $i$ and $j$ refer to the **same** string or array, creating a "window" that looks inward.

---

### 1. Comparison: LCS vs. Interval DP

| Feature | Two-String DP (e.g., LCS) | Interval DP (e.g., LPS, MCM) |
| :--- | :--- | :--- |
| **Input Type** | 2 different strings/arrays | 1 single string/array |
| **State $dp[i][j]$** | $i$ is for String A, $j$ is for String B | Both $i$ and $j$ are indices in the **same** string |
| **Physical Meaning** | "How much of String A matches String B?" | "What is the property of the segment between $i$ and $j$?" |
| **Traversal** | Row-by-Row (Linear) | **Gap Method (Diagonal)** |



---

### 2. Why the Gap Method doesn't work for 2 Strings
The Gap Method relies on the fact that as a gap increases, it encompasses smaller sub-segments of the **same space**.

* **In LCS (Two Strings):** If you move $i$ in String A, it has no physical relationship to index $j$ in String B. They are like two parallel lines that never meet.
* **In Interval DP (One String):** $i$ and $j$ are moving toward or away from each other on the same line. To know the answer for the "big" range $[0, 10]$, you **must** know the answer for the "inner" range $[1, 9]$.



#### Two strings: the grid holds prefixes, not windows

![s4 lcs](svgs/s4_lcs.svg)

---

### 3. The Only Exception: The "Palindrome Trick"
The only time these two worlds overlap is when we turn a "one-string" problem into a "two-string" problem. 

To find the **Longest Palindromic Subsequence** of String $S$:
1.  **Interval Way:** Use the Gap Method on String $S$.
2.  **LCS Way:** Use standard 2D DP on String $S$ and its reverse $S^R$. 

In the second method, you are treating the reversed string as a "second entity," allowing you to use simple row-by-row DP instead of the Gap Method.

#### The palindrome trick: LPS(s) = LCS(s, reverse(s))

![s5 trick](svgs/s5_trick.svg)

---

### 4. Summary of Dependencies

* **Standard DP (LCS):**
    $dp[i][j]$ depends on $dp[i-1][j]$ and $dp[i][j-1]$.
    *(Looking at shorter prefixes of two strings)*.

* **Interval DP (LPS):**
    $dp[i][j]$ depends on $dp[i+1][j-1]$.
    *(Looking at the inner heart of the same string)*.



#### Summary: which tool, which order?

![s6 summary](svgs/s6_summary.svg)

---

### Conclusion
**Interval DP is about the relationship between two points in the same space.** Because two different strings do not share a common "inner range," the Gap Method and Interval DP logic are reserved for single-entity problems.

