# 1D DP — Revision and Questions

Five questions:
1. Fibonacci (all the DP steps)
2. Frog Jump with K Distances
3. LC 91 Decode Ways
4. LC 639 Decode Ways II
5. Count Ways to Partition a Set into K Subsets

---

# Dynamic Programming — the idea

**DP means: remember the previous state.** When the same problem comes again, use the stored answer instead of solving it again.

![DP: remember the previous state](svgs/dp_idea.svg)

### Where is the state stored?

In a data structure with **fast retrieval**:
- an **array** in about 90% of DP problems;
- a **HashMap** in some questions.

### The process

DP is mostly built on recursion. The first two steps, faith and the recursive tree, do most of the work.

![The DP process in 7 steps](svgs/dp_process.svg)

### When does DP apply?

Draw the tree diagram first. DP applies if two nodes have:
1. the **same arguments**,
2. the **same subtree** below them,
3. the **same return value**.

### How to find the time complexity of memoization

**TC = (number of states) × (work done in one state).** Or write the tabulation and read the TC from the loop bounds, which is usually easier.

---

# Q1. Fibonacci

### Problem description

Given `n`, return the `n`-th Fibonacci number, where `fib(0) = 0`, `fib(1) = 1` and `fib(n) = fib(n-1) + fib(n-2)`.

### Constraints

- `n >= 0`
- `n <= 46` for the codes below, because `fib(47)` does not fit in an `int`.

### Examples

- **Example 1:** `n = 5` → `5`
- **Example 2:** `n = 8` → `21`

![Fibonacci: what it asks](svgs/fib_ask.svg)

### Java code — memoization

```java
public static int fib_memo(int n, int[] dp) {
    if (n <= 1) {
        return dp[n] = n;
    }

    if (dp[n] != -1)
        return dp[n];

    int ans = fib_memo(n - 1, dp) + fib_memo(n - 2, dp);
    return dp[n] = ans;
}
```

The base case is `n <= 1` so that **a negative value never reaches the array index**.

### Java code — tabulation

```java
public static int fib_DP(int N, int[] dp) {
    for (int n = 0; n <= N; n++) {
        if (n <= 1) {
            dp[n] = n;
            continue;
        }

        int ans = dp[n - 1] + dp[n - 2]; // fib_01(n - 1, dp) + fib_01(n - 2, dp);

        dp[n] = ans;
    }

    return dp[N];
}
```

`ans` is kept as a separate variable to show the mapping: the call `fib_memo(n-1, dp)` simply becomes `dp[n-1]`.

### Java code — two variables (space optimised)

```java
public static int fib_twoPointer(int N) {
    int a = 0, b = 1;
    for (int n = 0; n < N; n++) {
        // System.out.print(a + " ");

        int sum = a + b;
        a = b;
        b = sum;
    }

    return a;
}
```

### Java code — driver and print helpers

```java
public static void fibo() {
    int n = 8;
    int[] dp = new int[n + 1];
    Arrays.fill(dp, -1);

    System.out.println(fib_memo(n, dp));
    System.out.println(fib_DP(n, dp));
    System.out.println(fib_twoPointer(n));

    print1D(dp);
}
```

```java
public static void print1D(int[] arr) {
    for (int ele : arr) {
        System.out.print(ele + " ");
    }
    System.out.println();
}

public static void print2D(int[][] arr) {
    for (int[] ar : arr) {
        print1D(ar);
    }
}
```

- `-1` is the default value in `dp`, because it can never be a real answer here.
- The driver prints `21` three times, and then `0 1 1 2 3 5 8 13 21`.

### The logic

In the tree of `fib(5)`, the node 3 appears twice with the same argument, the same subtree and the same return value. So DP applies.

![The logic: the recursion tree of fib(5) and its repeated states](svgs/fib_tree.svg)

### Dry run — memoization

![Dry run of fib_memo(5)](svgs/fib_memo_dry.svg)

### Dry run — tabulation

![Dry run of fib_DP(8)](svgs/fib_tab_dry.svg)

### Dry run — two variables

![Dry run of fib_twoPointer(8)](svgs/fib_two_dry.svg)

### Time and space complexity

