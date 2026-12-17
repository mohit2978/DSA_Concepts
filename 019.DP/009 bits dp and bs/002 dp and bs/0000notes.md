# DP and binary search, then greedy

**DP assignment:** Super Egg Drop and Burst Balloons are very important problems on **MCM** (matrix chain multiplication style DP). Let's first see the egg drop problem.

## Q1. Super Egg Drop (LeetCode 887)

You are given `k` identical eggs and a building with `n` floors labelled `1` to `n`. There is a floor `f` (`0 <= f <= n`) such that any egg dropped at a floor **higher** than `f` breaks, and any egg dropped **at or below** `f` does not break. Each move, you take an unbroken egg and drop it from any floor `x` (`1 <= x <= n`). A broken egg cannot be used again; an egg that does not break can be reused.

Return the **minimum number of moves** needed to determine, **with certainty**, the value of `f`.

* The question is **not** to find the floor `f` itself; it asks for the minimum number of attempts that is guaranteed to find it, whatever `f` is.
* `f` is called the critical (or threshold) floor. An egg can break even at the 1st floor, and there can also be a case where the egg does not break even at the n-th floor.

#### Constraints
- `1 <= k <= 100`
- `1 <= n <= 10^4`

#### Examples
```text
Input: k = 1, n = 2     Output: 2
Input: k = 2, n = 6     Output: 3
Input: k = 3, n = 14    Output: 4
```

![Super egg drop question](svgs/egg_question.svg)

### Recurrence

Drop the egg from floor `i`:
* if it **breaks**, `f` is below `i`: we have `k - 1` eggs and the `i - 1` floors below → `solve(k - 1, i - 1)`;
* if it does **not** break, `f` is `i` or higher, so we go to the `n - i` floors above it (treat them as the whole building) and search up → `solve(k, n - i)`.

Base cases:
* if eggs = 0, no attempts are possible → 0;
* if floors = 0, nothing to test → 0;
* if eggs = 1, in the worst case we must go floor by floor up to `n` → return `n`.

### When `min`, when `max`?

* We write **max** wherever we don't know the outcome, so we consider the **worst case**. Whether the egg breaks is not in our hands, so we take `max(break, not break)`. It is like planning a trip without knowing if a room will be free: you plan for the longest possible stay.
* We write **min** wherever we have full knowledge and the choice is ours. We choose the floor, so we take the minimum over all floors. It is like a trip where everything is known: you pick the shortest plan.
* So: when we don't know, take the max (the worst of the worst cases); when we know, take the best.
* The same trick gives the **longest path**: in Dijkstra / Floyd-Warshall, put −1 × the weights in the matrix and you get the longest path.

![When min and when max](svgs/egg_minmax.svg)

### Memoized code (gives TLE)

> This memoised code gives TLE: it tries every floor for every state. Some optimisation is needed.

```java
class Solution {
    private int solve(int k,int n,int[][] dp){
        if(k==0||n==0) return dp[k][n]=0;
        if(k==1) return dp[k][n]=n;
        if(dp[k][n]!=-1) return dp[k][n];
        int res=Integer.MAX_VALUE;
        int tres=0;
        for(int i=1;i<=n;i++){
            int r1=solve(k,n-i,dp);
            int r2=solve(k-1,i-1,dp);
            tres=Math.max(r1,r2);
            res=Math.min(tres,res);
        }
        return dp[k][n]=res+1;
    }
    public int superEggDrop(int k, int n) {
        int[][] dp=new int[k+1][n+1];
        for(int[] d:dp){
            Arrays.fill(d,-1);
        }
        return  solve(k,n,dp);
    }
}
```

* **TC:** $O(k \cdot n^2)$: $k \cdot n$ states, each trying $n$ floors.
* **SC:** $O(n \cdot k)$ for `dp` (+ recursion stack).

### Tabulation

```java
class Solution {
    public int superEggDrop(int K, int N) {
        int[][] dp=new int[K+1][N+1];
        for(int[] d:dp){
            Arrays.fill(d,-1);
        }
        for(int k=0;k<K+1;k++){
            for(int n=0;n<N+1;n++){
                if(k==0||n==0) {
                    dp[k][n]=0;
                    continue;}
                if(k==1) {
                    dp[k][n]=n;
                    continue;}

                int res=Integer.MAX_VALUE;
                int tres=0;
                for(int i=1;i<=n;i++){
                    int r1=dp[k][n-i];
                    int r2=dp[k-1][i-1];
                    tres=Math.max(r1,r2);
                    res=Math.min(tres,res);
                }
                dp[k][n]=res+1;
            }
        }
        return dp[K][N];
    }
}
```

![Tabulation dry run](svgs/egg_tab.svg)

### Optimisation: binary search on the floor

If we use binary search on `n` floors we need about $\log_2 n$ eggs: for $10^9$ floors, $\log_2(10^9) \approx 30$ eggs. Think of the building as horizontal: if the egg does not break at the k-th floor, we will not go down; obviously we go up.

