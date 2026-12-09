
## Q1 Single element in sorted array
Given an array nums sorted in non-decreasing order. Every number in the array except one appears twice. Find the single number in the array.


Examples:
Input :nums = [1, 1, 2, 2, 3, 3, 4, 5, 5, 6, 6]

Output:4

Explanation: Only the number 4 appears once in the array.

Input : nums = [1, 1, 3, 5, 5]

Output:3

Explanation: Only the number 3 appears once in the array.

Brute - Search whole array ->O(n)
Better - Xor solution ->O(n)
Optimal-> as this is sorted so can use BS!! ->O(log n)

**Key pair pattern:**

- Before the unique element, every pair starts at an **even** index.
- After it, every pair starts at an **odd** index.

So looking at any `mid` tells us which side of the unique element we are on.

![Key pair pattern](svgs/sn_pattern.svg)

### Brute

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
  
    int singleNonDuplicate(vector<int>& nums) {
        int n = nums.size(); 
        
  
        if (n == 1) return nums[0];


        for (int i = 0; i < n; i++) {
          
            if (i == 0) {
                if (nums[i] != nums[i + 1])
                    return nums[i];
            }
    
            else if (i == n - 1) {
                if (nums[i] != nums[i - 1])
                    return nums[i];
            }
      
            else {
                if (nums[i] != nums[i - 1] && nums[i] != nums[i + 1])
                    return nums[i];
            }
        }

     
        return -1;
    }
};

int main() {
    vector<int> nums = {1, 1, 2, 2, 3, 3, 4};
    
    // Create an object of the Solution class.
    Solution sol;
    
    int ans = sol.singleNonDuplicate(nums);
    
    // Print the result.
    cout << "The single element is: " << ans << "\n";
    
    return 0;
}

```

**Dry run:**

![Brute force dry run](svgs/sn_brute.svg)

**Time:** O(n). **Space:** O(1).

## Optimal

```java



public class Solution {
   private int  findByBs( int[] arr,int si,int ei,int n){
    //why put equal to as need to check the last element present too
    while(si<=ei){
        int mid=(si+ei)/2;
        if((mid%2==0 && mid<n-1 && arr[mid]==arr[mid+1]) || (mid%2!=0 &&mid>0 && arr[mid]==arr[mid-1])) 
            si=mid+1;
        else if((mid%2==0 && mid>0 && arr[mid]==arr[mid-1]) || (mid%2!=0 && mid<n && arr[mid]==arr[mid+1]))
             ei=mid-1;
         else return arr[mid];    
    }
    return -1;
   }
    public int singleNonDuplicate(int[] nums) {
      return findByBs(nums,0,nums.length-1,nums.length);
    }
    public static void main(String[] args) {
        int[] nums = {1, 1, 2, 2, 3, 3, 4};
        
    
        Solution sol = new Solution();
        
        int ans = sol.singleNonDuplicate(nums);
        
        System.out.println("The single element is: " + ans);
    }
}
/*
Output:
The single element is: 4
*/
```

**Dry run:**

- For an even `mid`, compare it with `mid + 1`. For an odd `mid`, compare it with `mid - 1`.
- If they are equal, the pair is normal and the unique element is on the right.
- If `mid`'s other neighbour is equal, the pair is shifted and the unique element is on the left.
- If neither neighbour is equal, `mid` is the answer.

![Optimal dry run](svgs/sn_opt.svg)

**Time:** O(log n). **Space:** O(1).


## My wrong solution

```java
class Solution {
    int bs(vector<int> &a, int si, int ei, int n) {
        while (si <= ei) {
            int mid = si + (ei - si) / 2;

            if (mid % 2 == 0) {
                if (mid < n - 1 && a[mid] == a[mid + 1])
                    si = mid + 1;
                else if (mid > 0 && a[mid] == a[mid - 1])
                    ei = mid - 1;
            }

            else {
                if (a[mid] == a[mid - 1])
                    si = mid + 1;
                else if (mid < n && a[mid] == a[mid + 1])
                    ei = mid - 1;
            }
        }

        return si;
    }