| Version | Time | Space | Why |
|---|---|---|---|
| Plain recursion | `O(2^n)` | `O(n)` stack | each call makes two more calls |
| Memoization | `O(n)` | `O(n)` dp + `O(n)` stack | `n + 1` states, `O(1)` work each |
| Tabulation | `O(n)` | `O(n)` dp | the same states in a loop, no call stack |
| Two variables | `O(n)` | `O(1)` | each cell only reads the two cells before it |

Deep recursion in DP can cause a **stack overflow**. The fix is tabulation.

![Fibonacci edge cases](svgs/fibedge_cases.svg)

**Also revise:** Maze Path, Unique Paths (grid DP, never go out of bounds), LC 746 Min Cost Climbing Stairs, Friends Pairing.

---

# Q2. Frog Jump with K Distances

### Problem description

There are `n` stones, and `height[i]` is the height of stone `i`. A frog starts on stone `0` and wants to reach stone `n - 1`.

From stone `i` the frog can jump to any stone `j` with `i + 1 <= j <= i + k`. The jump costs `|height[i] - height[j]|`. Return the minimum total cost to reach the last stone.

### Constraints

- `1 <= n <= 10^5`
- `1 <= k <= 100`
- `1 <= height[i] <= 10^4`

### Examples

- **Example 1:** `n = 4`, `height = [10, 30, 40, 50]`, `k = 2` → `40`. Jump 0 → 1 costs 20 and 1 → 3 costs 20.
- **Example 2:** `n = 5`, `height = [10, 40, 50, 20, 60]`, `k = 3` → `50`. Jump 0 → 1 costs 30 and 1 → 4 costs 20.

![Frog jump with k distances: what it asks](svgs/fj_ask.svg)

### Java code — memoization

```java
class Solution {
    private int helper(int[] heights, int k, int[] dp, int idx) {
        if (idx == 0) {
            return dp[idx] = 0;
        }
        if (dp[idx] != -1) return dp[idx];
        int val = (int) 1e9;
        for (int i = 1; i <= k && idx - i >= 0; i++) {
            int sum = Math.abs(heights[idx] - heights[idx - i]);
            sum += helper(heights, k, dp, idx - i);
            val = Math.min(sum, val);
        }
        return dp[idx] = val;
    }

    public int frogJump(int[] heights, int k) {
        int n = heights.length;
        int[] dp = new int[n];
        Arrays.fill(dp, -1);
        return helper(heights, k, dp, n - 1);
    }
}
```

### Java code — at most 2 jumps (classic Frog Jump)

The same function, called with `k = 2`:

```java
class Solution {
    public int helper(int[] heights, int k, int[] dp, int idx) {
        if (idx == 0) {
            return dp[idx] = 0;
        }
        if (dp[idx] != -1) return dp[idx];
        int val = (int) 1e9;
        for (int i = 1; i <= k && idx - i >= 0; i++) {
            int sum = Math.abs(heights[idx] - heights[idx - i]);
            sum += helper(heights, k, dp, idx - i);
            val = Math.min(sum, val);
        }
        return dp[idx] = val;
    }

    public int frogJump(int[] heights) {
        int n = heights.length;
        int[] dp = new int[n];
        Arrays.fill(dp, -1);
        return helper(heights, 2, dp, n - 1);
    }
}
```

### The logic

- `helper(idx)` = minimum cost to reach stone `idx` from stone `0`.
- The last jump into `idx` came from one of the `k` stones before it, so try each one and take the minimum:
  `helper(idx) = min over i = 1..k of helper(idx - i) + |height[idx] - height[idx - i]|`
- Base case: `helper(0) = 0`.

![The logic: which stone was the last jump from?](svgs/fj_logic.svg)

### Dry run

![Frog jump dry run on Example 2](svgs/fj_dry.svg)

### Time and space complexity

- **Time:** `O(n · k)`. There are `n` states and each tries at most `k` jumps, so at most `10^7` steps. Without `dp` it is exponential, up to about `O(k^n)`.
- **Space:** `O(n)` for `dp` + `O(n)` recursion stack.

> **Note (tested):** the answers are correct (600/600). But the recursion goes `n` deep, and at `n = 10^5` it gave a `StackOverflowError` with Java's default stack. Convert it to tabulation for large inputs.

![Frog jump edge cases](svgs/fjedge_cases.svg)

---

# Q3. LC 91 — Decode Ways (Medium)

### Problem description

