# Next Greater / Smaller — Monotonic Stack

Seven questions:
1. Next Greater / Smaller on the Right / Left (the four functions)
2. LC 503 Next Greater Element II (circular array)
3. Stock Span (all prices given)
4. LC 901 Online Stock Span (prices arrive one by one)
5. LC 907 Sum of Subarray Minimums
6. LC 2104 Sum of Subarray Ranges
7. LC 402 Remove K Digits

---

# Monotonic Stack — the idea

A **monotonic stack** keeps its elements sorted from bottom to top at all times. Before pushing a new element, pop every element that would break the order.

| Stack | Bottom to top | Pop while | Finds |
|---|---|---|---|
| **Increasing** | `1, 3, 5, 8` | `top > current` | next **smaller** element |
| **Decreasing** | `10, 8, 6, 2` | `top < current` | next **greater** element |

![Monotonic stack: always sorted from bottom to top](svgs/ng_mono.svg)

**Remember:** the stack order is the **opposite** of what you search for.
- *Greater* in the name → **decreasing** stack.
- *Smaller* in the name → **increasing** stack.

### Where it is used

- Largest Rectangle in Histogram: NSOL and NSOR give the width of each bar.
- Trapping Rain Water: a decreasing stack finds the walls on both sides.
- Sum of Subarray Minimums: NSOL and NSOR give the range in which an element is the minimum.
- Sliding Window Maximum: the same idea, usually with a deque.

### When should you think of a stack?

- **Stack:** the **order matters** (subarrays, digits) and you need the nearest smaller or greater element.
- **Heap or sorting:** the order does not matter.

---

# Q1. Next Greater / Smaller on the Right / Left

### Problem description

For every index `i` of an array, find the **index** of the first element that is greater (or smaller) than `arr[i]`, going to the right (or to the left). This gives four functions:

| Function | Finds the first index `j` with | Loop | Pop while | If there is none |
|---|---|---|---|---|
| **NGOR** (Next Greater On Right) | `j > i`, `arr[j] > arr[i]` | left to right | `arr[top] < arr[i]` | `n` |
| **NGOL** (Next Greater On Left) | `j < i`, `arr[j] > arr[i]` | right to left | `arr[top] < arr[i]` | `-1` |
| **NSOR** (Next Smaller On Right) | `j > i`, `arr[j] < arr[i]` | left to right | `arr[top] > arr[i]` | `n` |
| **NSOL** (Next Smaller On Left) | `j < i`, `arr[j] < arr[i]` | right to left | `arr[top] > arr[i]` | `-1` |

### Constraints

- The array has at least one element. Negative and equal values are allowed.
- Expected: `O(n)` time.

### Examples

- **Example 1 (NGOR):** `arr = [3, 2, -1, 4, 5, -3, -7, -6, -4, 6, 5]` → `[3, 3, 3, 4, 9, 9, 7, 8, 9, 11, 11]`
- **Example 2:** `arr = [3, 1, 4, 2, 5, 3]`
  - NGOR → `[2, 2, 4, 4, 6, 6]`
  - NGOL → `[-1, 0, -1, 2, -1, 4]`
  - NSOR → `[1, 6, 3, 6, 5, 6]`
  - NSOL → `[-1, -1, 1, 1, 3, 3]`

![Next greater / smaller: what it asks](svgs/ng_ask.svg)

### Java code

```java
import java.util.Stack;
import java.util.Arrays;

public class question {

    // N : Next, G = greater, S : Smaller, L : Left, R : Right
    public static void NGOR(int[] arr, int[] ans) {
        int n = arr.length;
        Arrays.fill(ans, n); // Java : Arrays.fill(ans,n);

        Stack<Integer> st = new Stack<>();
        for (int i = 0; i < n; i++) {
            while (st.size() != 0 && arr[st.peek()] < arr[i]) {
                ans[st.pop()] = i;
            }
            st.push(i);
        }
    }

    public static void NGOL(int[] arr, int[] ans) {
        int n = arr.length;
        Arrays.fill(ans, -1); // Java : Arrays.fill(ans,-1);

        Stack<Integer> st = new Stack<>();
        for (int i = n - 1; i >= 0; i--) {
            while (st.size() != 0 && arr[st.peek()] < arr[i]) {
                ans[st.pop()] = i;
            }
            st.push(i);
        }
    }

    public static void NSOR(int[] arr, int[] ans) {
        int n = arr.length;
        Arrays.fill(ans, n); // Java : Arrays.fill(ans,n);

        Stack<Integer> st = new Stack<>();
        for (int i = 0; i < n; i++) {
            while (st.size() != 0 && arr[st.peek()] > arr[i]) {
                ans[st.pop()] = i;
            }
            st.push(i);
        }
    }

    public static void NSOL(int[] arr, int[] ans) {
        int n = arr.length;
        Arrays.fill(ans, -1); // Java : Arrays.fill(ans,-1);

        Stack<Integer> st = new Stack<>();
        for (int i = n - 1; i >= 0; i--) {
            while (st.size() != 0 && arr[st.peek()] > arr[i]) {
                ans[st.pop()] = i;
            }
            st.push(i);
        }
    }
}   
```

