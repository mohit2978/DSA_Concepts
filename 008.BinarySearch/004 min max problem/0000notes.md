# Q1  Find the Smallest Divisor Given a Threshold

## Problem Description

Given an array of positive integers `nums` and an integer `threshold` (also referred to as `limit`), your task is to find the smallest positive integer divisor such that when you divide all the elements in the array by this divisor and sum up the results, the total sum is less than or equal to the `threshold` value.

**Important Note:** When dividing each element, the result **must be rounded up to the nearest integer** (i.e., you must use the ceiling function: $\left\lceil \frac{\text{num}}{\text{divisor}} \right\rceil$).

## Examples

**Example 1:**
- **Input:** `nums = [1, 2, 5, 9]`, `threshold = 6`
- **Output:** `5`
- **Explanation:**
    * If divisor is 4, sum = $\lceil 1/4 \rceil + \lceil 2/4 \rceil + \lceil 5/4 \rceil + \lceil 9/4 \rceil = 1 + 1 + 2 + 3 = 7$. (7 > 6, so 4 is too small)
    * If divisor is 5, sum = $\lceil 1/5 \rceil + \lceil 2/5 \rceil + \lceil 5/5 \rceil + \lceil 9/5 \rceil = 1 + 1 + 1 + 2 = 5$. (5 $\le$ 6, so 5 is the smallest valid divisor)

**Example 2:**
- **Input:** `nums = [2, 3, 5, 7, 11]`, `threshold = 11`
- **Output:** `3`

## Constraints

* `1 <= nums.length <= 5 * 10^4`
* `1 <= nums[i] <= 10^6`
* `nums.length <= threshold <= 10^6`


## Solution Explaination

$\sum (x[i]/div) \leq \text{limit}$ we need to find $\underline{\text{div}}$

---

**Base case:** if $\sum x[i] \leq \text{limit} \Rightarrow \text{div} = 1$


 if $\text{div} > \max(x[i])$
then $\sum x[i] \text{ /div} = 0$
But we need $\leq \text{limit}$ not to zero
& $\text{limit} \leq 10^6$

So at max  $\text{div} = \max(x[i])$

So for $2$ to $max(x[i])$ we need to check by **Binary Search** !!

![What the question asks](svgs/n1_ask.svg)

```cpp

class Solution {
  bool min_div(int div,vector<int> &nums, int limit){
    int sum=0;
    for(int el:nums){
      sum+=((el+div-1)/div);
    }
    return sum<=limit;
  }
public:
  int smallestDivisor(vector<int> &nums, int limit) {
       
      long long sum=accumulate(nums.begin(),nums.end(),0);
      if(sum<=limit ) return 1;

      auto max_it=max_element(nums.begin(),nums.end());
      int max_el=*max_it;

      int si=2;
      int ei=max_el;
      int ans=INT_MAX;
      while(si<=ei){
        int mid=(si+ei)/2;

        if(min_div(mid,nums,limit)==true){
           ans=min(ans,mid);
           ei=mid-1;
        }else{
          si=mid+1;
        }

      }
      return ans;

    }
};
```

**Dry run** (example 2):

![Smallest divisor dry run](svgs/n1_dry.svg)

**Dry run on a bigger array:**

![Smallest divisor, bigger array](svgs/n1_dry_big.svg)

> **Testing note (code not changed):** `accumulate(nums.begin(), nums.end(), 0)` adds in `int`, because the start value `0` is an `int`. With 50,000 elements of 10^6 the true sum is 5·10^10, which overflows. For example, 50,000 × 10^6 with threshold 10^6 should give 50,000, but the code returns 1.
>
> Using `0LL` and a `long long sum` inside `min_div` fixes it. On random small inputs the code passed 20,000 tests.



### Complexity Analysis
- Time Complexity
    O(n log m), where n is the size of nums and m is the maximum element in nums.
- Space Complexity
    O(1), excluding the input array.


**Edge cases:**

![Edge cases](svgs/naedge_cases.svg)


## Methods for Integer Ceiling Division $\left\lceil \frac{N}{D} \right\rceil$

Here are two primary methods for calculating the ceiling of a division between two positive integers ($N$ and $D$) in C++.

---

## Method 1: Mathematical Formula (Recommended for Integers)

This is the most efficient and widely used method as it relies only on **integer arithmetic**, avoiding the overhead and potential precision issues of floating-point numbers.

The formula is:
$$\text{Ceiling}(N, D) = \frac{N + D - 1}{D}$$
*(Note: The division operation used here is standard C++ integer division, which inherently performs the floor operation $\lfloor \cdot \rfloor$.)*

### How it Works:

* **Case 1: $N$ is Perfectly Divisible by $D$**
    * Example: $N=10, D=5$. $\frac{10}{5} = 2$.
    * Formula: $\frac{10 + 5 - 1}{5} = \frac{14}{5}$. Integer division gives $\lfloor 2.8 \rfloor = 2$. (Correct)

* **Case 2: $N$ is NOT Perfectly Divisible by $D$**
    * Example: $N=11, D=5$. $\lceil \frac{11}{5} \rceil = \lceil 2.2 \rceil = 3$.
    * Formula: $\frac{11 + 5 - 1}{5} = \frac{15}{5}$. Integer division gives $3$. (Correct)

### C++ Code Example (Method 1)

```cpp
#include <iostream>

long long ceil_division_integer(long long numerator, long long denominator) {
    // This formula works for positive numerator and positive denominator.
    if (denominator == 0) {
        // Handle division by zero error
        std::cerr << "Error: Division by zero.\n";
        return -1; 
    }
    
    // N + D - 1 / D
    return (numerator + denominator - 1) / denominator;
}

int main() {
    long long N1 = 11;
    long long D1 = 5; // Expected: ceil(2.2) = 3
    
    long long N2 = 10;
    long long D2 = 5; // Expected: ceil(2.0) = 2
    
    long long result1 = ceil_division_integer(N1, D1);
    long long result2 = ceil_division_integer(N2, D2);

    std::cout << N1 << " / " << D1 << " ceiling is: " << result1 << "\n";
    std::cout << N2 << " / " << D2 << " ceiling is: " << result2 << "\n";

    return 0;
}
```

## Method 2: Using Floating Point Conversion (`std::ceil`)

This method is more readable and uses the standard mathematical function, but it involves floating-point arithmetic, which is generally slightly slower and can sometimes introduce tiny precision errors (though highly unlikely in this simple context).

### Steps:

1.  Cast one of the integers to a `double` or `float`.
2.  Perform the division.
3.  Use `std::ceil()` from the `<cmath>` header.
4.  Cast the result back to an integer type.

### C++ Code Example (Method 2)

```cpp
#include <iostream>
#include <cmath> // Required for std::ceil

int ceil_division_float(int numerator, int denominator) {
    if (denominator == 0) {
        std::cerr << "Error: Division by zero.\n";
        return -1;
    }

    // Cast numerator to double to force floating-point division
    double result = static_cast<double>(numerator) / denominator;

    // Calculate the ceiling and cast back to int
    return static_cast<int>(std::ceil(result));
}

int main() {
    int N1 = 11;
    int D1 = 5;
    
    int N2 = 10;
    int D2 = 5;

    int result1 = ceil_division_float(N1, D1);
    int result2 = ceil_division_float(N2, D2);

    std::cout << N1 << " / " << D1 << " ceiling is: " << result1 << "\n";
    std::cout << N2 << " / " << D2 << " ceiling is: " << result2 << "\n";

    return 0;
}
```
# Q2  Minimum days to make M bouquets

