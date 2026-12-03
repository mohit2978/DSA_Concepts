# Target set: coin change with an infinite supply of coins

Coins `{2, 3, 5, 7}`, target `10`, every coin can be used any number of times. Two different questions can be asked:

1. **Permutations:** how many ordered sequences of coins add up to the target? (`2 2 3 3`, `3 2 2 3`, `2 3 3 2` ... are all different.)
2. **Combinations:** how many multisets add up to the target? (`2 2 3 3` is one way, whatever the order.)

#### Permutation vs combination: coins {2, 3, 5, 7}, target 10

![p1 idea](svgs/p1_idea.svg)

---

# Q1. Coin change: number of permutations

## Explanation

For the target `tar`, the **last** coin can be any coin that fits, so `f(tar) = Σ f(tar - coin)` over all coins. The loop over coins always starts from 0 (we may go back to an earlier coin), which is why the order matters. Only `tar` changes, so a 1D `dp` is enough.

#### Permutation recursion tree: coins {1, 2}, target 4

![p2 tree](svgs/p2_tree.svg)

## Memoization

`dp` is filled with -1 (not 0), because 0 can be a real answer: no way exists when every coin is bigger than the target.

```java
public class Main {
    public static int coinChange_perm_memo(int[] coins,int tar,int[] dp){
        if(tar ==0) return dp[tar]=1;
        if(dp[tar]!=-1) return dp[tar];
        int count=0;
        for(int coin:coins){
            if(tar-coin>=0){
                count+=coinChange_perm_memo(coins,tar-coin,dp);
            }
        }
        return dp[tar]=count;
    }
    public static int coinChange(int[] coins, int amount) {
        if(amount==0) return 0;
        int[] dp=new int[amount+1];
        //System.out.print(dp.length+" ");
        Arrays.fill(dp,-1);
        int res= coinChange_perm_memo(coins,amount,dp);

        return res;
    }

    public static void main(String[] args) throws Exception {
        Scanner scn=new Scanner(System.in);
        int n=scn.nextInt();
        int [] coins=new int[n];
        for(int i=0;i<n;i++){
            coins[i]=scn.nextInt();
        }
        int amount=scn.nextInt();
        System.out.println(coinChange(coins,amount));
    }
}
```

## Tabulation

`dp[tar]` needs smaller targets only, so fill from left to right.

```java
public class Main {
    public static int coinChange_perm_memo(int[] coins,int Tar,int[] dp){
        for(int tar=0;tar<=Tar;tar++){
            if(tar ==0)  {
                dp[tar]=1;
                continue;
            }
            int count=0;
            for(int coin:coins){
                if(tar-coin>=0){
                    count+=dp[tar-coin];
                }
            }
            dp[tar]=count;
        }
        return dp[Tar];

    }
    public static int coinChange(int[] coins, int amount) {
        if(amount==0) return 0;
        int[] dp=new int[amount+1];
        Arrays.fill(dp,-1);
        int res= coinChange_perm_memo(coins,amount,dp);

        return res;
    }

    public static void main(String[] args) throws Exception {
        Scanner scn=new Scanner(System.in);
        int n=scn.nextInt();
        int [] coins=new int[n];
        for(int i=0;i<n;i++){
            coins[i]=scn.nextInt();
        }
        int amount=scn.nextInt();
        System.out.println(coinChange(coins,amount));
    }
}
```

### Shorter version

The `tar == 0` case moves out of the loop as `dp[0] = 1`. Time O(n × target).

```java
public static int coinChangePermutation_DP(int[] arr, int Tar, int[] dp) {
    dp[0] = 1;
    for (int tar = 0; tar <= Tar; tar++) {
        for (int ele : arr) {
            if (tar - ele >= 0) {
                dp[tar] += dp[tar - ele];
            }
        }
    }

    return dp[Tar];
}
```

#### Permutation tabulation: coins {2, 3, 5, 7}, target 10

![p3 tab](svgs/p3_tab.svg)

## Time and space complexity

#### Time and space complexity

![p4 tc](svgs/p4_tc.svg)

## Edge cases

![p edge cases](svgs/pedge_cases.svg)

---

# Q2. Coin Change II (LeetCode 518): number of combinations

Link--> https://leetcode.com/problems/coin-change-ii/

## Question

Given an integer array `coins` of different denominations and an integer `amount`, return the number of combinations that make up that amount. If it cannot be made, return 0. You have an infinite number of each coin. The answer fits in a signed 32-bit integer.

```text
Input:  amount = 5, coins = [1, 2, 5]
Output: 4
Explanation: 5 = 5, 5 = 2+2+1, 5 = 2+1+1+1, 5 = 1+1+1+1+1

Input:  amount = 3, coins = [2]
Output: 0

Input:  amount = 10, coins = [10]
Output: 1
```

### Constraints