> **Fixed so that it compiles:** `st.length` is now `st.size()`, and `java.util.Arrays` is imported. The logic is unchanged.

### The logic

- The stack holds the indices that are still **waiting** for their answer.
- A new element `arr[i]` **challenges** the top. If it is greater (for NGOR), then `i` is the answer of the top, so pop it. Repeat.
- Then push `i`, because now it waits for its own answer.
- Whatever is left in the stack at the end has no answer, so it keeps the default (`n` or `-1`).
- For the **left** versions, run the loop backwards. For the **smaller** versions, flip the comparison sign.

![The logic: a new element answers the ones it pops](svgs/ng_logic.svg)

### Dry run — NGOR

![Dry run of NGOR](svgs/ng_ngor_dry.svg)

### Dry run — NGOL

![Dry run of NGOL](svgs/ng_ngol_dry.svg)

### Dry run — NSOR

![Dry run of NSOR](svgs/ng_nsor_dry.svg)

### Dry run — NSOL

![Dry run of NSOL](svgs/ng_nsol_dry.svg)

### Time and space complexity

- **Time:** `O(n)`. For stack questions, count the pushes and pops instead of the loops. Every index is pushed once and popped at most once, so there are at most `2n` operations.
- **Space:** `O(n)`. If nothing is popped (for example a sorted array), all indices stay in the stack.

![Next greater / smaller edge cases](svgs/ngedge_cases.svg)

### Stack and queue with a LinkedList

`LinkedList` can replace the `Stack` class:
- **Stack:** `addFirst()` and `removeFirst()`
- **Queue:** `addLast()` and `removeFirst()`

---

# Q2. LC 503 — Next Greater Element II (Medium)

### Problem description

Given a **circular** integer array `nums` (the next element of `nums[nums.length - 1]` is `nums[0]`), return the **next greater number** for every element in `nums`.

The next greater number of a number `x` is the first greater number to its traversing-order next in the array, which means you could search circularly to find it. If it does not exist, return `-1` for this number.

### Constraints

- `1 <= nums.length <= 10^4`
- `-10^9 <= nums[i] <= 10^9`

### Examples

- **Example 1:** `nums = [1,2,1]` → `[2,-1,2]`. The number 2 has no next greater number. The second 1 searches circularly and finds 2.
- **Example 2:** `nums = [1,2,3,4,3]` → `[2,3,4,-1,4]`

![Next Greater Element II: what it asks](svgs/ci_ask.svg)

### First attempt — right, else left (wrong)

The idea was: take the next greater element on the right. If there is none, take the next greater element on the left.

```java
class Solution {
    public void NGOR(int[] arr, int[] ans) {
        int n = arr.length;
        Arrays.fill(ans, -1);

        Stack<Integer> st = new Stack<>();
        for (int i = 0; i < n; i++) {
            while (st.size() != 0 && arr[st.peek()] < arr[i]) {
                ans[st.pop()] = arr[i];
            }
            st.push(i);
        }
    }

    public static void NGOL(int[] arr, int[] ans) {
        int n = arr.length;
        Arrays.fill(ans, -1);

        Stack<Integer> st = new Stack<>();
        for (int i = n - 1; i >= 0; i--) {
            while (st.size() != 0 && arr[st.peek()] < arr[i]) {
                ans[st.pop()] = arr[i];
            }
            st.push(i);
        }
    }

    public int[] nextGreaterElements(int[] nums) {
        int n = nums.length;
        int[] ngor = new int[n];
        int[] ngol = new int[n];
        NGOR(nums, ngor);
        NGOL(nums, ngol);
        for (int i = 0; i < n; i++) {
            if (ngor[i] == -1) {
                ngor[i] = ngol[i];
            }
        }
        return ngor;
    }
}
```

