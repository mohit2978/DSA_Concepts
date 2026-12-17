# Cut type: Catalan numbers

Cut-type DP problems often follow the **Catalan numbers**.

**Catalan number sequence:** `1, 1, 2, 5, 14, 42, 132, 429, …` (remember at least the first few).

## Q1. Unique Binary Search Trees (LeetCode 96): counting BSTs

Given an integer `n`, return the number of structurally unique BSTs (binary search trees) which have exactly `n` nodes of unique values from `1` to `n`.

#### Constraints
- `1 <= n <= 19`

#### Examples
```text
Input: n = 3   Output: 5
Input: n = 1   Output: 1
```

### Building the pattern by hand

Keys `A < B < C < D < E`. How many ways can you make a BST?
* **n = 1:** only `A`: 1 way.
* **n = 2:** `A` root with `B` on its right, or `B` root with `A` on its left: 2 ways.
* **n = 3:** root `A` → `BC` on the right can be arranged 2 ways; root `B` → `A` left, `C` right: 1 way; root `C` → `AB` on the left: 2 ways. **Total 5.**
* **n = 4:** root `A` → `BCD` on the right: 5 ways (from n = 3); root `B` → `A` (1 way) and `CD` (2 ways) = 2; root `C` → `AB` (2) and `D` (1) = 2; root `D` → `ABC` = 5. **Total 5 + 5 + 2 + 2 = 14.**
* **n = 5:** root `A` → `BCDE`: 14; root `B` → `A` (1) × `CDE` (5) = 5; root `C` → `AB` (2) × `DE` (2) = 4; root `D` → `ABC` (5) × `E` (1) = 5; root `E` → `ABCD`: 14. **Total 14 + 14 + 5 + 5 + 4 = 42.**

![Counting BSTs](svgs/cat_question.svg)

### The cut idea

Choose a key as the root (the cut): the smaller keys form the left subtree, the bigger keys the right subtree, and the two sides are independent, so their counts multiply. A kind of cut-set code:

```java
class Solution {
    // number of BSTs that can be made from the keys si … ei
    int solve(int si, int ei, int[][] dp) {
        if (dp[si][ei] != 0) return dp[si][ei];
        int res = 0;
        for (int cut = si; cut <= ei; cut++) {          // "cut" is the root
            int lres = (si == cut) ? 1 : solve(si, cut - 1, dp);   // left part
            int rres = (ei == cut) ? 1 : solve(cut + 1, ei, dp);   // right part
            res += lres * rres;
        }
        return dp[si][ei] = res;
    }

    public int numTrees(int n) {
        return solve(1, n, new int[n + 2][n + 2]);
    }
}
```

![The cut idea](svgs/cat_cut.svg)

### The pattern as a DP (O(n²))

Look at the pattern for `n = 5`: with the array `[1, 1, 2, 5, 14, _]` (index 0 = no node = 1 way),
`arr[5] = 1·14 + 1·5 + 2·2 + 5·1 + 14·1` — the 1st term pairs `arr[0]` with `arr[4]`, the 2nd pairs `arr[1]` with `arr[3]`, and so on. These products come from the BST counts above.

```java
class Solution {
    public int numTrees(int n) {
        int[] arr=new int[n+1];
        arr[0]=1;
        for(int i=1;i<=n;i++){
            for(int j=i-1,k=0;j>=0;j--,k++){
                arr[i]+=arr[j]*arr[k];
            }
        }
        return arr[n];
    }
}
```

> Earlier drafts of this loop ran `i < n` instead of `i <= n` (that misses `arr[n]`), or set `arr[i] = 1` only for `i == 0` inside the loop; the version above is the accepted one.

![DP dry run](svgs/cat_dp.svg)

### The closed formula

$$C_n = \frac{\binom{2n}{n}}{n + 1} = \frac{(2n)!}{n! \cdot n! \cdot (n + 1)}$$

Either remember the formula or remember the pattern.

* **5th Catalan number** $= \binom{10}{5} / 6 = 252 / 6 = 42$.
* One way: build a DP of factorials, then use it to compute $(2n)!$ and $n!$. This helps in questions with many queries (n = 5, then n = 8, and so on).
* Remember the property $\binom{n}{r} = \binom{n}{n - r}$: to compute $\binom{n}{r}$, only handle $r \leq n/2$; for every $r > n/2$ use $\binom{n}{n - r}$.

#### Formula version (added)

```java
class Solution {
    // nCr using r <= n / 2 (nCr = nC(n-r)), multiplying and dividing step by step
    long nCr(int n, int r) {
        if (r > n - r) r = n - r;
        long res = 1;
        for (int i = 0; i < r; i++) {
            res = res * (n - i) / (i + 1);   // always an exact integer
        }
        return res;
    }

    public int numTrees(int n) {
        return (int) (nCr(2 * n, n) / (n + 1));   // n-th Catalan number
    }
}
```

