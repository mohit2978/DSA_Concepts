# Q1. Median of Two Sorted Arrays (LeetCode 4) [Hard]

Link--> https://leetcode.com/problems/median-of-two-sorted-arrays/

## Question

Given two **sorted** arrays `nums1` and `nums2` of size `m` and `n`, return the **median** of the two sorted arrays. The overall run time should be `O(log(m + n))`.

```text
Input:  nums1 = [1,3], nums2 = [2]       Output: 2.00000     (merged = [1,2,3])
Input:  nums1 = [1,2], nums2 = [3,4]     Output: 2.50000     (merged = [1,2,3,4], (2 + 3) / 2)
```

## Constraints

- `nums1.length == m`, `nums2.length == n`
- `0 <= m <= 1000`
- `0 <= n <= 1000`
- `1 <= m + n <= 2000`
- `-10^6 <= nums1[i], nums2[i] <= 10^6`

## What is the median?

![01a what is median](svgs/01a_what_is_median.svg)

## Approach 1: Merge both arrays

```java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        int n = nums1.length, m = nums2.length, i = 0, j = 0, idx = 0;
        int[] merged = new int[n + m];
        while (i < n && j < m)
            merged[idx++] = nums1[i] <= nums2[j] ? nums1[i++] : nums2[j++];
        while (i < n) merged[idx++] = nums1[i++];
        while (j < m) merged[idx++] = nums2[j++];

        int mid = (n + m) / 2;
        if ((n + m) % 2 == 0) return (merged[mid - 1] + merged[mid]) / 2.0;
        return merged[mid];
    }
}
```

### Dry Run

![01b merge approach](svgs/01b_merge_approach.svg)

## Approach 2: Binary search on the cut (optimal)

### The idea

![01c cut idea](svgs/01c_cut_idea.svg)

### When is a cut valid?

![01d valid cut](svgs/01d_valid_cut.svg)

### Not valid: move left

![01e move left](svgs/01e_move_left.svg)

### Not valid: move right

![01f move right](svgs/01f_move_right.svg)

### Why seg = (sz + 1) / 2?

![01j why sz plus 1](svgs/01j_why_sz_plus_1.svg)

### Why hi = n and not n - 1?

![01g why hi n](svgs/01g_why_hi_n.svg)

### Nothing on one side: the infinity trick

![01h infinity trick](svgs/01h_infinity_trick.svg)

### Why must a be the smaller array?

![01i why smaller array](svgs/01i_why_smaller_array.svg)

## Code

