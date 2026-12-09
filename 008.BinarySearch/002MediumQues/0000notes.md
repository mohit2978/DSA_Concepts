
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


**Dry run:**

![Brute force dry run](svgs/sn_brute.svg)

**Time:** O(n). **Space:** O(1).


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

![Why the wrong solution fails](svgs/sn_wrong.svg)

odd size array always as one element not repeating so always odd sized array.so 2-sized array not in any case

## Correct solution (my code, fixed)

```cpp
class Solution {
    int bs(vector<int>& a, int si, int ei, int n) {
        while (si <= ei) {
            int mid = si + (ei - si) / 2;
            if (a[mid] != a[mid - 1] && a[mid] != a[mid + 1])
                return a[mid];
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

        return a[si];
    }

public:
    int singleNonDuplicate(vector<int>& nums) {
        int n = nums.size();
        if (n == 1)
            return nums[0];
        if (nums[0] != nums[1])
            return nums[0];
        if (nums[n - 1] != nums[n - 2])
            return nums[n - 1];

        return bs(nums, 0, n - 1, n);
    }
};
```

**What changed from the wrong version:**

- **New check first:** if `a[mid]` differs from **both** neighbours, `mid` has no partner, so it is the answer: `return a[mid]`. This removes the infinite loop.
- **Returns a value:** `return a[si]` instead of `return si`.
- **Safe neighbour reads:** `singleNonDuplicate` already returns when the unique element is at index `0` or `n - 1`. So inside `bs()`, `mid` is never `0` or `n - 1`, and `a[mid - 1]` and `a[mid + 1]` are always valid.

**Which way to move** (the pair pattern):

- **Even `mid`, pair is `(mid, mid+1)`:** the pair starts at an even index, so we are **before** the unique element: `si = mid + 1`.
- **Even `mid`, pair is `(mid-1, mid)`:** the pair starts at an odd index, so we are **after** it: `ei = mid - 1`.
- **Odd `mid`, pair is `(mid-1, mid)`:** that pair starts at an even index, so go right: `si = mid + 1`.
- **Odd `mid`, pair is `(mid, mid+1)`:** that pair starts at an odd index, so go left: `ei = mid - 1`.

### Dry run of the correct code

![Correct code dry run](svgs/sn_fixed.svg)

The same code on `[1, 1, 2, 2, 3, 3, 4, 4, 5, 6, 6, 7, 7, 8, 8]`:

![Correct code on a longer array](svgs/sn_fixed_long.svg)

**Time:** O(log n). **Space:** O(1).

## Edge cases

![Edge cases](svgs/snedge_cases.svg)

## Same but small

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