![The closed formula](svgs/cat_formula.svg)

### Applications

The same numbers count many things (from GeeksforGeeks):

1. Number of possible binary search trees with `n` keys.
2. Number of expressions containing `n` pairs of correctly matched parentheses. For `n = 3`: `((()))`, `()(())`, `()()()`, `(())()`, `(()())`.
3. Number of ways a convex polygon of `n + 2` sides can be split into triangles by connecting vertices. (n = 1: triangle, 1 way; n = 2: square, 2 ways; n = 3: pentagon, 5 ways.)
4. Number of full binary trees (every vertex has 0 or 2 children) with `n + 1` leaves. (n = 1: 1; n = 2: 2; n = 3: 5.)
5. Number of different unlabelled binary trees with `n` nodes.
6. Number of paths with `2n` steps on a grid from the bottom left to the top right that do not cross above the main diagonal (n = 1: 1 way; n = 2: 2 ways; n = 3: 5 ways). Very famous.
7. Number of ways to insert `n` pairs of parentheses in a word of `n + 1` letters, e.g. for `n = 2`: `(ab)c`, `a(bc)`; for `n = 3`: `((ab)c)d`, `(a(bc))d`, `(ab)(cd)`, `a((bc)d)`, `a(b(cd))`.
8. Number of non-crossing partitions of the set `{1, …, 2n}` in which every block has size 2.
9. Number of Dyck words of length `2n` (n X's and n Y's where no prefix has more Y's than X's), e.g. for length 6: `XXXYYY`, `XYXXYY`, `XYXYXY`, `XXYYXY`, `XXYXYY`.
10. Number of ways to tile a stairstep shape of height `n` with `n` rectangles.
11. Number of ways to connect the points on a circle with disjoint chords (similar to 3).
12. Number of "mountain ranges" with `n` up-strokes and `n` down-strokes that all stay above the starting line. Very important.
13. Number of stack-sortable permutations of `{1, …, n}`.
14. Number of permutations of `{1, …, n}` that avoid the pattern 123 (no three-term increasing subsequence). For `n = 3`: `132, 213, 231, 312, 321`.

Items 1–3 can be asked directly; the rest are good to recognise.

![The same numbers in disguise](svgs/cat_apps.svg)

### How to spot Catalan in an interview

If the series shown is `1, 2, 5`, it's very likely Catalan. Use Catalan numbers in "number of ways" questions: form the BSTs (or the objects) for `n = 1, 2, 3` by hand and check whether the counts match. If they do, good. Otherwise, apply the MCM logic.

When a question comes, build `n = 1, 2, 3`, then get `n = 4` from `n = 3` and `n = 5` from `n = 4`. In an OA, `C(2n, n) / (n + 1)` can solve it the other way too: both are the same. To compute `C(2n, n)` you need `(2n)!` and `n!`, stored in a factorial array.

Don't lead with the formula in an interview: its proof is not easy. Solving it from the pattern shows the interviewer that you have some insight.

### Time and space complexity (Q1)

| Solution | Time | Space |
| :--- | :--- | :--- |
| Cut-set recursion with memo | $O(n^3)$: $O(n^2)$ ranges, each trying $O(n)$ roots | $O(n^2)$ |
| DP pattern `arr[i] += arr[j] · arr[k]` | $O(n^2)$ | $O(n)$ |
| Formula $\binom{2n}{n} / (n + 1)$ | $O(n)$ | $O(1)$ |

![Catalan edge cases](svgs/catedge_cases.svg)

> Tested: all three versions give the Catalan numbers for every `n` from 1 to 19 (`n = 19 → 1767263190`).

---

## Q2. Unique Binary Search Trees II (LeetCode 95)

Given an integer `n`, return all the structurally unique BSTs which have exactly `n` nodes of unique values from `1` to `n`. Return the answer in any order.

#### Constraints
- `1 <= n <= 8`

#### Examples
```text
Input: n = 3
Output: [[1,null,2,null,3],[1,null,3,2],[2,1,3],[3,1,null,null,2],[3,2,null,1]]

Input: n = 1
Output: [[1]]
```

This one also uses a cut, and we have to return the BST nodes themselves. The plan: for `[1, 2, 3, 4]`, cut at 3 → the left part `[1, 2]` and the right part `[4]`; `[1, 2]` cut at 1 → left empty, right `[2]`; and so on.

Sketch:

