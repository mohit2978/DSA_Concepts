# Q1. Reverse Pairs (LeetCode 493)

Link--> https://leetcode.com/problems/reverse-pairs/

## Question

Given an integer array `nums`, return *the number of **reverse pairs** in the array*.

A **reverse pair** is a pair `(i, j)` where:
- `0 <= i < j < nums.length` and
- `nums[i] > 2 * nums[j]`

---

### Examples

**Example 1:**
```text
Input: nums = [1,3,2,3,1]
Output: 2
Explanation: The reverse pairs are:
- (1, 4) --> nums[1] = 3, nums[4] = 1, 3 > 2 * 1
- (3, 4) --> nums[3] = 3, nums[4] = 1, 3 > 2 * 1
```

**Example 2:**
```text
Input: nums = [2,4,3,5,1]
Output: 3
Explanation: The reverse pairs are:
- (1, 4) --> nums[1] = 4, nums[4] = 1, 4 > 2 * 1
- (2, 4) --> nums[2] = 3, nums[4] = 1, 3 > 2 * 1
- (3, 4) --> nums[3] = 5, nums[4] = 1, 5 > 2 * 1
```

---

### Constraints

- `1 <= nums.length <= 5 * 10^4`
- `-2^31 <= nums[i] <= 2^31 - 1`

---

## Explanation

### What is a reverse pair?

![01a what is reverse pair](svgs/01a_what_is_reverse_pair.svg)

### Brute force: O(n^2)

![01b brute force](svgs/01b_brute_force.svg)

## Why can't we use the same code as Count Inversion?

### 1. Recap: count inversion counts inside the merge

![02a recap count inversion](svgs/02a_recap_count_inversion.svg)

### 2. The real reason: there is a gap

![02b the gap](svgs/02b_the_gap.svg)

### 3. Wrong idea 1, small example: `[6, 13, 3, 5]` gives 0 instead of 2

![02c wrong idea1 small](svgs/02c_wrong_idea1_small.svg)

### 4. Wrong idea 1, bigger example: gives 8 instead of 23

![02d wrong idea1 big](svgs/02d_wrong_idea1_big.svg)

### 5. Wrong idea 1, negative numbers: `[-3, -2]` gives 0 instead of 1

![02e wrong negative](svgs/02e_wrong_negative.svg)

### 6. Wrong idea 2, change the merge condition: `[5, 3, 2]` gives 2 instead of 1

![02f wrong idea2](svgs/02f_wrong_idea2.svg)

## Correct approach: first count, then merge

### The fix: two separate jobs

![03a the fix](svgs/03a_the_fix.svg)

### Why count before merge?

![03b count before merge](svgs/03b_count_before_merge.svg)

### Why does right never go back?

![03c right never goes back](svgs/03c_right_never_goes_back.svg)

### Why `right - (mid + 1)`, without `+ 1`?

![03d range formula](svgs/03d_range_formula.svg)

### Why long long?

![03e why long long](svgs/03e_why_long_long.svg)

### Count Inversion and Reverse Pairs, side by side

![03f comparison](svgs/03f_comparison.svg)

## Code

```cpp
class Solution {
public:
    int reversePairs(vector<int>& nums) {
        return mergeSort(nums, 0, nums.size() - 1);
    }

private:
    // Function to count reverse pairs across two sorted halves
    int countPairs(vector<int>& nums, int low, int mid, int high) {
        int right = mid + 1;
        int cnt = 0;
        for (int i = low; i <= mid; i++) {
            while (right <= high && (long long)nums[i] > 2LL * nums[right]) {
                right++;
            }
            cnt += (right - (mid + 1));
        }
        return cnt;
    }

    // Standard merge function to merge two sorted halves
    void merge(vector<int>& nums, int low, int mid, int high) {
        vector<int> temp;
        int left = low;
        int right = mid + 1;

        while (left <= mid && right <= high) {
            if (nums[left] <= nums[right]) {
                temp.push_back(nums[left++]);
            } else {
                temp.push_back(nums[right++]);
            }
        }

        while (left <= mid) temp.push_back(nums[left++]);
        while (right <= high) temp.push_back(nums[right++]);

        for (int i = low; i <= high; ++i) {
            nums[i] = temp[i - low];
        }
    }

    // Merge Sort + Counting Reverse Pairs
    int mergeSort(vector<int>& nums, int low, int high) {
        if (low >= high) return 0;

        int mid = low + (high - low) / 2;
        int cnt = 0;

        cnt += mergeSort(nums, low, mid);
        cnt += mergeSort(nums, mid + 1, high);
        cnt += countPairs(nums, low, mid, high);
        merge(nums, low, mid, high);

        return cnt;
    }
};

```

