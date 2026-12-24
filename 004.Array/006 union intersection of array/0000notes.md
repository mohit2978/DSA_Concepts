## Q1. Union of two sorted arrays

Given two sorted arrays **nums1** and **nums2**, return an array that contains the **union** of these two arrays. The elements in the union must be in ascending order.

The union of two arrays is an array where all values are distinct and are present in either the first array, the second array, or both.

**Examples:**

**Input:** `nums1 = [1, 2, 3, 4, 5], nums2 = [1, 2, 7]`  
**Output:** `[1, 2, 3, 4, 5, 7]`  
**Explanation:** The elements 1, 2 are common to both, 3, 4, 5 are from nums1 and 7 is from nums2

**Input:** `nums1 = [3, 4, 6, 7, 9, 9], nums2 = [1, 5, 7, 8, 8]`  
**Output:** `[1, 3, 4, 6, 7, 8, 9]`  
**Explanation:** The element 7 is common to both, 3, 4, 6, 9 are from nums1 and 1, 5, 8 is from nums2

**Input:** `nums1 = [3, 4, 4, 4], nums2 = [6, 7, 7]`  
**Output:** `[3, 4, 6, 7]`  

**Constraints:**
- `1 <= nums1.length, nums2.length <= 1000`
- `-10^4 <= nums1[i], nums2[i] <= 10^4`
- Both `nums1` and `nums2` are sorted in non-decreasing order

![Union question](svgs/ui_question.svg)



### Logic

It is exactly like the merge step of merge sort: compare the two current values, add the smaller one (or the common one), and then skip **all** copies of the value that was added, so every value appears only once.
```cpp

class Solution {
public:
    vector<int> unionArray(vector<int>& nums1, vector<int>& nums2) {
        int i=0,j=0;
        vector<int> res;
        while(i<nums1.size() && j<nums2.size()){
            if(nums1[i]==nums2[j]){
                int val=nums1[i];
                res.push_back(val);
                while(nums1[i]==val) i++;
                while(nums2[j]==val) j++;
            }
            else if(nums1[i]<nums2[j]){
                int val=nums1[i];
                res.push_back(val);
                while(nums1[i]==val) i++;
            }else{
                 int val=nums2[j];
                res.push_back(val);
                while(nums2[j]==val) j++;
            }

        }

        while(i<nums1.size()){
           int val=nums1[i];
            res.push_back(val);
            while(nums1[i]==val) i++;
        }

        while(j<nums2.size()){
             int val=nums2[j];
            res.push_back(val);
            while(nums2[j]==val) j++;
        }

        return res;

    }
};
```

> **Bug in the C++ code above:** the skip loops like `while(nums1[i]==val) i++;` have no `i < nums1.size()` check. When the last value of an array is repeated (e.g. `nums1 = [3, 4, 4, 4]`), the loop reads one element past the end. In C++ this is undefined behaviour: it often passes by luck, but a checked build (`-D_GLIBCXX_DEBUG`) stops with "out-of-bounds index 4". The fix is `while(i < nums1.size() && nums1[i]==val) i++;` in every skip loop.

![The bug](svgs/ui_bug.svg)

**Java (added; same logic, with the missing bound checks):**

```java
class Solution {
    public int[] unionArray(int[] nums1, int[] nums2) {
        int i = 0, j = 0, n = nums1.length, m = nums2.length;
        List<Integer> res = new ArrayList<>();
        while (i < n && j < m) {
            if (nums1[i] == nums2[j]) {
                int val = nums1[i];
                res.add(val);
                while (i < n && nums1[i] == val) i++;
                while (j < m && nums2[j] == val) j++;
            } else if (nums1[i] < nums2[j]) {
                int val = nums1[i];
                res.add(val);
                while (i < n && nums1[i] == val) i++;
            } else {
                int val = nums2[j];
                res.add(val);
                while (j < m && nums2[j] == val) j++;
            }
        }

        while (i < n) {
            int val = nums1[i];
            res.add(val);
            while (i < n && nums1[i] == val) i++;
        }

        while (j < m) {
            int val = nums2[j];
            res.add(val);
            while (j < m && nums2[j] == val) j++;
        }

        return res.stream().mapToInt(x -> x).toArray();
    }
}
```

![Union dry run](svgs/ui_dry.svg)

**Complexity:** $O(n + m)$ time, $O(1)$ extra space besides the result.

### Edge cases

![Union edge cases](svgs/uiedge_cases.svg)
## Q2. Intersection of two sorted arrays

Given two sorted arrays, **nums1** and **nums2**, return an array containing the intersection of these two arrays. Each element in the result must appear as many times as it appears in both arrays.

The intersection of two arrays is an array where all values are present in both arrays.

**Examples:**

**Input:** `nums1 = [1, 2, 2, 3, 5], nums2 = [1, 2, 7]`  
**Output:** `[1, 2]`  
**Explanation:** The elements 1, 2 are the only elements present in both nums1 and nums2

**Input:** `nums1 = [1, 2, 2, 3, 3, 3], nums2 = [2, 3, 3, 4, 5, 7]`  
**Output:** `[2, 3, 3]`  
**Explanation:** The element 2 appears in both arrays only one time. The element 3 appears in both arrays two times so we add element 3 equal to its number of occurrences.

**Input:** `nums1 = [-45, -45, 0, 0, 2], nums2 = [-50, -45, 0, 0, 5, 7]`  
**Output:** `[-45, 0, 0]`  

**Constraints:**
- `1 <= nums1.length, nums2.length <= 1000`
- `-10^4 <= nums1[i], nums2[i] <= 10^4`
- Both `nums1` and `nums2` are sorted in non-decreasing order.

![Intersection question](svgs/it_question.svg)

### Logic

If the two current values are equal, take it and move **both** pointers by one (so a value appears as often as in both arrays). Otherwise skip all copies of the smaller value: they can not match anything that is left in the other array.


```cpp

class Solution {
public:
    vector<int> intersectionArray(vector<int>& nums1, vector<int>& nums2) {
        int i=0,j=0;
        vector<int> res;
        while(i<nums1.size() && j<nums2.size()){
            if(nums1[i]==nums2[j]){
                int val=nums1[i];
                res.push_back(val);
                i++;
                j++;
            }
            else if(nums1[i]<nums2[j]){
                int val=nums1[i];
                while(nums1[i]==val) i++;
            }else{
                 int val=nums2[j];
                while(nums2[j]==val) j++;
            }

        }
        return res;
    }
};

```

> **Same bug:** the two skip loops have no bound check, so they can read past the end of `nums1` or `nums2`.

**Java (added; same logic, with the missing bound checks):**

```java
class Solution {
    public int[] intersectionArray(int[] nums1, int[] nums2) {
        int i = 0, j = 0, n = nums1.length, m = nums2.length;
        List<Integer> res = new ArrayList<>();
        while (i < n && j < m) {
            if (nums1[i] == nums2[j]) {
                int val = nums1[i];
                res.add(val);
                i++;
                j++;
            } else if (nums1[i] < nums2[j]) {
                int val = nums1[i];
                while (i < n && nums1[i] == val) i++;
            } else {
                int val = nums2[j];
                while (j < m && nums2[j] == val) j++;
            }
        }
        return res.stream().mapToInt(x -> x).toArray();
    }
}
```

![Intersection dry run](svgs/it_dry.svg)

**Complexity:** $O(n + m)$ time, $O(1)$ extra space besides the result.

### Edge cases

![Intersection edge cases](svgs/ixedge_cases.svg)