**When to apply binary search?** When the search space can be partitioned in the middle, and comparing the middle value lets us eliminate one side.

Here, for a fixed cell `dp[k][n]`:
* `r1 = dp[k][n - i]` (not break) **decreases** as `i` grows (fewer floors above);
* `r2 = dp[k - 1][i - 1]` (break) **increases** as `i` grows (more floors below).

`max(r1, r2)` is smallest where the two curves cross. If `r2 < r1` (the break side is still the smaller one), the crossing is to the right, so `lo = mid + 1`; otherwise `hi = mid - 1`.

![Why binary search works](svgs/egg_bs.svg)

### Binary search on tabulation

```java
class Solution {

    public int superEggDrop(int K, int N) {
        int[][] dp=new int[K+1][N+1];
        for(int[] d:dp){
            Arrays.fill(d,-1);
        }
        for(int k=0;k<K+1;k++){
            for(int n=0;n<N+1;n++){
                if(k==0||n==0) {
                    dp[k][n]=0;
                    continue;}
                if(k==1) {
                    dp[k][n]=n;
                    continue;}

                int res=Integer.MAX_VALUE;
                int tres=0;
                int lo=1, hi=n;
                while(lo<=hi){
                    int mid=lo+(hi-lo)/2;
                    //not breaks
                    int r1=dp[k][n-mid];
                    //breaks
                    int r2=dp[k-1][mid-1];
                    tres=Math.max(r1,r2);
                    res=Math.min(tres,res);
                    if(r2<r1) lo=mid+1;
                    else hi=mid-1;
                }
                dp[k][n]=res+1;
            }
        }
        return dp[K][N];
    }
}
```

### Binary search on memoization

```java
class Solution {

    private int solve(int k,int n,int[][] dp){
        if(k==0||n==0) return 0;
        if(k==1) return n;
        if(dp[k][n]!=-1) return dp[k][n];
        int res=Integer.MAX_VALUE;
        int tres=0;
        int lo=1;
        int hi=n;
        while(lo<=hi){
            int mid=lo+(hi-lo)/2;
            int r1=solve(k,n-mid,dp);
            int r2=solve(k-1,mid-1,dp);
            tres=Math.max(r1,r2);
            res=Math.min(tres,res);
            if(r2<r1) lo=mid+1;
            else hi=mid-1;
        }
        return dp[k][n]=res+1;
    }
    public int superEggDrop(int k, int n) {
        int[][] dp=new int[k+1][n+1];
        for(int[] d:dp){
            Arrays.fill(d,-1);
        }
        return  solve(k,n,dp);
    }
}
```

### Time and space complexity

| Solution | Time | Space |
| :--- | :--- | :--- |
| Memoization (try every floor) | $O(k \cdot n^2)$: TLE | $O(k \cdot n)$ + recursion stack |
| Tabulation (try every floor) | $O(k \cdot n^2)$ | $O(k \cdot n)$ |
| Binary search on tabulation | $O(k \cdot n \log n)$: every cell is filled | $O(k \cdot n)$ |
| Binary search on memoization | $O(k \cdot n \log n)$ worst case; in practice only the states reached are computed | $O(k \cdot n)$ + recursion stack |

(For `k = 100`, `n = 10^4` the memoised binary-search version ran in about 5 ms and the tabulated one in about 160 ms.)

![Super egg drop edge cases](svgs/eggedge_cases.svg)

> Tested: all four versions match an independent "how many floors can `m` moves cover" formula on 1500 random `(k, n)` pairs (the plain memo version on `n <= 60`), and give 2, 3, 4 on the examples.

---

## Q2. Egg Drop With 2 Eggs and N Floors (LeetCode 1884)

A similar one. You are given **two identical eggs** and a building with `n` floors labelled `1` to `n`. There is a floor `f` (`0 <= f <= n`) such that any egg dropped above `f` breaks and any egg dropped at or below `f` does not. In each move you may drop an unbroken egg from any floor `x` (`1 <= x <= n`); a broken egg cannot be used again, an unbroken one can be reused. Return the minimum number of moves needed to determine `f` with certainty.

#### Constraints
- `1 <= n <= 1000`

#### Examples
```text
Input: n = 2     Output: 2
Explanation: drop the first egg from floor 1 and the second from floor 2.
If the first egg breaks, f = 0. If the second breaks but the first didn't, f = 1.
Otherwise, if both survive, f = 2.

Input: n = 100   Output: 14
Explanation: drop the 1st egg at floor 9. If it breaks, f is between 0 and 8: drop the 2nd egg
from floor 1 upwards, one at a time (at most 1 + 8 = 9 drops). If it does not break, drop the
1st egg again at floor 22; if it breaks, f is between 9 and 21: try floors 10, 11, … with the
2nd egg (at most 2 + 12 = 14 drops). Otherwise continue with floors 34, 45, 55, 64, 72, 79,
85, 90, 94, 97, 99 and 100. Regardless of the outcome it takes at most 14 drops.
```

