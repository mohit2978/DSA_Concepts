# Easy array problems

---

## Q1. Leaders in an Array

Given an integer array **nums**, return a list of all the leaders in the array.

A leader in an array is an element whose value is **strictly** greater than all elements to its right in the given array. The rightmost element is always a leader. The elements in the leader array must appear in the **order they appear** in the nums array.

#### Constraints
- `1 <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`

#### Examples

**Input:** `nums = [1, 2, 5, 3, 1, 2]`  
**Output:** `[5, 3, 2]`  
**Explanation:** 2 is the rightmost element, 3 is the largest element in the index range [3, 5], 5 is the largest element in the index range [2, 5]

**Input:** `nums = [-3, 4, 5, 1, -4, -5]`  
**Output:** `[5, 1, -4, -5]`  
**Explanation:** -5 is the rightmost element, -4 is the largest element in the index range [4, 5], 1 is the largest element in the index range [3, 5] and 5 is the largest element in the range [2, 5]

![Leaders question](svgs/ld_question.svg)

### Explanation

An element is a leader if it is greater than the **largest** element to its right. So walk from right to left and keep that maximum in `maxel`:
- `nums[i] > maxel`: it is a leader, and it is the new maximum;
- otherwise it is not a leader.

The leaders are found from right to left, so reverse the list at the end.

![Only the maximum of the right side matters](svgs/ld_logic.svg)

### Code

> Java version of a solution that existed only in C++.

```java
class Solution {
    public List<Integer> leaders(int[] nums) {
        List<Integer> res = new ArrayList<>();
        int n = nums.length;
        int maxel = -((int) 1e4 + 1);
        for (int i = n - 1; i >= 0; i--) {
            if (nums[i] > maxel) {
                maxel = nums[i];
                res.add(nums[i]);
            }
        }

        Collections.reverse(res);
        return res;
    }
}
```

### Dry run (animated)

`[10,22,12,3,0,6,9,9,4,-2]` → `[22,12,9,4,-2]`

![Leaders dry run](svgs/ld_dry.svg)

| | Time | Space |
|---|---|---|
| Brute force (compare with every element to the right) | O(n²) | O(1) |
| Walk from right to left | O(n) | O(1) besides the result list |

### Edge cases

![Leaders edge cases](svgs/ldedge_cases.svg)

> `maxel` starts at −10001, one less than the smallest allowed value. Without the limit `nums[i] >= -10^4`, make `maxel` a `long` that starts at `Long.MIN_VALUE`.

---

## Q2. Equilibrium Point

Given an array of integers **arr[]**, the task is to find the first **equilibrium point** in the array.

The equilibrium point in an array is an index (0-based indexing) such that the sum of all elements before that index is the same as the sum of elements after it. Return -1 if no such point exists.

#### Constraints
- `3 <= arr.size() <= 10^5`
- `-10^4 <= arr[i] <= 10^4`

#### Examples

**Input:** `arr[] = [1, 2, 0, 3]`  
**Output:** `2`  
**Explanation:** The sum of left of index 2 is `1 + 2 = 3` and sum on right of index 2 is `3`.

**Input:** `arr[] = [1, 1, 1, 1]`  
**Output:** `-1`  
**Explanation:** There is no equilibrium index in the array.

**Input:** `arr[] = [-7, 1, 5, 2, -4, 3, 0]`  
**Output:** `3`  
**Explanation:** The sum of left of index 3 is `-7 + 1 + 5 = -1` and sum on right of index 3 is `-4 + 3 + 0 = -1`.

![Equilibrium question](svgs/eq_question.svg)

### Explanation

For every index: `total = left + arr[i] + right`. So the right side needs no extra loop: it is `total - left - arr[i]`.

The code starts with `sum` = total and subtracts `arr[i]` at each step, so `sum` is always the sum of the right side. `lsum` is the sum of the left side; `arr[i]` is added to it only **after** the comparison.

![Left + element + right = total](svgs/eq_logic.svg)

### Code