A message containing letters from `A-Z` can be **encoded** into numbers using the mapping `'A' -> "1"`, `'B' -> "2"`, …, `'Z' -> "26"`.

To **decode** an encoded message, all the digits must be grouped and then mapped back into letters using the reverse of the mapping (there may be multiple ways). For example, `"11106"` can be mapped into:
- `"AAJF"` with the grouping `(1 1 10 6)`
- `"KJF"` with the grouping `(11 10 6)`

The grouping `(1 11 06)` is invalid, because `"06"` cannot be mapped into `F`: `"6"` is different from `"06"`.

Given a string `s` containing only digits, return the **number** of ways to **decode** it. The test cases are generated so that the answer fits in a **32-bit** integer.

### Constraints

- `1 <= s.length <= 100`
- `s` contains only digits and may contain leading zero(s).

### Examples

- **Example 1:** `s = "12"` → `2`. `"AB"` (1 2) or `"L"` (12).
- **Example 2:** `s = "226"` → `3`. `"BZ"` (2 26), `"VF"` (22 6) or `"BBF"` (2 2 6).
- **Example 3:** `s = "06"` → `0`. `"06"` cannot be mapped to `"F"` because of the leading zero.

![Decode ways: what it asks](svgs/dw_ask.svg)

### The logic

- At every index take **1 digit or 2 digits**.
- 1 digit is valid if it is not `0`. 2 digits are valid if the number is between **10 and 26** (`26` = `Z`).
- `f(idx) = f(idx + 1) + f(idx + 2)`, counting only the valid choices.
- `f(s.length()) = 1`: the empty string has exactly one decoding.

![The logic: take 1 digit or 2 digits](svgs/dw_logic.svg)

### Attempt 1 — substring (wrong)

```java
class Solution {
    public int solveDecoding(String s){
        if(s.length()<=1) return 1;
        char c=s.charAt(0);
        int n1=c-'0';
        int a1=0,a2=0;
        if(n1>0){
            a1=solveDecoding(s.substring(1));
        }
        if(s.length()>=2){
            char c1=s.charAt(1);
            int n2=c1-'0';

            int newno=n1*10+n2;
            if(newno>=10&&newno<=26){
                a2=solveDecoding(s.substring(2));
            }
        }

        return a1+a2;
    }
    public int numDecodings(String s) {
        if(s.length()==1) return 1;
        return solveDecoding(s);
    }
}
```

- `substring` copies the string, so every call costs `O(n)` extra.
- It is also **wrong for strings that end in 0**: a leftover `"0"` has length 1, so it returns 1 without checking the digit. `"0"` gives 1 (should be 0) and `"10"` gives 2 (should be 1). `"06"` does give the correct 0.

![Why attempt 1 is wrong: strings that end in 0](svgs/dw_wrong.svg)

### Attempt 2 — pass the index (correct, but TLE)

Pass the whole string and an index instead of cutting a substring. Time Limit Exceeded on 45 ones (`"111…1"`).

```java
class Solution {
    public int solveDecoding(String s,int idx){
        if(idx==s.length()) return 1;
        char c=s.charAt(idx);
        int n1=c-'0';
        int a1=0,a2=0;
        if(n1>0){
            a1=solveDecoding(s,idx+1);
        }
        if(idx+1<s.length()){
            char c1=s.charAt(idx+1);
            int n2=c1-'0';

            int newno=n1*10+n2;
            if(newno>=10&&newno<=26){
                a2=solveDecoding(s,idx+2);
            }
        }

        return a1+a2;
    }
    public int numDecodings(String s) {
        //if(s.length()==1) return 1;
        return solveDecoding(s,0);
    }
}
```

![Why attempt 2 is slow: the same index is solved again and again](svgs/dw_tle.svg)

### Attempt 3 — memoization

Use a `dp[]` of size `s.length() + 1`. The extra cell is for the empty string at the end.

```java
class Solution {
    public int solveDecoding(String s,int idx,int[] dp){
        if(idx==s.length()) return dp[idx]=1;
        if(dp[idx]!=-1) return dp[idx];
        char c=s.charAt(idx);
        int n1=c-'0';
        int a1=0,a2=0;
        if(n1>0){
            a1=solveDecoding(s,idx+1,dp);
        }
        if(idx+1<s.length()){
            char c1=s.charAt(idx+1);
            int n2=c1-'0';

            int newno=n1*10+n2;
            if(newno>=10&&newno<=26){
                a2=solveDecoding(s,idx+2,dp);
            }
        }

        return dp[idx]=a1+a2;
    }
    public int numDecodings(String s) {
        int[] dp=new int[s.length()+1];
        Arrays.fill(dp,-1);
        return solveDecoding(s,0,dp);
    }
}
```

