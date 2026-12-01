# Q1. Rotate Array (LeetCode 189)

Link--> https://leetcode.com/problems/rotate-array/

## Question

Given an integer array `nums`, rotate the array to the right by `k` steps, where `k` is non-negative. The rotation must be performed in-place using `O(1)` extra space.

**Example 1**

```text
Input:  nums = [1,2,3,4,5,6,7], k = 3
Output: [5,6,7,1,2,3,4]

After 1 step: [7,1,2,3,4,5,6]
After 2 steps: [6,7,1,2,3,4,5]
After 3 steps: [5,6,7,1,2,3,4]
```

**Example 2**

```text
Input:  nums = [-1,-100,3,99], k = 2
Output: [3,99,-1,-100]
```

**Constraints**

- `1 <= nums.length <= 100000`
- `-2^31 <= nums[i] <= 2^31 - 1`
- `0 <= k <= 100000`

## Explanation

### What does the question ask?

![1a question](svgs/1a_question.svg)

### Why do three reversals work?

![1b why reverse](svgs/1b_why_reverse.svg)

### Why k = ((k % n) + n) % n ?

![1c k](svgs/1c_k.svg)

## Code (Java)

```java
class Solution {
    private void swap(int[] nums, int i, int j) {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }

    private void reverse(int[] nums, int left, int right) {
        while (left < right) {
            swap(nums, left++, right--);
        }
    }

    public void rotate(int[] nums, int k) {
        int n = nums.length;
        k = ((k % n) + n) % n;

        reverse(nums, 0, n - 1);
        reverse(nums, 0, k - 1);
        reverse(nums, k, n - 1);
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [1,2,3,4,5,6,7], k = 3

![1d dry1](svgs/1d_dry1.svg)

### Dry Run 2: [-1,-100,3,99], k = 2

![1e dry2](svgs/1e_dry2.svg)

## Edge Cases

### 1. Only one element

![1x one](svgs/1x_one.svg)

### 2. K = 0

![1x k0](svgs/1x_k0.svg)

### 3. K = n

![1x kn](svgs/1x_kn.svg)

### 4. K is bigger than n

![1x big](svgs/1x_big.svg)

### 5. Two elements

![1x two](svgs/1x_two.svg)

### 6. Negative k (left rotation)

![1x neg](svgs/1x_neg.svg)

## Time Complexity: `O(n)`

![1f time](svgs/1f_time.svg)

## Space Complexity: `O(1)`

![1g space](svgs/1g_space.svg)

---

# Q2. Segregate Negative and Non-Negative Elements

## Question

Given an integer array `arr`, rearrange it in-place so that every negative element appears before every non-negative element. The relative order within either group does not have to be preserved. Treat zero as non-negative.

**Example 1**

```text
Input:  arr = [4,-3,7,-1,0,-6,2]
Output: [-3,-1,-6,4,0,7,2]
```

Any arrangement in which all negative values precede all non-negative values is valid.

**Constraints**

- `1 <= arr.length <= 100000`
- `-10^9 <= arr[i] <= 10^9`

## Explanation

### The idea: three regions, two pointers

![2a regions](svgs/2a_regions.svg)

### The order inside a group is not kept

![2d order](svgs/2d_order.svg)

## Code (Java)

```java
class Solution {
    public void segregateNegative(int[] arr) {
        int boundary = -1;

        for (int scan = 0; scan < arr.length; scan++) {
            if (arr[scan] < 0) {
                boundary++;
                int temp = arr[boundary];
                arr[boundary] = arr[scan];
                arr[scan] = temp;
            }
        }
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [4,-3,7,-1,0,-6,2]

![2b dry1](svgs/2b_dry1.svg)

### Dry Run 2: [-2,5,-7,-1,8]

![2c dry2](svgs/2c_dry2.svg)

## Edge Cases

### 1. Only one element

![2x one](svgs/2x_one.svg)

### 2. All are negative

![2x allneg](svgs/2x_allneg.svg)

### 3. No negative element

![2x allpos](svgs/2x_allpos.svg)

### 4. Already arranged

![2x done](svgs/2x_done.svg)

### 5. Positives first

![2x rev](svgs/2x_rev.svg)

### 6. Zeros belong to the right side

![2x zero](svgs/2x_zero.svg)

## Time Complexity: `O(n)`

![2y time](svgs/2y_time.svg)

## Space Complexity: `O(1)`

![2z space](svgs/2z_space.svg)

---

# Q3. Segregate 0s and 1s

## Question

Given an array of only `0` and `1`, rearrange it in-place so that all the `0`s come before all the `1`s.

**Example**

```text
Input:  arr = [1,0,1,0,1,1,0]
Output: [0,0,0,1,1,1,1]
```

**Constraints**

- `arr[i]` is `0` or `1`
- Do it in one pass, with `O(1)` extra space

## Explanation

### The idea: the same as Q2

![3a regions](svgs/3a_regions.svg)

## Code (C++, from the pages)

```cpp
void segregateZeroAndOne(vector<int> &arr)
{
    int n = arr.size(), pt = -1, itr = 0;
    while (itr < n)
    {
        if (arr[itr] == 0)
            swap(arr[++pt], arr[itr]);
        itr++;
    }
}
```

## Detailed Dry Runs

### Dry Run: [1,0,1,0,1,1,0]

![3b dry1](svgs/3b_dry1.svg)

### Dry Run 2: [0,1,1,0,0]

![3c dry2](svgs/3c_dry2.svg)

## Edge Cases

### 1. Only one element

![3x one](svgs/3x_one.svg)

### 2. All 0

![3x zeros](svgs/3x_zeros.svg)

### 3. All 1

![3x ones](svgs/3x_ones.svg)

### 4. Reverse order

![3x rev](svgs/3x_rev.svg)

## Time Complexity: `O(n)`

![3y time](svgs/3y_time.svg)

## Space Complexity: `O(1)`

![3z space](svgs/3z_space.svg)

---

# Q4. Segregate 0s, 1s and 2s (Sort Colors, LeetCode 75)

Link--> https://leetcode.com/problems/sort-colors/

## Question

Given an array `nums` of only `0`, `1` and `2` (red, white and blue), sort it in-place so that equal values are adjacent, in the order `0`, `1`, `2`. Do not use the library sort function.

```text
Input:  nums = [2,0,2,1,1,0]
Output: [0,0,1,1,2,2]

Input:  nums = [2,0,1]
Output: [0,1,2]
```

**Constraints**

- `n == nums.length`
- `1 <= n <= 300`
- `nums[i]` is `0`, `1` or `2`

## Explanation

### The idea: four regions, three pointers

![4a regions](svgs/4a_regions.svg)

### Why itr does not move after a 2?

![4b why not move](svgs/4b_why_not_move.svg)

## Code (C++, from the pages)

```cpp
void segregateZeroOneAndTwo(vector<int> &arr)
{
    int n = arr.size(), pt1 = -1, pt2 = n - 1, itr = 0;
    while (itr <= pt2)
    {
        if (arr[itr] == 0)
            swap(arr[++pt1], arr[itr++]);
        else if (arr[itr] == 2)
            swap(arr[pt2--], arr[itr]);
        else
            itr++;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [2,0,2,1,1,0]

![4c dry1](svgs/4c_dry1.svg)

### Dry Run 2: [0,1,2,0,1,2,1]

![4d dry2](svgs/4d_dry2.svg)

## Edge Cases

### 1. Only one element

![4x one](svgs/4x_one.svg)

### 2. All 1

![4x same](svgs/4x_same.svg)

### 3. All 2

![4x twos](svgs/4x_twos.svg)

### 4. No 1 in the array

![4x no1](svgs/4x_no1.svg)

### 5. Reverse order

![4x rev](svgs/4x_rev.svg)

### 6. Already sorted

![4x done](svgs/4x_done.svg)

## Time Complexity: `O(n)`

![4y time](svgs/4y_time.svg)

## Space Complexity: `O(1)`

![4z space](svgs/4z_space.svg)

---

# Q5. Segregate 0s, 1s, 2s and 3s

## Question

Given an array of only `0`, `1`, `2` and `3`, sort it in-place in one pass.

```text
Input:  arr = [0,3,2,1,3,3,0,2,2,1,1,2]
Output: 0 0 1 1 1 2 2 2 2 3 3 3
```

**Constraints**

- `arr[i]` is `0`, `1`, `2` or `3`
- Do it in one pass, with `O(1)` extra space

## Explanation

### The idea: five regions, four pointers

![5a regions](svgs/5a_regions.svg)

### Why if (pt2 == ptu) ptu-- ?

![5b why ptu](svgs/5b_why_ptu.svg)

## Code (C++, from the pages)

```cpp
int solve(){
    int arr[]={0,3,2,1,3,3,0,2,2,1,1,2};
    int size=sizeof(arr)/sizeof(arr[0]);
    int pt0=-1;
    int pt1=0;
    int ptu=size-1;
    int pt2=size;
    while(pt1<=ptu){
        if(arr[pt1]==0){
            pt0++;
            swap(arr[pt0],arr[pt1]);
            pt1++;
        }else if(arr[pt1]==1){
            pt1++;
        }else if(arr[pt1]==2){
            swap(arr[ptu],arr[pt1]);
            ptu--;
        }else{
            pt2--;
            swap(arr[pt2],arr[pt1]);
            if(pt2==ptu) ptu--;
        }
    }

    for(int i=0;i<size;i++){
        cout<<arr[i]<<" ";
    }
}
int main()
{
#ifndef ONLINE_JUDGE
    freopen("input.txt","r",stdin);
    freopen("output.txt","w",stdout);
#endif
    solve();
    return 0;
}
```

## Detailed Dry Runs

### Dry Run 1: [0,3,2,1,3,3,0,2,2,1,1,2]

![5c dry1](svgs/5c_dry1.svg)

### Dry Run 2: [3,2,1,0]

![5d dry2](svgs/5d_dry2.svg)

## Edge Cases

### 1. Only one element

![5x one](svgs/5x_one.svg)

### 2. All 3

![5x same](svgs/5x_same.svg)

### 3. Only 2 and 3

![5x 23](svgs/5x_23.svg)

### 4. Already sorted

![5x done](svgs/5x_done.svg)

### 5. No 0 and no 2

![5x no](svgs/5x_no.svg)

## Time Complexity: `O(n)`

![5y time](svgs/5y_time.svg)

## Space Complexity: `O(1)`

![5z space](svgs/5z_space.svg)

---

# Q6. Max Sum in the Configuration (GFG)

## Question

Given a zero-indexed array `A` of length `N`, find the maximum possible value of:

```text
0 × A[0] + 1 × A[1] + ... + (N - 1) × A[N - 1]
```

You may rotate the array clockwise or counter-clockwise any number of times.

**Example 1**

```text
Input:  N = 4, A = [8,3,1,2]
Output: 29

Rotations and scores:
[8,3,1,2] -> 8×0 + 3×1 + 1×2 + 2×3 = 11
[3,1,2,8] -> 3×0 + 1×1 + 2×2 + 8×3 = 29
[1,2,8,3] -> 1×0 + 2×1 + 8×2 + 3×3 = 27
[2,8,3,1] -> 2×0 + 8×1 + 3×2 + 1×3 = 17
```

**Constraints**

- `1 <= N <= 10000`
- `1 <= A[i] < 1000`

**Expected Time Complexity:** `O(N)`, **Expected Auxiliary Space:** `O(1)`

## Explanation

### Brute force: calculate every rotation

![6a brute](svgs/6a_brute.svg)

### Find the pattern with a b c d e

![6b pattern](svgs/6b_pattern.svg)

### From S1 to S2 in O(1)

![6c formula](svgs/6c_formula.svg)

### Where do we stop?

![6d stop](svgs/6d_stop.svg)

### Why long?

![6e long](svgs/6e_long.svg)

## Code (Java)

```java
class Solution {
    public long maxSum(int[] arr) {
        int n = arr.length;
        long sum = 0;
        long weighted = 0;

        for (int i = 0; i < n; i++) {
            sum += arr[i];
            weighted += (long) i * arr[i];
        }

        long answer = weighted;
        for (int i = 1; i < n; i++) {
            weighted = weighted - sum + (long) n * arr[i - 1];
            answer = Math.max(answer, weighted);
        }

        return answer;
    }
}
```

## My submitted code (the same formula, but with `int`)

```java
class GfG
{
    int max_sum(int A[], int n)
    {
        int sum=0;
        int res=0;
        for(int i=0;i<n;i++){
            sum+=A[i];
            res+=(i*A[i]);
        }
        int maxAns=res;
        for(int i=0;i<n-1;i++){
            int res1=res-sum+(n*A[i]);
            maxAns=Math.max(res1,maxAns);
            res=res1;

        }
        return maxAns;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [8,3,1,2]

![6f dry1](svgs/6f_dry1.svg)

### Dry Run 2: [1,2,3,4,5]

![6g dry2](svgs/6g_dry2.svg)

### Dry Run 3: [5,4,3,2,1]

![6h dry3](svgs/6h_dry3.svg)

## Edge Cases

### 1. Only one element

![6x one](svgs/6x_one.svg)

### 2. Two elements

![6x two](svgs/6x_two.svg)

### 3. All are equal

![6x same](svgs/6x_same.svg)

### 4. Already the best order

![6x done](svgs/6x_done.svg)

## Time Complexity: `O(n)`

![6y time](svgs/6y_time.svg)

## Space Complexity: `O(1)`

![6z space](svgs/6z_space.svg)

---

# Q7. Container With Most Water (LeetCode 11)

Link--> https://leetcode.com/problems/container-with-most-water/

## Question

You are given an integer array `height` of length `n`. There are `n` vertical lines; the endpoints of the line at index `i` are `(i, 0)` and `(i, height[i])`.

Choose two lines that, together with the x-axis, form a container holding the maximum possible amount of water. Return that maximum area. The container's sides may not be slanted.

**Example 1**

```text
Input:  height = [1,8,6,2,5,4,8,3,7]
Output: 49
Explanation: Lines at indices 1 and 8 give width 7 and height min(8,7) = 7.
             Area = 7 × 7 = 49.
```

**Example 2**

```text
Input:  height = [1,1]
Output: 1
```

**Constraints**

- `n == height.length`
- `2 <= n <= 100000`
- `0 <= height[i] <= 10000`

## Explanation

### What does the question ask?

![7a question](svgs/7a_question.svg)

### Why do we move the shorter line?

![7b why shorter](svgs/7b_why_shorter.svg)

### What if both heights are equal?

![7c equal](svgs/7c_equal.svg)

### Brute force

![7d brute](svgs/7d_brute.svg)

## Code (Java)

```java
class Solution {
    public int maxArea(int[] height) {
        int left = 0;
        int right = height.length - 1;
        int best = 0;

        while (left < right) {
            int width = right - left;

            if (height[left] < height[right]) {
                best = Math.max(best, height[left] * width);
                left++;
            } else {
                best = Math.max(best, height[right] * width);
                right--;
            }
        }

        return best;
    }
}
```

## My submitted code (`width--` in every round)

```java
class Solution {
    public int maxArea(int[] height) {
        int i=0;
        int j=height.length-1;
        int width=j;
        int maxwater=0;
        while(i<j){
            int water=0;
            if(height[i]<height[j]){
                water=width*height[i];
                i++;
            }
            else {
                water=width*height[j];
                j--;
            }
            if(water>maxwater) maxwater=water;
            width--;
        }
        return maxwater;
    }
}
```

## Rajneesh's short code

```java
public int maxArea(int[] arr) {
    int n = arr.length, maxArea = 0, i = 0, j = n - 1;
    while (i < j) {
        int w = j - i;
        maxArea = arr[i] < arr[j] ? Math.max(maxArea, arr[i++] * w) : Math.max(maxArea, arr[j--] * w);
    }

    return maxArea;
}
```

## Detailed Dry Runs

### Dry Run 1: [1,8,6,2,5,4,8,3,7]

![7e dry1](svgs/7e_dry1.svg)

### Dry Run 2: [1,1]

![7f dry2](svgs/7f_dry2.svg)

### Dry Run 3: [4,3,2,1,4]

![7g dry3](svgs/7g_dry3.svg)

## Edge Cases

### 1. A line of height 0

![7x zero](svgs/7x_zero.svg)

### 2. All heights are 0

![7x allzero](svgs/7x_allzero.svg)

### 3. Increasing heights

![7x inc](svgs/7x_inc.svg)

### 4. Decreasing heights

![7x dec](svgs/7x_dec.svg)

### 5. All heights are equal: the widest wins

![7x same](svgs/7x_same.svg)

### 6. Two tall lines in the middle

![7x mid](svgs/7x_mid.svg)

## Time Complexity: `O(n)`

![7y time](svgs/7y_time.svg)

## Space Complexity: `O(1)`

![7z space](svgs/7z_space.svg)

---

# Q8. Trapping Rain Water (LeetCode 42)

Link--> https://leetcode.com/problems/trapping-rain-water/

## Question

Given `n` non-negative integers representing an elevation map where the width of each bar is `1`, compute how much water it can trap after raining.

```text
Input:  height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
Explanation: The elevation map is represented by the array [0,1,0,2,1,0,1,3,2,1,2,1].
             In this case, 6 units of rain water are trapped.

Input:  height = [4,2,0,3,2,5]
Output: 9
```

**Constraints**

- `n == height.length`
- `1 <= n <= 2 * 10^4`
- `0 <= height[i] <= 10^5`

There are 3 approaches.

## Explanation

### What does the question ask?

![8a question](svgs/8a_question.svg)

### Next greater is wrong, we need the maximum

![8b max not next](svgs/8b_max_not_next.svg)

## Approach 1: lmax and rmax arrays

```java
class Solution {
    public int trap(int[] height) {
        int n=height.length;
        int[] lmax=new int[n];
        int[] rmax=new int[n];
        lmax[0]=height[0];
        rmax[n-1]=height[n-1];
        for(int i=1;i<n;i++){
            lmax[i]=Math.max(lmax[i-1],height[i]);
        }
        for(int i=n-2;i>=0;i--){
            rmax[i]=Math.max(rmax[i+1],height[i]);
        }
        int res=0;
        for(int i=0;i<n;i++){
            res+=Math.min(lmax[i],rmax[i]);
            res-=height[i];
        }
        return res;
    }
}
```

### Dry Run 1: [0,1,0,2,1,0,1,3,2,1,2,1]

![8c ap1 dry1](svgs/8c_ap1_dry1.svg)

### Dry Run 2: the 16 bars of the pages, answer 150

![8d ap1 dry2](svgs/8d_ap1_dry2.svg)

## Approach 2: stack

```java
class Solution {
    public int trap(int[] height) {
    int n = height.length;
    LinkedList<Integer>st=new LinkedList<>();

    int totalWater = 0;
    for (int i = 0; i < n; i++)
    {
        while (st.size() != 0 && height[st.getFirst()] <= height[i])
        {
            int idx = st.removeFirst();
            if (st.size() == 0)
                break;

            int w = i - st.getFirst() - 1;
            int h = height[idx];

            totalWater += w * (Math.min(height[st.getFirst()], height[i]) - h);
        }

        st.addFirst(i);
    }

    return totalWater;
    }
}
```

### The idea: left boundary below, right boundary coming

![8e stack idea](svgs/8e_stack_idea.svg)

### Is the -1 at the bottom needed?

![8f minus1](svgs/8f_minus1.svg)

### Dry Run 1: the 16 bars of the pages, answer 150

![8g ap2 dry1](svgs/8g_ap2_dry1.svg)

### Dry Run 2: [4,2,0,3,2,5]

![8h ap2 dry2](svgs/8h_ap2_dry2.svg)

## Approach 3: two pointers (best, C++)

```cpp
class Solution
{
public:
    int trap(vector<int> &arr){
        int n=arr.size();
        int i=0;
        int j=n-1;
        int lmax=0;
        int rmax=0;
        int water=0;
        while(i<j){
            lmax=max(arr[i],lmax);
            rmax=max(arr[j],rmax);

            water+=(lmax<rmax?(lmax-arr[i++]):(rmax-arr[j--]));
        }
        return water;

    }
};
```

### Why can the smaller side be calculated immediately?

![8i two pointer idea](svgs/8i_two_pointer_idea.svg)

### Dry Run 1: the 16 bars of the pages

![8j ap3 dry1](svgs/8j_ap3_dry1.svg)

### Dry Run 2: [0,1,0,2,1,0,1,3,2,1,2,1]

![8k ap3 dry2](svgs/8k_ap3_dry2.svg)

### Dry Run 3: [4,2,0,3,2,5]

![8l ap3 dry3](svgs/8l_ap3_dry3.svg)

## Edge Cases

### 1. Only one bar

![8x one](svgs/8x_one.svg)

### 2. Two bars: no place for water

![8x two](svgs/8x_two.svg)

### 3. Increasing heights

![8x inc](svgs/8x_inc.svg)

### 4. Decreasing heights

![8x dec](svgs/8x_dec.svg)

### 5. All bars are equal

![8x same](svgs/8x_same.svg)

### 6. One deep valley

![8x valley](svgs/8x_valley.svg)

### 7. The tallest bar is in the middle

![8x peak](svgs/8x_peak.svg)

### 8. All bars are 0

![8x zero](svgs/8x_zero.svg)

## Time Complexity: `O(n)`

![8y time](svgs/8y_time.svg)

## Space Complexity: `O(1) with two pointers`

![8z space](svgs/8z_space.svg)

---

# Old handwritten pages

Everything below is already covered above. Delete this section together with the jpg files.

![alt text](<001basic ques segregate 0123 conatiner most wtr_231123_170649(11).jpg>) ![alt text](<001basic ques segregate 0123 conatiner most wtr_231123_170649(12).jpg>) ![alt text](<001basic ques segregate 0123 conatiner most wtr_231123_170649(13).jpg>) ![alt text](<001basic ques segregate 0123 conatiner most wtr_231123_170649(14).jpg>) ![alt text](<001basic ques segregate 0123 conatiner most wtr_231123_170649(15).jpg>) ![alt text](<001basic ques segregate 0123 conatiner most wtr_231123_170649(16).jpg>) ![alt text](<001basic ques segregate 0123 conatiner most wtr_231123_170649(17).jpg>) ![alt text](<001basic ques segregate 0123 conatiner most wtr_231123_170649(18).jpg>) ![alt text](<001basic ques segregate 0123 conatiner most wtr_231123_170649(19).jpg>) ![alt text](<001basic ques segregate 0123 conatiner most wtr_231123_170649(20).jpg>) ![alt text](<001basic ques segregate 0123 conatiner most wtr_231123_170649(21).jpg>) ![alt text](<001basic ques segregate 0123 conatiner most wtr_231123_170649(22).jpg>) ![alt text](<001basic ques segregate 0123 conatiner most wtr_231123_170649(23).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(7).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(8).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(9).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(10).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(11).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(12).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(13).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(14).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(15).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(16).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(17).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(18).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(19).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(20).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(21).jpg>) ![alt text](<005min stk duplicate ltters trapping rain_231121_014732(22).jpg>)