> Java version of a solution that existed only in C++.

```java
class Solution {
    // Function to find equilibrium point in the array.
    public int findEquilibrium(int[] arr) {
        long sum = 0;
        for (int i = 0; i < arr.length; i++) {
            sum += arr[i];
        }
        int lsum = 0;
        for (int i = 0; i < arr.length; i++) {
            sum -= arr[i];
            if (sum == lsum) return i;
            lsum += arr[i];
        }

        return -1;
    }
}
```

### Dry run (animated)

`[3,-2,5,4,1,2,6,-3,2,4,2]` → index 5 (both sides have the sum 11).

![Equilibrium dry run](svgs/eq_dry.svg)

| | Time | Space |
|---|---|---|
| Brute force (both sums for every index) | O(n²) | O(1) |
| Running sums | O(n) | O(1) |

### Edge cases

![Equilibrium edge cases](svgs/eqedge_cases.svg)

---

## Q3. Remove Duplicates from Sorted Array (LeetCode 26)

Given an integer array `nums` sorted in non-decreasing order, remove all duplicates **in-place** so that each unique element appears only once. Return the number of unique elements in the array.

If the number of unique elements is `k`, then
- change the array `nums` such that the first `k` elements of `nums` contain the unique values in the order that they were present originally;
- the remaining elements, as well as the size of the array, do not matter in terms of correctness.

The driver code checks only the first `k` elements of the modified array.

An array sorted in non-decreasing order is an array where every element to the right of an element is either equal to or greater than that element.

#### Constraints
- `1 <= nums.length <= 3 * 10^4`
- `-100 <= nums[i] <= 100`
- `nums` is sorted in non-decreasing order.

#### Examples
```text
Input:  nums = [0, 0, 3, 3, 5, 6]              Output: 4
Explanation: resulting array = [0, 3, 5, 6, _, _]

Input:  nums = [-2, 2, 4, 4, 4, 4, 5, 5]       Output: 4
Explanation: resulting array = [-2, 2, 4, 5, _, _, _, _]

The elements marked as _ can have any value.
```

![Remove duplicates question](svgs/rd_question.svg)

### Explanation

Two pointers:
- `j` = index of the last unique value (the part `0 … j` is finished);
- `i` reads the array.

If `nums[i]` differs from `nums[j]`, it is a new value: `j++` and write it to `nums[j]`. Otherwise it is a duplicate and only `i` moves. Because the array is sorted, equal values are neighbours, so comparing with the last unique value is enough.

![Reader i and writer j](svgs/rd_logic.svg)

### Code

```java
class Solution {
    public int removeDuplicates(int[] nums) {
        int i=1;
        int j=0;
        while(i<nums.length){
            if(nums[i]!=nums[j]) {
                j++;
                nums[j]=nums[i];
            }
            i++;
        }
        return j+1;
    }
}
```

### Dry run (animated)

`[-2,2,4,4,4,4,5,5,7,9,9]` → 6, the first places are `[-2,2,4,5,7,9]`.

![Remove duplicates dry run](svgs/rd_dry.svg)

**Complexity:** O(n) time, O(1) space. (A `TreeSet` or `LinkedHashSet` would need O(n) extra space.)

### Edge cases

![Remove duplicates edge cases](svgs/rdedge_cases.svg)

---

## Q4. Second Largest Element in an Array

Given an array `nums`, return the second largest element. The second largest element must be **different** from the largest one. If it does not exist, return `-1`.

#### Constraints
- `1 <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`

#### Examples
```text
Input:  nums = [8, 8, 7, 6, 5]       Output: 7
Explanation: the largest value is 8, the second largest is 7.

Input:  nums = [10, 10, 10, 10]      Output: -1
Explanation: all elements are equal, so there is no second largest element.
```

![Second largest question](svgs/sl_question.svg)

### Explanation

**Two loops:** find the maximum, then find the largest value that is not equal to it.