### Dry run — memoization

![Decode ways memoization dry run on 123455](svgs/dw_memo_dry.svg)

### Attempt 4 — tabulation

- The answer is `dp[0]`, and the array fills from **right to left**.
- The base case of the memoization stays as it is. Tabulation moves **from the base case towards the answer**.
- The helper no longer needs `idx`, because the loop supplies it.

```java
class Solution {
    public int solveDecoding(String s,int[] dp){
        for(int idx=s.length();idx>=0;idx--){
            if(idx==s.length())
                { dp[idx]=1;
                    continue;
                }
            char c=s.charAt(idx);
            int n1=c-'0';
            int a1=0,a2=0;
            if(n1>0){
                a1=dp[idx+1];
            }
            if(idx+1<s.length()){
                char c1=s.charAt(idx+1);
                int n2=c1-'0';

                int newno=n1*10+n2;
                if(newno>=10&&newno<=26){
                    a2=dp[idx+2];
                }
            }

            dp[idx]=a1+a2;
        }

        return dp[0];
    }

    public int numDecodings(String s) {
        int[] dp=new int[s.length()+1];
        return solveDecoding(s,dp);
    }
}
```

### Dry run — tabulation

![Decode ways tabulation dry run on 123455](svgs/dw_tab_dry.svg)

### Attempt 5 — two variables

Each cell reads only `dp[idx + 1]` and `dp[idx + 2]`, so two variables are enough:
- `idxp1 = 1` is the cell for `idx + 1`;
- `idxp2 = 0` at the start, because there is no `idx + 2` yet;
- after each step, `idxp2 = idxp1` and `idxp1 = res`.

```java
class Solution {
    public int solveDecoding(String s){
        int idxp1=1;
        int idxp2=0;
        int res=0;
        for(int idx=s.length()-1;idx>=0;idx--){
            char c=s.charAt(idx);
            int n1=c-'0';
            if(n1>0){
                res+=idxp1;
            }
            if(idx+1<s.length()){
                char c1=s.charAt(idx+1);
                int n2=c1-'0';

                int newno=n1*10+n2;
                if(newno>=10&&newno<=26){
                    res+=idxp2;
                }
            }

            idxp2=idxp1;
            idxp1=res;
            res=0;
        }

        return idxp1;
    }
    public int numDecodings(String s) {
        return solveDecoding(s);
    }
}
```

### Dry run — two variables

![Decode ways two-variable dry run on 123455](svgs/dw_opt_dry.svg)

### A shorter version of the same three steps

A `0` returns at once, so the number only needs the check `num <= 26`.

**Memoization:**

```java
// 91
int numDecodings(String s, int idx, int[] dp) {
    if (idx == s.length()) {
        return dp[idx] = 1;
    }

    if (dp[idx] != -1)
        return dp[idx];

    char ch1 = s.charAt(idx);
    if (ch1 == '0')
        return 0;

    int count = 0;
    count += numDecodings(s, idx + 1, dp);

    if (idx < s.length() - 1) {
        char ch2 = s.charAt(idx + 1);
        int num = (ch1 - '0') * 10 + (ch2 - '0');
        if (num <= 26)
            count += numDecodings(s, idx + 2, dp);
    }
    return dp[idx] = count;
}
```

**Tabulation:**

```java
int numDecodings_DP(String s, int IDX, int[] dp) {
    for (int idx = s.length(); idx >= 0; idx--) {
        if (idx == s.length()) {
            dp[idx] = 1;
            continue;
        }

        char ch1 = s.charAt(idx);
        if (ch1 == '0') {
            dp[idx] = 0;
            continue;
        }

        int count = 0;
        count += dp[idx + 1];// numDecodings(s, idx + 1, dp);

        if (idx < s.length() - 1) {
            char ch2 = s.charAt(idx + 1);
            int num = (ch1 - '0') * 10 + (ch2 - '0');
            if (num <= 26)
                count += dp[idx + 2];// numDecodings(s, idx + 2, dp);
        }
        dp[idx] = count;
    }

    return dp[IDX];
}
```

