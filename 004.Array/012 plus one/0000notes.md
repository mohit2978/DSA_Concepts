| # | Question |
|---|---|
| 1 | [LC 66 Plus One](#q1-66-plus-one) |
| 2 | [Values whose positive and negative forms both exist](#q2-find-values-whose-positive-and-negative-forms-both-exist) |

---


# Q1. 66. Plus One

**Difficulty:** Easy

## Problem Description

You are given a **large integer** represented as an integer array `digits`, where each `digits[i]` is the $i^{th}$ digit of the integer. The digits are ordered from most significant to least significant in left-to-right order. The large integer does not contain any leading `0`'s.

Increment the large integer by one and return *the resulting array of digits*.

### Example 1:
**Input:** `digits = [1,2,3]`  
**Output:** `[1,2,4]`  
**Explanation:** The array represents the integer 123.  
Incrementing by one gives 123 + 1 = 124.  
Thus, the result should be [1,2,4].

### Example 2:
**Input:** `digits = [4,3,2,1]`  
**Output:** `[4,3,2,2]`  
**Explanation:** The array represents the integer 4321.  
Incrementing by one gives 4321 + 1 = 4322.  
Thus, the result should be [4,3,2,2].

### Example 3:
**Input:** `digits = [9]`  
**Output:** `[1,0]`  
**Explanation:** The array represents the integer 9.  
Incrementing by one gives 9 + 1 = 10.  
Thus, the result should be [1,0].

## Constraints:
- `1 <= digits.length <= 100`
- `0 <= digits[i] <= 9`
- `digits` does not contain any leading `0`'s.

![Plus One: what it asks](svgs/po_question.svg)


### My sol

```cpp
class Solution {
public:
    vector<int> plusOne(vector<int>& digits) {
        int n=digits.size();
        vector<int>res;
        int carry=0;
        digits[n-1]++;
        bool carryNeed=false;
        for(int i=n-1;i>=0;i--){
            int sum=digits[i];
            sum+=(carryNeed==true)?carry:0;
            int val=sum;
            carryNeed=false;
            if(sum>9){
                val=sum%10;
                carry=sum/10;
                carryNeed=true;
            }
            res.push_back(val);
        }
        if(carry>=0 && carryNeed==true) res.push_back(carry);
        reverse(res.begin(),res.end());
        return res;
    }
};

```

Java (added, same logic):

```java
class Solution {
public int[] plusOne(int[] digits) {
    int n = digits.length;
    List<Integer> res = new ArrayList<>();
    int carry = 0;
    digits[n - 1]++;
    boolean carryNeed = false;
    for (int i = n - 1; i >= 0; i--) {
        int sum = digits[i];
        sum += (carryNeed == true) ? carry : 0;
        int val = sum;
        carryNeed = false;
        if (sum > 9) {
            val = sum % 10;
            carry = sum / 10;
            carryNeed = true;
        }
        res.add(val);
    }
    if (carry >= 0 && carryNeed == true) res.add(carry);
    Collections.reverse(res);
    int[] out = new int[res.size()];
    for (int i = 0; i < out.length; i++) out[i] = res.get(i);
    return out;
}
}
```

The last digit is increased first, then the loop carries from right to left into `res` (built in reverse), and `res` is reversed at the end.

![Dry run (my solution): [2, 9, 9]](svgs/po_mysol_dry.svg)

### Insert operation

```cpp
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v = {10, 20, 30};

    // 1. Insert at the front
    v.insert(v.begin(), 5);      // Result: {5, 10, 20, 30}

    // 2. Insert at the back
    v.insert(v.end(), 40);       // Result: {5, 10, 20, 30, 40}

    // 3. Insert at index 2 (between 10 and 20)
    v.insert(v.begin() + 2, 15); // Result: {5, 10, 15, 20, 30, 40}

    return 0;
}
```

Java (added): `ArrayList.add(index, value)` does the same.

```java
List<Integer> v = new ArrayList<>(List.of(10, 20, 30));

v.add(0, 5);      // {5, 10, 20, 30}
v.add(40);        // {5, 10, 20, 30, 40}
v.add(2, 15);     // {5, 10, 15, 20, 30, 40}
```

![vector::insert / ArrayList.add](svgs/po_insert.svg)

### Another possible solution

```cpp
//Approach (Simple follow Math Addition Principles)
//T.C : O(n) 
//S.C : O(1)
class Solution {
public:
    vector<int> plusOne(vector<int>& digits) {
        int n = digits.size();

        int i = n-1; //Start from LSB like usual math addition

        while(i >= 0) {
            if(digits[i] < 9) {
                digits[i] += 1;
                return digits;
            }

            //else we did get 9
            digits[i] = 0; //9+1 = 10
            i--;
        }

        digits.insert(begin(digits), 1); //1 is the carry forwarded till the end

        return digits;


    }
};
```

Java (added, same logic; a Java array cannot grow, so the final insert of 1 at the front becomes a new array of size n + 1 whose first element is 1 and the rest 0, which is exactly what the digits are at that point):

```java
class Solution {
public int[] plusOne(int[] digits) {
    int n = digits.length;

    int i = n - 1;

    while (i >= 0) {
        if (digits[i] < 9) {
            digits[i] += 1;
            return digits;
        }

        digits[i] = 0;
        i--;
    }

    int[] res = new int[n + 1];
    res[0] = 1;
    return res;
}
}
```

![Dry run (simple solution): [4, 9, 9] and [9, 9, 9]](svgs/po_simple_dry.svg)

### Complexity

- **My solution:** O(n) time; O(n) extra for `res`.
- **Simple solution:** O(n) time in the worst case (all 9s), but it stops at the first digit smaller than 9; O(1) extra, except the new array when every digit is 9.

![Plus One edge cases](svgs/poedge_cases.svg)

---

# Q2. Find values whose positive and negative forms both exist

### Problem

Given an integer array, return each positive value `x` for which both `x` and `-x` occur.

Example:

```text
Input:  [1, 2, -1, -2, 3]
Output: [1, 2]
```

![Both signs: what it asks](svgs/bs_question.svg)

### Optimal solution using a set

```java
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class Solution {
    public List<Integer> findValuesWithBothSigns(int[] nums) {
        Set<Integer> seen = new HashSet<>();
        Set<Integer> matches = new HashSet<>();

        for (int value : nums) {
            // Zero has no positive/negative pair, and -Integer.MIN_VALUE
            // cannot be represented by an int.
            if (value == 0 || value == Integer.MIN_VALUE) {
                continue;
            }
            if (seen.contains(-value)) {
                matches.add(Math.abs(value));
            }
            seen.add(value);
        }

        return new ArrayList<>(matches);
    }
}
```

- Time: `O(n)` average
- Extra space: `O(n)`
- Duplicate matches are removed.
- The output order is unspecified; sort the result if the contract requires ordering.

![Dry run (set)](svgs/bs_set_dry.svg)

### Without extra memory: sort + two pointers (Java, added)

If extra memory is forbidden, sort the array and use two pointers. That takes `O(n log n)` time because of sorting and `O(1)` auxiliary space when the sort is in-place. After finding a match, move both pointers (skipping repeats) to avoid an infinite loop and duplicate answers.

```java
class SolutionTwoPointers {
public List<Integer> findValuesWithBothSigns(int[] nums) {
    Arrays.sort(nums);
    List<Integer> res = new ArrayList<>();
    int i = 0, j = nums.length - 1;
    while (i < j) {
        long sum = (long) nums[i] + nums[j];
        if (sum == 0) {
            if (nums[i] == 0) break;
            res.add(nums[j]);
            int left = nums[i], right = nums[j];
            while (i < j && nums[i] == left) i++;
            while (i < j && nums[j] == right) j--;
        } else if (sum < 0) {
            i++;
        } else {
            j--;
        }
    }
    return res;
}
}
```

- `sum` is a `long`, so `Integer.MIN_VALUE + Integer.MIN_VALUE` cannot overflow.
- `0 + 0 = 0` is not a pair; once both pointers reach zeros there is nothing left to find.
- The result comes out in decreasing order of `x`.

![Dry run (sort + two pointers)](svgs/bs_tp_dry.svg)

![Both signs edge cases](svgs/bsedge_cases.svg)

