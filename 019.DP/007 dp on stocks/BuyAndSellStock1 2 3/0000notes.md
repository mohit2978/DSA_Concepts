# Q1 Best Time to Buy and Sell Stock

[View question on takeUforward](https://takeuforward.org/plus/dsa/problems/best-time-to-buy-and-sell-stock?subject=dsa&approach=optimal)

Given an array `arr` of `n` integers, where `arr[i]` represents the price of the stock on the `i`th day, determine the maximum profit achievable by buying and selling the stock at most once.

The stock must be purchased before it is sold, and both actions cannot occur on the same day.

### Test Cases

**Example 1**

- Input: `arr = [10, 7, 5, 8, 11, 9]`
- Output: `6`

**Example 2**

- Input: `arr = [5, 4, 3, 2, 1]`
- Output: `0`

**Example 3**

- Input: `arr = [3, 8, 1, 4, 6, 2]`
- Output: `5`

### Constraints

- $1 \le n \le 10^5$
- $0 \le arr[i] \le 10^6$

  
Here we are talking of any one stock buy and one and then sell it .

Also can be solved by NGOR (next greater on right).

## Explanation

Every day can be the SELL day. For that day the best BUY day is the cheapest day before it, so keep the minimum price seen so far (`mini`) and the best profit.

#### Dry run: arr = [10, 7, 5, 8, 11, 9]

![o1 dry](svgs/o1_dry.svg)

#### Dry run: arr = [3, 8, 1, 4, 6, 2]  (a later minimum)

![o2 dry](svgs/o2_dry.svg)

## Code

```java
class Solution {
   /*
   Given an array arr of n integers, where arr[i] represents price of the stock on the ith day. Determine the maximum profit achievable by buying and selling the stock at most once. 
    The stock should be purchased before selling it, and both actions cannot occur on the same day.
   */
  /*
  every day is potential sell day
  we choose min day before that sell day 
  so to get max profit on that sell day we need to buy on which price is minimum
  */
    public int stockBuySell1(int[] arr, int n) {
        int maxProfit = 0;
        int mini = arr[0]; 
        for (int i = 1; i < n; i++) {
            int curProfit = arr[i] - mini; 
            maxProfit = Math.max(maxProfit, curProfit); 
            mini = Math.min(mini, arr[i]); 
        }
        return maxProfit; 
    }
}

```

## Time and space complexity

#### Time and space complexity

![o3 tc](svgs/o3_tc.svg)

## Edge cases

![o edge cases](svgs/oedge_cases.svg)

---

# Q2 Best Time to Buy and Sell Stock II

[View question on takeUforward](https://takeuforward.org/plus/dsa/problems/best-time-to-buy-and-sell-stock-ii?subject=dsa&approach=optimal)

Given an array `arr` of `n` integers, where `arr[i]` represents the price of the stock on the `i`th day, determine the maximum profit achievable by completing any number of transactions.

You may buy and sell the stock multiple times, but you can hold at most one share at a time. You must sell the stock before buying it again. Buying and selling on the same day is allowed.

### Test Cases

**Example 1**

- Input: `arr = [9, 2, 6, 4, 7, 3]`
- Output: `7`

**Example 2**

- Input: `arr = [2, 3, 4, 5, 6]`
- Output: `4`

**Example 3**

- Input: `arr = [8, 6, 5, 4, 3]`
- Output: `0`

### Constraints

- $1 \le n \le 10^5$
- $0 \le arr[i] \le 10^4$

Now here we can buy multiple shares .

## Explanation

On each day we either do nothing or make one move: buy (if we hold nothing) or sell (if we hold a share). The state is `(ind, buy)`, where `buy = 1` means we hold a share.

#### The idea on the graph

![t1 idea](svgs/t1_idea.svg)

#### The state f(ind, buy)

![t2 state](svgs/t2_state.svg)

## Recursion

### C++

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    int func(int ind, int buy, int n, vector<int> &arr) {
        if (ind == n) {
            return 0;
        }

        int profit = 0;

        if (buy == 0) {
            profit = max(
                func(ind + 1, 0, n, arr),
                -arr[ind] + func(ind + 1, 1, n, arr)
            );
        }

        if (buy == 1) {
            profit = max(
                func(ind + 1, 1, n, arr),
                arr[ind] + func(ind + 1, 0, n, arr)
            );
        }

        return profit;
    }

public:
    int stockBuySell(vector<int> &arr, int n) {
        if (n == 0) {
            return 0;
        }
        return func(0, 0, n, arr);
    }
};
```

### Java

```java
class Solution {
    private int func(int ind, int buy, int n, int[] arr) {
        if (ind == n) {
            return 0;
        }

        int profit = 0;

        if (buy == 0) {
            profit = Math.max(
                func(ind + 1, 0, n, arr),
                -arr[ind] + func(ind + 1, 1, n, arr)
            );
        }

        if (buy == 1) {
            profit = Math.max(
                func(ind + 1, 1, n, arr),
                arr[ind] + func(ind + 1, 0, n, arr)
            );
        }

        return profit;
    }

    public int stockBuySell(int[] arr, int n) {
        if (n == 0) {
            return 0;
        }
        return func(0, 0, n, arr);
    }
}
```

#### Recursion tree for arr = [1, 5, 3]

![t3 tree](svgs/t3_tree.svg)

The same `(ind, buy)` pairs repeat, and there are only `n × 2` of them: memoize.

## Memoization

### C++

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    int func(int ind, int buy, int n, vector<int> &arr,
             vector<vector<int>> &dp) {
        if (ind == n) {
            return 0;
        }

        if (dp[ind][buy] != -1) {
            return dp[ind][buy];
        }

        int profit = 0;

        if (buy == 0) {
            profit = max(
                func(ind + 1, 0, n, arr, dp),
                -arr[ind] + func(ind + 1, 1, n, arr, dp)
            );
        }

        if (buy == 1) {
            profit = max(
                func(ind + 1, 1, n, arr, dp),
                arr[ind] + func(ind + 1, 0, n, arr, dp)
            );
        }

        return dp[ind][buy] = profit;
    }

public:
    int stockBuySell(vector<int> &arr, int n) {
        if (n == 0) {
            return 0;
        }

        vector<vector<int>> dp(n, vector<int>(2, -1));
        return func(0, 0, n, arr, dp);
    }
};
```

### Java

```java
import java.util.Arrays;

class Solution {
    private int func(int ind, int buy, int n, int[] arr, int[][] dp) {
        if (ind == n) {
            return 0;
        }

        if (dp[ind][buy] != -1) {
            return dp[ind][buy];
        }

        int profit = 0;

        if (buy == 0) {
            profit = Math.max(
                func(ind + 1, 0, n, arr, dp),
                -arr[ind] + func(ind + 1, 1, n, arr, dp)
            );
        }

        if (buy == 1) {
            profit = Math.max(
                func(ind + 1, 1, n, arr, dp),
                arr[ind] + func(ind + 1, 0, n, arr, dp)
            );
        }

        return dp[ind][buy] = profit;
    }

    public int stockBuySell(int[] arr, int n) {
        if (n == 0) {
            return 0;
        }

        int[][] dp = new int[n][2];
        for (int[] row : dp) {
            Arrays.fill(row, -1);
        }

        return func(0, 0, n, arr, dp);
    }
}
```

## Tabulation

### C++

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    int func(vector<int> &arr, int n) {
        vector<vector<int>> dp(n + 1, vector<int>(2, 0));

        for (int ind = n - 1; ind >= 0; ind--) {
            for (int buy = 0; buy <= 1; buy++) {
                int profit = 0;

                if (buy == 0) {
                    profit = max(
                        dp[ind + 1][0],
                        -arr[ind] + dp[ind + 1][1]
                    );
                }

                if (buy == 1) {
                    profit = max(
                        dp[ind + 1][1],
                        arr[ind] + dp[ind + 1][0]
                    );
                }

                dp[ind][buy] = profit;
            }
        }

        return dp[0][0];
    }

public:
    int stockBuySell(vector<int> &arr, int n) {
        return func(arr, n);
    }
};
```

### Java

```java
class Solution {
    private int func(int n, int[] arr, int[][] dp) {
        for (int ind = n - 1; ind >= 0; ind--) {
            for (int buy = 0; buy <= 1; buy++) {
                int profit = 0;

                if (buy == 0) {
                    profit = Math.max(
                        dp[ind + 1][0],
                        -arr[ind] + dp[ind + 1][1]
                    );
                }

                if (buy == 1) {
                    profit = Math.max(
                        dp[ind + 1][1],
                        arr[ind] + dp[ind + 1][0]
                    );
                }

                dp[ind][buy] = profit;
            }
        }

        return dp[0][0];
    }