**Two variables** (they follow each other, exactly like Fibonacci):

```java
int numDecodings_Opti(String s) {
    int a = 1, b = 0;
    for (int idx = s.length() - 1; idx >= 0; idx--) {

        int count = 0;
        char ch1 = s.charAt(idx);
        if (ch1 != '0') {

            count += a;

            if (idx < s.length() - 1) {
                char ch2 = s.charAt(idx + 1);
                int num = (ch1 - '0') * 10 + (ch2 - '0');
                if (num <= 26)
                    count += b;
            }
        }
        b = a;
        a = count;
    }

    return a;
}
```

### Time and space complexity

| Version | Time | Space | Why |
|---|---|---|---|
| Substring | `O(n · 2^n)` upper bound | `O(n^2)` | two calls per index, each copies a string |
| Index recursion | `O(2^n)` upper bound | `O(n)` stack | the Fibonacci tree |
| Memoization | `O(n)` | `O(n)` dp + `O(n)` stack | `n + 1` states, `O(1)` work each |
| Tabulation | `O(n)` | `O(n)` dp | no stack |
| Two variables | `O(n)` | `O(1)` | only two cells are read |

No modulo is needed here, because the answer is guaranteed to fit in 32 bits. In Q4 it is not.

![Decode ways edge cases](svgs/dwedge_cases.svg)

---

# Q4. LC 639 — Decode Ways II (Hard)

### Problem description

The mapping and the decoding are the same as in Q3 (`'A' -> "1"`, …, `'Z' -> "26"`).

**In addition**, an encoded message may contain the `*` character, which can represent any digit from `1` to `9` (`0` is excluded). For example, `"1*"` may represent any of `"11"`, `"12"`, …, `"19"`. Decoding `"1*"` is equivalent to decoding **any** of the messages it can represent.

Given a string `s` consisting of digits and `*` characters, return the **number** of ways to **decode** it. Since the answer may be very large, return it **modulo** `10^9 + 7`.

### Constraints

- `1 <= s.length <= 10^5`
- `s[i]` is a digit or `*`.

### Examples

- **Example 1:** `s = "*"` → `9`. It can be any of `"1"` to `"9"`, and each has one decoding.
- **Example 2:** `s = "1*"` → `18`. Each of the 9 messages `"11"` to `"19"` has 2 decodings.
- **Example 3:** `s = "2*"` → `15`. `"21"` to `"26"` have 2 decodings each, and `"27"` to `"29"` have 1 each: `12 + 3`.

![Decode ways II: what it asks](svgs/ds_ask.svg)

### The logic

It is Q3 with a **count** in front of each choice. Count how many numbers fit, and multiply:

| Characters | Ways | Why |
|---|---|---|
| `0` alone | 0 | no letter is 0 |
| digit 1–9 alone | 1 | |
| `*` alone | 9 | 1 to 9 |
| `1*` | 9 | 11 to 19 |
| `2*` | 6 | 21 to 26 |
| `*n`, n = 0–6 | 2 | the star is 1 or 2 |
| `*n`, n = 7–9 | 1 | the star is 1 |
| `**` | 15 | 9 starting with 1, 6 starting with 2 |

`dp[idx] = single × dp[idx + 1] + pair × dp[idx + 2]`

![The logic: how many numbers fit the two characters?](svgs/ds_logic.svg)

### First solution — try every star value (wrong)

