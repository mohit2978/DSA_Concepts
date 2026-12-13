# Dice and Friends Pairing

Three questions:
1. Friends Pairing — count the ways
2. Board Path with a Dice — count the ways
3. Friends Pairing — print all the ways

---

# Q1. Friends Pairing — count the ways (Easy)

### Problem description

Given `N` friends, each one can remain single or can be paired up with some other friend. Each friend can be paired only once. Find the total number of ways in which friends can remain single or can be paired up.

Since the answer can be very large, return it **modulo** `10^9 + 7`.

### Constraints

- `1 <= N <= 10^4`
- Expected: `O(N)` time and `O(1)` extra space.

### Examples

- **Example 1:** `N = 3` → `4`
  - `{1}, {2}, {3}`: all single
  - `{1}, {2,3}`: 2 and 3 paired, 1 single
  - `{1,2}, {3}`: 1 and 2 paired, 3 single
  - `{1,3}, {2}`: 1 and 3 paired, 2 single
  - `{1,2}` and `{2,1}` are the same.
- **Example 2:** `N = 2` → `2`. Both are single, or 1 and 2 are paired.

![Friends pairing: what it asks](svgs/fp_ask.svg)

### Java code — memoization

```java
class Solution
{
    public long cfp(int n,long [] dp,long mod){
        if(n==0||n==1) return dp[n]=1;
        if(dp[n]!=0) return dp[n];
        return dp[n]=(cfp(n-1,dp,mod)+(n-1)*cfp(n-2,dp,mod))%mod;
    }

    public long countFriendsPairings(int n)
    {
        long mod=(long)(1e9+7);
        long dp[]=new long[n+1];
        return cfp(n,dp,mod);
    }
}
```

### Java code — tabulation

```java
class Solution
{
    public long countFriendsPairings(int N)
    {
        long mod=(long)(1e9+7);
        long dp[]=new long[N+1];
        for(int n=0;n<=N;n++){
            if(n==0||n==1) {
                dp[n]=1;
                continue;
            }

            dp[n]=(dp[n-1]+(n-1)*dp[n-2])%mod;
        }
        return dp[N];
    }
}
```

### Java code — two variables (space optimised)

```java
class Solution
{
    public long countFriendsPairings(int N)
    {
        long mod=(long)(1e9+7);
        long n1=1;
        long n2=1;
        for(int n=0;n<N;n++){
            long res=(n2+(n+1)*n1)%mod;
            n1=n2;
            n2=res;
        }
        return n1;
    }
}
```

### The logic

**Faith:** one friend either stays single or goes in a pair. The function already knows the answer for the friends who are left.

- **Stays single:** `n - 1` friends are left → `f(n - 1)`.
- **Goes in a pair:** there are `n - 1` friends to pair with, and `n - 2` friends are left each time → `(n - 1) * f(n - 2)`.
- `f(n) = f(n - 1) + (n - 1) * f(n - 2)`
- **Base case:** with 0 or 1 friends left there is only one way → `f(0) = f(1) = 1`.

![The logic: stay single, or pick a partner](svgs/fp_logic.svg)

### Dry run — memoization

![Friends pairing memoization dry run for n = 4](svgs/fp_memo_dry.svg)

### Dry run — tabulation

For `n = 4` the `dp` array is `1 1 2 4 10`. It fills from left to right, and the first two cells are the base case.

![Friends pairing tabulation dry run for N = 5](svgs/fp_tab_dry.svg)

### Dry run — two variables

- Only the previous two values are needed, so the whole array is not.
- **Why the multiplier is `n + 1`:** the formula uses `n - 1`, starting from `n = 2`. This loop starts from `n = 0`, so it is 2 behind: `(n + 2) - 1 = n + 1`.
- The loop runs `N` times, and then `n1` is the answer.

![Friends pairing two-variable dry run for N = 4](svgs/fp_opt_dry.svg)

### Time and space complexity