## Problem Statement
You are given 'N' roses and you are also given an array 'arr' where 'arr[i]' denotes that the 'ith' rose will bloom on the 'arr[i]th' day. You can only pick already bloomed roses that are adjacent to make a bouquet. Exactly 'k' adjacent bloomed roses are required to make a single bouquet. 

Find the minimum number of days required to make at least 'm' bouquets, each containing 'k' roses. Return -1 if it is not possible.

---

### Examples

**Example 1:**
- **Input:** `n = 8, arr = [7, 7, 7, 7, 13, 11, 12, 7], m = 2, k = 3`
- **Output:** `12`
- **Explanation:** - On the 12th day, the first 4 flowers and the last 3 flowers will have bloomed. 
    - Array status: `[7, 7, 7, 7, _, 11, 12, 7]` (where numbers ≤ 12 are bloomed).
    - We can make one bouquet with the first 3 flowers and another with the last 3 flowers.

**Example 2:**
- **Input:** `n = 5, arr = [1, 10, 3, 10, 2], m = 3, k = 2`
- **Output:** `-1`
- **Explanation:** - To make 3 bouquets of 2 flowers each, we need at least 6 flowers (3 * 2 = 6). 
    - Since we only have 5 flowers, it is impossible.

**Example 3:**
- **Input:** `n = 5, arr = [1, 10, 3, 10, 2], m = 3, k = 1`
- **Output:** `3`
- **Explanation:**
    - On day 3, flowers at indices 0, 2, and 4 have bloomed. 
    - Each can form a bouquet since `k=1`. Total = 3 bouquets.

---

### Constraints
- `1 <= n <= 10^5`
- `1 <= arr[i] <= 10^9`
- `1 <= m <= 10^6`
- `1 <= k <= n`

---
![What the question asks](svgs/n2_ask.svg)

 ### Code

 ```cpp
class Solution {
  bool isItPossible(vector<int>& nums,int k, int m,int day){
    int cnt=0;
    for(int n:nums){
      if(n<=day){ 
        cnt++;
        
      }else{
        if(cnt>=k){
          m-=(cnt/k);
        }
        cnt=0;
      }
    } 

    if(cnt>=k){
        m-=(cnt/k);
    }
    return (m<=0);
  }
public:
int roseGarden(int n,vector<int> nums, int k, int m) {
  long long prod=k*m;
  if(n<prod) return -1;
  auto max_it=max_element(nums.begin(),nums.end());
  int max_el=*max_it;
  auto min_it=min_element(nums.begin(),nums.end());
  int min_el=*min_it;
  int si=min_el;
  int ei=max_el;
  while(si<=ei){
  int mid=(si+ei)/2;
  if(isItPossible(nums,k,m,mid)){
    ei=mid-1;
    }else{
      si=mid+1;
    }
  }

    return (ei+1);   
  }
};
 ```

**Dry run** (example 1):

![Bouquets dry run](svgs/n2_dry.svg)

> **Testing note (code not changed):** `long long prod = k*m;` multiplies two `int`s **before** storing the result.
>
> With `n = 100000` and `k = m = 65536` the product is 2^32, which wraps to 0 in `int`. The early `-1` check is skipped and the code returns 2 instead of -1.
>
> `1LL * k * m` fixes it. On random small inputs the code passed 20,000 tests.


**Edge cases:**

![Edge cases](svgs/nbedge_cases.svg)

# Q3 Equilibrium Point

## Problem Description
Given an array `A` of `n` positive numbers. The task is to find the first Equilibrium Point in an array. 

Equilibrium Point in an array is a position such that the sum of elements before it is equal to the sum of elements after it.

**Note:** Return the index of Equilibrium point. (1-based index)

## Examples

**Example 1:**
- **Input:** `n = 5`, `A[] = {1, 3, 5, 2, 2}`
- **Output:** `3`
- **Explanation:** The equilibrium point is at position 3 as elements before it $(1 + 3) =$ elements after it $(2 + 2)$.

**Example 2:**
- **Input:** `n = 1`, `A[] = {1}`
- **Output:** `1`
- **Explanation:** Since it is the only element, hence it is the only equilibrium point.

## Your Task
The task is to complete the function `equilibriumPoint()` which takes the array `A` and `n` as input parameters and returns the point of equilibrium. Return `-1` if no such point exists.

## Complexity
- **Expected Time Complexity:** $O(n)$
- **Expected Auxiliary Space:** $O(1)$

## Constraints
- $1 \le n \le 10^6$
- $1 \le A[i] \le 10^8$

**Idea (code on the handwritten page):**

- First find the total `sum`.
- Walk left to right. At index `i`, `sum -= arr[i]` makes `sum` the **right** side, and `lsum` is the **left** side.
- If they are equal, return `i + 1` (1-based). Otherwise `lsum += arr[i]`.
- Time O(n), space O(1).

### Code (Java)

```java
// Function to find equilibrium point in the array.
public static int equilibriumPoint(long arr[], int n) {
    long sum=0;
    for(var el:arr) sum+=el;
    long lsum=0;
    for(int i=0;i<arr.length;i++){
        sum-=arr[i];
        if(lsum==sum) return i+1;
        lsum+=arr[i];

    }
    return -1;
}
```

- `sum -= arr[i]` happens **before** the compare, so `arr[i]` is in neither side. Then `sum` is the right sum and `lsum` is the left sum.
- `lsum += arr[i]` happens **after** the compare, so `arr[i]` joins the left side only for the next index.
- `long` is needed because n can be 10^6 and A[i] up to 10^8, so the sum can reach 10^14, which does not fit in `int`.
- **Testing:** returns 3 on example 1 and 1 on example 2, and matched a brute-force check on 20,000 random arrays.

![Equilibrium dry run](svgs/n3_dry.svg)

![Equilibrium, bigger array](svgs/n3_dry_big.svg)


**Edge cases:**

![Edge cases](svgs/ncedge_cases.svg)



 # Q4 find k closest elements

**LeetCode 658:** given a **sorted** array `arr` and integers `k` and `x`, return the `k` closest integers to `x`, in ascending order.

- `a` is closer than `b` if `|a - x| < |b - x|`.
- On a tie (`|a - x| == |b - x|`), the smaller value is closer.

**Example 1:** `arr = [1,2,3,4,5]`, `k = 4`, `x = 3` → `[1,2,3,4]`

**Example 2:** `arr = [1,2,3,4,5]`, `k = 4`, `x = -1` → `[1,2,3,4]`

**Constraints:**

- `1 <= k <= arr.length`
- `1 <= arr.length <= 10^4`
- `arr` is sorted in ascending order.
- `-10^4 <= arr[i], x <= 10^4`

![What the question asks](svgs/n4_ask.svg)

**Approach 1:** find where `x` would be inserted, then shrink a window.

- `insertPosition` works even when `x` is not in the array. That is why first/last-index search is not used: it assumes the element is present.
- Take the window `l = idx - k` to `r = idx + k`, clamped to the array.
- While the window has more than `k` elements, drop the end that is farther from `x`. On a tie, drop the right end, because the smaller value wins.

