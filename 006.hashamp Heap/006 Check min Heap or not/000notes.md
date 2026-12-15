# Check if an Array is a Min Heap

### Problem description

Given an array, check if it represents a **min heap**. Print `"Yes"` if it does, otherwise print `"No"`.

The array is read as a tree: the children of index `i` are at `2i + 1` and `2i + 2`. An array always fills the tree level by level, so the tree is always complete. Only the **order** has to be checked: every parent must be smaller than or equal to its children.

### Constraints

- `1 <= n <= 10^5`
- `-10^9 <= arr[i] <= 10^9`

### Examples

- **Example 1:** `[10, 20, 30, 21, 23]` → `Yes`
- **Example 2:** `[10, 20, 30, 25, 15]` → `No`, because 20 > 15.

![Check min heap: what it asks](svgs/ch_ask.svg)

---

## Approach 1 — recursive

### Java code

```java
import java.util.*;

public class Main {
    static String solve(int[] arr, int n, int i) {
        int lidx = 2 * i + 1;
        int ridx = 2 * i + 2;
        String lres = "Yes";
        String rres = "Yes";
        // the parent must not be larger than a child
        if ((lidx < n && arr[i] > arr[lidx]) || (ridx < n && arr[i] > arr[ridx])) return "No";

        if (lidx < n) lres = solve(arr, n, lidx);
        if (ridx < n) rres = solve(arr, n, ridx);

        if (lres.equals("No") || rres.equals("No")) return "No";
        return "Yes";
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int t = sc.nextInt();
        while (t-- > 0) {
            int n = sc.nextInt();
            int[] arr = new int[n];
            for (int i = 0; i < n; i++) {
                arr[i] = sc.nextInt();
            }
            System.out.println(solve(arr, n, 0));
        }
    }
}
```

### The logic

`solve(i)` checks the subtree with root `i`:
- If `i` is larger than one of its children, return `"No"`.
- Otherwise, check the left subtree and the right subtree. The answer is `"Yes"` only if both are `"Yes"`.

**Note:** the code checks the right subtree even when the left one is already `"No"`. The answer is still correct. Returning at once after a `"No"` would only save time.

### Dry run 1 — Example 1

![Recursive dry run on Example 1](svgs/ch_rec_dry1.svg)

### Dry run 2 — Example 2

![Recursive dry run on Example 2](svgs/ch_rec_dry2.svg)

### Time and space complexity

- **Time:** `O(n)`, every node is checked once.
- **Space:** `O(log n)` for the recursion, because the tree is complete.

---

## Approach 2 — iterative

### Java code

```java
class Solution {
    // check if the given array is a min heap
    public boolean isHeap(int[] nums) {
        int n = nums.length;

        // go through the non-leaf nodes from the back
        for (int i = n / 2 - 1; i >= 0; i--) {
            int leftChildInd = 2 * i + 1;
            int rightChildInd = 2 * i + 2;

            // the left child is smaller than the parent
            if (leftChildInd < n && nums[leftChildInd] < nums[i])
                return false;

            // the right child is smaller than the parent
            if (rightChildInd < n && nums[rightChildInd] < nums[i])
                return false;
        }

        return true;
    }

    public static void main(String[] args) {
        int[] nums = {10, 20, 30, 21, 23};
        System.out.println(new Solution().isHeap(nums) ? "The given array is a min-heap." : "The given array is not a min-heap.");
    }
}
```

### The logic

- Only the nodes **with a child** need a check: the indexes `0` to `n/2 - 1`. The leaves have nothing to compare.
- For each of them, compare with the left and the right child. One wrong pair is enough for `false`.

### Dry run

![Iterative dry run](svgs/ch_itr_dry.svg)

### Time and space complexity

- **Time:** `O(n)`
- **Space:** `O(1)`

![Check min heap edge cases](svgs/chedge_cases.svg)