| Version | Time | Space |
|---|---|---|
| Memoization | `O(N)` | `O(N)` dp + `O(N)` stack |
| Tabulation | `O(N)` | `O(N)` dp |
| Two variables | `O(N)` | `O(1)` |

> **Note (tested):** all three are correct for every `N` from 0 to 2000. At `N = 10^4` the memoized version gave a `StackOverflowError` with Java's default stack; the two loop versions work.

![Friends pairing edge cases](svgs/fpedge_cases.svg)

---

# Q2. Board Path with a Dice — count the ways

### Problem description

You stand on cell `sp` of a straight board and must reach cell `ep`. Each throw of a dice moves you forward by 1 to 6 cells. Count the different sequences of throws that land **exactly** on `ep`.

### Constraints

- `0 <= sp <= ep`
- `ep - sp <= 32` for the `int` codes below. At a distance of 33 the answer no longer fits in an `int`.

### Examples

- **Example 1:** `sp = 0`, `ep = 10` → `492`
- **Example 2:** `sp = 7`, `ep = 10` → `4`. The throws are `1+1+1`, `1+2`, `2+1` and `3`.

![Board path with a dice: what it asks](svgs/bp_ask.svg)

### Java code — memoization

```java
public static int boardPath_memo(int sp, int ep, int[] dp) {
    if (sp == ep) {
        return dp[sp] = 1;
    }

    if (dp[sp] != 0)
        return dp[sp];

    int count = 0;
    for (int dice = 1; dice <= 6 && sp + dice <= ep; dice++) {
        count += boardPath_memo(sp + dice, ep, dp);
    }

    return dp[sp] = count;
}
```

### Java code — tabulation

```java
public static int boardPath_DP(int SP, int ep, int[] dp) {
    for (int sp = ep; sp >= SP; sp--) {
        if (sp == ep) {
            dp[sp] = 1;
            continue;
        }

        int count = 0;
        for (int dice = 1; dice <= 6 && sp + dice <= ep; dice++) {
            count += dp[sp + dice];// boardPath_memo(sp + dice, ep, dp);
        }

        dp[sp] = count;
    }

    return dp[SP];
}
```

> **Added:** the last line `return dp[SP];` was missing, so the method did not compile.

### Java code — LinkedList, 7 nodes (added)

This is the code for the LinkedList method drawn on the handwritten pages:

```java
public static int boardPath_LL(int SP, int ep) {
    LinkedList<Integer> ll = new LinkedList<>();
    for (int sp = ep; sp >= SP; sp--) {
        if (sp >= ep - 1) {          // the first two cells are 1 and 1
            ll.addFirst(1);
            continue;
        }

        if (ll.size() <= 6)          // fewer than 7 nodes: nothing to subtract
            ll.addFirst(2 * ll.getFirst());
        else                         // 7 nodes: subtract the tail and drop it
            ll.addFirst(2 * ll.getFirst() - ll.removeLast());
    }

    return ll.getFirst();
}
```

### The logic

- From cell `sp`, try all six throws: `count(sp) = count(sp + 1) + … + count(sp + 6)`.
- A throw that goes past `ep` is not allowed, so the loop stops at `sp + dice <= ep`.
- **Base case:** `sp == ep` → 1 way.
- `(7, 10)` is reached by `1 + 6` and by `6 + 1`. The state is the same, so DP applies.
- `dp` uses `0` as the empty marker. This is safe because every cell has at least 1 way (throw 1 every time).

![The logic: the recursion tree of (0, 10)](svgs/bp_logic.svg)

### Dry run — memoization

![Board path memoization dry run from 0 to 10](svgs/bp_memo_dry.svg)

### Dry run — tabulation

Each cell reads the cells to its **right**, so the loop goes from `ep` down to `SP`.

![Board path tabulation dry run from 10 down to 0](svgs/bp_tab_dry.svg)

### From 6 additions to one step

Look at the `dp` array: `492 248 125 63 32 16 8 4 2 1 1`.

- The first two values from the right are 1 and 1. Then each value is **double** the one before it, up to 32.
- After that the six-cell window is full. When it slides, one cell comes in and one goes out:
  `count(sp) = 2 * count(sp + 1) - count(sp + 7)`