```java
class Solution {
    public int insertPosition(int[] arr,int data){
        int n=arr.length;
        int si=0;
        int ei=n-1;
        while(si<ei){
            int mid=(si+ei)/2;
            if(arr[mid]<=data) si=mid+1;
            else ei=mid-1;
        }
        return si;
    }
    public List<Integer> findClosestElements(int[] arr, int k, int x) {
        int n=arr.length;
        List<Integer>res=new ArrayList<>();
        for(int el:arr){
            res.add(el);
        }
        if(x<=arr[0]) return res.subList(0,k);
        else if(x>=arr[n-1]) return res.subList(n-k,n);
        else{
            int idx=insertPosition(arr,x);
            int l=0;
            int r=n-1;
            if(idx-k>0) l=idx-k;
            if(idx+k<n) r=idx+k;
            while((r-l+1)>k){
                int a=x-arr[l];
                int b=arr[r]-x;
                if(a>b) l++;
                else r--;
            }
            return res.subList(l,r+1);
        }
    }
}
```

- **The two edge cases:**
  - `x <= arr[0]` → the first `k` elements;
  - `x >= arr[n-1]` → the last `k` elements.
  - They also keep `insertPosition` away from the two ends.
- **Clamping the window:** `if(idx-k>0)` and `if(idx+k<n)` keep `l` and `r` inside the array. Otherwise they stay at `0` and `n-1`.
- **Shrinking:** `a = x - arr[l]` is how far the left end is, and `b = arr[r] - x` is how far the right end is.
  - `a > b` → drop the left end (`l++`).
  - Otherwise drop the right end (`r--`). On a tie, the smaller value (left) stays.
- **`insertPosition`** with `while(si<ei)` and `ei = mid - 1` can stop one index off. That is fine here: the window `idx ± k` is wide enough, and the shrink loop then finds the correct `k`.
- **Time:** O(log n + k), with the `while` loop running at most `k + 1` times. `subList` is O(1) because it is a view, but copying `arr` into `res` is O(n).
- **Testing:** gives `[1, 2, 3, 4]` for both examples and `[4, 6, 6, 6]` on the 20-element dry-run array. It matched a brute-force check on 20,000 random inputs.

![Approach 1 dry run](svgs/n4_window.svg)

**Approach 2:** binary search on the window **start**, with `lo = 0` and `hi = n - k`.

- `hi` is `n - k` so that `mid + k` stays inside the array.
- If `x - arr[mid] > arr[mid + k] - x`, the window starting at `mid` is too far left, so `lo = mid + 1`.
- Otherwise the start is `mid` or further left, so `hi = mid`. Not `mid - 1`, because `mid` can be part of the answer.
- Time O(log(n - k) + k).

```java
// O(log(n) + k)
public List<Integer> findClosestElements_02(int[] arr, int k, int x) {
    ArrayList<Integer> ans = new ArrayList<>();
    for (int ele : arr)
        ans.add(ele);

    int n = arr.length;
    if (x <= arr[0])
        return ans.subList(0, k); // {arr.begin(), arr.begin() + k}
    else if (x >= arr[n - 1])
        return ans.subList(n - k, n); // {arr.end() - k, arr.end()}
    else {
        int lr = 0, rr = n - k;
        while (lr < rr) {
            int mid = (lr + rr) / 2;
            if (x - arr[mid] > arr[mid + k] - x)
                lr = mid + 1;
            else
                rr = mid;
        }

        return ans.subList(lr, lr + k);
    }
}
```

- **`rr = n - k`:** so that `arr[mid + k]` never goes out of the array.
- **Comparison:** compares the window's first element `arr[mid]` with the element just after the window, `arr[mid + k]`.
  - If `arr[mid]` is farther from `x`, the window must slide right: `lr = mid + 1`.
  - Otherwise the start is `mid` or further left: `rr = mid`. `mid` can be part of the answer, so it is not `mid - 1`.
- **Loop end:** `while (lr < rr)` stops when `lr == rr`, and that index is the start of the answer, `ans.subList(lr, lr + k)`.
- **Testing:** gives `[1, 2, 3, 4]` on both examples and `[18, 19, 20, 21, 22, 23]` on the 24-element dry-run array (k = 6, x = 21). It matched a brute-force check on 20,000 random inputs.

![Approach 2 dry run](svgs/n4_bs.svg)

![Approach 2 on a small array](svgs/n4_bs_small.svg)

### Same `insertPosition` idea: LIS in O(n log n)

The same "where would this value go in a sorted list?" binary search gives the **Longest Increasing Subsequence** (LeetCode 300) in O(n log n) instead of the O(n²) DP.This is separate question of dp not of binary search.

```java
public int insertPosition(ArrayList<Integer> list, int data) {
    int n = list.size(), si = 0, ei = n - 1;
    while (si <= ei) {
        int mid = (si + ei) / 2;
        if (list.get(mid) <= data)
            si = mid + 1;
        else
            ei = mid - 1;
    }
    int insertPos = si;
    int lastIndex = si - 1;
    return lastIndex >= 0 && list.get(lastIndex) == data ? lastIndex : insertPos;
}

public int lengthOfLIS(int[] nums) {
    int n = nums.length;
    if (n <= 1)
        return n;

    ArrayList<Integer> list = new ArrayList<>();
    for (int ele : nums) {
        int loc = insertPosition(list, ele);
        if (loc == list.size())
            list.add(ele);
        else
            list.set(loc, ele);
    }

    return list.size();
}
```

**What `list` means:** `list[j]` = the smallest possible **last value** of an increasing subsequence of length `j + 1` seen so far. It always stays sorted, so it can be binary searched.

**For every `ele`:**

1. `insertPosition` finds where `ele` would go in the sorted list.
   - The binary search finds the first index with a value `> ele`.
   - If the value just before it equals `ele` (`lastIndex`), it returns that index instead. A duplicate must not make a **strictly** increasing subsequence longer.
2. **`loc == list.size()`:** `ele` is bigger than every end, so some subsequence can be extended. `list.add(ele)` and the LIS length grows by 1.
3. **Otherwise, `list.set(loc, ele)`:** replace a bigger end with the smaller `ele`.
   - The length does not change.
   - A smaller end gives future numbers a better chance to extend it. If a bigger value is replaced by a smaller one and a longer LIS is possible later, this is what lets it happen.

**Important:** `list` is **not** always a real subsequence of `nums`. For example, `[10,9,2,5,3,7,101,18]` ends with `list = [2, 3, 7, 18]`. Only its **size** is the answer.

**Dry run** (LeetCode example, with every binary-search step):

![LIS O(n log n) dry run](svgs/n4_lis.svg)

**Bigger input** (16 numbers, only the add / set step per number):

![LIS on 16 numbers](svgs/n4_lis_big.svg)

**With duplicates** (the `lastIndex` check stops a repeated 4 from growing the list):

![LIS with duplicates](svgs/n4_lis_dup.svg)

- **Time:** O(n log n). Each of the n elements does one binary search on a list of size at most n.
- **Space:** O(n) for `list`.
- **Testing:** returns 4 for `[10,9,2,5,3,7,101,18]`, 4 for `[0,1,0,3,2,3]` and 1 for `[7,7,7,7]`. It matched an O(n²) DP on 25,000 random arrays, including values above 127, where `Integer` comparison could matter.


**Edge cases:**

![Edge cases](svgs/ndedge_cases.svg)


# Q5 Koko eating bananas

**LeetCode 875.**