### Code (the binary-search memo with k = 2)

```java
class Solution {
        private int solve(int k,int n,int[][] dp){
            if(k==0||n==0) return 0;
            if(k==1) return n;
            if(dp[k][n]!=-1) return dp[k][n];
            int res=Integer.MAX_VALUE;
            int tres=0;
            int lo=1;
            int hi=n;
            while(lo<=hi){
                int mid=lo+(hi-lo)/2;
                int r1=solve(k,n-mid,dp);
                int r2=solve(k-1,mid-1,dp);
                tres=Math.max(r1,r2);
                res=Math.min(tres,res);
                if(r2<r1) lo=mid+1;
                else hi=mid-1;
            }
            return dp[k][n]=res+1;
        }
    private int superEggDrop(int k, int n) {
        int[][] dp=new int[k+1][n+1];
        for(int[] d:dp){
            Arrays.fill(d,-1);
        }
        return  solve(k,n,dp);
    }
    public int twoEggDrop(int n) {
        return superEggDrop(2,n);
    }
}
```

**Complexity:** TC $O(n \log n)$ (2 × n states, each with a binary search), SC $O(n)$.

> Tested: matches the moves formula for every random `n` up to 1000 (1500 cases); gives 2 and 14 on the examples.

> To do: LeetCode 1092 (Shortest Common Supersequence).

---

## Greedy algorithms

* Graph: many graph algorithms are greedy (Prim's, Dijkstra, Kruskal).
* Sorting: many sorting algorithms are greedy. If we see `5, 2, …` and it needs to be sorted, there is no need to look at the future: from the current situation we can already say that 2 comes before 5.

**So:** whenever, based on the current situation, we can take the optimal decision and it leads to the answer, that is **greedy**.

* **Recursion** sees all the options and then picks the result: slowest.
* **DP** stores the results of the recursion to stop duplicate calls: fast.
* **Greedy** takes one specific path and it leads to the result: fastest.

Greedy problems can also be solved by DP, since DP just explores all paths without duplicate calls.

![Recursion vs DP vs greedy](svgs/gr_tree.svg)

### Greedy problems

1. **Fractional knapsack.** For 0/1 knapsack, work through this example:

   | | | | |
   | :--- | :--- | :--- | :--- |
   | P | 50 | 40 | 300 |
   | W | 20 | 10 | 30 |
   | P / W | 2.5 | 4 | 10 |

   Capacity = 25. This tells why greedy doesn't work in 0/1 knapsack (see the animation).
2. **Job scheduling problem.**
3. **Huffman encoding** and **optimal merge pattern** (almost the same problem).

![Fractional vs 0/1 knapsack](svgs/fk_01.svg)

---

## Fractional knapsack (Java, added)

Given `n` items with a value and a weight, and a bag of capacity `W`, put items in the bag to get the **maximum total value**. Unlike 0/1 knapsack, you may take a **fraction** of an item (its value counts in proportion).

**Greedy:** sort the items by `value / weight` (highest first). Take whole items while they fit; when the next item does not fit, take the fraction that fills the bag, then stop.

```java
class Item {
    int value, weight;
    Item(int value, int weight) {
        this.value = value;
        this.weight = weight;
    }
}

class Solution {
    // Greedy: take items in decreasing order of value / weight
    double fractionalKnapsack(int W, Item[] arr, int n) {
        Arrays.sort(arr, (a, b) -> Double.compare((double) b.value / b.weight,
                                                 (double) a.value / a.weight));
        double total = 0.0;
        int remaining = W;
        for (int i = 0; i < n; i++) {
            if (arr[i].weight <= remaining) {          // the whole item fits
                total += arr[i].value;
                remaining -= arr[i].weight;
            } else {                                   // take only the fraction that fits
                total += (double) arr[i].value * remaining / arr[i].weight;
                break;                                 // the bag is full
            }
        }
        return total;
    }
}
```

#### Dry run (animated)

6 items `(value, weight)`: `(60,10) (100,20) (120,30) (40,25) (90,15) (30,5)`, capacity 60. The answer is 320.

![Fractional knapsack dry run](svgs/fk_dry.svg)

#### Time and space complexity

| Solution | Time | Space |
| :--- | :--- | :--- |
| Sort by value / weight + one pass | $O(n \log n)$ | $O(1)$ extra (the sort itself may use $O(\log n)$) |

![Fractional knapsack edge cases](svgs/fkedge_cases.svg)

> Tested: matches the best greedy fill over **every** order of the items on 1500 random inputs (an optimal fractional solution always fills the bag in some order, with at most one item taken partly). On the example above (capacity 25) it gives 250, and on `values = [60, 100, 120]`, `weights = [10, 20, 30]`, `W = 50` it gives 240.