> **Why it fails:** "next greater on the left" is the **nearest** one on the left, walking backwards. But the circle walks **forward** from index 0, so it meets the **first** greater one. For `[5,4,3,2,1]` it returns `[-1,5,4,3,2]` instead of `[-1,5,5,5,5]`. In the tests it was right only 798 times out of 1501.

![Why "right, else left" is wrong](svgs/ci_wrong.svg)

### Java code — go around twice

```java
class Solution {
    public int[] nextGreaterElements(int[] arr) {
        int n = arr.length;
        int[] ans = new int[n];
        Arrays.fill(ans, -1);

        Stack<Integer> st = new Stack<>();
        for (int i = 0; i < 2 * n; i++) {
            while (st.size() != 0 && arr[st.peek()] < arr[i % n]) {
                ans[st.pop()] = arr[i % n];
            }
            if (i < n) st.push(i);
        }
        return ans;
    }
}
```

### The logic

- Imagine the array written twice. Then the next greater element is always on the right.
- There is no need to copy it: loop `i` from `0` to `2n - 1` and read `arr[i % n]`.
- **Push only when `i < n`.** In the second round, the indices without an answer are already waiting in the stack.

![The logic: go around twice with i % n](svgs/ci_logic.svg)

### Dry run

![Next Greater Element II dry run](svgs/ci_dry.svg)

### Time and space complexity

- **Time:** `O(2n)` loop + at most `n` pushes and pops = `O(n)`.
- **Space:** `O(n)` for the stack.

![Next Greater Element II edge cases](svgs/ciedge_cases.svg)

---

# Q3. Stock Span

### Problem description

The **span** of a stock's price on a given day is the maximum number of **consecutive** days, ending on that day and including it, for which the price was **less than or equal** to the price on that day.

Given all the prices, return the span for every day.

### Constraints

- `1 <= prices.length <= 10^5`
- `1 <= prices[i] <= 10^5`

### Examples

- **Example 1:** `prices = [100, 80, 60, 70, 60, 75, 85]` → `[1, 1, 1, 2, 1, 4, 6]`
  - 70 → span 2 (70, 60)
  - 75 → span 4 (75, 60, 70, 60)
  - 85 → span 6 (85, 75, 60, 70, 60, 80)

![Stock span: what it asks](svgs/sp_ask.svg)

### Java code — with NGOL

```java
public static int[] NGOL(int[] arr, int n) {
    int[] ans = new int[n];
    Arrays.fill(ans, -1);
    Stack<Integer> st = new Stack<>();
    for (int i = n - 1; i >= 0; i--) {
        while (st.size() != 0 && arr[st.peek()] < arr[i]) {
            ans[st.peek()] = i;
            st.pop();
        }

        st.push(i);
    }
    return ans;
}

public static int[] calculateSpan(int[] arr, int n) {
    int[] ans = NGOL(arr, n);
    for (int i = 0; i < n; i++)
        ans[i] = i - ans[i];
    return ans;
}
```

### Java code — one pass

Often preferred in interviews: one loop from left to right and no helper.

```java
public static int[] stockSpan(int[] arr, int n) {
    Stack<Integer> s = new Stack<>();
    int[] span = new int[n];

    for (int i = 0; i < n; i++) {
        // Pop elements that are less than or equal to current
        while (!s.isEmpty() && arr[s.peek()] <= arr[i]) {
            s.pop();
        }

        // If stack empty, span is i+1 (entire range)
        // Else, span is distance to top of stack
        span[i] = s.isEmpty() ? (i + 1) : (i - s.peek());

        s.push(i);
    }
    return span;
}
```

### The logic

- The span stops at the first **strictly greater** price on the left. So find the NGOL of each day.
- `span = i - NGOL[i]`. If there is no greater price, `NGOL = -1` and the span is `i + 1`, which is every day so far.

![The logic: span = i - next greater on the left](svgs/sp_logic.svg)

**Counting the numbers between `a` and `b`:**

| Ends | Count | Example with 2 and 6 |
|---|---|---|
| both included `[a, b]` | `b - a + 1` | 5 |
| one included `(a, b]` | `b - a` | 4 |
| none included `(a, b)` | `b - a - 1` | 3 |