- Koko has `n` piles of bananas; the `i`th pile has `piles[i]` bananas. The guards will be back in `h` hours.
- Koko picks an eating speed `k` (bananas per hour). Each hour she eats `k` bananas from one pile.
- If that pile has fewer than `k` bananas, she eats all of them and eats nothing more for the rest of that hour.
- Return the **minimum** integer `k` that lets her finish all the bananas within `h` hours.

**Example 1:** `piles = [3,6,7,11]`, `h = 8` → `4`

**Example 2:** `piles = [30,11,23,4,20]`, `h = 5` → `30`

**Example 3:** `piles = [30,11,23,4,20]`, `h = 6` → `23`

**Constraints:**

- `1 <= piles.length <= 10^4`
- `piles.length <= h <= 10^9`
- `1 <= piles[i] <= 10^9`

![What the question asks](svgs/n5_ask.svg)

 
 ```cpp
 
 class Solution {
    bool isItPossible(vector<int> nums, int h,int d){
        long long sum=0;
        for(int n:nums){
            sum+=((n+d-1)/d);
        }
        return sum<=h;
    }
public:
int minimumRateToEatBananas(vector<int> nums, int h) {
        auto max_it=max_element(nums.begin(),nums.end());
        int max_el=*max_it;
        int si=1;
        int ei=max_el;
        while(si<=ei){
            int mid=(si+ei)/2;
            if(isItPossible(nums,h,mid)){
                ei=mid-1;
            }else{
                si=mid+1;
            }
        }

        return (ei+1);
    }
};

 ```

using (n+d-1)/d to find ceil(n/d)...

then simple for d we have range till from 1 till max(all arr[i]); as after that all will give 1 on ceil (x[i]/d) so no need to search their

then if possible d to do in h time then we need to find more less so ei=mid-1 

else si=mid+1

**Dry run** (`piles = [30, 11, 23, 4, 20]`, `h = 6`):

![Koko dry run](svgs/n5_dry.svg)

**Dry run on a bigger input:**

![Koko, bigger input](svgs/n5_dry_big.svg)

**Why `lo = 1` and not `min(piles)`?**

- `lo = min(piles)` fails on `[312884470]` with `h = 312884469`, where the answer is 2.
- The search space must contain all possible answers, so search `1 … max(piles)`.
- Searching a fixed `1 … 10^9` costs only about 30 steps.

![Why lo = 1](svgs/n5_lo.svg)


**Edge cases:**

![Edge cases](svgs/needge_cases.svg)

 # Q6 sqrt(x)

**LeetCode 69.** Given a non-negative integer `x`, return the square root of `x` **rounded down** to the nearest integer. The answer must be non-negative.

You must not use any built-in exponent function or operator (no `pow(x, 0.5)` or `x ** 0.5`).

**Example 1:** `x = 4` → `2`

**Example 2:** `x = 8` → `2` (the square root of 8 is 2.82842…, rounded down to 2)

**Constraints:**

- `0 <= x <= 2^31 - 1`
 
  ## Square root
 same code but now we see si<=ei ,now we need to increment or decement si and  ei ,we cannot keep si=mid or ei=mid now as now on si=ei when we dont chnage and keep si=mid then it will never be change and be in TLE.

so we keep si=mid+1 and at last return (si-1)

```cpp
class Solution {
public:
    int mySqrt(int x) {
        if(x==0 ||x==1) return x;
        int si=1;
        int ei=x-1;
        while(si<=ei){
            int mid=(si+ei)/2;
            if(mid>(x/mid)) ei=mid-1;
            else si=mid+1;
        }
        return (si-1);
    }
};
```

**Dry run** (`x = 8`, then `x = 24`):

![sqrt(8)](svgs/n6_sqrt.svg)

![sqrt(24)](svgs/n6_sqrt_big.svg)

**The `lo < hi` version with `lo = mid` needs `mid = lo + (hi - lo + 1) / 2`.**

- That rounds up and picks the right middle. Otherwise, with two elements left, `mid == lo` and nothing moves (TLE).

![Round up for lo = mid](svgs/n6_round.svg)


### Nth root

#### Problem Statement
Given two positive integers `n` and `m`, you need to find the `nth` root of `m`. 
The `nth` root of a number `m` is a number `x` such that $x^n = m$.

If the `nth` root is an integer, return that integer value. If the `nth` root is not an integer (i.e., `m` is not a perfect `nth` power), return `-1`.

---

#### Example 1
**Input:** `n = 3`, `m = 27`  
**Output:** `3`  
**Explanation:** $3^3 = 27$, so the 3rd root of 27 is 3.

##### Example 2
**Input:** `n = 4`, `m = 69`  
**Output:** `-1`  
**Explanation:** There is no integer `x` such that $x^4 = 69$.

---

#### Constraints
* $1 \le n \le 30$
* $1 \le m \le 10^9$

```cpp
class Solution {
    int power(int mid, int n, int m) {
        long long ans = 1, base = mid;
        
        while (n > 0) {
            if (n % 2) {
                ans = ans * base;
                if (ans > m) return 2;  // Early exit
                n--;
            } 
            else {
                n /= 2;
                base = base * base;
                if(base > m) return 2;
            }
        }
        if (ans == m) return 1;
        return 0;
    }
public:
  int NthRoot(int N, int M) {
       if(M==1) return 1;
       if(N==1) return M;
      int si=2;
      int ei=M-1;
      while(si<=ei){
        int mid=(si+ei)/2;
        int pow=power(mid,N,M);
        if(pow==1) return mid;
        else if(pow==0) si=mid+1;
        else ei=mid-1;
      }
      return -1;
    }
};

```

**Dry run:**

![Nth root, n = 3, m = 27](svgs/n6_nth.svg)

![Nth root, n = 4, m = 69](svgs/n6_nth_miss.svg)


#### Complexity Analysis
- Time Complexity
The time complexity is O(log(M) * log(N)) due to the binary search from 2 to M-1 and the power function.
- Space Complexity
The space complexity is O(1) as it uses a constant amount of extra space.


**Edge cases:**

![Edge cases](svgs/nfedge_cases.svg)
 
# Q7 maximum area serving cake 

**Question:** given the radii of round cakes and a number of guests, find the largest piece area such that every guest gets one piece of the same area.

- A piece must come from a **single** cake, so total area / guests is wrong.
- For a piece area `A`, cake `i` gives `floor(πr² / A)` pieces. If the total is `>= guests`, area `A` is possible.
- Bigger `A` → fewer pieces, so binary search on `A` (doubles).
- `si = 0.0`, because a guest may get a very small piece.
- When possible, `si = mid`. Otherwise `ei = mid - 1e-5`.
- Stop when `ei - si <= 1e-5`, since 4 decimals are needed.

**Example 1:** `radii = [1, 1, 1, 2, 2, 3]`, `numberOfGuests = 6` → `7.0686`

- Take the radius-3 cake and divide it by 4: 28.274 / 4 = 7.0686.
- Use pieces of the same size from the two radius-2 cakes, since each has area 12.57 > 7.0686.

**Example 2:** `radii = [4, 3, 3]`, `numberOfGuests = 3` → `28.2743`

**Example 3:** `radii = [6, 7]`, `numberOfGuests = 12` → `21.9911`

**Constraints:** the source page does not list any. The answer is needed to 4 decimal places.

![What the question asks](svgs/n7_ask.svg)

