 # Q1 Search in Rotated Sorted Array I

Given an integer array `nums`, sorted in ascending order (with distinct values) and a target value `k`. The array is rotated at some pivot point that is unknown.

Find the index at which `k` is present, and if `k` is not present, return `-1`.

## Examples

**Example 1:**
- **Input:** `nums = [4, 5, 6, 7, 0, 1, 2]`, `k = 0`
- **Output:** `4`
- **Explanation:** The target `0` is present at index 4 in the array.

**Example 2:**
- **Input:** `nums = [4, 5, 6, 7, 0, 1, 2]`, `k = 3`
- **Output:** `-1`
- **Explanation:** The target `3` is not present in the given array.

## Constraints

* `1 <= nums.length <= 10^4`
* `-10^4 <= nums[i] <= 10^4`
* All values of `nums` are unique.
* `nums` is an ascending array that is possibly rotated.
* `-10^4 <= k <= 10^4`

***

 
 
## Intuition: at least one half is always sorted



![What the question asks](svgs/r1_ask.svg)

### Step 1: See the two sorted parts

Rotation cuts the sorted array into two pieces and swaps them. Each piece is still sorted inside:

- **Part 1:** `8 9 10 11 12 13 14`. Every value is `>= nums[lo] = 8`.
- **Part 2:** `1 2 3 4 5 6 7`. Every value is `< nums[lo] = 8`.

There is only **one drop** in the whole array: `14 -> 1`.

![Two sorted parts](svgs/r1_parts.svg)

### Step 2: Compare `nums[mid]` with `nums[lo]`

This comparison tells us **which part `mid` is in**, and so which side of `mid` the drop is on. The side without the drop is sorted.

> `mid` and `lo` are **indexes**. When the page says "Suppose mid = 2", it means the **element** `nums[mid] = 2` (index `8`). Likewise "mid = 11" means `nums[mid] = 11` (index `3`). These positions are just supposed, to show both cases.

**Case 1: `nums[mid] = 2` and `2 < 8`, so the right half is sorted**

- If everything from `lo` to `mid` were increasing, `nums[mid]` would be bigger than `8`. It is `2`, so the drop happened somewhere between `lo` and `mid`.
- There is only one drop, so none is left after `mid`.
- Therefore `[mid .. hi]` = `2 3 4 5 6 7` **is sorted**. On the page, "[2 to hi]" means from the **element** `2` up to the **index** `hi`.

**Case 2: `nums[mid] = 11` and `11 > 8`, so the left half is sorted**

- If the drop were between `lo` and `mid`, `nums[mid]` would be in part 2, and so smaller than `8`. It is `11`, so there is no drop before `mid`.
- Therefore `[lo .. mid]` = `8 9 10 11` **is sorted**.

![Compare nums[mid] with nums[lo]](svgs/r1_compare.svg)

| Check | Where is the drop? | Sorted half | In the code |
|---|---|---|---|
| `nums[lo] <= nums[mid]` | not between `lo` and `mid` | left, `[lo .. mid]` | `if` |
| `nums[lo] > nums[mid]` | between `lo` and `mid` | right, `[mid .. hi]` | `else` |

**Why `<=` and not `<`?** When `lo == mid` (one or two elements left), both values are equal. The left half is then a single element, which is sorted, so it belongs in the `if` case.

### Step 3: Decide where to search

A sorted half has a useful property: its two ends are its smallest and largest values, so **one range check** tells us whether the target can be there.

- Target **inside** the sorted half's range: search that half.
- Target **outside** it: search the other half, even though it may not be sorted.

| `nums[mid]` | Sorted half | Target | In range? | Move |
|---|---|---|---|---|
| `2` | right `[2 .. 7]` | `5` | `2 <= 5 <= 7`, yes | right: `lo = mid + 1` |
| `2` | right `[2 .. 7]` | `10` | no | left: `hi = mid - 1` |
| `11` | left `[8 .. 11]` | `9` | `8 <= 9 <= 11`, yes | left: `hi = mid - 1` |
| `11` | left `[8 .. 11]` | `3` | no | right: `lo = mid + 1` |

![Which half to search](svgs/r1_which.svg)

### Dry run

- **Example A:** `target = 3`. Every step uses the `if` case (left half sorted).
- **Example B:** `target = 7`. The first step uses the `else` case (right half sorted).

