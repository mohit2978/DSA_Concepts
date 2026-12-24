## Q1. 3Sum Closest (LeetCode 16)

Given an integer array `nums` of length `n` and an integer `target`, find three integers in `nums` such that the sum is closest to `target`.

Return *the sum of the three integers*.

You may assume that each input would have exactly one solution.

### Example 1:

```
Input: nums = [-1,2,1,-4], target = 1
Output: 2
Explanation: The sum that is closest to the target is 2. (-1 + 2 + 1 = 2).
```

### Example 2:

```
Input: nums = [0,0,0], target = 1
Output: 0
Explanation: The sum that is closest to the target is 0. (0 + 0 + 0 = 0).
```

### Constraints:

- `3 <= nums.length <= 500`
- `-1000 <= nums[i] <= 1000`
- `-10^4 <= target <= 10^4`

![3Sum Closest question](svgs/tc_question.svg)

### Logic

Sort the array. Fix `nums[i]`, then run a two-pointer scan on the rest. At every step compare the current sum with the best one so far. If the sum is smaller than the target, only a bigger sum can get closer, so move `l` right. If it is bigger, move `r` left. If it equals the target, nothing can be closer, so return at once.

![Why the pointers move that way](svgs/tc_logic.svg)

## My solution

The code existed only in C++. Here it is in Java with the same logic: the helper `twoSum` returns the pair sum closest to `tar − nums[i]`.

```java
class Solution {
    int twoSum(int l, int r, int tar, int[] arr) {
        int tres = arr[l] + arr[r];
        while (l < r) {
            int sum = arr[l] + arr[r];
            if (sum == tar) return sum;
            if (sum < tar) l++;
            else r--;
            if (Math.abs(tar - sum) < Math.abs(tar - tres)) tres = sum;
        }
        return tres;
    }

    public int threeSumClosest(int[] nums, int tar) {
        int n = nums.length;
        int res = nums[0] + nums[1] + nums[2];
        if (n == 3) {
            return res;
        }
        Arrays.sort(nums);
        for (int i = 0; i < n - 2; i++) {
            int val = twoSum(i + 1, n - 1, tar - nums[i], nums);
            int tres = val + nums[i];
            if (tres == tar) return tres;
            if (Math.abs(tar - tres) < Math.abs(tar - res)) res = tres;
        }
        return res;
    }
}
```

![Dry run](svgs/tc_dry.svg)

**Complexity:** $O(n^2)$ time (sorting is $O(n \log n)$, then $n$ two-pointer scans of $O(n)$), $O(1)$ extra space.

## Another solution: the same idea, written inline

```java
class Solution {
    public int threeSumClosest(int[] nums, int target) {
        Arrays.sort(nums);
        int n = nums.length;
        int result = nums[0] + nums[1] + nums[2]; // Initial best guess

        for (int i = 0; i < n - 2; i++) {
            int left = i + 1, right = n - 1;

            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];

                if (Math.abs(target - sum) < Math.abs(target - result)) {
                    result = sum;
                }

                if (sum == target) return target;
                else if (sum < target) left++;
                else right--;
            }
        }

        return result;
    }
}
```

### Edge cases

![Edge cases](svgs/tcedge_cases.svg)