The span is `(NGOL, i]`: the greater day is not included and today is. So it is simply `b - a`.

### Dry run — with NGOL

![Stock span dry run with NGOL](svgs/sp_ngol_dry.svg)

### Dry run — one pass

![Stock span dry run in one pass](svgs/sp_one_dry.svg)

### Time and space complexity

| Version | Time | Space |
|---|---|---|
| With NGOL | `O(n)`, two loops | `O(n)` stack |
| One pass | `O(n)` | `O(n)` stack |

### Watch out: old data in a member array

An earlier C++ version of this code kept the answer array as a **member variable** and prepared it with `resize(n, -1)`. In C++, `resize` fills only the **newly added** slots. So when the same object is used again, the old answers stay and the result is wrong (only 284 of 1501 tests passed on a reused object).
- **Fix:** use a local array, as the Java code does with `new int[n]` and `Arrays.fill(ans, -1)`. In C++, `assign(n, -1)` also works.
- In C++, also pass large vectors by reference (`&`). Passing by value copies the whole array on every call.

![Stock span edge cases](svgs/spedge_cases.svg)

---

# Q4. LC 901 — Online Stock Span (Medium)

### Problem description

Design an algorithm that collects daily price quotes for some stock and returns the **span** of that stock's price for the current day.

The span of the stock's price in one day is the maximum number of consecutive days (starting from that day and going backward) for which the stock price was less than or equal to the price of that day.
- If the prices in the last four days are `[7,2,1,2]` and the price today is `2`, then the span of today is `4`.
- If the prices in the last four days are `[7,34,1,2]` and the price today is `8`, then the span of today is `3`.

Implement the `StockSpanner` class:
- `StockSpanner()` initializes the object of the class.
- `int next(int price)` returns the span of the stock's price, given that today's price is `price`.

### Constraints

- `1 <= price <= 10^5`
- At most `10^4` calls will be made to `next`.

### Examples

- **Example 1:** `next(100)`, `next(80)`, `next(60)`, `next(70)`, `next(60)`, `next(75)`, `next(85)` → `1, 1, 1, 2, 1, 4, 6`

![Online stock span: what it asks](svgs/on_ask.svg)

### Java code — LinkedList as the stack

```java
class StockSpanner {
    LinkedList<int[]> stk;
    int day;

    public StockSpanner() {
        stk = new LinkedList<>();
        day = 0;

        stk.addFirst(new int[] { -1, -1 });
    }

    public int next(int price) {
        while (stk.getFirst()[0] != -1 && stk.getFirst()[1] <= price)
            stk.removeFirst();

        int span = day - stk.getFirst()[0];
        stk.addFirst(new int[] { day++, price });
        return span;
    }
}
```

### Java code — Stack class

```java
class StockSpanner {
    Stack<int[]> st;
    int day;

    public StockSpanner() {
        this.st = new Stack<>();
        this.day = 0;

        st.push(new int[] { -1, -1 }); // {day, price}
    }

    public int next(int price) {
        while (st.peek()[0] != -1 && st.peek()[1] <= price)
            st.pop();

        int span = day - st.peek()[0];
        st.push(new int[] { day++, price });
        return span;
    }
}
```

### The logic

- **Offline** questions give all the data first (Q3). In **online** questions the data keeps arriving, so we cannot loop from right to left. The one-pass idea of Q3 still works.
- There is no array to look up old prices, so the stack stores `{day, price}`. An `int[]` of size 2 is enough. A `Pair` class is needed only when the two values have different types.
- **The wall `{-1, -1}`** at the bottom is never popped. Without it, reading the top of an empty stack would throw an exception. With it, the first price gets `0 - (-1) = 1`.

![The logic: store day and price, with a wall at the bottom](svgs/on_logic.svg)

### Dry run

![Online stock span dry run](svgs/on_dry.svg)

### Time and space complexity

- **Time:** `O(n)` for `n` calls in total, so `O(1)` per call **on average** (amortized). A single call can be `O(n)`, but each price is popped at most once.
- **Space:** `O(n)`, when the prices keep falling.

![Online stock span edge cases](svgs/onedge_cases.svg)

---

# Q5. LC 907 — Sum of Subarray Minimums (Medium)

### Problem description