```java
class Solution {
    public int solveDecoding(String s,int idx,int[] dp){
        if(idx==s.length()) return dp[idx]=1;
        if(dp[idx]!=-1) return dp[idx];
        char c=s.charAt(idx);

        if(c=='*'){
            int count=0;
            for(char nc='1';nc<='9';nc++){
                int n1=nc-'0';

                if(n1>0){
                    count+=solveDecoding(s,idx+1,dp);
                }
                if(idx+1<s.length()){
                    char c1=s.charAt(idx+1);
                    if(c1!='*'){
                        int n2=c1-'0';
                        int newno=n1*10+n2;
                        if(newno>=10&&newno<=26){
                            count+=solveDecoding(s,idx+2,dp);
                        }
                    }
                    else{
                        for(char nc1='1';nc1<='9';nc1++){
                            int newno=n1*10+nc1;
                            if(newno>=10&&newno<=26){
                                count+=solveDecoding(s,idx+2,dp);
                            }
                            else break;
                        }

                    }
                }
            }
            return dp[idx]=count;
        }
        else{
            int n1=c-'0';
            int a1=0,a2=0;
            if(n1>0){
                a1=solveDecoding(s,idx+1,dp);
            }
            if(idx+1<s.length()){
                char c1=s.charAt(idx+1);
                if(c1!='*'){
                    int n2=c1-'0';
                    int newno=n1*10+n2;
                    if(newno>=10&&newno<=26){
                        a2+=solveDecoding(s,idx+2,dp);
                    }
                }
                else{
                    for(char nc1='1';nc1<='9';nc1++){
                        int newno=n1*10+nc1;
                        if(newno>=10&&newno<=26){
                            a2+=solveDecoding(s,idx+2,dp);
                        }
                        else break;
                    }

                }
            }

            return dp[idx]=a1+a2;
        }
    }
    public int numDecodings(String s) {
        int[] dp=new int[s.length()+1];
        Arrays.fill(dp,-1);
        return solveDecoding(s,0,dp);
    }
}
```

> **Bugs (tested, 587/707 correct):**
> - `n1*10+nc1` adds the character code of `nc1` (49 for `'1'`), so `newno` is at least 59 and the loop breaks at once. Pairs that end in `*` are never counted: `"1*"` gives 9 instead of 18, and `"**"` gives 81 instead of 96. With `n1*10+(nc1-'0')` it passes 707/707.
> - It uses `int` without the modulo, so long inputs overflow.

![Why the first solution is wrong](svgs/ds_wrong.svg)

### Keeping the number inside the int range

The helper returns a `long`, and every sum is taken modulo `10^9 + 7`. Cast to `int` only at the end.

- `(a + b) % mod = (a % mod + b % mod) % mod`
- `(a - b) % mod = (a % mod - b % mod + mod) % mod`
- `(a * b) % mod = (a % mod * b % mod) % mod`
- **Division has no such rule**, so never take a modulo through a division.

`long` is needed because `15 * dp[idx + 2]` can pass `2^31 - 1` before the modulo is applied.

### Java code — memoization

```java
class Solution {
    int mod=(int)1e9+7;
    public long solveDecoding(String s,int idx,long[] dp){
        if(idx==s.length()){
            return dp[idx]=1;
        }
        if(dp[idx]!=-1) return dp[idx];
        long count=0;
        char ch1=s.charAt(idx);
        if(ch1=='0') return 0;
        if(ch1=='*'){
            count=(count%mod+9*solveDecoding(s,idx+1,dp)%mod)%mod;
            if(idx<s.length()-1){
                char ch2=s.charAt(idx+1);
                if(ch2=='*'){
                    count=(count%mod+15*solveDecoding(s,idx+2,dp)%mod)%mod;
                }
                else if(ch2>='0'&&ch2<='6'){
                    count=(count%mod+2*solveDecoding(s,idx+2,dp)%mod)%mod;
                }
                else if(ch2>'6'&&ch2<='9'){
                    count=(count%mod+solveDecoding(s,idx+2,dp)%mod)%mod;
                }
            }

        }
        else{
            count=(count%mod+solveDecoding(s,idx+1,dp)%mod)%mod;
            if(idx<s.length()-1){
                if(s.charAt(idx+1)!='*'){
                    char ch2=s.charAt(idx+1);
                    int num=(ch1-'0')*10+(ch2-'0');
                    if(num<=26){
                        count=(count%mod+solveDecoding(s,idx+2,dp)%mod)%mod;
                    }
                }
                else{
                    if(s.charAt(idx)=='1'){
                        count=(count%mod+9*solveDecoding(s,idx+2,dp)%mod)%mod;
                    }
                    else if(s.charAt(idx)=='2'){
                        count=(count%mod+6*solveDecoding(s,idx+2,dp)%mod)%mod;
                    }
                }
            }
        }
        return dp[idx]=count;
    }
    public int numDecodings(String s) {
        long[] dp=new long[s.length()+1];
        Arrays.fill(dp,-1);
        return (int)solveDecoding(s,0,dp);
    }
}
```