   public:
    int singleNonDuplicate(vector<int> &nums) {
        int n = nums.size();
        if (n == 1) return nums[0];
        if (nums[0] != nums[1]) return nums[0];
        if (nums[n - 1] != nums[n - 2]) return nums[n - 1];

        return bs(nums, 0, n - 1, n);
    }
};
```

### Why this binary search is wrong

**Bug 1: infinite loop.**

- When `mid` itself is the unique element, `a[mid] != a[mid-1]` and `a[mid] != a[mid+1]`.
- Neither branch changes `si` or `ei`, so `while (si <= ei)` repeats forever.
- Failing case: `a = [1, 1, 2, 3, 3]`, `si = 0`, `ei = 4`, `mid = 2`.
- Random testing: it never ends in 9,044 of 20,000 tests, which is every case where the unique element is not at either end.

**Bug 2: returns an index, not a value.**

- `bs(...)` returns `si`, but `singleNonDuplicate(...)` must return `nums[si]`.
- Example: if the unique value 7 is at index 4, returning 4 is wrong. The answer must be 7.

**Bug 3: wrong right-bound check.**

- Before reading `a[mid+1]`, use `mid + 1 < n` (or `mid < n - 1`).
- The condition `mid < n` is not the correct safety check.

**Bug 4: weak search movement.**

- If an even `mid` matches `mid + 1`, that complete pair can be skipped with `left = mid + 2`.
- Using `mid + 1` keeps one member of a pair that is already verified.

![Why the wrong solution fails](svgs/sn_wrong.svg)

odd size array always as one element not repeating so always odd sized array.so 2-sized array not in any case

### Correct binary search: main idea

- Force `mid` to be **even**, then compare `nums[mid]` with `nums[mid + 1]`.
- **Equal pair:** the unique element is to the **right**, so `left = mid + 2`.
- **Broken pair:** the unique element is at `mid` or to the **left**, so `right = mid`.

The code and its dry run are below.

## Why not right=mid-1?


**Search invariant:** the unique element is always inside the inclusive interval `[left, right]`.

- **Case 1, `nums[mid] == nums[mid+1]`:** this is a complete normal pair, so the unique element must be after it. `left = mid + 2` discards both `mid` and `mid + 1`.
- **Case 2, `nums[mid] != nums[mid+1]`:** the normal pairing is broken, so the unique element is either exactly at `mid` or somewhere to its left. `right = mid`: we **must** keep `mid` as a candidate.
- **Why not `right = mid - 1`?** In `[1, 1, 2, 3, 3]`, `mid = 2` is the unique element.
  - `right = mid` keeps the interval `[0, 2]`, so index 2 is still included.
  - `right = mid - 1` gives `[0, 1]`, so index 2 is discarded and the answer is lost.

**General rule:**

- Use `right = mid` when `mid` **may** still be the answer.
- Use `right = mid - 1` only when you have proved `mid` **cannot** be the answer.

**Memory trick:** broken pair → keep `mid`. Complete pair → skip both elements.

![Why right = mid](svgs/sn_rmid.svg)

## Why mid-- when mid is odd? Why not mid++?

**Pairing strategy:** we want `mid` to be the **even start** of a pair, so we can always compare `nums[mid]` with `nums[mid+1]`. An even index is the first element of a pair, and an odd index is the second.

- **When `mid` is odd,** for example `mid = 3`, it is the second element of the pair (2, 3). `mid--` gives 2, the pair's even start, and comparing `nums[2]` with `nums[3]` is safe.
- **Why not `mid++`?** It jumps to the **next** pair instead of fixing the current one, and it can push `mid` so far right that `mid + 1` is invalid.
- **Boundary example:** `nums = [1, 1, 2]`, `left = 0`, `right = 2`, and the calculated `mid = 1` is odd.
  - `mid--` → 0 compares `nums[0]` with `nums[1]`. Both indices are inside `[left, right]`.
  - `mid++` → 2 would read `nums[3]`, which is **out of bounds**.
- **Invariant:** `left` and `right` stay even. After `mid--`, `mid` is even and `mid + 1 <= right`, so `nums[mid+1]` is safe.
- **Can `mid++` ever be used?** A different algorithm could round upward, but it would need different comparisons, boundary handling and invariant. With this algorithm, `mid--` is the safe and consistent choice.

**Memory trick:** odd `mid` → `mid--` → even pair start.

![Why mid--](svgs/sn_odd.svg)


```cpp
class Solution {
   public:
    int singleNonDuplicate(vector<int> &nums) {
        int n = nums.size();
        if (n == 1) return nums[0];
        int l = 0, r = n - 1;
        while (l < r) {
            int mid = l + (r - l) / 2;
            if (mid % 2 == 1) mid--;
            if (nums[mid] == nums[mid + 1])
                l = mid + 2;
            else
                r = mid;
        }
        return nums[l];
    }
};
```

or

```cpp
class Solution {
   public:
    int singleNonDuplicate(vector<int> &nums) {
        int n = nums.size();
        if (n == 1) return nums[0];
        int l = 0, r = n - 1;
        while (l < r) {
            int mid = l + (r - l) / 2;
            mid-=(mid%2);
            if (nums[mid] == nums[mid + 1])
                l = mid + 2;
            else
                r = mid;
        }
        return nums[l];
    }
};
```

### Dry run of the correct code

Both versions above do the same thing: `mid -= (mid % 2)` is the same as `if (mid % 2 == 1) mid--`.

![Correct code dry run](svgs/sn_correct.svg)

The same code on `[1, 1, 2, 2, 3, 3, 4, 5, 5, 6, 6]`:

![Correct code on a longer array](svgs/sn_correct_long.svg)

**Why it terminates:** every iteration moves `left` forward or `right` backward, and the unique element always stays inside `[left, right]`.

**Time:** O(log n). **Space:** O(1).

## Edge cases

![Edge cases](svgs/snedge_cases.svg)