```java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        if(nums2.length<nums1.length) return findMedianSortedArrays(nums2,nums1);
        int sz=nums1.length+nums2.length;
        int seg=(sz+1)/2;
        int lo=0;
        int hi=nums1.length;
        while(lo<=hi){
            int amid=(lo+hi)/2;
            int bmid=seg-amid;
            int aMidm1=(amid==0)?Integer.MIN_VALUE:nums1[amid-1];
            int amid1=(amid==nums1.length)?Integer.MAX_VALUE:nums1[amid];
            int bMidm1=(bmid==0)?Integer.MIN_VALUE:nums2[bmid-1];
            int bmid1=(bmid==nums2.length)?Integer.MAX_VALUE:nums2[bmid];            
            
            if(aMidm1<=bmid1 && bMidm1<=amid1 ){
                if(sz%2==0){
                    int v1=Math.max(aMidm1,bMidm1);
                    int v2=Math.min(amid1,bmid1);
                    return (v1+v2)/2.0;
                }
                else return Math.max(aMidm1,bMidm1);
            }
            else if(aMidm1>bmid1) hi=amid-1;
            else lo=amid+1;

        }
        return -1;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: even total, 6 + 8

![01k dry1](svgs/01k_dry1.svg)

### Dry Run 2: odd total, 4 + 5

![01k dry2](svgs/01k_dry2.svg)

### Dry Run 3: moves in both directions, 7 + 8

![01k dry3](svgs/01k_dry3.svg)

### Dry Run 4: the arrays are swapped, 9 + 4

![01k dry4](svgs/01k_dry4.svg)

### Dry Run 5: LeetCode example 1

![01k dry5](svgs/01k_dry5.svg)

### Dry Run 6: LeetCode example 2

![01k dry6](svgs/01k_dry6.svg)

## Edge Cases

### 1. One array is empty

`a = []`, `b = [1]`

![01l edge empty](svgs/01l_edge_empty.svg)

### 2. One array is empty, even total

`a = []`, `b = [2, 3, 5, 8]`

![01l edge empty2](svgs/01l_edge_empty2.svg)

### 3. One element each

`a = [5]`, `b = [2]`

![01l edge one one](svgs/01l_edge_one_one.svg)

### 4. All of a is smaller

`a = [1, 2, 3]`, `b = [10, 11, 12, 13]`

![01l edge all left](svgs/01l_edge_all_left.svg)

### 5. All of a is bigger

`a = [10, 11, 12]`, `b = [1, 2, 3, 4]`

![01l edge all right](svgs/01l_edge_all_right.svg)

### 6. All elements are equal

`a = [2, 2, 2]`, `b = [2, 2, 2, 2]`

![01l edge dup](svgs/01l_edge_dup.svg)

### 7. Duplicates across both arrays

`a = [1, 3, 3, 5]`, `b = [3, 3, 4, 6]`

![01l edge some dup](svgs/01l_edge_some_dup.svg)

### 8. Negative numbers

`a = [-9, -4, -1]`, `b = [-7, -3, 0, 2]`

![01l edge negative](svgs/01l_edge_negative.svg)

### 9. Very different sizes

`a = [7]`, `b = [1, 2, 3, 4, 5, 6, 8, 9, 10, 11]`

![01l edge sizes](svgs/01l_edge_sizes.svg)

> Both arrays empty cannot happen, because `m + n >= 1`.

## Time Complexity

![03a time halving](svgs/03a_time_halving.svg)

![03b time compare](svgs/03b_time_compare.svg)

## Space Complexity

![03c space](svgs/03c_space.svg)

| Approach | Time | Space |
|---|---|---|
| Merge | `O(n + m)` | `O(n + m)` |
| Binary search on the cut | `O(log(min(n, m)))` | `O(1)` |

![alt text](<006 youtube median of sorted arrays_231231_184214.jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(1).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(2).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(3).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(4).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(5).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(6).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(7).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(8).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(9).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(10).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(11).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(12).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(13).jpg>)

---

# Q2. K-th Element of Two Sorted Arrays (GFG) [Hard]

## Question

Given two **sorted** arrays `arr1` and `arr2` of size `N` and `M`, and an element `K`, find the element that would be at the `K`-th position of the final sorted array.

```text
Input:  arr1 = [2,3,6,7,9], arr2 = [1,4,8,10], k = 5
Output: 6
        final sorted array = 1 2 3 4 6 7 8 9 10, the 5th element is 6

Input:  arr1 = [100,112,256,349,770], arr2 = [72,86,113,119,265,445,892], k = 7
Output: 256
        final sorted array = 72 86 100 112 113 119 256 265 349 445 770 892, the 7th element is 256
```

## Constraints

- `1 <= N, M <= 10^6`
- `1 <= arr1[i], arr2[i] < INT_MAX`
- `1 <= K <= N + M`

## Approach 1: Merge both arrays

```java
class Solution {
    public long kthElement(int nums1[], int nums2[], int n, int m, int k) {
        int i = 0, j = 0, idx = 0;
        int[] merged = new int[n + m];
        while (i < n && j < m)
            merged[idx++] = nums1[i] <= nums2[j] ? nums1[i++] : nums2[j++];
        while (i < n) merged[idx++] = nums1[i++];
        while (j < m) merged[idx++] = nums2[j++];
        return merged[k - 1];
    }
}
```

### Dry Run

![02a merge approach](svgs/02a_merge_approach.svg)

## Approach 2: Binary search on the cut (optimal)

### The idea

![02b kth idea](svgs/02b_kth_idea.svg)

### Why lo = max(0, k - m) and hi = min(k, n)?

![02c lo hi bucket](svgs/02c_lo_hi_bucket.svg)

### What happens without these limits?

![02d lo hi needed](svgs/02d_lo_hi_needed.svg)

## Code

```java
 