    public int stockBuySell(int[] arr, int n) {
        if (n == 0) {
            return 0;
        }

        int[][] dp = new int[n + 1][2];
        return func(n, arr, dp);
    }
}
```

#### Tabulation dry run: arr = [9, 2, 6, 4, 7, 3]

![t4 tab](svgs/t4_tab.svg)

## Space Optimized

### C++

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    int func(vector<int> &arr, int n) {
        vector<int> ahead(2, 0);
        vector<int> cur(2, 0);

        for (int ind = n - 1; ind >= 0; ind--) {
            cur[0] = max(ahead[0], -arr[ind] + ahead[1]);
            cur[1] = max(ahead[1], arr[ind] + ahead[0]);
            ahead = cur;
        }

        return ahead[0];
    }

public:
    int stockBuySell(vector<int> &arr, int n) {
        if (n == 0) {
            return 0;
        }
        return func(arr, n);
    }
};
```

### Java

```java
class Solution {
    private int func(int n, int[] arr) {
        int[] ahead = new int[2];
        int[] cur = new int[2];

        for (int ind = n - 1; ind >= 0; ind--) {
            cur[0] = Math.max(ahead[0], -arr[ind] + ahead[1]);
            cur[1] = Math.max(ahead[1], arr[ind] + ahead[0]);
            ahead = cur.clone();
        }

        return ahead[0];
    }

    public int stockBuySell(int[] arr, int n) {
        if (n == 0) {
            return 0;
        }
        return func(n, arr);
    }
}
```