![Dry run of search in rotated sorted array](svgs/r1_dry.svg)

**Dry run of examples 1 and 2:**

![Dry run examples](svgs/r1_dry_ex.svg)



`2<8` case right to 2 is sorted as after 8 as 8 is lo it should be increasing. so here right half is sorted.This is else case of code


 else left half is sorted .If case of code


 now why `if else` inside as there is possibility that element we searching for is not in sorted part . 

```cpp
class Solution {

    int bs(vector<int> &nums, int target,int low ,int high){
        int n=nums.size();
        while(low<=high){
            int mid=(low+high)/2;
            if(nums[mid]==target) return mid;
            // Check if the left part is sorted
            if (nums[low] <= nums[mid]) {
                if (nums[low] <= target && target <= nums[mid]) {
                    // Target exists in the left sorted part
                    high = mid - 1 ;
                } else {
                    // Target does not exist in the left sorted part
                    low = mid + 1;
                }
            } else {
                // Check if the right part is sorted
                if (nums[mid] <= target && target <= nums[high]) {
                    // Target exists in the right sorted part
                    low = mid + 1;
                } else {
                    // Target does not exist in the right sorted part
                    high = mid - 1;
                }
        }
        }
        return -1;
    }
public:
    int search(vector<int> &nums, int k) {
       return bs(nums,k,0,nums.size()-1);
    }
};

```

**Edge cases:**

![Edge cases](svgs/raedge_cases.svg)



seee

```cpp
            if (nums[low] <= nums[mid]) {///condition 1
                
            } else {//condition 2 nums[lo]>nums[mid]
               
        }
        }
``` 


 
# Q2 search in rotated sorted array-2

Link--> https://leetcode.com/problems/search-in-rotated-sorted-array-ii/

## Question Description

Given an integer array `nums`, sorted in non-decreasing order (it **may contain duplicates**) and then rotated at an unknown pivot, and a target value `k`, return `true` if `k` is present in `nums`, otherwise return `false`.

Try to reduce the number of operations as much as possible.

## Question Examples

**Example 1:**
- **Input:** `nums = [7, 8, 1, 2, 3, 3, 3, 4, 5, 6]`, `k = 3`
- **Output:** `true`
- **Explanation:** `3` is present in the array (indexes 4, 5 and 6).

**Example 2:**
- **Input:** `nums = [7, 8, 1, 2, 3, 3, 3, 4, 5, 6]`, `k = 10`
- **Output:** `false`
- **Explanation:** `10` is not present in the array.

**Example 3:**
- **Input:** `nums = [1, 0, 1, 1, 1]`, `k = 0`
- **Output:** `true`
- **Explanation:** `0` is present at index 1. Here `nums[lo] = nums[mid] = nums[hi] = 1`, the tricky case.

## Question Constraints

* `1 <= nums.length <= 5000`
* `-10^4 <= nums[i] <= 10^4`
* `-10^4 <= k <= 10^4`
* `nums` is non-decreasing and possibly rotated. Values can repeat.

![What the question asks](svgs/r2_ask.svg)




```cpp

class Solution {
        int bs(vector<int> &nums, int target,int low ,int high){
        int n=nums.size();
        while(low<=high){
            int mid=(low+high)/2;
            if(nums[mid]==target ||target==nums[low]) return true;
            // Check if the left part is sorted
            if (nums[low] < nums[mid]) {
                if (nums[low] <= target && target <= nums[mid]) {
                    // Target exists in the left sorted part
                    high = mid - 1 ;
                } else {
                    // Target does not exist in the left sorted part
                    low = mid + 1;
                }
            } else if (nums[mid] < nums[high]) {
                // Check if the right part is sorted
                if (nums[mid] <= target && target <= nums[high]) {
                    // Target exists in the right sorted part
                    low = mid + 1;
                } else {
                    // Target does not exist in the right sorted part
                    high = mid - 1;
                }
        } else low++;
        }
        return false;
    }
public:
    bool searchInARotatedSortedArrayII(vector<int> &nums, int k)  {
      return bs(nums,k,0,nums.size()-1);
    }
};
```


### `hi--` version (Java)