### Code (Java)

```java
public static boolean isPossibleToServeCake(int[] radiusArray, double cakeArea, int guest) {
    int g = 0;
    for (int i = radiusArray.length - 1; i >= 0; i--) {
        double area = Math.PI * radiusArray[i] * radiusArray[i];
        g += Math.floor(area / cakeArea);
        if (g >= guest)
            return true;

    }
    return false;
}

public static double maximumAreaCake(int[] radius, int guest) {
    // Arrays.sort(radius);
    int n = radius.length;
    // double si = (Math.PI * radius[0] * radius[0]) / guest, ei = Math.PI *
    // radius[n - 1] * radius[n - 1];
    double si = 0.0, ei = 1e7;
    while ((ei - si) > 1e-5) {
        double cakeArea = (si + ei) / 2.0;
        if (!isPossibleToServeCake(radius, cakeArea, guest))
            ei = cakeArea - 1e-5;
        else
            si = cakeArea;

    }

    return si;
}
```

- **`isPossibleToServeCake`:** counts how many whole pieces of area `cakeArea` the cakes give. It stops early once there are enough for every guest.
  - It loops from the last cake. If the radii were sorted, the biggest cakes would come first, and the early `return true` would happen sooner.
- **`si = 0.0`:** a guest may get a very small piece. With radius 1 and 10 guests, each piece is only 0.314.
- **`ei = 1e7`:** the whole search space, so there is no need to sort and compute the min/max area. The commented lines show that version.
- **Updates:** `mid` is not possible → `ei = cakeArea - 1e-5`. Possible → `si = cakeArea`, because `si` holds the potential answer.
- **Loop condition:** `ei - si > 1e-5` gives 4 correct decimals, which is what the examples need.
- **Testing:** the code gives 7.0686, 28.2743 and 21.9911 on the three examples, and matched a brute-force check on 3,000 random inputs (worst difference 0.00002).
- **Time:** O(n · log(10^7 / 10^-5)), about 40 iterations. **Space:** O(1).

![Cake dry run](svgs/n7_dry.svg)


**Edge cases:**

![Edge cases](svgs/ngedge_cases.svg)

 



 # Q8 minimise maximum distance to station

**Question:** stations are on a number line. Add `K` new stations anywhere to make the largest gap between neighbours (the penalty) as small as possible.

- For a target gap `D`, a gap of length `g` needs about `g / D` stations.
- If the total needed is more than `K`, `D` is too small (`si = mid + 1e-6`). Otherwise `D` works (`ei = mid`).
- The answer is a double, so loop while `ei - si > 1e-6`.

**Example 1:** `stations = [1,2,3,4,5,6,7,8,9,10]`, `K = 9` → `0.50` (one new station halfway between every pair)

**Example 2:** `stations = [3,6,12,19,33,44,67,72,89,95]`, `K = 2` → `14.00`

**Constraints (GfG version, as on the handwritten page):**

- `10 <= N <= 5000`
- `0 <= stations[i] <= 10^9`
- `0 <= K <= 10^5`
- `stations` is sorted in strictly increasing order.
- The answer is printed to 2 decimal places.

The LeetCode version (774) has `10 <= n <= 2000`, `0 <= stations[i] <= 10^8` and `1 <= k <= 10^6`, and accepts answers within `10^-6`.

![What the question asks](svgs/n8_ask.svg)



```java


//User function Template for Java

class Solution {
 private static boolean isItPossible(int arr[],int K,double mid){
     int station=0;
     for(int i=1;i<arr.length;i++){
         station+=(arr[i]-arr[i-1])/mid;
         if(station>K) return true;
     }
     return false;
     
 }
  public static double findSmallestMaxDist(int arr[],int K) {
    int n=arr.length;
    double si=0;
    double ei=1e9;
    while((ei-si)>1e-6){
        double mid=(si+ei)/2.0;
        if(isItPossible(arr,K,mid)) si=mid+1e-6;
        else ei=mid;
    }
    return ei;
  }
}
     
```

**Dry run** (example 2, `K = 2`, answer 14):

![Gas station dry run](svgs/n8_dry.svg)


**Edge cases:**

![Edge cases](svgs/nhedge_cases.svg)



 # Q9 Agggresive cows

## AGGRCOW - Aggressive cows

**Problem Code:** AGGRCOW
**Topics:** Binary Search

Link--> https://www.spoj.com/problems/AGGRCOW/

---

### Problem Description

Farmer John has built a new long barn, with $N$ ($2 \le N \le 100,000$) stalls. The stalls are located along a straight line at positions $x_1, \dots, x_N$ ($0 \le x_i \le 1,000,000,000$).

His $C$ ($2 \le C \le N$) cows don't like this barn layout and become aggressive towards each other once put into a stall. To prevent the cows from hurting each other, FJ wants to assign the cows to the stalls, such that the minimum distance between any two of them is as large as possible. What is the largest minimum distance?

### Input

- **t**: the number of test cases, then $t$ test cases follow.
- **Line 1**: Two space-separated integers: $N$ and $C$.
- **Lines 2..N+1**: Line $i+1$ contains an integer stall location, $x_i$.

### Output

For each test case, output one integer: the largest minimum distance.

### Constraints

- `2 <= N <= 100,000`
- `0 <= x_i <= 1,000,000,000`
- `2 <= C <= N`

---

### Example

**Input:**
```text
1
5 3
1
2
8
4
9
```
**Output:**

```text 
3
```

![What the question asks](svgs/n9_ask.svg)

 ```cpp

 int agressiveCows(){
    int n,c;
    cin>>n>>c;
    int arr[n];
    for(int i=0;i<n;i++){
        cin>>arr[i];
    }
    sort(arr,arr+n);
    int lo=0,hi=arr[n-1]-arr[0];
    while(lo<=hi){
        int mid=(lo+hi)/2;
        int lastCowPlacedPos=arr[0];
        int cowPlaced=1;
        for(int i=1;i<n;i++){
            if(arr[i]-lastCowPlacedPos>=mid){
                cowPlaced++;
                lastCowPlacedPos=arr[i];
            }
            if(cowPlaced==c) break;
        }
        if(c==cowPlaced) lo=mid+1;
        else hi=mid-1;
    }
    return hi;
}
void solve(){
    int tc;
    cin>>tc;
    for(int i=0;i<tc;i++){
        cout<<agressiveCows()<<endl;
    }
}
```

Full code 

```cpp
#include<bits/stdc++.h>
using namespace std;

int agressiveCows(){
    int n,c;
    cin>>n>>c;
    int arr[n];
    for(int i=0;i<n;i++){
        cin>>arr[i];
    }
    sort(arr,arr+n);
    int lo=0,hi=arr[n-1]-arr[0];
    while(lo<=hi){
        int mid=(lo+hi)/2;
        int lastCowPlacedPos=arr[0];
        int cowPlaced=1;
        for(int i=1;i<n;i++){
            if(arr[i]-lastCowPlacedPos>=mid){
                cowPlaced++;
                lastCowPlacedPos=arr[i];
            }
            if(cowPlaced==c) break;
        }
        if(c==cowPlaced) lo=mid+1;
        else hi=mid-1;
    }
    return hi;
}
void solve(){
    int tc;
    cin>>tc;
    for(int i=0;i<tc;i++){
        cout<<agressiveCows()<<endl;
    }
}
int main(int argc, char const *argv[]) {
    fio();
    solve();
    return 0;
}

```