## Detailed Dry Runs

### Dry Run 1: `[1, 3, 2, 3, 1]`, answer 2

![04 dry1](svgs/04_dry1.svg)

### Dry Run 2: `[2, 4, 3, 5, 1]`, answer 3

![04 dry2](svgs/04_dry2.svg)

### Dry Run 3: one complete merge, `[6, 13, 21, 25]` and `[1, 2, 3, 4, 4, 5, 9, 11, 13]`, answer 23

![04 dry3 page example](svgs/04_dry3_page_example.svg)

### Dry Run 4: `[12, 3, 25, 6, 1, 9, 2, 4]`, answer 14

![04 dry4](svgs/04_dry4.svg)

### Dry Run 5: `[6, 13, 3, 5]`, where the wrong idea failed, answer 2

![04 dry5 where wrong idea fails](svgs/04_dry5_where_wrong_idea_fails.svg)

## Edge Cases

### 1. Only one element

`[7]`, answer 0

![05 edge single](svgs/05_edge_single.svg)

### 2. Two elements, one pair

`[5, 2]`, answer 1

![05 edge two](svgs/05_edge_two.svg)

### 3. Exactly double is NOT a pair

`[6, 3]`, answer 0

![05 edge double](svgs/05_edge_double.svg)

### 4. Sorted positive numbers: 0 pairs

`[1, 2, 3, 4]`, answer 0

![05 edge sorted](svgs/05_edge_sorted.svg)

### 5. Reverse sorted, but not all are pairs

`[8, 6, 4, 2]`, answer 2

![05 edge reverse](svgs/05_edge_reverse.svg)

### 6. Every pair is a reverse pair

`[27, 9, 3, 1]`, answer 6

![05 edge max](svgs/05_edge_max.svg)

### 7. All equal and positive: 0 pairs

`[4, 4, 4]`, answer 0

![05 edge equal pos](svgs/05_edge_equal_pos.svg)

### 8. Zeros: 0 > 0 is false

`[0, 0, 0]`, answer 0

![05 edge zero](svgs/05_edge_zero.svg)

### 9. Equal NEGATIVE numbers: every pair counts

`[-5, -5, -5]`, answer 3

![05 edge neg equal](svgs/05_edge_neg_equal.svg)

### 10. Sorted, but still a pair (negatives)

`[-3, -2]`, answer 1

![05 edge neg sorted](svgs/05_edge_neg_sorted.svg)

### 11. Positive and negative together

`[4, -1, 0, -6]`, answer 5

![05 edge mixed](svgs/05_edge_mixed.svg)

### 12. Int maximum: 2 x overflows int

`[2147483647, 1073741823, 2147483647]`, answer 1

![05 edge int max](svgs/05_edge_int_max.svg)

### 13. Int minimum: 2 x overflows int

`[-5, -2147483648, -2147483648]`, answer 3

![05 edge int min](svgs/05_edge_int_min.svg)

## Time Complexity: `O(n log n)`

![06 time](svgs/06_time.svg)

## Space Complexity: `O(n)`

![07 space](svgs/07_space.svg)

---

# Q2. Maximize Area of Square Hole in Grid (LeetCode 2943)

There is an `m x n` grid that is initially formed by `n + 2` horizontal bars and `m + 2` vertical bars. The bars are 1-indexed.

You are given two integers `n` and `m`, and two integer arrays `hBars` and `vBars`.
- `hBars` contains the indices of horizontal bars that can be removed.
- `vBars` contains the indices of vertical bars that can be removed.

When you remove a horizontal or vertical bar, the boundary between adjacent cells disappears, merging them into a larger opening.

Return *the **maximum possible area** of a **square-shaped hole** that can be formed after removing some bars (possibly none).*

---

### Examples