The `C++` code above is the `lo++` version. This is the `hi--` version from the image. Only **two** places differ: the first `if` checks `nums[hi]`, and the last `else` does `hi--`.

```java
class Solution {
    private boolean binarySearch(int[] nums, int tar, int lo, int hi) {
        while (lo <= hi) {
            int mid = (lo + hi) / 2;
            if (nums[mid] == tar || tar == nums[hi]) return true;   // checks hi
            else if (nums[mid] > nums[lo]) {                        // left half is sorted
                if (tar >= nums[lo] && tar < nums[mid]) hi = mid - 1;
                else lo = mid + 1;
            }
            else if (nums[mid] < nums[hi]) {                        // right half is sorted
                if (tar > nums[mid] && tar <= nums[hi]) lo = mid + 1;
                else hi = mid - 1;
            }
            else hi--;                                              // cannot decide
        }
        return false;
    }

    public boolean search(int[] nums, int target) {
        return binarySearch(nums, target, 0, nums.length - 1);
    }
}
```

**Dry run of the C++ `lo++` code** (examples 3, 1 and 2):

![Q2 dry run](svgs/r2_dry.svg)


## Why do we need `lo++` or `hi--`?

In Q1 all values are distinct, so comparing `nums[mid]` with `nums[lo]` always tells us which half is sorted. With duplicates they can be **equal**, and equal tells us nothing.

Look at these two arrays, with `target = 0` and `mid = 2`:

| | Array | `nums[lo]` | `nums[mid]` | `nums[hi]` | Where is 0? |
|---|---|---|---|---|---|
| A | `[1, 0, 1, 1, 1]` | 1 | 1 | 1 | **left** of mid |
| B | `[1, 1, 1, 0, 1]` | 1 | 1 | 1 | **right** of mid |

The code sees exactly the same three values, but the target is on opposite sides. No rule using only these values can pick the correct half for both. For example, Q1's `nums[low] <= nums[mid]` would say "left half is sorted" for A, but the left half `1 0 1` is not sorted, so it would go right and miss `0`.

So we do not throw away a half. We throw away **one element that we know is not the target**, and try again with the new `mid`.

![Why duplicates force lo++ or hi--](svgs/r2_why.svg)

### Why are the first two conditions still safe?

They use **strict** comparisons, so equality never reaches them:

- **`nums[mid] > nums[lo]`:** if the drop were between `lo` and `mid`, `nums[mid]` would be in part 2, where every value is `<= nums[lo]`. It is bigger, so there is no drop and the left half is sorted.
- **`nums[mid] < nums[hi]`:** if the drop were between `mid` and `hi`, `nums[mid]` would be in part 1, where every value is `>= nums[hi]`. It is smaller, so there is no drop and the right half is sorted.

We reach the last `else` only when both are false: `nums[lo] >= nums[mid] >= nums[hi]`. Then `nums[mid]` equals `nums[lo]`, or `nums[hi]`, or both.

## Why are both `lo++` and `hi--` valid?

Because in each version, the element being dropped has **already been compared with the target** in the first `if`:

| Version | First `if` checks | So in `else` we know | Safe move |
|---|---|---|---|
| lo version | `nums[mid]`, `nums[lo]` | `nums[lo] != target` | `lo++` |
| hi version | `nums[mid]`, `nums[hi]` | `nums[hi] != target` | `hi--` |

1. **The target is never lost:** only a non-target element is dropped.
2. **The window stays valid:** removing an element from one end of a rotated sorted array leaves a rotated (or fully sorted) array, so the same logic works again.
3. **The loop always ends:** the window gets smaller every time.

The two versions can take different paths, but they always give the same answer.

### Dry run on the handwritten page's array

`nums = [7, 7, 7, 7, 7, 7, 7, 8, 2, 3, 4, 5, 6]`, `target = 8`

**lo version:** as `lo` increases, `mid` **shifts right** until it reaches `8`.

**hi version:** as `hi` decreases, `mid` **shifts left**, and here `hi` itself reaches `8`.

> The page marks `mid` at an earlier `7`. The real first `mid` is `(0 + 12) / 2 = 6`. Its value is also `7`, so the reasoning is the same.

![lo++ and hi-- both reach the target](svgs/r2_both.svg)

### Important: the check and the move must match