#### Space optimized: ahead and cur

![t5 space](svgs/t5_space.svg)

## Better approach: greedy (sum of all rises)

With unlimited trades, a rise from 2 to 6 gives the same profit whether it is one trade or several day-by-day trades. So just add every positive difference `arr[i] - arr[i-1]`. Same answer, O(n) time, O(1) space, no DP needed.

### C++

```cpp
class Solution {
public:
    int stockBuySell(vector<int> &arr, int n) {
        int profit = 0;
        for (int i = 1; i < n; i++) {
            // take every price rise: buy yesterday, sell today
            if (arr[i] > arr[i - 1]) profit += arr[i] - arr[i - 1];
        }
        return profit;
    }
};
```

### Java

```java
class Solution {
    public int stockBuySell(int[] arr, int n) {
        int profit = 0;
        for (int i = 1; i < n; i++) {
            // take every price rise: buy yesterday, sell today
            if (arr[i] > arr[i - 1]) profit += arr[i] - arr[i - 1];
        }
        return profit;
    }
}
```

#### Better approach (greedy): sum of all rises

![t6 greedy](svgs/t6_greedy.svg)

## Time and space complexity

#### Time and space complexity

![t7 tc](svgs/t7_tc.svg)

## Edge cases

![t edge cases](svgs/tedge_cases.svg)

---

# Q3 Best Time to Buy and Sell Stock III

[View question on takeUforward](https://takeuforward.org/plus/dsa/problems/best-time-to-buy-and-sell-stock-iii?subject=dsa&approach=optimal)

Given an array `arr` of `n` integers, where `arr[i]` represents the stock price on the `i`th day, determine the maximum profit obtainable by completing at most two transactions.

You may hold at most one share at a time, so a stock must be sold before it can be bought again. Buying and selling on the same day is allowed.

### Test Cases

**Example 1**

- Input: `arr = [4, 2, 7, 1, 11, 5]`
- Output: `15`

**Example 2**

- Input: `arr = [1, 3, 2, 8, 4, 9]`
- Output: `12`

**Example 3**

- Input: `arr = [5, 7, 2, 10, 6, 9]`
- Output: `11`

### Constraints

- $1 \le n \le 10^5$
- $0 \le arr[i] \le 10^6$

## Explanation

Same as Stock II plus a counter `cap` = trades still allowed. A trade is counted when we sell (`cap - 1`), and when `cap == 0` no more profit is possible.

#### Why a trade counter is needed

![h1 idea](svgs/h1_idea.svg)

#### The state f(ind, buy, cap)

![h2 state](svgs/h2_state.svg)

## Recursion

### C++

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    int func(int ind, int buy, int cap, int n, vector<int> &arr) {
        if (ind == n || cap == 0) {
            return 0;
        }

        if (buy == 0) {
            return max(
                func(ind + 1, 0, cap, n, arr),
                -arr[ind] + func(ind + 1, 1, cap, n, arr)
            );
        }

        return max(
            func(ind + 1, 1, cap, n, arr),
            arr[ind] + func(ind + 1, 0, cap - 1, n, arr)
        );
    }

public:
    int stockBuySell(vector<int> &arr, int n) {
        if (n == 0) {
            return 0;
        }
        return func(0, 0, 2, n, arr);
    }
};
```

### Java

```java
class Solution {
    private int func(int ind, int buy, int cap, int n, int[] arr) {
        if (ind == n || cap == 0) {
            return 0;
        }

        if (buy == 0) {
            return Math.max(
                func(ind + 1, 0, cap, n, arr),
                -arr[ind] + func(ind + 1, 1, cap, n, arr)
            );
        }

        return Math.max(
            func(ind + 1, 1, cap, n, arr),
            arr[ind] + func(ind + 1, 0, cap - 1, n, arr)
        );
    }

