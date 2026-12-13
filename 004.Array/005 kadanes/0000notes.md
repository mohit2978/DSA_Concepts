# Kadane's Algorithm

Three questions:
1. Maximum Subarray Sum (LC 53)
2. LC 152 Maximum Product Subarray
3. LC 918 Maximum Sum Circular Subarray

**Subarray or subsequence?**
- **Subarray:** neighbouring elements. When we stand at `arr[i]`, it is always taken. The only choice is to **join** the old subarray or to **start** a new one.
- **Subsequence:** the elements do not have to be neighbours. The choice is to take `arr[i]` or not.

---

# Q1. LC 53 — Maximum Subarray (Medium)

### Problem description

Given an integer array `nums`, find the subarray with the largest sum, and return its sum.

A subarray is a contiguous **non-empty** sequence of elements within an array.

### Constraints

- `1 <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`

### Examples

- **Example 1:** `nums = [2, 3, 5, -2, 7, -4]` → `15`. The subarray from index 0 to index 4.
- **Example 2:** `nums = [-2, -3, -7, -2, -10, -4]` → `-2`. The element at index 0 or index 3 alone.

![Maximum subarray: what it asks](svgs/kd_ask.svg)

### Java code — Kadane's algorithm

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int mxsum = -10001;   // smaller than any possible nums[i]
        int sum = -10001;
        for (int n : nums) {
            sum = Math.max(sum + n, n);
            mxsum = Math.max(sum, mxsum);
        }
        return mxsum;
    }
}
```

### The logic

- `sum` = the best sum of a subarray that **ends at the current element**.
- `sum = max(sum + n, n)`: join the old subarray, or start a new one.
  - If the old sum is positive, it helps, so join.
  - If the old sum is negative, it only makes the result smaller, so start again.
- `mxsum` = the best value of `sum` at any position.

![The logic: join the old subarray, or start new](svgs/kd_logic.svg)

**The start value.** It must be smaller than every possible `nums[i]`, so `-10001` (that is, `-(10^4 + 1)`) is enough here.
- `Integer.MIN_VALUE` is **wrong**: adding a negative number to it overflows and gives a large **positive** number. In the tests it failed for 1243 of 2307 arrays.
- `-(10^9)` is **safe**: `-10^9 - 10^4` still fits in an `int`.
- Starting both with `nums[0]`, and the loop at index 1, also always works.

![The start value: why not Integer.MIN_VALUE](svgs/kd_init.svg)

### Dry run — Example 1

![Kadane dry run on Example 1](svgs/kd_dry1.svg)

### Dry run — Example 2, all negative

![Kadane dry run on Example 2](svgs/kd_dry2.svg)

### Time and space complexity

- **Time:** `O(n)`, one pass.
- **Space:** `O(1)`

![Maximum subarray edge cases](svgs/kdedge_cases.svg)

---

# Q2. LC 152 — Maximum Product Subarray (Medium)

### Problem description

Given an integer array `nums`, find the subarray with the **largest product**, and return that product.

A subarray is a contiguous **non-empty** sequence of elements within an array.

### Constraints

- `1 <= nums.length <= 2 * 10^4`
- `-10 <= nums[i] <= 10`
- The product of any subarray of `nums` fits in a 32-bit integer.

### Examples

- **Example 1:** `nums = [4, 5, 3, 7, 1, 2]` → `840`. The whole array.
- **Example 2:** `nums = [-5, 0, -2]` → `0`. For example `[0]`, `[-5, 0]` or `[0, -2]`.

![Maximum product subarray: what it asks](svgs/mp_ask.svg)

### Java code

```java
class Solution {
    public int maxProduct(int[] nums) {
        int mxp = nums[0];
        int mnp = nums[0];
        int prevmxp = nums[0];
        int prevmnp = nums[0];
        int n = nums.length;
        int res = nums[0];
        for (int i = 1; i < n; i++) {
            mxp = Math.max(Math.max(prevmxp * nums[i], prevmnp * nums[i]), nums[i]);
            mnp = Math.min(Math.min(prevmxp * nums[i], prevmnp * nums[i]), nums[i]);
            prevmnp = mnp;
            prevmxp = mxp;
            res = Math.max(mxp, res);
        }

        return res;
    }
}
```

### The logic

- With products, a **negative** number turns the smallest product into the largest one. So keep **both** the largest (`mxp`) and the smallest (`mnp`) product that end at the current element.
- For each element there are three candidates: `old max * n`, `old min * n`, and `n` alone (start new).
- `mxp` is the largest of the three and `mnp` is the smallest.
- A `0` makes both products 0. After it, the subarray starts again.

![The logic: keep the largest and the smallest](svgs/mp_logic.svg)

### Without `prevmxp` and `prevmnp` (wrong)

```java
class Solution {
    public int maxProduct(int[] nums) {
        int mxp = nums[0];
        int mnp = nums[0];
        int n = nums.length;
        int res = nums[0];
        for (int i = 1; i < n; i++) {
            mxp = Math.max(Math.max(mxp * nums[i], mnp * nums[i]), nums[i]);
            mnp = Math.min(Math.min(mxp * nums[i], mnp * nums[i]), nums[i]);   // BUG: mxp is already the new value
            res = Math.max(mxp, res);
        }

        return res;
    }
}
```

> **Why it fails (tested, 1435/2004 correct):** `mxp` is changed first, and then `mnp` is calculated from the **new** `mxp`. It needs the **old** one. For `[-1, -2, -4]` it returns 16 instead of 8. So the old values must be saved first.

![Why prevmxp and prevmnp are needed](svgs/mp_wrong.svg)

### Dry run 1

![Maximum product dry run with negatives and a zero](svgs/mp_dry1.svg)

### Dry run 2 — Example 2

![Maximum product dry run on Example 2](svgs/mp_dry2.svg)

### Time and space complexity

- **Time:** `O(n)`, one pass.
- **Space:** `O(1)`

![Maximum product subarray edge cases](svgs/mpedge_cases.svg)

---

# Q3. LC 918 — Maximum Sum Circular Subarray (Medium)

Link: https://leetcode.com/problems/maximum-sum-circular-subarray/description/

### Problem description

Given a **circular** integer array `nums` of length `n`, return the maximum possible sum of a non-empty subarray of `nums`.

A circular array means the end of the array connects to the beginning of the array. The next element of `nums[i]` is `nums[(i + 1) % n]`, and the previous element of `nums[i]` is `nums[(i - 1 + n) % n]`.

A subarray may include each element of `nums` at most **once**.

### Constraints

- `n == nums.length`
- `1 <= n <= 3 * 10^4`
- `-3 * 10^4 <= nums[i] <= 3 * 10^4`

### Examples

- **Example 1:** `nums = [1,-2,3,-2]` → `3`. The subarray `[3]`.
- **Example 2:** `nums = [5,-3,5]` → `10`. The subarray `[5,5]`.
- **Example 3:** `nums = [-3,-2,-3]` → `-2`. The subarray `[-2]`.

![Maximum sum circular subarray: what it asks](svgs/ci_ask.svg)

### Java code

```java
class Solution {
    public int maxSubarraySumCircular(int[] nums) {
        int cmax=nums[0];
        int cmin=nums[0];
        int gmax=nums[0];
        int gmin=nums[0];
        int sum=nums[0];
        for(int i=1;i<nums.length;i++){
            cmax=Math.max(cmax+nums[i],nums[i]);
            gmax=Math.max(gmax,cmax);
            
            cmin=Math.min(cmin+nums[i],nums[i]);
            gmin=Math.min(gmin,cmin);
            
            sum+=nums[i];
        }
        
        return sum==gmin?gmax:Math.max(gmax,sum-gmin);
    }
}
```

### The logic

The best subarray has one of two forms:
- **Case A, no wrap:** it lies inside the array. This is normal Kadane → `gmax`.
- **Case B, wrap:** it takes the end **and** the beginning. Then the elements that are left out form one piece in the middle. To make the wrapped sum as large as possible, that piece must be the **minimum subarray** → `sum - gmin`.

So find the maximum and the minimum subarray in the same loop. The answer is `max(gmax, sum - gmin)`.

![The logic: total minus the minimum subarray](svgs/ci_logic.svg)

**The special case `sum == gmin`.** Here the minimum subarray is the whole array, so `sum - gmin = 0` would mean "take nothing", which is not allowed. Return `gmax` instead.
- This always happens when **all elements are negative**. Without the check, the tests failed for 499 of 2307 arrays.
- It can also happen when not all elements are negative, for example `[-3, 1, -3]` or a single positive element. Returning `gmax` is correct there too.

![The special case sum == gmin](svgs/ci_special.svg)

### Dry run — Example 2

![Circular subarray dry run on Example 2](svgs/ci_dry1.svg)

### Dry run — the minimum subarray is in the middle

![Circular subarray dry run with a middle minimum](svgs/ci_dry2.svg)

### Dry run — Example 3, all negative

![Circular subarray dry run on Example 3](svgs/ci_dry3.svg)

### Time and space complexity

- **Time:** `O(n)`, one pass.
- **Space:** `O(1)`

![Circular subarray edge cases](svgs/ciedge_cases.svg)