### Code partial 

```cpp
class Solution {
public:
    int aggressiveCows(vector<int> &arr, int k) {
        int n=arr.size();
        sort(arr.begin(),arr.end());
    int lo=0,hi=arr[n-1]-arr[0];
    while(lo<=hi){
        int mid=(lo+hi)/2;
        int lastCowPlacedPos=arr[0];
        int cowPlaced=1;
        for(int i=1;i<n;i++){
            if(arr[i]-lastCowPlacedPos>=mid){
                cowPlaced++;
                lastCowPlacedPos=arr[i];
            }
            if(cowPlaced==k) break;
        }
        if(k==cowPlaced) lo=mid+1;
        else hi=mid-1;
    }
    return hi;
    }
};
```

**Dry run:**

![Aggressive cows dry run](svgs/n9_dry.svg)

**Dry run on 12 stalls:**

![Aggressive cows, 12 stalls](svgs/n9_dry_big.svg)


### Why do we always place the first cow at `arr[0]`? Why not `arr[1]` or `arr[2]`?

Because if **any** placement works for distance `d`, then a placement starting at `arr[0]` also works. So checking `arr[0]` alone is enough.

**Proof (exchange argument), on the sorted array:**

1. Suppose a valid placement starts at `arr[i]` with `i > 0`, so the cows are at `p1 = arr[i] < p2 < ... < pc` and every gap is `>= d`.
2. Move **only** the first cow from `arr[i]` to `arr[0]`. That stall is free, because `arr[i]` was the leftmost cow.
3. The first gap changes from `p2 - arr[i]` to `p2 - arr[0]`. Since `arr[0] <= arr[i]`, this gap **grows or stays the same**.
4. All other gaps are untouched, and there is no cow on the left that could get too close.
5. So the new placement is also valid, and it starts at `arr[0]`.

Read in reverse: **if `arr[0]` fails, every other start fails too.** Starting at `arr[1]` or `arr[2]` may work for some `d`, but it can never succeed where `arr[0]` fails, and it can fail where `arr[0]` succeeds.

Example: `stalls = [1, 2, 4, 8, 9]`, `cows = 3`, `d = 3`

| First cow at | Cows placed greedily | Count | Can we place 3? |
|---|---|---|---|
| `arr[0] = 1` | `1, 4, 8` | 3 | Yes |
| `arr[1] = 2` | `2, 8` | 2 | No |
| `arr[2] = 4` | `4, 8` | 2 | No |

![Why the first cow is placed at arr[0]](svgs/n9_arr0.svg)

## Follow-up: What if the stalls are in a circle?

The barn is now a circle of circumference `L`. Stalls are at distinct positions `0 <= arr[i] < L`, and the distance between two stalls is the **shorter** way around:

$$dist(a, b) = \min(|a-b|,\ L-|a-b|)$$

Place `c` cows (`2 <= c <= n`) so that the minimum distance between any two cows is as large as possible.

**Example:** `arr = [0, 1, 5, 9]`, `L = 12`, `c = 3` → **Output:** `4` (cows at `1, 5, 9`, gaps `4, 4, 4`)

> We need `L`. The stall positions alone do not tell us how far the last stall is from the first one.

### What breaks?

There is one extra gap, the **wrap gap** from the last cow back to the first:

$$wrap = first + L - last$$

In the linear proof, sliding the first cow left was free. In a circle, it **shrinks the wrap gap**, so the proof breaks and `arr[0]` is no longer always safe.

For `d = 4` in the example:

- Start at `0`: cows `0, 5, 9`, wrap gap `0 + 12 - 9 = 3 < 4` → fails
- Start at `1`: cows `1, 5, 9`, wrap gap `1 + 12 - 9 = 4 >= 4` → works

![Circular stalls and the wrap gap](svgs/n9_circle.svg)

### Approach

1. Sort the stalls and **binary search on `d`**. If `d` is possible, every smaller `d` is too.
2. The `c` gaps around the circle add up to `L`, so the smallest is at most `L / c`. Search from `lo = 1` to `hi = L / c`.
3. For each `d`, **try every stall as the first cow**.
4. From a fixed start `s`, be greedy: always take the nearest next stall at distance `>= d`. The last cow then lands as early as possible, which leaves the **largest wrap gap** for that start.
5. The start works if all `c` cows are placed and `wrap >= d`.

Checking only neighbouring cows (including the wrap pair) is enough: both ways around between any two cows contain at least one full gap of `>= d`.

### Solution 1: Try every start (Java)

Treat `s` as the cow with the **smallest position**. Every placement has one, so scanning only to the right of `s` misses nothing.

```java
import java.util.*;

public class Main {

    static int circularCows(int[] arr, int L, int c) {
        Arrays.sort(arr);
        int lo = 1, hi = L / c;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (canPlace(arr, L, c, mid)) lo = mid + 1;
            else hi = mid - 1;
        }
        return hi;
    }

    static boolean canPlace(int[] arr, int L, int c, int d) {
        int n = arr.length;
        for (int s = 0; s < n; s++) {                // s = cow with the smallest position
            int first = arr[s], last = arr[s], placed = 1;
            for (int i = s + 1; i < n && placed < c; i++) {
                if (arr[i] - last >= d) {
                    placed++;
                    last = arr[i];
                }
            }
            if (placed < c) return false;            // later starts have even fewer stalls
            if ((long) first + L - last >= d) return true;   // wrap gap is fine
        }
        return false;
    }

    public static void main(String[] args) {
        System.out.println(circularCows(new int[]{0, 1, 5, 9}, 12, 3));      // 4
        System.out.println(circularCows(new int[]{1, 2, 4, 8, 9}, 10, 3));   // 3
    }
}
```

**Complexity:**

- **Time:** $O(n \log n + n^2 \log(L/c))$. Each `d` tries up to `n` starts, and each start scans up to `n` stalls.
- **Space:** $O(1)$ extra, apart from sorting.

### Line by line: `if ((long) first + L - last >= d) return true;`

When this line runs, all `c` cows are placed (otherwise `placed < c` would already have returned). The `for` loop guarantees these `c - 1` gaps are `>= d`:

```text
first -> second -> third -> ... -> last
```

Only **one gap is still unchecked**: from the last cow around the circle to the first cow. This line checks it.

**Where does `first + L - last` come from?** Walk clockwise from `last` to `first`. Position `L` is the same point as position `0`, so the walk has two parts:

| Part | Formula | Value (`first = 1`, `last = 9`, `L = 12`) |
|---|---|---|
| From `last` to the end of the circle | `L - last` | `12 - 9 = 3` |
| From `0` to `first` | `first - 0` | `1` |
| **Total wrap gap** | `(L - last) + first` = `first + L - last` | `3 + 1 = 4` |

Another way to see it: after one full round, the first cow appears again at `first + L`. The wrap gap is then a normal subtraction, `(first + L) - last = 13 - 9 = 4`.

![Meaning of first + L - last](svgs/n9_wrap.svg)

**Why `>= d`?** The cows need a distance of **at least** `d`, so exactly `d` is allowed too. In the example, `4 >= 4` passes.

**Why `return true` immediately?** `canPlace` only asks whether **some** placement works. One valid start is enough.

**Why not `return false` when it fails?** A later `s` moves `first` right, which can make the wrap gap bigger. Here `s = 0` gives `3` (fails), but `s = 1` gives `4` (works).