- `1 <= coins.length <= 300`
- `1 <= coins[i] <= 5000`
- All values of `coins` are unique.
- `0 <= amount <= 5000`

## Explanation

Make sure that once a coin is passed, it is never used again: **look ahead, never back**. In the 1D code this is done by swapping the two loops of the permutation code: the coin loop goes outside, so all copies of coin 1 are placed before any coin 2, and `2 + 1` can never be built after `1 + 2`.

#### Why the loop order decides permutation vs combination

![c2 order](svgs/c2_order.svg)

## Recursion (from the pages)

Pass the index `idx` and loop from `idx`, never from 0:

```java
public static int coinChangeCombination(int[] arr, int tar, int idx) {
    if (tar == 0) {
        return 1;
    }
    int count = 0;
    for (int i = idx; i < arr.length; i++)
        if (tar - arr[i] >= 0) {
            count += coinChangeCombination(arr, tar, i);
        }

    return count;
}
```

## Memoized version (from the pages)

```java
public static int coinChangeCombination(int[] arr, int tar, int idx, int[][] dp) {
    if (tar == 0) {
        return dp[idx][tar] = 1;
    }
    int count = 0;
    for (int i = idx; i < arr.length; i++)
        if (tar - arr[i] >= 0) {
            count += coinChangeCombination(arr, tar - arr[i], i, dp);
        }

    return dp[idx][tar] = count;
}
```

In combination questions repetition is rare (each `(idx, tar)` pair is reached by a unique order), so memoization helps little and its time is close to the recursion.

#### Checking the recursive / memo codes from the pages

![c4 check](svgs/c4_check.svg)

## 1D tabulation (submitted)

Coin outer loop, target inner loop, starting at `tar = coin` (smaller targets cannot use the coin). Time O(n × target).

```java
class Solution {
public static int coinChange_comb(int[] coins,int Tar,int[] dp){
        dp[0]=1;
        
        for(int coin:coins)
        {
         for(int tar=coin;tar<=Tar;tar++){
          if(tar-coin>=0){
              dp[tar]+=dp[tar-coin];
          }
              
       }
         
    }
    return dp[Tar];
    }
    public int change(int amount, int[] coins) {
  
        if(amount==0) return 1;
        int[] dp=new int[amount+1];
       
        int res= coinChange_comb(coins,amount,dp);
       
        return res;
    }
}
```

#### Combination 1D tabulation, one row per coin pass

![c1 tab](svgs/c1_tab.svg)

## Index from the end (arr.length - 1 down to 0)

A small change: go from the last index to 0. The table is the same idea, mirrored; `dp[i][tar] = Σ dp[idx][tar - arr[idx]]`.

```java
public static void coinChnage() {
    int[] arr = { 2, 3, 5, 7 };
    int tar = 10;

    int[][] dp = new int[arr.length][tar + 1];
    System.out.println(coinChangeCombination(arr, tar, arr.length - 1, dp));

    print2D(dp);
}

public static int coinChangeCombination(int[] arr, int tar, int li, int[][] dp) {
    if (tar == 0) {
        return dp[li][tar] = 1;
    }
    int count = 0;
    for (int i = li; i >= 0; i--)
        if (tar - arr[i] >= 0) {
            count += coinChangeCombination(arr, tar - arr[i], i, dp);
        }

    return dp[li][tar] = count;
}
```

## 2D tabulation with an idx loop

`dp[i][tar]` = ways using coins `0..i`. The extra loop over `idx` makes it O(n² × target), so prefer the 1D version (it was accepted, but slow).

```java
public static int coinChange_comb(int[] coins,int Tar,int[][] dp){
    for(int i=0;i<dp.length;i++){
        for(int tar=0;tar<dp[0].length;tar++){
            if(tar==0) {
                dp[i][tar]=1;
                continue;
            }
            for(int idx=0;idx<=i;idx++){
            if(tar-coins[idx]>=0){
                dp[i][tar]+=dp[idx][tar-coins[idx]];
            }
        }
     }
    }
    return dp[coins.length-1][Tar];
     
    }
    public int change(int amount, int[] coins) {
  
        if(amount==0) return 1;
        int[][] dp=new int[coins.length][amount+1];
       
        int res=coinChange_comb(coins,amount,dp);
       
        return res;
       
    }
```

#### 2D tabulation with the extra idx loop (code 2 in the notes)

![c3 2d](svgs/c3_2d.svg)

### The same with li from the end

```java
public static int coinChangeCombination_2DP(int[] arr, int Tar, int LI, int[][] dp) {

    for (int li = 0; li <= LI; li++) {
        for (int tar = 0; tar <= Tar; tar++) {
            if (tar == 0) {
                dp[li][tar] = 1;
                continue;
            }

            for (int i = li; i >= 0; i--)
                if (tar - arr[i] >= 0) {
                    dp[li][tar] += dp[i][tar - arr[i]];
                }
        }
    }

    return dp[LI][Tar];
}
```

