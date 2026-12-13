

## Q1 leaders in an array  

Given an integer array **nums**, return a list of all the leaders in the array.

A leader in an array is an element whose value is **strictly** greater than all elements to its right in the given array. The rightmost element is always a leader. The elements in the leader array must appear in the **order they appear** in the nums array.

**Examples:**

**Input:** `nums = [1, 2, 5, 3, 1, 2]`  
**Output:** `[5, 3, 2]`  
**Explanation:** 2 is the rightmost element, 3 is the largest element in the index range [3, 5], 5 is the largest element in the index range [2, 5]

**Input:** `nums = [-3, 4, 5, 1, -4, -5]`  
**Output:** `[5, 1, -4, -5]`  
**Explanation:** -5 is the rightmost element, -4 is the largest element in the index range [4, 5], 1 is the largest element in the index range [3, 5] and 5 is the largest element in the range [2, 5]



```cpp
class Solution {
public:
    vector<int> leaders(vector<int>& nums) {
      vector<int> res;
      int n=nums.size();
      int maxel=-(1e4+1);
      for(int i=n-1;i>=0;i--){
            if(nums[i]>maxel){
                maxel=nums[i];
                res.push_back(nums[i]);
            }
      }

      reverse(res.begin(),res.end());
      return res;
    }

};
```

tc-->O(n)

## Q2 Equilibrium point 
Given an array of integers **arr[]**, the task is to find the first **equilibrium point** in the array.

The equilibrium point in an array is an index (0-based indexing) such that the sum of all elements before that index is the same as the sum of elements after it. Return -1 if no such point exists.

**Examples:**

**Input:** `arr[] = [1, 2, 0, 3]`  
**Output:** `2`  
**Explanation:** The sum of left of index 2 is `1 + 2 = 3` and sum on right of index 2 is `3`.

**Input:** `arr[] = [1, 1, 1, 1]`  
**Output:** `-1`  
**Explanation:** There is no equilibrium index in the array.

**Input:** `arr[] = [-7, 1, 5, 2, -4, 3, 0]`  
**Output:** `3`  
**Explanation:** The sum of left of index 3 is `-7 + 1 + 5 = -1` and sum on right of index 3 is `-4 + 3 + 0 = -1`.

**Constraints:**
- `3 <= arr.size() <= 10^5`
- `-10^4 <= arr[i] <= 10^4`


```cpp

class Solution {
    public:
      // Function to find equilibrium point in the array.
      int findEquilibrium(vector<int> &arr) {
          long sum=0;
          for(int i=0;i<arr.size();i++){
              sum+=arr[i];
          }
          int lsum=0;
          for(int i=0;i<arr.size();i++){
              sum-=arr[i];
              if(sum==lsum) return i;
              lsum+=arr[i];
          }
          
          return -1;
          
      }
  };
  
  ```

## Q3 Remove duplicates from sorted array


Given an integer array nums sorted in non-decreasing order, remove all duplicates in-place so that each unique element appears only once.



Return the number of unique elements in the array.



If the number of unique elements be k, then,

Change the array nums such that the first k elements of nums contain the unique values in the order that they were present originally.
The remaining elements, as well as the size of the array does not matter in terms of correctness.
The driver code will assess correctness by printing and checking only the first k elements of the modified array.


An array sorted in non-decreasing order is an array where every element to the right of an element is either equal to or greater in value than that element.


Examples:
---
Input: nums = [0, 0, 3, 3, 5, 6]

Output: 4

Explanation:

Resulting array = [0, 3, 5, 6, _, _]

There are 4 distinct elements in nums and the elements marked as _ can have any value.

---

Input: nums = [-2, 2, 4, 4, 4, 4, 5, 5]

Output: 4

Explanation:

Resulting array = [-2, 2, 4, 5, _, _, _, _]

There are 4 distinct elements in nums and the elements marked as _ can have any value.