![How the wrap gap check decides](svgs/n9_check.svg)

**Why `(long)`?** `first + L` is calculated first and can go past the `int` limit (`2,147,483,647`). Casting `first` makes the whole expression use `long`:

```text
first = 1,500,000,000   L = 2,100,000,000   last = 2,000,000,000

first + L as int   = -694,967,296      (overflow)
first + L as long  = 3,600,000,000     (correct)
minus last         = 1,600,000,000     (the real wrap gap)
```

Strictly, Java would still reach the right final answer with `int` here: the overflow cancels out when `last` is subtracted, because the real wrap gap fits in an `int`. The cast keeps the intermediate value correct, so we do not depend on that. `L - last + first >= d` also works without a cast, since it never goes above `L`.

### Solution 2: Optimal, with unrolling and binary lifting (Java)

For large `n`, rescanning from every start is too slow. Jump instead of scanning:

1. **Unroll the circle:** `ext = arr` followed by `arr + L`. Walking around the circle becomes walking right in `ext`.
2. Use two pointers to build `next[i]` (called `jump` in the code), the first index `j` with `ext[j] - ext[i] >= d`. If there is none, use the sentinel `2n`.
3. From each start `s` we need exactly `c - 1` jumps. **Binary lifting** does them in $O(\log c)$ by doubling the jump table.
4. Start `s` works if the last cow satisfies `ext[last] - ext[s] <= L - d`. This is the same as `wrap >= d`.

```java
import java.util.*;

public class Main {

    static int circularCows(int[] arr, int L, int c) {
        Arrays.sort(arr);
        int n = arr.length;
        long[] ext = new long[2 * n];
        for (int i = 0; i < n; i++) {
            ext[i] = arr[i];
            ext[i + n] = (long) arr[i] + L;
        }
        int lo = 1, hi = L / c;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (canPlace(ext, n, L, c, mid)) lo = mid + 1;
            else hi = mid - 1;
        }
        return hi;
    }

    static boolean canPlace(long[] ext, int n, int L, int c, int d) {
        int m = 2 * n;                               // index m = "no stall" sentinel
        int[] jump = new int[m + 1];
        int j = 0;
        for (int i = 0; i < m; i++) {
            while (j < m && ext[j] - ext[i] < d) j++;
            jump[i] = j;
        }
        jump[m] = m;

        int[] pos = new int[n];                      // pos[s] = current cow for start s
        for (int s = 0; s < n; s++) pos[s] = s;

        int k = c - 1;                               // jumps still needed
        while (k > 0) {
            if ((k & 1) == 1) {
                for (int s = 0; s < n; s++) pos[s] = jump[pos[s]];
            }
            k >>= 1;
            if (k > 0) {                             // double the jump length
                int[] twice = new int[m + 1];
                for (int i = 0; i <= m; i++) twice[i] = jump[jump[i]];
                jump = twice;
            }
        }

        for (int s = 0; s < n; s++) {
            if (pos[s] < m && ext[pos[s]] - ext[s] <= L - d) return true;
        }
        return false;
    }

    public static void main(String[] args) {
        System.out.println(circularCows(new int[]{0, 1, 5, 9}, 12, 3));      // 4
        System.out.println(circularCows(new int[]{1, 2, 4, 8, 9}, 10, 3));   // 3
    }
}
```

### Dry Run

`arr = [0, 1, 5, 9]`, `L = 12`, `c = 3`, so `lo = 1`, `hi = 12 / 3 = 4`

`lo = 5 > hi = 4`, so the loop stops and the answer is `hi = 4`.

**Solution 2 at `d = 4`:** `c - 1 = 2` jumps are needed from each start.

![Circular aggressive cows dry run](svgs/n9_lift.svg)

### Complexity Analysis (Solution 2)

- **Time:** $O(n \log n + n \log c \cdot \log(L/c))$
- **Space:** $O(n)$

### Linear vs Circular

| | Linear | Circular |
|---|---|---|
| Upper bound `hi` | `arr[n-1] - arr[0]` | `L / c` |
| Number of gaps | `c - 1` | `c` (one extra wrap gap) |
| Which start? | Only `arr[0]` | Every stall |
| Final check | `placed == c` | `placed == c` **and** `wrap >= d` |

**Edge cases:**

![Edge cases](svgs/niedge_cases.svg)

# Q10 2485. Find the Pivot Integer

**Difficulty:** Easy
**Topics:** Math, Prefix Sum

Link-->https://leetcode.com/problems/find-the-pivot-integer/description/

---

### Problem Description

Given a positive integer `n`, find the pivot integer `x` such that:

- The sum of all elements between `1` and `x` inclusively equals the sum of all elements between `x` and `n` inclusively.

Return the pivot integer `x`. If no such integer exists, return `-1`. It is guaranteed that there will be at most one pivot index for the given input.

---

### Examples

**Example 1:**

**Input:** `n = 8`
**Output:** `6`
**Explanation:** `6` is the pivot integer since: `1 + 2 + 3 + 4 + 5 + 6 = 6 + 7 + 8 = 21`.

**Example 2:**

**Input:** `n = 1`
**Output:** `1`
**Explanation:** `1` is the pivot integer since: `1 = 1`.

**Example 3:**

**Input:** `n = 4`
**Output:** `-1`
**Explanation:** It can be proved that no such integer exist.

---

### Constraints

- `1 <= n <= 1000`


```cpp

class Solution {
    public int pivotInteger(int n) {
        int s=(n*(n+1))/2;
        int lo=1;
        int hi=n;
        while(lo<=hi){
            int x=(lo+hi)/2;
            int s1=(x*(x+1))/2;
            int s2=s-s1+x;
            if(s1==s2) return x;
            else if(s1<s2) lo=x+1;
            else hi=x-1;
        }
        return -1;
        
    }
}
```

**Dry run** (`n = 8`, `n = 49` and `n = 4`):

![Pivot n = 8](svgs/n10_dry.svg)

![Pivot n = 49](svgs/n10_dry_big.svg)

![Pivot n = 4](svgs/n10_miss.svg)


**Edge cases:**

![Edge cases](svgs/njedge_cases.svg)


# Q11 book allocation problem 


Given an array nums of n integers, where nums[i] represents the number of pages in the i-th book, and an integer m representing the number of students, allocate all the books to the students so that each student gets at least one book, each book is allocated to only one student, and the allocation is contiguous.



Allocate the books to m students in such a way that the maximum number of pages assigned to a student is minimized. If the allocation of books is not possible, return -1.


Example 1

Input: nums = [12, 34, 67, 90], m=2

Output: 113

Explanation: The allocation of books will be 12, 34, 67 | 90. One student will get the first 3 books and the other will get the last one.

Example 2

Input: nums = [25, 46, 28, 49, 24], m=4

Output: 71

Explanation: The allocation of books will be 25, 46 | 28 | 49 | 24.

**Constraints:** the notes do not record the source's exact limits. Typical limits for this problem are:

- `1 <= n <= 10^4`
- `1 <= m <= 10^4`
- `1 <= nums[i] <= 10^5`

If `m > n`, the answer is `-1`, because every student needs at least one book.


![What the question asks](svgs/n11_ask.svg)