Changing `lo++` to `hi--` **without** changing the first `if` gives wrong answers:

| First `if` checks | `else` does | Array | Target | What happens |
|---|---|---|---|---|
| `nums[lo]` | `hi--` | `[2, 2, 2, 0]` | `0` | drops `0` unchecked, returns `false` (**wrong**) |
| `nums[hi]` | `lo++` | `[3, 1, 1]` | `3` | drops `3` unchecked, returns `false` (**wrong**) |

![The check and the move must match](svgs/r2_pair.svg)

### Complexity

- **Time:** usually about $O(\log n)$ when there are few duplicates. The worst case is $O(n)$, for example `[1, 1, 1, 1, 1]` with target `0`, where every step removes only one element.
- **Space:** $O(1)$


**Edge cases:**

![Edge cases](svgs/rbedge_cases.svg)

# Q3 Find min in rotated sorted array

Given an integer array nums of size N, sorted in ascending order with distinct values, and then rotated an unknown number of times (between 1 and N), find the minimum element in the array.

---
Example 1

Input : nums = [4, 5, 6, 7, 0, 1, 2, 3]

Output: 0

Explanation: Here, the element 0 is the minimum element in the array.

---
Example 2

Input : nums = [3, 4, 5, 1, 2]

Output: 1

Explanation:Here, the element 1 is the minimum element in the array.

---
Example 3

Input : nums = [4, 5, 6, 7, -7, 1, 2, 3]

Output:

-7

---
Constraints

n == nums.length

 1 <= n <= $10^4$

 -$10^4$ <= nums[i] <= $10^4$

 All the integers of nums are unique.
 nums is sorted and rotated between 1 and n times.

![What the question asks](svgs/r3_ask.svg)

**Idea (handwritten pages):**

- The minimum is always in the **right** part, so compare `mid` with `hi`.
- `arr[mid] <= arr[hi]` → mid is in the right sorted part, so the minimum is at `mid` or to its left: `hi = mid`.
- Otherwise the minimum is to the right of `mid`: `lo = mid + 1`.
- When `lo == hi`, `lo` is the first element that satisfies `arr[mid] <= arr[hi]`, so return `arr[lo]`.

![Why compare with hi](svgs/r3_why.svg)


if we had max in rotated sorted array then we would have searched from `arr[lo]`

```cpp
class Solution {
    private int findPivot(int[] arr){
        int lo=0;
        int hi=arr.length-1;
        while(lo<hi){
            int mid=(lo+hi)/2;
            if(arr[mid]<=arr[hi] ){
                hi=mid;
            }
            else lo=mid+1;
        }
        return arr[lo];
    }
    public int findMin(int[] nums) {
          return findPivot(nums);
    }
}
```

**Dry run** (examples 1 and 2):

![Find min dry run](svgs/r3_dry.svg)

**Dry run on 14 elements:**

![Find min, bigger array](svgs/r3_dry_big.svg)


**Edge cases:**

![Edge cases](svgs/rcedge_cases.svg)




|







# Q4 find min in rotated sorted array II

**Difficulty:** Hard

## Problem Description

Suppose an array of length `n` sorted in ascending order is **rotated** between `1` and `n` times. For example, the array `nums = [0,1,4,4,5,6,7]` might become:
- `[4,5,6,7,0,1,4]` if it was rotated `4` times.
- `[0,1,4,4,5,6,7]` if it was rotated `7` times.

Notice that **rotating** an array `[a[0], a[1], a[2], ..., a[n-1]]` 1 time results in the array `[a[n-1], a[0], a[1], a[2], ..., a[n-2]]`.

Given the sorted rotated array `nums` that may contain **duplicates**, return *the minimum element of this array*.

You must decrease the overall operation steps as much as possible.

## Examples

**Example 1:**
- **Input:** `nums = [1,3,5]`
- **Output:** `1`

**Example 2:**
- **Input:** `nums = [2,2,2,0,1]`
- **Output:** `0`

## Constraints

- `n == nums.length`
- `1 <= n <= 5000`
- `-5000 <= nums[i] <= 5000`
- `nums` is sorted and rotated between `1` and `n` times.

**Follow up:** This problem is similar to **Find Minimum in Rotated Sorted Array**, but `nums` may contain **duplicates**. Would this affect the runtime complexity? How and why?