Given an array of integers `arr`, find the sum of `min(b)`, where `b` ranges over every (contiguous) subarray of `arr`. Since the answer may be large, return the answer **modulo** `10^9 + 7`.

### Constraints

- `1 <= arr.length <= 3 * 10^4`
- `1 <= arr[i] <= 3 * 10^4`

### Examples

- **Example 1:** `arr = [3,1,2,4]` → `17`. The minimums of the 10 subarrays are `3, 1, 2, 4, 1, 1, 2, 1, 1, 1`.
- **Example 2:** `arr = [11,81,94,43,3]` → `444`

![Sum of subarray minimums: what it asks](svgs/sm_ask.svg)

### Java code — brute force

Fix the start `i`, move the end `j`, and keep the minimum so far.

```java
class Solution {
    public int sumSubarrayMins(int[] arr) {
        int n = arr.length;
        int mod = (int) 1e9 + 7;
        int sum = 0;

        for (int i = 0; i < n; i++) {

            // Minimum of the subarray that starts at i
            int mini = arr[i];

            for (int j = i; j < n; j++) {
                mini = Math.min(mini, arr[j]);
                sum = (sum + mini) % mod;
            }
        }

        return sum;
    }
}
```

### Java code — optimal, `>=` on the left

```java
class Solution {
    int MOD = (int) 1e9 + 7;

    void nseorFun(int[] arr, int n, int[] nseor) {
        Stack<Integer> s = new Stack<>();
        for (int i = 0; i < n; i++) {
            while (s.size() > 0 && arr[s.peek()] > arr[i]) {
                nseor[s.peek()] = i;
                s.pop();
            }
            s.push(i);
        }
    }

    void nseolFun(int[] arr, int n, int[] nseol) {
        Stack<Integer> s = new Stack<>();
        for (int i = n - 1; i >= 0; i--) {
            // equal to, for duplicates, is here
            while (s.size() > 0 && arr[s.peek()] >= arr[i]) {
                nseol[s.peek()] = i;
                s.pop();
            }
            s.push(i);
        }
    }

    public int sumSubarrayMins(int[] arr) {
        int n = arr.length;
        int[] nseol = new int[n];
        int[] nseor = new int[n];
        Arrays.fill(nseol, -1);
        Arrays.fill(nseor, n);
        nseolFun(arr, n, nseol);
        nseorFun(arr, n, nseor);
        int ans = 0;
        for (int i = 0; i < n; i++) {
            int left = i - nseol[i];
            int right = nseor[i] - i;
            long freq = left * right;
            long tres = (arr[i] * freq) % MOD;
            ans = (int) ((ans + tres) % MOD);
        }
        return ans;
    }
}
```

### Java code — optimal, `>=` on the right

Both versions work. Only the side that has the `>=` is different.

```java
class Solution {
    int MOD = (int) 1e9 + 7;

    void nseorFun(int[] arr, int n, int[] nseor) {
        Stack<Integer> s = new Stack<>();
        for (int i = 0; i < n; i++) {
            // equal to, for duplicates, is here
            while (s.size() > 0 && arr[s.peek()] >= arr[i]) {
                nseor[s.peek()] = i;
                s.pop();
            }
            s.push(i);
        }
    }

    void nseolFun(int[] arr, int n, int[] nseol) {
        Stack<Integer> s = new Stack<>();
        for (int i = n - 1; i >= 0; i--) {
            while (s.size() > 0 && arr[s.peek()] > arr[i]) {
                nseol[s.peek()] = i;
                s.pop();
            }
            s.push(i);
        }
    }

    public int sumSubarrayMins(int[] arr) {
        int n = arr.length;
        int[] nseol = new int[n];
        int[] nseor = new int[n];
        Arrays.fill(nseol, -1);
        Arrays.fill(nseor, n);
        nseolFun(arr, n, nseol);
        nseorFun(arr, n, nseor);
        int ans = 0;
        for (int i = 0; i < n; i++) {
            int left = i - nseol[i];
            int right = nseor[i] - i;
            long freq = left * right;
            long tres = (arr[i] * freq) % MOD;
            ans = (int) ((ans + tres) % MOD);
        }
        return ans;
    }
}
```

### The logic

**Contribution:** instead of finding the minimum of each subarray, ask in how many subarrays `arr[i]` is the minimum. In `[3,1,2,4]`, 3 counts once, 1 counts 6 times, 2 counts twice and 4 counts once.