### Java code — tabulation (right to left, as in Q3)

```java
class Solution {
    int mod=(int)1e9+7;
    public long solveDecoding(String s,int IDX,long[] dp){
        for(int idx=s.length();idx>=0;idx--){
        if(idx==s.length()){
            dp[idx]=1;
            continue;
        }
        if(s.charAt(idx)=='0') {
            dp[idx]=0;
            continue;
        }
        long count=0;
        char ch1=s.charAt(idx);

        if(ch1=='*'){
            count=(count%mod+9*dp[idx+1]%mod)%mod;
            if(idx<s.length()-1){
                char ch2=s.charAt(idx+1);
                if(ch2=='*'){
                    count=(count%mod+15*dp[idx+2]%mod)%mod;
                }
                else if(ch2>='0'&&ch2<='6'){
                    count=(count%mod+2*dp[idx+2]%mod)%mod;
                }
                else if(ch2>'6'&&ch2<='9'){
                    count=(count%mod+dp[idx+2]%mod)%mod;
                }

            }

        }
        else{
            count=(count%mod+dp[idx+1]%mod)%mod;
            if(idx<s.length()-1){
                if(s.charAt(idx+1)!='*'){
                    char ch2=s.charAt(idx+1);
                    int num=(ch1-'0')*10+(ch2-'0');
                    if(num<=26){
                        count=(count%mod+dp[idx+2]%mod)%mod;
                    }
                }
                else{
                    if(s.charAt(idx)=='1'){
                        count=(count%mod+9*dp[idx+2]%mod)%mod;
                    }
                    else if(s.charAt(idx)=='2'){
                        count=(count%mod+6*dp[idx+2]%mod)%mod;
                    }
                }
            }
        }
        dp[idx]=count;
    }
    return dp[IDX];

    }
    public int numDecodings(String s) {
        long[] dp=new long[s.length()+1];
        Arrays.fill(dp,-1);
        return (int)solveDecoding(s,0,dp);
    }
}
```

### Dry run — tabulation

![Decode ways II tabulation dry run](svgs/ds_tab_dry.svg)

### Java code — two variables

- `b` is `dp[idx + 1]` and `a` is `dp[idx + 2]`.
- The loop starts at `s.length() - 2`, because `b` already holds the last character: `0` → 0, `*` → 9, any other digit → 1.
- After each step, `a = b` and `b = count`.

```java
class Solution {
    int mod=(int)1e9+7;
    public long solveDecoding(String s){
        long a=1;
        long b=1;
        if(s.charAt(s.length()-1)=='0') b=0;
        else if(s.charAt(s.length()-1)=='*') b=9;
        for(int idx=s.length()-2;idx>=0;idx--){
        long count=0;
        if(s.charAt(idx)=='0') {
            count=0;
            a=b;
            b=count;
            continue;
        }

        char ch1=s.charAt(idx);

        if(ch1=='*'){
            count=(count%mod+9*b%mod)%mod;
            if(idx<s.length()-1){
                char ch2=s.charAt(idx+1);
                if(ch2=='*'){
                    count=(count%mod+15*a%mod)%mod;
                }
                else if(ch2>='0'&&ch2<='6'){
                    count=(count%mod+2*a%mod)%mod;
                }
                else if(ch2>'6'&&ch2<='9'){
                    count=(count%mod+a%mod)%mod;
                }

            }

        }
        else{
            count=(count%mod+b%mod)%mod;
            if(idx<s.length()-1){
                if(s.charAt(idx+1)!='*'){
                    char ch2=s.charAt(idx+1);
                    int num=(ch1-'0')*10+(ch2-'0');
                    if(num<=26){
                        count=(count%mod+a%mod)%mod;
                    }
                }
                else{
                    if(s.charAt(idx)=='1'){
                        count=(count%mod+9*a%mod)%mod;
                    }
                    else if(s.charAt(idx)=='2'){
                        count=(count%mod+6*a%mod)%mod;
                    }
                }
            }
        }
        a=b;
        b=count;

    }
    return b;

    }
    public int numDecodings(String s) {
        return (int)solveDecoding(s);
    }
}
```

### Dry run — two variables

![Decode ways II two-variable dry run on 12*2*3](svgs/ds_opt_dry.svg)

### Time and space complexity