Whoever sees the pattern in this 2D table can squeeze it into the 1D code: row `i` starts as row `i - 1` and only the cells `tar >= coins[i]` change.

## Time and space complexity

#### Time and space complexity

![c5 tc](svgs/c5_tc.svg)

## Edge cases

![c edge cases](svgs/cedge_cases.svg)

---

# Q3. Coin Change (LeetCode 322): fewest coins

Link--> https://leetcode.com/problems/coin-change/

## Question

Given coins of different denominations and an amount, return the fewest number of coins needed to make up that amount, or -1 if it cannot be made. You have an infinite number of each coin.

```text
Input:  coins = [1, 2, 5], amount = 11
Output: 3
Explanation: 11 = 5 + 5 + 1

Input:  coins = [2], amount = 3
Output: -1

Input:  coins = [1], amount = 0
Output: 0
```

### Constraints

- `1 <= coins.length <= 12`
- `1 <= coins[i] <= 2^31 - 1`
- `0 <= amount <= 10^4`

## Explanation

We only need the minimum, so permutation or combination does not matter: the easier permutation-style loop is used. `-1` cannot be stored in the DP (it would become the minimum), so a big value is used as infinity: `1e8` = impossible, `1e9` = not computed yet.

## Memoization

```java
class Solution {
    public int coinChange_perm_memo(int[] coins,int tar,int[] dp){
        if(tar ==0) return dp[tar]= 0;
        if(dp[tar]!=(int)1e9) return dp[tar];
        int min=(int)1e8;
        for(int coin:coins){
            if(tar-coin>=0){
                min=Math.min(min,coinChange_perm_memo(coins,tar-coin,dp)+1);
            }
        }
        return dp[tar]=min;
    }
    public int coinChange(int[] coins, int amount) {
        if(amount==0) return 0;
        int[] dp=new int[amount+1];
        //System.out.print(dp.length+" ");
        Arrays.fill(dp,(int)1e9);
        int res= coinChange_perm_memo(coins,amount,dp);

        return res!=(int)1e8?res:-1;
    }
}
```

## Tabulation (first version)

Here `min` is updated inside the `if`, and if no coin fits, `dp[tar]` keeps the fill value `1e9` (coins `[2]`, amount `1`), so both sentinels are checked at the end.

```java
class Solution {
    public int coinChange_perm_memo(int[] coins,int Tar,int[] dp){
        for(int tar=0;tar<=Tar;tar++){
            if(tar ==0) {
                dp[tar]= 0;
                continue;
            }
            int min=(int)1e8;
            for(int coin:coins){
                if(tar-coin>=0){
                    dp[tar]=Math.min(min,dp[tar-coin]+1);
                    min=dp[tar];
                }
            }

        }
        return dp[Tar];

    }
    public int coinChange(int[] coins, int amount) {
        if(amount==0) return 0;
        int[] dp=new int[amount+1];
        //System.out.print(dp.length+" ");
        Arrays.fill(dp,(int)1e9);
        int res= coinChange_perm_memo(coins,amount,dp);

        return res!=(int)1e8&&res!=(int)1e9?res:-1;
    }
}
```

## Tabulation (simpler)

```java
class Solution {
    public int coinChange_perm_memo(int[] coins,int Tar,int[] dp){
        for(int tar=0;tar<=Tar;tar++){
            if(tar ==0) {
                dp[tar]= 0;
                continue;
            }
            int min=(int)1e8;
            for(int coin:coins){
                if(tar-coin>=0){
                    min=Math.min(min,dp[tar-coin]+1);
                }
            }
            dp[tar]=min;
        }

        return dp[Tar];

    }
    public int coinChange(int[] coins, int amount) {
        if(amount==0) return 0;
        int[] dp=new int[amount+1];
        //System.out.print(dp.length+" ");
        Arrays.fill(dp,(int)1e9);
        int res= coinChange_perm_memo(coins,amount,dp);

        return res!=(int)1e8?res:-1;
    }
}
```

#### Coin change (min coins) tabulation: coins [1, 2, 5], amount 11

![m1 tab](svgs/m1_tab.svg)

#### Why 1e8 and 1e9 (impossible vs not computed)

![m2 inf](svgs/m2_inf.svg)

## Time and space complexity

#### Time and space complexity

![m3 tc](svgs/m3_tc.svg)

## Edge cases

![m edge cases](svgs/medge_cases.svg)

---

# Q4. Combination Sum IV (LeetCode 377)

Link--> https://leetcode.com/problems/combination-sum-iv/

## Question

Given an array of distinct integers `nums` and a target integer `target`, return the number of possible combinations that add up to `target`. Different sequences are counted as different combinations.