- `left = i - (next smaller on the left)` = the number of possible **starts**.
- `right = (next smaller on the right) - i` = the number of possible **ends**.
- Every start goes with every end, so the count is `left * right`. **Multiply, do not add**, because the two choices are independent.
- `arr[i]` adds `arr[i] * left * right` to the answer.

![The logic: how often is arr[i] the minimum?](svgs/sm_logic.svg)

**Duplicates:** use `>=` on exactly **one** side. If both sides are strict, two equal values both claim the same subarray, and it is counted twice.

![Why one side needs >= for duplicates](svgs/sm_dup.svg)

### Dry run

![Sum of subarray minimums dry run](svgs/sm_dry.svg)

### Time and space complexity

| Version | Time | Space |
|---|---|---|
| Brute force | `O(n^2)` | `O(1)` |
| Optimal | `O(n)`, two stack passes + one loop | `O(n)` |

![Sum of subarray minimums edge cases](svgs/smedge_cases.svg)

### Follow-up: the sum of subarray maximums

Use a decreasing stack (next **greater** on both sides) instead of an increasing one. The code is in Q6.

---

# Q6. LC 2104 — Sum of Subarray Ranges (Medium)

### Problem description

You are given an integer array `nums`. The **range** of a subarray of `nums` is the difference between the largest and the smallest element in the subarray. Return the **sum of all subarray ranges** of `nums`.

A subarray is a contiguous **non-empty** sequence of elements within an array.

**Follow-up:** can you find a solution with `O(n)` time complexity?

### Constraints

- `1 <= nums.length <= 1000`
- `-10^9 <= nums[i] <= 10^9`

### Examples

- **Example 1:** `nums = [1,2,3]` → `4`. `[1,2]` and `[2,3]` have range 1, and `[1,2,3]` has range 2.
- **Example 2:** `nums = [1,3,3]` → `4`. `[1,3]` and `[1,3,3]` have range 2.
- **Example 3:** `nums = [4,-2,-3,4,1]` → `59`

![Sum of subarray ranges: what it asks](svgs/sr_ask.svg)

### Java code

```java
class Solution {
    void nseorFun(int[] arr, int n, int[] nseor) {
        Stack<Integer> s = new Stack<>();
        for (int i = 0; i < n; i++) {
            while (s.size() > 0 && arr[s.peek()] > arr[i]) {
                nseor[s.peek()] = i;
                s.pop();
            }
            s.push(i);
        }
    }

    void ngeorFun(int[] arr, int n, int[] ngeor) {
        Stack<Integer> s = new Stack<>();
        for (int i = 0; i < n; i++) {
            while (s.size() > 0 && arr[s.peek()] < arr[i]) {
                ngeor[s.peek()] = i;
                s.pop();
            }
            s.push(i);
        }
    }

    void nseolFun(int[] arr, int n, int[] nseol) {
        Stack<Integer> s = new Stack<>();
        for (int i = n - 1; i >= 0; i--) {
            while (s.size() > 0 && arr[s.peek()] >= arr[i]) {
                nseol[s.peek()] = i;
                s.pop();
            }
            s.push(i);
        }
    }

    void ngeolFun(int[] arr, int n, int[] ngeol) {
        Stack<Integer> s = new Stack<>();
        for (int i = n - 1; i >= 0; i--) {
            while (s.size() > 0 && arr[s.peek()] <= arr[i]) {
                ngeol[s.peek()] = i;
                s.pop();
            }
            s.push(i);
        }
    }

    long sumSubarrayMins(int[] arr) {
        int n = arr.length;
        int[] nseol = new int[n];
        int[] nseor = new int[n];
        Arrays.fill(nseol, -1);
        Arrays.fill(nseor, n);
        nseolFun(arr, n, nseol);
        nseorFun(arr, n, nseor);
        long ans = 0;
        for (int i = 0; i < n; i++) {
            int left = i - nseol[i];
            int right = nseor[i] - i;
            long freq = left * right;
            long tres = arr[i] * freq;
            ans = ans + tres;
        }
        return ans;
    }

    long sumSubarrayMaxs(int[] arr) {
        int n = arr.length;
        int[] ngeol = new int[n];
        int[] ngeor = new int[n];
        Arrays.fill(ngeol, -1);
        Arrays.fill(ngeor, n);
        ngeolFun(arr, n, ngeol);
        ngeorFun(arr, n, ngeor);
        long ans = 0;
        for (int i = 0; i < n; i++) {
            int left = i - ngeol[i];
            int right = ngeor[i] - i;
            long freq = left * right;
            long tres = arr[i] * freq;
            ans = ans + tres;
        }
        return ans;
    }

    public long subArrayRanges(int[] nums) {
        return sumSubarrayMaxs(nums) - sumSubarrayMins(nums);
    }
}
```