- For example `2 * 32 - 1 = 63`, `2 * 63 - 1 = 125`, `2 * 125 - 2 = 248`.

![Why one subtraction is enough: a sliding window](svgs/bp_window.svg)

So only the last 7 values are needed. Keep them in a LinkedList:
- fewer than 7 nodes: `addFirst(2 * head)`;
- 7 nodes: `addFirst(2 * head - tail)` and `removeLast()`.

![Board path LinkedList dry run](svgs/bp_ll_dry.svg)

### Time and space complexity

`n = ep - sp` is the distance to cover.

| Version | Time | Space |
|---|---|---|
| Plain recursion | exponential, at most `O(6^n)` | `O(n)` stack |
| Memoization | `O(6n)` = `O(n)` | `O(n)` dp + `O(n)` stack |
| Tabulation | `O(6n)` = `O(n)` | `O(n)` dp |
| LinkedList | `O(n)`, one step per cell | `O(7)` = `O(1)` |

![Board path edge cases](svgs/bpedge_cases.svg)

---

# Q3. Friends Pairing — print all the ways

### Problem description

Given the friends as a string, where each character is one friend, print every way in which they can remain single or be paired up. Return the number of ways.

### Constraints

- All characters are different.
- The length should be small, because the number of lines grows very fast: 9 friends already give 2620 lines.

### Examples

- **Example 1:** `friends = "ABC"` → prints `A B C`, `A BC`, `AB C`, `AC B` and returns `4`
- **Example 2:** `friends = "AB"` → prints `A B`, `AB` and returns `2`

![Print all friends pairings: what it asks](svgs/pf_ask.svg)

### Java code

```java
public static long printFriendsPairing(String friends, String ans) {
    if (friends.length() == 0) {
        System.out.println(ans);
        return 1;
    }

    char ch = friends.charAt(0);
    long count = 0;
    count += printFriendsPairing(friends.substring(1), ans + ch + " ");
    for (int i = 1; i < friends.length(); i++) {
        String rstr = friends.substring(1, i) + friends.substring(i + 1);
        count += printFriendsPairing(rstr, ans + ch + friends.charAt(i) + " ");
    }

    return count;
}
```

### The logic

The first friend has two choices:
- **stay single:** recurse on `friends.substring(1)`;
- **pair with friend `i`:** remove both friends, and recurse on the rest.

When nobody is left, `ans` is one complete arrangement, so print it and return 1.

![The logic: the first friend decides](svgs/pf_logic.svg)

### Removing the paired friend with substring

For `ABCDEF` with the pair `AD` (`i = 3`), `BCEF` must be passed on:

![How the paired friend is removed with substring](svgs/pf_substring.svg)

| Language | Function | Second argument | Code for this step |
|---|---|---|---|
| Java | `substring(start, end)` | end index, **not included** | `substring(1, i) + substring(i + 1)` |
| C++ | `substr(start, length)` | **length** | `substr(1, i - 1) + substr(i + 1)` |

Without `substring`, a `visited` array would be needed to mark the friends already used.

### Dry run

![Dry run of printFriendsPairing for ABC](svgs/pf_dry.svg)

### Time and space complexity

- **Time:** at least `O(n · f(n))`, where `f(n)` is the count from Q1, because `f(n)` lines of about `n` characters are printed. This is **exponential, not `O(n)`**. `dp` cannot help, because every line must be printed. With the string copies, the upper bound is `O(n^2 · f(n))`.
- **Space:** `O(n^2)`. The recursion is at most `n` deep, and each level keeps its own strings of length `O(n)`.

> **Note (tested):** the printed lines and the returned count match a brute force for 0 to 9 friends.

![Print friends pairing edge cases](svgs/pfedge_cases.svg)

### Remember for DP on strings

A **subsequence** moves in one direction only. You may pick or skip any character, but you can never go back. From `ABCDE`, going left to right, `BDE`, `DE` and `BE` are subsequences.