**Example 1:**
```text
Input: n = 2, m = 1, hBars = [2, 3], vBars = [2]
Output: 4
Explanation:
The initial grid has horizontal bars [1, 2, 3, 4] and vertical bars [1, 2, 3].
By removing horizontal bar 2 and vertical bar 2, we can form a square hole of size 2 x 2.
The maximum square area is 2 * 2 = 4.
```

**Example 2:**
```text
Input: n = 1, m = 1, hBars = [2], vBars = [2]
Output: 4
Explanation:
The initial grid has horizontal bars [1, 2, 3] and vertical bars [1, 2, 3].
By removing horizontal bar 2 and vertical bar 2, the adjacent 1x1 cells merge to form a 2 x 2 square hole.
The maximum square area is 2 * 2 = 4.
```

**Example 3:**
```text
Input: n = 2, m = 3, hBars = [2, 3], vBars = [2, 4]
Output: 4
Explanation:
- Longest consecutive horizontal bars we can remove: [2, 3] (length 2), creating a span of 2 + 1 = 3.
- Longest consecutive vertical bars we can remove: [2] or [4] (length 1), creating a span of 1 + 1 = 2.
- Since the hole must be a square, side = min(3, 2) = 2.
- Maximum square area = 2 * 2 = 4.
```

---

### Constraints

- `1 <= n <= 10^9`
- `1 <= m <= 10^9`
- `1 <= hBars.length <= 100`
- `2 <= hBars[i] <= n + 1`
- `1 <= vBars.length <= 100`
- `2 <= vBars[i] <= m + 1`
- All values in `hBars` are **distinct**.
- All values in `vBars` are **distinct**.

![Square hole examples](svgs/hg_question.svg)


### The idea 

We already have 1 × 1 squares; to make the square bigger, both the width and the height must grow.

- Removing vertical bar 2 merges two cells: the width becomes 2. To make it wider, bar 3 must go next, then 4: only **consecutive** removed bars make one gap.
- Removing `x` consecutive bars gives a width (or height) of `x + 1`.
- The same holds for horizontal bars and the height.
- So sort `vBars` and `hBars` and look for the longest runs of consecutive bars. For example `vBars = [2, 3, 5]`: removing 2 and 3 gives width 3. `hBars = [2, 5, 6]`: removing 5 and 6 gives a better height than 2 alone.
- The hole must be a square, so the side is `min(width, height)`. With width 3 and height 2 the side is `min(3, 2) = 2` and the area is `2 · 2 = 4`.

![The idea](svgs/hg_logic.svg)


```java
//Approach (Sort and process)
//T.C : O(vlogv + hlogh), v = vBars.size(), h = hBars.size()
//S.C : O(1)
class Solution {
    public int maximizeSquareHoleArea(int n, int m, int[] hBars, int[] vBars) {
        //1st Step : Sort the inputs
        Arrays.sort(hBars);
        Arrays.sort(vBars);

        int maxConsecutiveHBars = 1; //Length of Longest consecutive horizontal bars
        int maxConsecutiveVBars = 1; //Length of Longest consecutive Vertical bars

        //First find Length of Longest consecutive horizontal bars
        int currConsecutiveHBars = 1;
        for (int i = 1; i < hBars.length; i++) {
            if (hBars[i] - hBars[i - 1] == 1) {
                currConsecutiveHBars++;
            } else {
                currConsecutiveHBars = 1;
            }
            maxConsecutiveHBars = Math.max(maxConsecutiveHBars, currConsecutiveHBars);
        }

        //Simialrl, find Length of Longest consecutive vertical bars
        int currConsecutiveVBars = 1;
        for (int i = 1; i < vBars.length; i++) {
            if (vBars[i] - vBars[i - 1] == 1) {
                currConsecutiveVBars++;
            } else {
                currConsecutiveVBars = 1;
            }
            maxConsecutiveVBars = Math.max(maxConsecutiveVBars, currConsecutiveVBars);
        }

        //Square width and height must be same. We can reduce the larger one to match the smaller one
        // So, take the minimum of them.
        int side = Math.min(maxConsecutiveHBars, maxConsecutiveVBars) + 1;
        
        return side * side;
    }
}
```

![Dry run of the code](svgs/hg_dry.svg)

### Edge cases

![Edge cases](svgs/hgedge_cases.svg)