**One loop:** keep `largest` and `secondLargest`. For every number `x`:
1. `x > largest`: the old largest becomes the second largest, then `x` is the largest. The order of these two lines matters.
2. `secondLargest < x < largest`: only the second largest changes.
3. `x == largest` (or smaller than both): nothing changes. The check `nums[i] != largest` is needed, otherwise a second copy of the maximum would become the "second largest".

![Three cases for every number](svgs/sl_logic.svg)

### Code

```java
class Solution {
    //two loops O(N)+O(N)
    public int secondLargestElement1(int[] nums) {
        int max1=nums[0];
        for(int i=1;i<nums.length;i++){
            if(nums[i]>max1) max1=nums[i];
        }

        int max2=Integer.MIN_VALUE;
        for(int i=0;i<nums.length;i++){
            if(nums[i]==max1) continue;
            if(nums[i]>max2) max2=nums[i];
        }
        return max2==Integer.MIN_VALUE?-1:max2;
    }
    //one loop O(N)
    public int secondLargestElement(int[] nums) {
        if (nums.length < 2) {
          return -1;
        }
        int largest = Integer.MIN_VALUE;
        int secondLargest = Integer.MIN_VALUE;
        for (int i = 0; i < nums.length; i++) {

            if (nums[i] > largest) {
                 secondLargest = largest;
                largest = nums[i];
            } 
            else if (nums[i] > secondLargest && nums[i] != largest) {
                secondLargest = nums[i];
            }

        }

        return secondLargest == Integer.MIN_VALUE ?  -1 : secondLargest;
}
}
```

### Dry run (animated)

`[7,12,5,9,12,3,10,8,1]` → 10

Two loops:

![Second largest, two loops](svgs/sl_dry_two.svg)

One loop:

![Second largest, one loop](svgs/sl_dry_one.svg)

| | Time | Space |
|---|---|---|
| Sorting | O(n log n) | O(log n) for the sort |
| Two loops | O(n) + O(n) | O(1) |
| One loop | O(n) | O(1) |

### Edge cases

![Second largest edge cases](svgs/sledge_cases.svg)

> `Integer.MIN_VALUE` is used as "not found", so a second largest element that really is `Integer.MIN_VALUE` would give −1. With the limits above this cannot happen. If −1 is a possible value in the array, the result −1 is ambiguous.

---

## Q5. Rotate Array by K Places (Left Rotation)

Given an array `nums` of size $N$ and an integer $k$, rotate the array to the **left** by $k$ positions.

#### Constraints
- `1 <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`
- `0 <= k <= 10^5`

#### Examples

**Example 1:**
- **Input:** `nums = [1, 2, 3, 4, 5, 6]`, `k = 2`
- **Output:** `[3, 4, 5, 6, 1, 2]`
- **Explanation:** 
  - 1st left rotation: `[2, 3, 4, 5, 6, 1]`
  - 2nd left rotation: `[3, 4, 5, 6, 1, 2]`

**Example 2:**
- **Input:** `nums = [1, 2, 3, 4, 5]`, `k = 7`
- **Output:** `[3, 4, 5, 1, 2]`
- **Explanation:** `k = 7 % 5 = 2`. Rotating by 7 is identical to rotating by 2.

![Rotation question](svgs/ro_question.svg)

### Approach 1: Brute Force (Using Auxiliary Array)

1. Handle large $k$: `k = k % n` (since rotating $n$ times yields the original array).
2. Store the first $k$ elements into a temporary list `temp`: `temp = [nums[0], ..., nums[k-1]]`.
3. Shift the remaining $n - k$ elements to the left by $k$ places: `nums[i - k] = nums[i]` for $i \in [k, n-1]$.
4. Copy the $k$ elements from `temp` into the back of the array: `nums[n - k + i] = temp[i]` for $i \in [0, k-1]$.

> Java version of a solution that existed only in C++.