| Version | Time | Space |
|---|---|---|
| First solution, with dp | `O(81 · n)` = `O(n)` | `O(n)` dp + `O(n)` stack |
| Memoization | `O(n)` | `O(n)` dp + `O(n)` stack |
| Tabulation | `O(n)` | `O(n)` dp |
| Two variables | `O(n)` | `O(1)` |

The star changes the **count** inside a state, not the number of states, so the time is the same as in Q3.

> **Note (tested):** with Java's default stack, the memoized version gave a `StackOverflowError` on `10^5` stars. The two loop versions finished and agreed with each other.

![Decode ways II edge cases](svgs/dsedge_cases.svg)

---

# Q5. Count Ways to Partition a Set into K Subsets

### Problem description

Given two numbers `n` and `k`, where `n` is the number of elements in a set, find the number of ways to partition the set into `k` non-empty subsets. The order of the subsets does not matter.

### Constraints

- `1 <= k <= n`
- `n <= 15` for the `int` code below. At `n = 16` the answers for `k = 6` and `k = 7` no longer fit in an `int`.

### Examples

- **Example 1:** `n = 3`, `k = 2` → `3`. For the set {1, 2, 3}: `{1,2}, {3}`, then `{1}, {2,3}`, then `{1,3}, {2}`.
- **Example 2:** `n = 3`, `k = 1` → `1`. The only way is `{1,2,3}`.

![Partition a set into k subsets: what it asks](svgs/ps_ask.svg)

### Java code — memoization

```java
// https://www.geeksforgeeks.org/count-number-of-ways-to-partition-a-set-into-k-subsets/
public static int noOfWays(int n, int k, int[][] dp) {
    if (k == 1) {
        return dp[n][k] = 1;
    }
    if (n == k) {
        return dp[n][k] = 1;
    }

    if (dp[n][k] != 0)
        return dp[n][k];

    int uniqueGroup = noOfWays(n - 1, k - 1, dp);
    int partOfExisGroup = noOfWays(n - 1, k, dp) * k;

    return dp[n][k] = uniqueGroup + partOfExisGroup;
}
```

### The logic

Think of people and teams. One person either:
- **starts a new team**: the other `n - 1` people make `k - 1` teams → `noOfWays(n-1, k-1)`;
- **joins one of the `k` teams**: the other `n - 1` people already made `k` teams → `k * noOfWays(n-1, k)`.

Base cases:
- `k == 1`: everyone is in one set → 1 way;
- `n == k`: everyone is alone → 1 way. Without this case the recursion would reach `n < k`.

![The logic: start a new team, or join one](svgs/ps_logic.svg)

### Dry run

`{A, B, C, D, E}` into 3 subsets → `25`:

![Dry run for n = 5, k = 3](svgs/ps_dry.svg)

### A second way: combinations

Instead of giving the choice to the person, **give the choice to the group**. For `n = 4`, `k = 2`, choose who is in the first group:
- `4C1 + 4C2 + 4C3 = 2^4 - 4C0 - 4C4 = 14`.
- This counts every split **twice**, because `{A} | {B,C,D}` and `{B,C,D} | {A}` are the same split. So divide by `2!` → **7**.
- In the same way for `n = 3`, `k = 2`: `3C1 + 3C2 = 2^3 - 3C0 - 3C3 = 6`, and `6 / 2 = 3`.
- To avoid the double counting, keep one person fixed in the first group and choose who joins: `3C0 + 3C1 + 3C2 = 7`.

![A second way: give the choice to the group](svgs/ps_comb.svg)

The recurrence tree is **taller**, and the combination tree is **wider**. The recurrence does `O(1)` work per state. The combination method loops over every group size, so it does `O(n)` work per state. The recurrence is the one worth writing.

### Time and space complexity

- **Time:** `O(n · k)`. There are `n · k` states with `O(1)` work each. The combination method is `O(n^2 · k)`. Without `dp` the recursion is exponential.
- **Space:** `O(n · k)` for `dp` + `O(n)` recursion stack.

### Remember

- These values are the **Stirling numbers of the second kind**, `S(n, k)`.
- `0` is the empty marker in `dp`. That is safe only because a valid answer here is never 0. If 0 could be an answer, fill the table with `-1`, as in Q1 to Q4.

![Partition into k subsets edge cases](svgs/psedge_cases.svg)