```cpp
//remove duplicates from sorted array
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

## Q4 second largest element in an array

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
## Q5 Rotate Array by K Places (Left Rotation)

### Problem Statement
Given an array `nums` of size $N$ and an integer $k$, rotate the array to the **left** by $k$ positions.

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

---

### Visual Architecture & Dry Run
![Left Rotate Array](./svg_01_left_rotate_array.svg)

---

## Approach 1: Brute Force (Using Auxiliary Array)

### Intuition & Steps:
1. Handle large $k$: `k = k % n` (since rotating $n$ times yields the original array).
2. Store the first $k$ elements into a temporary vector `temp`: `temp = [nums[0], ..., nums[k-1]]`.
3. Shift the remaining $n - k$ elements to the left by $k$ places: `nums[i - k] = nums[i]` for $i \in [k, n-1]$.
4. Copy the $k$ elements from `temp` into the back of the array: `nums[n - k + i] = temp[i]` for $i \in [0, k-1]$.

### Complexity Analysis:
- **Time Complexity:** $O(N)$
  - Copying $k$ elements: $O(k)$
  - Shifting $n-k$ elements: $O(n-k)$
  - Copying back $k$ elements: $O(k)$
  - Total Time $= O(k) + O(n-k) + O(k) = \mathbf{O(N)}$
- **Space Complexity:** $\mathbf{O(k)}$ auxiliary space for `temp` array.

---

### C++ Code (Brute Force )
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    // Function to rotate the array to the left by k positions
    void rotateArray(vector<int>& nums, int k) {
        int n = nums.size(); // Size of array
        k = k % n; 
        
        vector<int> temp;
        

        for(int i=0; i < k; i++) {
            temp.push_back(nums[i]);
        }
        
        // Shift n-k elements of given array to the front
        for(int i=k; i < n; i++) {
            nums[i-k] = nums[i];
        }
        
        // Copy back the k elemnents at the end
        for(int i=0; i < k; i++) {
            nums[n-k+i] = temp[i];
        }
    }
};


void printArray(vector<int> nums) {
    for(int val : nums) {
        cout << val << " ";
    }
    cout << endl;
}

int main() {
    vector nums = {1, 2, 3, 4, 5, 6};
    int k = 2;

    cout << "Initial array: ";
    printArray(nums);

    // Create an instance of the Solution class
    Solution sol;
    
    /* Function call to rotate the 
    array to the left by k places */
    sol.rotateArray(nums, k);
    
    cout << "Array after rotating elements by " << k << " places: ";
    printArray(nums);

    return 0;
}
```

---

## Approach 2: Optimal In-Place 3-Reversal Algorithm

### Intuition & Mathematical Observation:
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

### Complexity Analysis:
- **Time Complexity:** $\mathbf{O(N)}$
  - 1st Reversal: $O(k)$
  - 2nd Reversal: $O(n - k)$
  - 3rd Reversal: $O(n)$
  - Total operations $= \frac{k}{2} + \frac{n-k}{2} + \frac{n}{2} = n \text{ swaps} = \mathbf{O(N)}$
- **Space Complexity:** $\mathbf{O(1)}$ Auxiliary Space (in-place modification).

---

### C++ Code (Optimal )
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    // Function to reverse the array between start and end
    void reverseArray(vector<int>& nums, int start, int end) {

        while (start < end) {
            int temp = nums[start];
            nums[start] = nums[end];
            nums[end] = temp;
            start++, end--;
        }
    }
    
public:
    // Function to rotate the array to the left by k positions
    void rotateArray(vector<int>& nums, int k) {
        int n = nums.size(); // Size of array
        k = k % n; // To avoid unnecessary rotations
        
        // Reverse the first k elements
        reverseArray(nums, 0, k - 1);

        // Reverse the last n-k elements
        reverseArray(nums, k, n - 1);

        // Reverse the entire vector
        reverseArray(nums, 0, n - 1);
    }
};

// Helper function to print the array
void printArray(vector<int> nums) {
    for(int val : nums) {
        cout << val << " ";
    }
    cout << endl;
}

int main() {
    vector nums = {1, 2, 3, 4, 5, 6};
    int k = 2;

    cout << "Initial array: ";
    printArray(nums);

    // Create an instance of the Solution class
    Solution sol;
    
    /* Function call to rotate the 
    array to the left by k places */
    sol.rotateArray(nums, k);
    
    cout << "Array after rotating elements by " << k << " places: ";
    printArray(nums);

    return 0;
}
```

---

### Java Code (Optimal )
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

/*
Complexity Analysis: 
Time Complexity: O(N), where N is the size of the array
As three reversals are performed taking O(k), O(N-k) and O(N) time respectively.

Space Complexity: O(1), as no extra space is used .
*/
```