## Complexity
- **Time Complexity:**
  - **Average Case:** $O(\log n)$
  - **Worst Case:** $O(n)$ (when elements are identical e.g., `nums[si] == nums[mid] == nums[ei]`, pointers can only be shrunk by 1 step at a time)
- **Space Complexity:** $O(1)$

![What the question asks](svgs/r4_ask.svg)

 
 
 

 
 ```cpp
 class Solution {
public:
    int findMin(vector<int>& arr) {
            int si=0;
      int ei=arr.size()-1;
       int ans = INT_MAX;  
      while(si<=ei){
        int mid=(si+ei)/2;
        if (arr[si] == arr[mid] && arr[mid] == arr[ei]) {
                ans = min(ans, arr[si]);
                si++;
                ei--;
                continue; // Skip the rest of the loop logic
            }
        if(arr[mid]>=arr[si]){//si to mid is sorted and min is si
            ans = min(ans, arr[si]);  
            si=mid+1;
        }else{//arr[mid]<arr[si] so arr[si] is not min and si to mid we have a j which is min or mid is that j so need to go on left
            ans = min(ans, arr[mid]);  
            ei=mid-1;
        }
      }
      return ans;
    }
};
```

**Dry run** (`[2, 2, 2, 0, 1]` and `[1, 3, 5]`):

![Find min II dry run](svgs/r4_dry.svg)

**Dry run with many duplicates** (13 elements):

![Find min II, many duplicates](svgs/r4_dry_big.svg)

 ### Why we need `continue`

When we execute `si++` and `ei--`, the boundaries of our search space change. We immediately want to **restart the loop** to recalculate `mid` using these new boundaries. 

We use `continue` to prevent the code from executing the rest of the binary search logic (the `mid` comparisons) with stale or invalid logic states. It ensures that the very next thing the program does is re-check the `while` condition and compute a fresh, accurate `mid`.

---

### Complexity Analysis

* **Average Case: $O(\log N)$**
    * In most scenarios, the array will still allow us to discard half of the search space in each step, behaving like a standard binary search.

* **Worst Case: $O(N)$**
    * **Example:** `[1, 1, 1, 1, 1, 1, 1]` or `[1, 1, 1, 0, 1, 1, 1]`.
    * If the `si`, `mid`, and `ei` elements are all identical, we cannot mathematically determine which half is sorted. We are forced to shrink the range step-by-step (`si++` and `ei--`). 
    * This linear time complexity is **unavoidable** for rotated arrays containing duplicates.

---

### Summary Table

| Case | Complexity | Condition |
| :--- | :--- | :--- |
| **Best Case** | $O(1)$ | Target found at the first `mid`. |
| **Average Case** | $O(\log N)$ | Distinct elements or clear rotation point. |
| **Worst Case** | $O(N)$ | Many duplicates making `nums[si] == nums[mid] == nums[ei]`. |


solution by rajneesh is also worst case O(n) solution !! Both are same!!

**The `hi--` version (handwritten pages, page 15 / image-7):** compare `mid` with `hi`.

- `arr[mid] < arr[hi]` → `hi = mid`.
- `arr[mid] > arr[hi]` → `lo = mid + 1`.
- Equal → `hi--`. When `arr[mid] == arr[hi]`, `arr[hi]` is never the **only** copy of the minimum, so dropping it is safe.
- Doing `lo++` instead is **not** safe, because `arr[lo]` can be the minimum itself.

![Why hi-- is safe](svgs/r4_hi.svg)

> **Testing note:** the `si++` version shown in image-8 (`nums[mid] > nums[si] → si = mid + 1`, `< → ei = mid`, equal `→ si++`) fails when the window is already sorted. For example, `[1, 2, 3]` returns 3 instead of 1, and it was wrong on 4,978 of 20,000 random arrays.
>
> The code in these notes (with `ans`) and the `hi--` version both passed every test.


**Edge cases:**

![Edge cases](svgs/rdedge_cases.svg)

# Q5 find peak element

**LeetCode 852, Peak Index in a Mountain Array.** An array `arr` is a **mountain** if:

- `arr.length >= 3`;
- there is some `i` with `0 < i < arr.length - 1` such that `arr[0] < arr[1] < … < arr[i]` and `arr[i] > arr[i + 1] > … > arr[arr.length - 1]`.