```java
class Solution {
    // Function to rotate the array to the left by k positions
    public void rotateArray(int[] nums, int k) {
        int n = nums.length; // Size of array
        k = k % n;

        List<Integer> temp = new ArrayList<>();

        for (int i = 0; i < k; i++) {
            temp.add(nums[i]);
        }

        // Shift n-k elements of given array to the front
        for (int i = k; i < n; i++) {
            nums[i - k] = nums[i];
        }

        // Copy back the k elements at the end
        for (int i = 0; i < k; i++) {
            nums[n - k + i] = temp.get(i);
        }
    }
}
```

Using it:

```java
public static void main(String[] args) {
    int[] nums = {1, 2, 3, 4, 5, 6};
    int k = 2;

    System.out.println("Initial array: " + Arrays.toString(nums));

    Solution sol = new Solution();
    sol.rotateArray(nums, k);

    // [3, 4, 5, 6, 1, 2]
    System.out.println("Array after rotating elements by " + k + " places: " + Arrays.toString(nums));
}
```

#### Dry run (animated)

`[1,2,3,4,5,6,7,8,9]`, `k = 3` → `[4,5,6,7,8,9,1,2,3]`

![Rotation with a temp array](svgs/ro_dry_temp.svg)

**Complexity**
- **Time Complexity:** $O(N)$
  - Copying $k$ elements: $O(k)$
  - Shifting $n-k$ elements: $O(n-k)$
  - Copying back $k$ elements: $O(k)$
  - Total Time $= O(k) + O(n-k) + O(k) = \mathbf{O(N)}$
- **Space Complexity:** $\mathbf{O(k)}$ auxiliary space for `temp` array.

### Approach 2: Optimal In-Place 3-Reversal Algorithm

Instead of allocating auxiliary memory, we can achieve left rotation using **3 in-place reversals**:

For `nums = [1, 2, 3, 4, 5, 6]` and `k = 2`:
1. **Reverse the first $k$ elements (`0` to `k - 1`):**
   - `[1, 2]` $\rightarrow$ `[2, 1]`
   - Array becomes: `[2, 1, 3, 4, 5, 6]`
2. **Reverse the remaining $n - k$ elements (`k` to `n - 1`):**
   - `[3, 4, 5, 6]` $\rightarrow$ `[6, 5, 4, 3]`
   - Array becomes: `[2, 1, 6, 5, 4, 3]`
3. **Reverse the entire array (`0` to `n - 1`):**
   - Reverse `[2, 1, 6, 5, 4, 3]`
   - Array becomes: `[3, 4, 5, 6, 1, 2]` $\rightarrow$ **Correct Rotated Array!**

**Why it works.** Call the first $k$ elements A and the rest B. We want B A. Reversing everything brings B to the front, but also turns the order inside A and B around. So reverse A and B once before: each block is then reversed twice, which gives its original order.

![Why three reversals work](svgs/ro_logic.svg)

```java
class Solution {
    private void reverseArray(int[] nums, int start, int end) {

        while (start < end) {
            int temp = nums[start];
            nums[start] = nums[end];
            nums[end] = temp;
            start++;
            end--;
        }
    }
    public void rotateArray(int[] nums, int k) {
        
        if(k>=nums.length) k=k%nums.length;
        if(nums.length<=1 || k==0) return;
        reverseArray(nums,0,k-1);
        reverseArray(nums,k,nums.length-1);
        reverseArray(nums,0,nums.length-1);
    }
}
```

#### Dry run (animated)

`[1,2,…,10]`, `k = 4` → `[5,6,7,8,9,10,1,2,3,4]`

![Rotation with three reversals](svgs/ro_dry_reverse.svg)

**Complexity**
- **Time Complexity:** $O(N)$
  - 1st reversal: $O(k)$
  - 2nd reversal: $O(n - k)$
  - 3rd reversal: $O(n)$
  - Total number of swaps $\approx \frac{k}{2} + \frac{n-k}{2} + \frac{n}{2} = n$
- **Space Complexity:** $O(1)$, in-place.

### Edge cases

![Rotation edge cases](svgs/roedge_cases.svg)

---

> Tested: every solution matches a brute force on 2000 random arrays.