//User function Template for Java


class Solution {
    public long kthElement( int nums1[], int nums2[], int n, int m, int k) {
        if(nums2.length<nums1.length) return kthElement(nums2,nums1,m,n,k);
        int seg=k;
        int lo=Math.max(0,k-m);
        int hi=Math.min(k,n);
        while(lo<=hi){
            int amid=(lo+hi)/2;
            int bmid=seg-amid;
            int aMidm1=(amid==0)?Integer.MIN_VALUE:nums1[amid-1];
            int amid1=(amid==nums1.length)?Integer.MAX_VALUE:nums1[amid];
            int bMidm1=(bmid==0)?Integer.MIN_VALUE:nums2[bmid-1];
            int bmid1=(bmid==nums2.length)?Integer.MAX_VALUE:nums2[bmid];            
            
            if(aMidm1<=bmid1 && bMidm1<=amid1 ){
                 return Math.max(aMidm1,bMidm1);
            }
            else if(aMidm1>bmid1) hi=amid-1;
            else lo=amid+1;

        }
        return -1;
        
    }
}
```

## Detailed Dry Runs

### Dry Run 1: k = 5

![02e dry1](svgs/02e_dry1.svg)

### Dry Run 2: k = 7

![02e dry2](svgs/02e_dry2.svg)

### Dry Run 3: k = 3, k is smaller than n

![02e dry3](svgs/02e_dry3.svg)

### Dry Run 4: k = 7, k is bigger than m

![02e dry4](svgs/02e_dry4.svg)

### Dry Run 5: k = 9, 7 + 8

![02e dry5](svgs/02e_dry5.svg)

## Edge Cases

### 1. K = 1 (the smallest)

`a = [4, 8, 9]`, `b = [2, 6, 7, 10]`, `k = 1`

![02f edge k1](svgs/02f_edge_k1.svg)

### 2. K = n + m (the biggest)

`a = [4, 8, 9]`, `b = [2, 6, 7, 10]`, `k = 7`

![02f edge kmax](svgs/02f_edge_kmax.svg)

### 3. One element each, k = 2

`a = [5]`, `b = [2]`, `k = 2`

![02f edge one](svgs/02f_edge_one.svg)

### 4. One array is empty

`a = []`, `b = [3, 6, 9, 12]`, `k = 3`

![02f edge empty](svgs/02f_edge_empty.svg)

### 5. All k come from a

`a = [1, 2, 3]`, `b = [10, 11, 12, 13]`, `k = 3`

![02f edge all a](svgs/02f_edge_all_a.svg)

### 6. All k come from b

`a = [10, 11, 12]`, `b = [1, 2, 3, 4]`, `k = 3`

![02f edge all b](svgs/02f_edge_all_b.svg)

### 7. Duplicates

`a = [2, 2, 5]`, `b = [2, 2, 2, 7]`, `k = 4`

![02f edge dup](svgs/02f_edge_dup.svg)

### 8. A is forced: k > m

`a = [5, 6, 7, 8]`, `b = [1, 2, 3, 4, 9]`, `k = 8`

![02f edge forced](svgs/02f_edge_forced.svg)

### 9. K is bigger than n + m

`a = [1, 2]`, `b = [3, 4, 5]`, `k = 6`

![02f edge big k](svgs/02f_edge_big_k.svg)

## Time Complexity

![04a time halving](svgs/04a_time_halving.svg)

![04b time compare](svgs/04b_time_compare.svg)

## Space Complexity

![04c space](svgs/04c_space.svg)

| Approach | Time | Space |
|---|---|---|
| Merge | `O(n + m)`, or `O(k)` if we stop early | `O(n + m)` |
| Binary search on the cut | `O(log(min(n, m)))` | `O(1)` |

![alt text](<006 youtube median of sorted arrays_231231_184214(14).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(15).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(16).jpg>) ![alt text](<006 youtube median of sorted arrays_231231_184214(17).jpg>)