Given a mountain array, return that index `i`. You must solve it in `O(log(arr.length))` time.

**Example 1:** `arr = [0,1,0]` → `1`

**Example 2:** `arr = [0,2,1,0]` → `1`

**Example 3:** `arr = [0,10,5,2]` → `1`

**Constraints:**

- `3 <= arr.length <= 10^5`
- `0 <= arr[i] <= 10^6`
- `arr` is guaranteed to be a mountain array.

**LeetCode 162 (Find Peak Element)** is almost the same question:

- a peak is strictly greater than its neighbours, with `nums[-1] = nums[n] = -∞`;
- there may be many peaks, and you can return any of them;
- the constraints are `1 <= nums.length <= 1000`, `-2^31 <= nums[i] <= 2^31 - 1` and `nums[i] != nums[i + 1]`.
- Examples: `[1,2,3,1]` → `2`, and `[1,2,1,3,5,6,4]` → `1` or `5`.

![What the question asks](svgs/r5_ask.svg)

![Follow the slope](svgs/r5_slope.svg)
 


```java
class Solution {
    public int peakIndexInMountainArray(int[] arr) {
         int n=arr.length;
        int lo=0;
        int hi=n-1;
        while(lo<hi){
            int mid=(lo+hi)/2;

            if(mid>0&&mid<n){
                if(arr[mid]>arr[mid-1]&& arr[mid]>arr[mid+1]) return mid;
                else if(arr[mid]<arr[mid-1] && arr[mid]>arr[mid+1]) hi=mid-1; 
                else lo=mid+1;
            }
            else   if(mid==0){
                return arr[0]>arr[1]?0:1;
            }
            else if(mid==n-2){//this is not required as covered by mid>0 &&mid<n 1st if iske bina bhi submit hora
                return arr[n-1]>arr[n-2]?n-1:n-2;
            }
   
        }
        return lo;
      }
}
```

**Dry run** (`[0, 10, 5, 2]` and `[0, 2, 1, 0]`):

![Peak dry run](svgs/r5_dry.svg)

**Dry run on 14 elements:**

![Peak dry run, bigger array](svgs/r5_dry_big.svg)

Here we  are handing `mid=0` and `mid=n-2` case if another case as those are edge cases and we might need to check if `mid-1>0` and  `mid+1<n` so we wanted to avoid that


`if(arr[mid]<arr[mid-1] && arr[mid]>arr[mid+1]) hi=mid-1; ` decreasing part of mountain 

better write as `if(arr[mid-1]>arr[mid] && arr[mid]>arr[mid+1]) hi=mid-1; `


 `elements at mid-1>mid>mid+1` so we put hi=mid-1 as we need to find peak


 else we are in increasing part so lo=mid+1

Complexity Analysis: 
Time Complexity:O(logN), N is size of the given array. As binary search is being used to find the minimum.

Space Complexity: As no additional space is used, so the Space Complexity is O(1).


**Edge cases:**

![Edge cases](svgs/reedge_cases.svg)







# Q6 Find how many time array is rotated

Given an integer array nums of size n, sorted in ascending order with distinct values. The array has been right rotated an unknown number of times, between 0 and n-1 (including). Determine the number of rotations performed on the array.

---

Example 1

Input : nums = [4, 5, 6, 7, 0, 1, 2, 3]

Output: 4

Explanation: The original array should be [0, 1, 2, 3, 4, 5, 6, 7]. So, we can notice that the array has been rotated 4 times.

---

Example 2

Input: nums = [3, 4, 5, 1, 2]

Output: 3

Explanation: The original array should be [1, 2, 3, 4, 5]. So, we can notice that the array has been rotated 3 times.

---

Example 3

Input: nums = [4, 5, 1, 2]

Output:

2

----

Constraints

 - n == nums.length
 - 1 <= n <= $10^4$
 - -$10^4$ <= nums[i] <= $10^4$
 - All the integers of nums are unique.

![What the question asks](svgs/r6_ask.svg)