```java
List<TreeNode> solve(int[] arr, int si, int ei) {
    List<TreeNode> res = new ArrayList<>();
    for (int i = si; i <= ei; i++) {
        List<TreeNode> left  = (i == si) ? null : solve(arr, si, i - 1);
        List<TreeNode> right = (i == ei) ? null : solve(arr, i + 1, ei);
        for (int j = 0; j < left.size(); j++) {
            for (int k = 0; k < right.size(); k++) {
                TreeNode temp = new TreeNode(arr[i]);
                temp.left = left.get(j);
                temp.right = right.get(k);
                res.add(temp);
            }
        }
    }
    return res;
}
```

> This sketch is not runnable as is: an empty side is `null`, so `left.size()` would throw. The accepted code below returns a list containing `null` for an empty range instead.

### Accepted code

```java
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    private List<TreeNode>solve(int si,int ei){
        if(si>=ei) {
            List<TreeNode>res=new ArrayList<>();
            if(si==ei) res.add(new TreeNode(si));
            else res.add(null);
            return res;
        }
        List<TreeNode>res=new ArrayList<>();
        for(int cut=si;cut<=ei;cut++){
            List<TreeNode>left=solve(si,cut-1);
            List<TreeNode>right=solve(cut+1,ei);

            for(int i=0;i<left.size();i++){
                for(int k=0;k<right.size();k++){
                    TreeNode root=new TreeNode(cut);
                    root.left=left.get(i);
                    root.right=right.get(k);
                    res.add(root);
                }
            }
        }
        return res;
    }
    public List<TreeNode> generateTrees(int n) {
        return solve(1,n);
    }
}
```

![generateTrees(3) dry run](svgs/ub2_dry.svg)

### The one mistake

The first version created the root **once per cut**, outside the two loops:

```java
class Solution {
    private List<TreeNode>solve(int si,int ei){
        if(si>=ei) {
            List<TreeNode>res=new ArrayList<>();
            if(si==ei) res.add(new TreeNode(si));
            else res.add(null);
            return res;
        }
        List<TreeNode>res=new ArrayList<>();
        for(int cut=si;cut<=ei;cut++){
            List<TreeNode>left=solve(si,cut-1);
            List<TreeNode>right=solve(cut+1,ei);
            TreeNode root=new TreeNode(cut);
            for(int i=0;i<left.size();i++){
                for(int k=0;k<right.size();k++){
                    root.left=left.get(i);
                    root.right=right.get(k);
                    res.add(root);
                }
            }
        }
        return res;
    }
    public List<TreeNode> generateTrees(int n) {
        return solve(1,n);
    }
}
```

Writing `TreeNode root = new TreeNode(cut);` outside the inner loops is wrong. The same node object is added to `res` again and again, and each later pairing overwrites its children. That was the only mistake; everything else was right.

![Where the root is created](svgs/ub2_bug.svg)

**Complexity:** TC $O(n \cdot C_n)$ (each of the $C_n$ trees takes $O(n)$ nodes to build; the recursion repeats sub-ranges), SC $O(n \cdot C_n)$ for the output.

![Unique BST II edge cases](svgs/ub2edge_cases.svg)

> Tested: for every `n` from 1 to 8 the accepted code returns exactly $C_n$ valid BSTs, all different. The root-outside-the-loop version returns 5 entries for `n = 3` but only 3 different trees.

---

## Q3. Generate Parentheses (LeetCode 22)

Given `n` pairs of parentheses, write a function to generate all combinations of well-formed parentheses.

#### Constraints
- `1 <= n <= 8`

#### Examples
```text
Input: n = 3   Output: ["((()))","(()())","(())()","()(())","()()()"]
Input: n = 1   Output: ["()"]
```

`n = 1` returns `()`; `n = 2` gives `()()` and `(())`. How to solve this with the cut type is left for later.

### Already solved solution

```java
class Solution {
    public void helper(String str,int open,int close,List<String>res,int n){
        if(close>open) return;
        if(open==n+1) return;
        if(open==close&&close==n){
            res.add(str);
            return;
        }
        helper(str+"(",open+1,close,res,n);
        helper(str+")",open,close+1,res,n);
        return;
    }
    public List<String> generateParenthesis(int n) {
        List<String> res=new ArrayList<>();
        int open=0;
        int close=0;
        String str="";
        helper(str,open,close,res,n);
        return res;
    }
}
```

![generateParenthesis(3) dry run](svgs/gp_dry.svg)

**Complexity:** TC $O(C_n \cdot n)$ ≈ $O(4^n / \sqrt{n})$ (each valid string costs $O(n)$ to build), SC $O(n)$ recursion depth (+ the output).

![Generate parentheses edge cases](svgs/gpedge_cases.svg)