    public int stockBuySell(int[] arr, int n) {
        if (n == 0) {
            return 0;
        }
        return func(0, 0, 2, n, arr);
    }
}
```

## Memoization

### C++

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    int func(int ind, int buy, int cap, int n, vector<int> &arr,
             vector<vector<vector<int>>> &dp) {
        if (ind == n || cap == 0) {
            return 0;
        }

        if (dp[ind][buy][cap] != -1) {
            return dp[ind][buy][cap];
        }

        if (buy == 0) {
            return dp[ind][buy][cap] = max(
                func(ind + 1, 0, cap, n, arr, dp),
                -arr[ind] + func(ind + 1, 1, cap, n, arr, dp)
            );
        }

        return dp[ind][buy][cap] = max(
            func(ind + 1, 1, cap, n, arr, dp),
            arr[ind] + func(ind + 1, 0, cap - 1, n, arr, dp)
        );
    }

public:
    int stockBuySell(vector<int> &arr, int n) {
        if (n == 0) {
            return 0;
        }

        vector<vector<vector<int>>> dp(
            n, vector<vector<int>>(2, vector<int>(3, -1))
        );
        return func(0, 0, 2, n, arr, dp);
    }
};
```

### Java

```java
import java.util.Arrays;

class Solution {
    private int func(int ind, int buy, int cap, int n, int[] arr,
                     int[][][] dp) {
        if (ind == n || cap == 0) {
            return 0;
        }

        if (dp[ind][buy][cap] != -1) {
            return dp[ind][buy][cap];
        }

        if (buy == 0) {
            return dp[ind][buy][cap] = Math.max(
                func(ind + 1, 0, cap, n, arr, dp),
                -arr[ind] + func(ind + 1, 1, cap, n, arr, dp)
            );
        }

        return dp[ind][buy][cap] = Math.max(
            func(ind + 1, 1, cap, n, arr, dp),
            arr[ind] + func(ind + 1, 0, cap - 1, n, arr, dp)
        );
    }

    public int stockBuySell(int[] arr, int n) {
        if (n == 0) {
            return 0;
        }

        int[][][] dp = new int[n][2][3];
        for (int ind = 0; ind < n; ind++) {
            for (int buy = 0; buy < 2; buy++) {
                Arrays.fill(dp[ind][buy], -1);
            }
        }

        return func(0, 0, 2, n, arr, dp);
    }
}
```

## Tabulation