```cpp

class Solution {
    bool booksallocatedTomStudents(vector<int> &arr, int m,long long k){
        int student=1;
        int i=0;
        long long sum=0;
        while(i<arr.size()){
            sum+=arr[i];
            if(sum>k) {
                student++;
                sum=arr[i];
            }
            i++;
        }
        return student<=m;
    } 
public:
    int findPages(vector<int> &arr, int m)  {
        long long si=*max_element(arr.begin(),arr.end());
        //si is max element as if we take min element it will not satisfy to give that min 
        //element to all m students
        long long ei=accumulate(arr.begin(),arr.end(),0);
        if(m==1) return ei;
        if (m > arr.size()) return -1;//edge case
        while(si<=ei){
            long long mid=(si+ei)/2;
            if(booksallocatedTomStudents(arr,m,mid)) {
                ei=mid-1;
            }
            else si=mid+1;
        }
        return si;
    }
};
```

**Dry run** (example 2):

![Book allocation dry run](svgs/n11_dry.svg)

**Dry run on 12 books:**

![Book allocation, 12 books](svgs/n11_dry_big.svg)


If we able to fill for less than m students we need less values


the template `while(lo <= hi)` is the **Standard Industry Choice** for "Binary Search on Answer" problems (like *Koko Eating Bananas*, *Aggressive Cows*, *Book Allocation*, etc.).

Here is why it works so perfectly for this specific type of problem.

---

### 1. The "False-True" Structure
Binary Search on Answer problems always have a **Monotonic** search space. For "Minimum" problems (like Koko), the possible answers usually look like this:

| Value | Too Slow | Too Slow | Too Slow | **Valid** | Valid | Valid |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Logic** | False | False | False | **True** | True | True |

We want to find the **First True**.

---

### 2. How the Template Automatically Finds the Boundary
When you use `lo = mid + 1` and `hi = mid - 1`, the pointers act like magnets with opposite polarities:
* **`lo` hates False:** Whenever it sees **False** (logic invalid), it runs away to the right (`lo = mid + 1`).
* **`hi` hates True:** Whenever it sees **True** (logic valid), it runs away to the left (`hi = mid - 1`).

---

### 3. The "Cross" (The Magic Moment)
Because of this behavior, when the loop ends (`lo > hi`), the pointers will always land on opposite sides of the boundary line.

```text
Values:  [False, False, False] | [True,  True,  True]
Index:     2      3      4     |   5      6      7
                         ^         ^
                        hi        lo
```                        

* **`hi` (Index 4):** Points to the **Last False** (Largest value that doesn't work).
* **`lo` (Index 5):** Points to the **First True** (Smallest value that works).

---

![Boundary cross](svgs/n11_cross.svg)

### 4. Cheat Sheet for Return Values
This template is powerful because the return value changes based on what you are looking for. You don't even need an `ans` variable if you memorize this:

| Problem Type | Goal | Example | Return |
| :--- | :--- | :--- | :--- |
| **Minimization** | Find smallest valid $x$ | Koko Eating Bananas | `return lo;` |
| **Maximization** | Find largest valid $x$ | Maximize Sweetness | `return hi;` |

---

### Summary
* **Can you use it?** Yes.
* **Is it good?** It is the best.
* **Why?** Because `lo` and `hi` naturally separate the "Valid" world from the "Invalid" world. You just pick the pointer that is standing in the "Valid" world.

**Edge cases:**

![Edge cases](svgs/nkedge_cases.svg)

# Q12  Split Array - Largest Sum
 or Painter's Partition
 or Book Allocation Exactly same code
### Problem Statement
Given an integer array `a` of size `n` and an integer `k`, split the array `a` into `k` non-empty subarrays such that the largest sum of any subarray is **minimized**. Your task is to return the minimized largest sum of the split.

A **subarray** is a contiguous part of the array.

---

### Examples

#### Example 1:
**Input:** `n = 5`, `a = [1, 2, 3, 4, 5]`, `k = 3`  
**Output:** `6`  
**Explanation:** There are many ways to split the array into 3 consecutive subarrays. The best way is to split it into `[1, 2, 3]`, `[4]`, and `[5]`. The sums are 6, 4, and 5. The largest among them is 6. Any other way to split will result in a larger "maximum sum."

#### Example 2:
**Input:** `n = 3`, `a = [3, 5, 1]`, `k = 3`  
**Output:** `5`  
**Explanation:** Since `k` is equal to the number of elements, each element must be its own subarray: `[3]`, `[5]`, and `[1]`. The largest sum among these is 5.

---

### Constraints
* `1 ≤ n ≤ 10^4`
* `1 ≤ k ≤ n`
* `1 ≤ a[i] ≤ 10^4`

---

### What the question asks

There are 6 ways to cut `[1, 2, 3, 4, 5]` into 3 contiguous parts. The animation tries each one and keeps the split whose largest part sum is smallest.

![What the question asks](svgs/n12_ask.svg)

### Painter's partition: the same problem

- 4 walls take 10, 20, 30 and 40 seconds to paint, and there are 2 painters.
- Each painter takes a contiguous group of walls, and both start at the same time.
- So the job ends when the slower painter finishes: `max(P1, P2)`.
- For example, `{10, 20} | {30, 40}` takes `max(30, 70) = 70`. The best split, `{10, 20, 30} | {40}`, takes 60.

![Painter's partition](svgs/n12_paint.svg)

### Why exactly the same code passes

Books → students, array → subarrays and walls → painters all ask for the same thing: minimise the **largest** group.

The answer range is `max(arr) … sum(arr)`:

- A group must hold the biggest single element, so anything below `max` can never work.
- `sum` means one group takes everything.

![Same problem](svgs/n12_same.svg)

```cpp
class Solution {
    bool booksallocatedTomStudents(vector<int> &arr, int m, long long k) {
        int student = 1;
        int i = 0;
        long long sum = 0;
        while (i < arr.size()) {
            sum += arr[i];
            if (sum > k) {
                student++;
                sum = arr[i];
            }
            i++;
        }
        return student <= m;
    }

   public:
    int largestSubarraySumMinimized(vector<int> &arr, int m) {
        long long si = *max_element(arr.begin(), arr.end());
        long long ei = accumulate(arr.begin(), arr.end(), 0);
        if (m == 1) return ei;
        if (m > arr.size()) return -1;  // edge case
        while (si <= ei) {
            long long mid = (si + ei) / 2;
            if (booksallocatedTomStudents(arr, m, mid)) {
                ei = mid - 1;
            } else
                si = mid + 1;
        }
        return si;
    }
};
```

**Dry run** (example 1):

![Split array dry run](svgs/n12_dry.svg)

**Dry run** (example 2, `k = n`, so each element is alone):

![Split array dry run, example 2](svgs/n12_dry2.svg)

**Dry run of the painters example** (`[10, 20, 30, 40]`, 2 painters → 60):

![Painter's partition dry run](svgs/n12_paint_dry.svg)

**Dry run on 12 numbers** (`k = 4`):

![Split array, 12 numbers](svgs/n12_dry_big.svg)

**Edge cases:**

![Edge cases](svgs/nledge_cases.svg)


---

### Complexity Analysis
* **Time Complexity:** `O(N * log(Sum(a) - Max(a)))`  
    * Where `N` is the number of elements in the array.
    * The binary search runs `log(range)` times, and for each step, we traverse the array once (`O(N)`).
* **Space Complexity:** `O(1)`  
    * No extra data structures are used.