```cpp
class Solution {
public:
    int findKRotation(vector<int> &arr)  {
        int si=0;
      int ei=arr.size()-1;
       int ans = INT_MAX;  
       int index=-1;
      while(si<=ei){
        int mid=(si+ei)/2;
        if(arr[mid]>=arr[si]){
            if(arr[si]<ans){
                ans=arr[si];
                index=si;
            }
            si=mid+1;
        }else{
            if(arr[mid]<ans){
                ans=arr[mid];
                index=mid;
            }
            ei=mid-1;
        }
      }
      return index;
    }
};
```

**Dry run** (examples 1, 2 and 3):

![Rotation count dry run](svgs/r6_dry.svg)

Number of rotations = **index of the minimum**, so this is Q3 returning the index instead of the value.


**Edge cases:**

![Edge cases](svgs/rfedge_cases.svg)


# More questions to practice (rotated array + binary search)

## 1. First re-solve without notes

| Notes | Question | Difficulty | Remember |
|---|---|---|---|
| Q1 | [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Medium | one half is always sorted |
| Q2 | [81. Search in Rotated Sorted Array II](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/) | Medium | duplicates: drop one checked end |
| Q3, Q6 | [153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Medium | index of min = number of right rotations |
| Q4 | [154. Find Minimum in Rotated Sorted Array II](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array-ii/) | Hard | min with duplicates |
| Q5 | [852. Peak Index in a Mountain Array](https://leetcode.com/problems/peak-index-in-a-mountain-array/) | Medium | follow the slope |

## 2. New questions: rotated array

| # | Question | Difficulty | Builds on | Hint |
|---|---|---|---|---|
| 1 | [1752. Check if Array Is Sorted and Rotated](https://leetcode.com/problems/check-if-array-is-sorted-and-rotated/) | Easy | Q1 | Linear scan, not BS. Count drops `nums[i] > nums[(i+1) % n]`: at most one is allowed |
| 2 | [2855. Minimum Right Shifts to Sort the Array](https://leetcode.com/problems/minimum-right-shifts-to-sort-the-array/) | Easy | Q6 | First verify there is at most one drop. If min is at index `p`, answer is `(n - p) % n` |
| 3 | [189. Rotate Array](https://leetcode.com/problems/rotate-array/) | Medium | Q6 | Not BS: build the rotation yourself with three reversals |
| 4 | [Pair Sum in Sorted and Rotated (GFG)](https://www.geeksforgeeks.org/problems/pair-sum-in-a-sorted-and-rotated-array/1) | Medium | Q3 | Find the drop, then two pointers: smallest and largest, moving circularly with `% n` |

## 3. New questions: peak / mountain

| # | Question | Difficulty | Builds on | Hint |
|---|---|---|---|---|
| 5 | [941. Valid Mountain Array](https://leetcode.com/problems/valid-mountain-array/) | Easy | Q5 | Linear warm-up: walk up, then walk down |
| 6 | [162. Find Peak Element](https://leetcode.com/problems/find-peak-element/) | Medium | Q5 | Many peaks are possible: always move towards the bigger neighbour |
| 7 | [1095. Find in Mountain Array](https://leetcode.com/problems/find-in-mountain-array/) | Hard | Q1, Q5 | Three searches: peak, then the left (ascending) side, then the right (descending) side |

## 4. Follow-ups an interviewer may ask (no link, code them yourself)

Assume distinct values, rotated ascending, and solve each in `O(log n)`. Let `p` = index of the minimum (Q3).

1. **Find the maximum:** it is just before the minimum, at index `(p - 1 + n) % n`.
2. **Find the k-th smallest (k starts from 1):** it is at index `(p + k - 1) % n`.
3. **Search in one pass by mapping indexes:** run normal BS on virtual indexes `0..n-1`, reading `nums[(mid + p) % n]`.
4. **Find floor and ceil of `x`:** use the same virtual indexes with lower bound.
5. **Count elements `<= x`:** upper bound on the virtual indexes.
6. **Array sorted in descending order and then rotated:** redo Q1 and Q3. Which comparisons flip?
7. **Duplicates:** which of the above can no longer be guaranteed in `O(log n)`, and why? (All that need `p`. See Q2 and Q4.)

## Suggested order

`1752 -> 153 -> 2855 -> 33 -> 81 -> 154 -> Pair Sum -> follow-ups -> 852 -> 162 -> 1095`

**Must do if short on time:** 33, 81, 153, 154, 162, 1095.