### C++

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int stockBuySell(vector<int> &arr, int n) {
        vector<vector<vector<int>>> dp(
            n + 1, vector<vector<int>>(2, vector<int>(3, 0))
        );

        for (int ind = n - 1; ind >= 0; ind--) {
            for (int buy = 0; buy <= 1; buy++) {
                for (int cap = 1; cap <= 2; cap++) {
                    if (buy == 0) {
                        dp[ind][buy][cap] = max(
                            dp[ind + 1][0][cap],
                            -arr[ind] + dp[ind + 1][1][cap]
                        );
                    } else {
                        dp[ind][buy][cap] = max(
                            dp[ind + 1][1][cap],
                            arr[ind] + dp[ind + 1][0][cap - 1]
                        );
                    }
                }
            }
        }

        return dp[0][0][2];
    }
};
```

### Java

```java
class Solution {
    public int stockBuySell(int[] arr, int n) {
        int[][][] dp = new int[n + 1][2][3];

        for (int ind = n - 1; ind >= 0; ind--) {
            for (int buy = 0; buy <= 1; buy++) {
                for (int cap = 1; cap <= 2; cap++) {
                    if (buy == 0) {
                        dp[ind][buy][cap] = Math.max(
                            dp[ind + 1][0][cap],
                            -arr[ind] + dp[ind + 1][1][cap]
                        );
                    } else {
                        dp[ind][buy][cap] = Math.max(
                            dp[ind + 1][1][cap],
                            arr[ind] + dp[ind + 1][0][cap - 1]
                        );
                    }
                }
            }
        }

        return dp[0][0][2];
    }
}
```

#### Tabulation dry run: arr = [4, 2, 7, 1, 11, 5]

![h3 tab](svgs/h3_tab.svg)

## Space Optimized

### C++

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int stockBuySell(vector<int> &arr, int n) {
        vector<vector<int>> ahead(2, vector<int>(3, 0));
        vector<vector<int>> cur(2, vector<int>(3, 0));

        for (int ind = n - 1; ind >= 0; ind--) {
            for (int buy = 0; buy <= 1; buy++) {
                for (int cap = 1; cap <= 2; cap++) {
                    if (buy == 0) {
                        cur[buy][cap] = max(
                            ahead[0][cap],
                            -arr[ind] + ahead[1][cap]
                        );
                    } else {
                        cur[buy][cap] = max(
                            ahead[1][cap],
                            arr[ind] + ahead[0][cap - 1]
                        );
                    }
                }
            }
            ahead = cur;
        }

        return ahead[0][2];
    }
};
```

### Java

```java
class Solution {
    public int stockBuySell(int[] arr, int n) {
        int[][] ahead = new int[2][3];
        int[][] cur = new int[2][3];

        for (int ind = n - 1; ind >= 0; ind--) {
            for (int buy = 0; buy <= 1; buy++) {
                for (int cap = 1; cap <= 2; cap++) {
                    if (buy == 0) {
                        cur[buy][cap] = Math.max(
                            ahead[0][cap],
                            -arr[ind] + ahead[1][cap]
                        );
                    } else {
                        cur[buy][cap] = Math.max(
                            ahead[1][cap],
                            arr[ind] + ahead[0][cap - 1]
                        );
                    }
                }
            }

            for (int buy = 0; buy < 2; buy++) {
                ahead[buy] = cur[buy].clone();
            }
        }

        return ahead[0][2];
    }
}
```

## Better approach: four variables

Track the best money in hand after each of the four actions so far: `buy1`, `sell1`, `buy2`, `sell2`. The second buy is paid from the first profit (`sell1 - price`). One pass, O(n) time, O(1) space.

### C++

```cpp
class Solution {
public:
    int stockBuySell(vector<int> &arr, int n) {
        // best money in hand after each of the 4 actions so far
        int buy1 = INT_MIN, sell1 = 0, buy2 = INT_MIN, sell2 = 0;
        for (int i = 0; i < n; i++) {
            buy1  = max(buy1, -arr[i]);          // 1st buy
            sell1 = max(sell1, buy1 + arr[i]);   // 1st sell
            buy2  = max(buy2, sell1 - arr[i]);   // 2nd buy uses 1st profit
            sell2 = max(sell2, buy2 + arr[i]);   // 2nd sell
        }
        return sell2;
    }
};
```

### Java

```java
class Solution {
    public int stockBuySell(int[] arr, int n) {
        // best money in hand after each of the 4 actions so far
        int buy1 = Integer.MIN_VALUE, sell1 = 0, buy2 = Integer.MIN_VALUE, sell2 = 0;
        for (int i = 0; i < n; i++) {
            buy1  = Math.max(buy1, -arr[i]);          // 1st buy
            sell1 = Math.max(sell1, buy1 + arr[i]);   // 1st sell
            buy2  = Math.max(buy2, sell1 - arr[i]);   // 2nd buy uses 1st profit
            sell2 = Math.max(sell2, buy2 + arr[i]);   // 2nd sell
        }
        return sell2;
    }
}
```

#### Better approach: four variables

![h4 four](svgs/h4_four.svg)

## Time and space complexity

#### Time and space complexity

![h5 tc](svgs/h5_tc.svg)

## Edge cases

![h edge cases](svgs/hedge_cases.svg)

---