```text
Input:  nums = [1, 2, 3], target = 4
Output: 7
Explanation: (1,1,1,1), (1,1,2), (1,2,1), (1,3), (2,1,1), (2,2), (3,1)

Input:  nums = [9], target = 3
Output: 0
```

### Constraints

- `1 <= nums.length <= 200`
- `1 <= nums[i] <= 1000`
- All elements of `nums` are unique.
- `1 <= target <= 1000`

#### Combination Sum IV: nums [1, 2, 3], target 4

![s1 idea](svgs/s1_idea.svg)

## Code (coin change permutation)

```java
class Solution {
    public static int coinChange_perm(int[] coins,int Tar,int[] dp){
        dp[0]=1;
        for(int tar=0;tar<=Tar;tar++)
        {   for(int coin:coins)
            {
                if(tar-coin>=0){
                    dp[tar]+=dp[tar-coin];
                }

            }

        }
        return dp[Tar];
    }
    public int combinationSum4(int[] nums, int target) {
        if(target==0) return 1;
        int[] dp=new int[target+1];

        int res= coinChange_perm(nums,target,dp);

        return res;
    }
}
```

### Follow-up: negative numbers

A good interview question to think about.

#### Follow-up: negative numbers

![s2 neg](svgs/s2_neg.svg)

## Edge cases

![s edge cases](svgs/sedge_cases.svg)

---

# Q5. Number of solutions of a linear equation of n variables

## Question

Given a linear equation of n variables with positive integer coefficients, find the number of non-negative integer solutions.

```text
Input:  coeff = [1, 2], rhs = 5
Output: 3
Explanation: x + 2y = 5 has (x=3,y=1), (x=1,y=2), (x=5,y=0).

Input:  coeff = [2, 2, 3], rhs = 4
Output: 3
Explanation: 2x + 2y + 3z = 4 has (0,2,0), (2,0,0), (1,1,0).
```

## Explanation

"How many 1s and 2s make 5?" A solution only counts how many times each coefficient is used, so it is **coin change combination**. Duplicates in the coefficient array do not matter: they are different variables (x and y), each with infinite supply.

Why not permutations here? `x` and `y` are counts, not an order: `(x = 1, y = 2)` is one solution however the coins are arranged.

#### Linear equation = coin change combination

![l1 idea](svgs/l1_idea.svg)

## Code (copied from Coin Change II)

```java
class Solution
{
    public static int coinChange_comb(int[] coins,int Tar,int[] dp){
        dp[0]=1;

        for(int coin:coins)
        {
            for(int tar=coin;tar<=Tar;tar++){
                if(tar-coin>=0){
                    dp[tar]+=dp[tar-coin];
                }

            }

        }
        return dp[Tar];
    }
    public static int count(int[] coeff, int rhs)
    {
        if(rhs==0) return 1;
        int[] dp=new int[rhs+1];

        int res= coinChange_comb(coeff,rhs,dp);

        return res;
    }
}
```

## Printing every solution (backtracking with coff[])

```java
public static int numberOfSolution(int[] arr, int Tar, int idx, int[] coff) {
    if (Tar == 0) {
        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + "(" + coff[i] + ") + ");
        }
        System.out.println();

        return 1;
    }

    int count = 0;
    for (int i = idx; i < arr.length; i++) {
        if (Tar - arr[i] >= 0) {
            coff[i]++;
            count += numberOfSolution(arr, Tar - arr[i], i, coff);
            coff[i]--;
        }
    }

    return count;
}
```

```java
int tar = 4;
System.out.println(numberOfSolution(arr, tar, 0, new int[arr.length]));
```

### With a nicer print

```java
public static int numberOfSolution(int[] arr, int Tar, int aTar, int idx, int[] coff) {
    if (Tar == 0) {
        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + "(" + coff[i] + ")");
            if (i != arr.length - 1)
                System.out.print(" + ");
        }

        System.out.println(" = " + aTar);

        return 1;
    }

    int count = 0;
    for (int i = idx; i < arr.length; i++) {
        if (Tar - arr[i] >= 0) {
            coff[i]++;
            count += numberOfSolution(arr, Tar - arr[i], aTar, i, coff);
            coff[i]--;
        }
    }

    return count;
}
```

#### Printing the solutions: 2x + 2y + 3z = 4

![l2 print](svgs/l2_print.svg)

## Edge cases

![l edge cases](svgs/ledge_cases.svg)

---

# Summary

- In this whole set, coins have an **infinite supply**.
- Combination: always look ahead, never back (loop from `idx`, or coin loop outside).
- Permutation: every coin can be the last one (loop from 0, or target loop outside).
- Coin change could not be done with the plain subsequence (take / skip) method for permutations; that would need a 2D DP over `(i, tar)`.
- With infinite supply the repetition is small; with single supply (0/1) much more repetition appears.