### The logic

- The sum of `(max - min)` over all subarrays = **(sum of all maximums) - (sum of all minimums)**.
- The sum of minimums is exactly Q5, without the modulo.
- The sum of maximums is the same code with next **greater** on both sides. One side uses "or equal" for duplicates.

![The logic: sum of maximums minus sum of minimums](svgs/sr_logic.svg)

### Dry run

![Sum of subarray ranges dry run](svgs/sr_dry.svg)

### Time and space complexity

- **Time:** `O(n)`. Four stack passes and two loops.
- **Space:** `O(n)` for the four arrays and the stack.

> **Note (tested):** correct for the given limit, `n <= 1000`. For `n = 10^5` it can be **wrong**: `left * right` is calculated as an `int` and can reach `2.5 * 10^9`. Writing `(long) left * right` fixes it.

![Sum of subarray ranges edge cases](svgs/sredge_cases.svg)

---

# Q7. LC 402 — Remove K Digits (Medium)

### Problem description

Given a string `num` representing a non-negative integer, and an integer `k`, return the smallest possible integer after removing `k` digits from `num`.

### Constraints

- `1 <= k <= num.length <= 10^5`
- `num` consists of only digits.
- `num` does not have any leading zeros except for the zero itself.

### Examples

- **Example 1:** `num = "1432219"`, `k = 3` → `"1219"`. Remove 4, 3 and 2.
- **Example 2:** `num = "10200"`, `k = 1` → `"200"`. Remove the leading 1. The number is `0200`, and the leading zero is dropped.
- **Example 3:** `num = "10"`, `k = 2` → `"0"`. Nothing is left, which is 0.

![Remove K digits: what it asks](svgs/rd_ask.svg)

### Java code

```java
class Solution {
    public String removeKdigits(String nums, int k) {
        if (k == nums.length()) return "0";
        Stack<Integer> stk = new Stack<>();
        for (int i = 0; i < nums.length(); i++) {
            while (k > 0 && stk.size() > 0 && nums.charAt(stk.peek()) > nums.charAt(i)) {
                stk.pop();
                k--;
            }
            stk.push(i);
        }

        // Digits never decreased: remove from the end
        while (k > 0 && stk.size() > 0) {
            stk.pop();
            k--;
        }
        if (stk.isEmpty()) return "0";
        StringBuilder res = new StringBuilder();
        while (!stk.isEmpty()) {
            res.append(nums.charAt(stk.peek()));
            stk.pop();
        }

        // res is reversed, so the leading zeros are at the back
        while (res.length() > 0 && res.charAt(res.length() - 1) == '0') {
            res.deleteCharAt(res.length() - 1);
        }

        // Reverse to get the actual number
        res.reverse();

        // Edge case
        if (res.length() == 0) return "0";

        return res.toString();
    }
}
```

### The logic

- The digits on the **left** matter most, so make them as small as possible first.
- If the top of the stack is **bigger** than the new digit, pop it. This uses one removal (`k--`).
- If `k > 0` at the end, the digits never go down, so remove from the **end**.
- The stack is read from top to bottom, so the result is reversed. Remove the zeros at the back (these are the leading zeros) and then reverse it.
- If nothing is left, return `"0"`.

A naive way is recursion with pick / not pick for every digit, which is up to `2^n` results.

![The logic: a smaller digit pops the bigger ones before it](svgs/rd_logic.svg)

### Dry run — Example 1

![Remove K digits dry run on 1432219](svgs/rd_dry1.svg)

### Dry run — Example 2

![Remove K digits dry run on 10200](svgs/rd_dry2.svg)

### Time and space complexity

- **Time:** `O(n)`. Each digit is pushed once and popped at most once.
- **Space:** `O(n)` for the stack and the result.

![Remove K digits edge cases](svgs/rdedge_cases.svg)