> Tested: matches a brute-force generator for every `n` from 1 to 8.

---

## Q4. Valid Palindrome III (LeetCode 1216)

Given a string `s` and an integer `k`, return `true` if `s` is a `k`-palindrome. A string is a `k`-palindrome if it can be transformed into a palindrome by removing at most `k` characters from it.

#### Examples
```text
Input: s = "abcdeca", k = 2    Output: true   (remove 'b' and 'e')
Input: s = "abbababa", k = 1   Output: true
```

This question is premium (paid), so it couldn't be submitted.

**Approach:** find the **longest palindromic subsequence (LPS)**; then `val = s.length() - LPS` is how many characters must be removed; `return val <= k;`.

### Code (added)

```java
class Solution {
    // longest palindromic subsequence of s[i..j]
    public boolean isValidPalindrome(String s, int k) {
        int n = s.length();
        int[][] dp = new int[n][n];
        for (int i = n - 1; i >= 0; i--) {
            dp[i][i] = 1;
            for (int j = i + 1; j < n; j++) {
                if (s.charAt(i) == s.charAt(j)) dp[i][j] = dp[i + 1][j - 1] + 2;
                else dp[i][j] = Math.max(dp[i + 1][j], dp[i][j - 1]);
            }
        }
        int val = n - dp[0][n - 1];      // characters that must be removed
        return val <= k;
    }
}
```

![Valid palindrome III dry run](svgs/vp3_dry.svg)

**Complexity:** TC $O(n^2)$, SC $O(n^2)$ for the LPS table.

![Valid palindrome III edge cases](svgs/vp3edge_cases.svg)

> Tested: matches a brute force that tries removing every combination of up to `k` characters, on 1500 random strings; gives `true` on both examples.

---

## Q5. Distinct Subsequences II (LeetCode 940)

Given a string `s`, return the number of **distinct non-empty subsequences** of `s`. Since the answer may be very large, return it modulo $10^9 + 7$. (A subsequence keeps the relative order of the remaining characters: `"ace"` is a subsequence of `"abcde"`, while `"aec"` is not.)

#### Constraints
- `1 <= s.length <= 2000`
- `s` consists of lowercase English letters.

#### Examples
```text
Input: s = "abc"   Output: 7   ("a", "b", "c", "ab", "ac", "bc", "abc")
Input: s = "aba"   Output: 6   ("a", "b", "ab", "aa", "ba", "aba")
Input: s = "aaa"   Output: 3   ("a", "aa", "aaa")
```

### Where the duplicates come from

In subsequences each character has 2 choices: it is part of the answer, or it is not. So each new character doubles the list. Take `"abcbca"`:

* `"a"` → `"", a`;
* `"ab"` → `"", a, b, ab`;
* `"abc"` → `"", a, b, ab, c, ac, bc, abc`;
* `"abcb"` → the 8 above, plus each of them with `b` added: `b, ab, bb, abb, cb, acb, bcb, abcb`.
  Here `b` and `ab` are **duplicates**.

Why? When `b` came the **first time**, it was added to everything that existed before it — the 2 elements `""` and `"a"`. Those 2 now get `b` again, so exactly those many duplicates appear: as many as there were elements just before the previous `b`. In the same way, for the second `c` the duplicates are the 4 elements that existed before the first `c`: `"", "a", "b", "ab"`.

### Code (added)

```java
class Solution {
    public int distinctSubseqII(String s) {
        final int MOD = 1_000_000_007;
        int n = s.length();
        long[] dp = new long[n + 1];   // dp[i] = distinct subsequences of s[0..i-1], counting the empty one
        dp[0] = 1;                     // only ""
        int[] last = new int[26];      // last[c] = 1-based position where c was seen before (0 = never)
        for (int i = 1; i <= n; i++) {
            int c = s.charAt(i - 1) - 'a';
            dp[i] = 2 * dp[i - 1] % MOD;                 // every old one, with and without s[i-1]
            if (last[c] > 0) {
                // the ones built before the previous c are now counted twice
                dp[i] = (dp[i] - dp[last[c] - 1] + MOD) % MOD;
            }
            last[c] = i;
        }
        return (int) ((dp[n] - 1 + MOD) % MOD);   // remove the empty subsequence
    }
}
```

![Distinct subsequences II dry run](svgs/ds2_dry.svg)

**Complexity:** TC $O(n)$, SC $O(n)$ (the `dp` array; `last` is 26 entries).

![Distinct subsequences II edge cases](svgs/ds2edge_cases.svg)

> Tested: matches a brute force that builds the set of all subsequences, on 1500 random strings; gives 7, 6, 3 on the examples and 46 on `"abcbca"`. A random 2000-letter string runs instantly.
