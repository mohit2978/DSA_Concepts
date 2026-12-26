# Searching an infinite (unknown-size) array

An "infinite array" in interviews does not mean infinite memory. It means you must search **without knowing the size N**.

### The constraint
* You may not use `.size()` or `.length`.
* You only have a function `get(index)` that returns the value at that index.
* Out of bounds, it either throws an error or returns a sentinel value such as `INT_MAX`.

### The problem
Binary search needs `low` and `high`. `low` is 0, but `high` cannot be `size − 1` because the size is unknown. Guessing a large constant such as 1,000,000 is either too small (target at index 2 million) or too big (array of size 5).

### The idea: exponential (galloping) search
Start small and **double** until the target is trapped, then binary search inside that range.

1. **Find the range:** start with `low = 0`, `high = 1`. While `get(high) < target`, set `low = high` and `high = high * 2`. When `target <= get(high)`, the target lies between the previous high and the current high.
2. **Binary search** in `[low, high]`.

Never guess a large number for `high`; find it by doubling. The search then costs time proportional to log of the target's position, however long the array is.

## Q. Search in a Sorted Array of Unknown Size (LeetCode 702)

This is an interactive problem. You have a sorted array of **unique** elements and an unknown size. You cannot access the array directly; you can only use the `ArrayReader` interface, where `ArrayReader.get(i)`:

- returns the value at index i (0-indexed) of the secret array, or
- returns `2^31 − 1` if i is out of the boundary of the array.

Given an integer `target`, return the index `k` where `secret[k] == target`, or `-1` if it does not exist. Your algorithm must run in O(log n) time.

**Example 1:** secret = [-1, 0, 3, 5, 9, 12], target = 9 → **4** (9 is at index 4).

**Example 2:** secret = [-1, 0, 3, 5, 9, 12], target = 2 → **-1** (2 is not in the array).

**Constraints:**
- `1 <= secret.length <= 10^4`
- `-10^4 <= secret[i], target <= 10^4`
- `secret` is sorted in strictly increasing order.

![LC 702: what it asks](svgs/ia_question.svg)

### Code

```cpp
/**
 * // This is the ArrayReader's API interface.
 * // You should not implement it, or speculate about its implementation
 * class ArrayReader {
 * public:
 * int get(int index);
 * };
 */

class Solution {
public:
    int search(const ArrayReader& reader, int target) {
        int low = 0;
        int high = 1;

        // Step 1: Find the Range (Exponential Expansion)
        // Keep doubling 'high' until we overshoot the target.
        // We also check if reader.get(high) is INT_MAX to stop expanding if we hit the "end".
        while (reader.get(high) < target) {
            low = high;      // Move low to the previous high (optimization)
            high = high * 2; // Double the range
        }

        // Step 2: Standard Binary Search within [low, high]
        while (low <= high) {
            int mid = low + (high - low) / 2;
            int val = reader.get(mid);

            if (val == target) return mid;
            
            if (val < target) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }
        
        return -1;
    }
};
```

Java (added, same logic):

```java
class Solution {
    public int search(ArrayReader reader, int target) {
        int low = 0;
        int high = 1;

        while (reader.get(high) < target) {
            low = high;
            high = high * 2;
        }

        while (low <= high) {
            int mid = low + (high - low) / 2;
            int val = reader.get(mid);

            if (val == target) return mid;

            if (val < target) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }

        return -1;
    }
}
```

No explicit `INT_MAX` check is needed in the doubling loop: once `high` is out of bounds, `get(high)` returns 2^31 − 1, which is never smaller than a valid target, so the loop stops by itself. The binary search then treats those out-of-bounds cells as +∞.

### Dry runs

![Dry run: target = 9](svgs/ia_dry1.svg)

![Dry run: target = 2 (not present)](svgs/ia_dry2.svg)

### Why doubling is fast

| Doublings | high |
|---:|---:|
| 1 | 2 |
| 10 | 1,024 |
| 20 | 1,048,576 |
| 30 | 1,073,741,824 |

Even with the target at index 10^9, about 30 doublings bound the range and about 30 binary-search steps find the index.

![Why doubling is fast](svgs/ia_growth.svg)

### Complexity

- **Time:** O(log T), where T is the index of the target. Finding the range takes about log₂ T doublings, and the binary search over a range of size about T takes another log₂ T steps: about 2 · log₂ T in total, compared with O(T) for a linear scan.
- **Space:** O(1): only `low`, `high` and `mid`.

## Galloping logic (LeetCode 702) on a long array

On a long array the doubling phase is the "gallop": each probe jumps twice as far as the previous one, and `low` follows to the last probe that was still too small. With a[i] = 3i + 1 and target 61 (index 20), the probes are at 1, 2, 4, 8, 16 (all smaller than 61) and then 32 (97 ≥ 61). The target is trapped in [16, 32] after 5 doublings, and binary search finishes inside that range.

![Galloping on a long array, target = 61](svgs/ia_gallop.svg)

![Edge cases](svgs/iaedge_cases.svg)

> For arrays far longer than LC 702 allows, `high * 2` can overflow an `int` once `high` passes 2^30. Use a `long` for `high`, or stop doubling at 2^30.
