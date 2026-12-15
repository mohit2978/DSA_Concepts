# Kth Largest Element

| Question | Idea | Time |
|---|---|---|
| Q1. LC 215 Kth largest in an array | min heap of size k, or quickselect | `O(n log k)`, or `O(n)` on average |
| Q2. LC 703 Kth largest in a stream | min heap of size k, kept between the calls | `O(log k)` per `add` |

---

# Q1. LC 215 — Kth Largest Element in an Array (Medium)

### Problem description

Given an integer array `nums` and an integer `k`, return the `k`th largest element in the array.

It is the `k`th largest element in the sorted order, **not** the `k`th distinct element.

### Constraints

- `1 <= k <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`

### Examples

- **Example 1:** `nums = [3, 2, 1, 5, 6, 4], k = 2` → `5`
- **Example 2:** `nums = [3, 2, 3, 1, 2, 4, 5, 5, 6], k = 4` → `4`

![Kth largest element: what it asks](svgs/ka_ask.svg)

## Approach 1 — max heap with all elements

### Java code

```java
class Solution {
    public int kthLargestElement(int[] nums, int k) {
        PriorityQueue<Integer> pq = new PriorityQueue<>(Collections.reverseOrder());   // max heap
        int n = nums.length;
        for (int i = 0; i < n; i++) {
            pq.add(nums[i]);
        }
        int ans = 0;
        while (k-- > 0) {          // remove the largest element k times
            ans = pq.peek();
            pq.remove();
        }
        return ans;
    }
}
```

### The logic

Put all elements into a **max heap**, so that the largest is at the top. Remove the top `k` times. The last removed element is the answer.

### Dry run

![Max heap dry run](svgs/ka_max_dry.svg)

### Time and space complexity

- **Time:** `O(n log n + k log n)`. Adding `n` elements costs `O(log n)` each.
- **Space:** `O(n)`, because all elements are in the heap.

## Approach 2 — min heap with only k elements

This code is added. It uses the same idea as Q2.

### Java code

```java
class Solution {
    public int kthLargestElement(int[] nums, int k) {
        PriorityQueue<Integer> pq = new PriorityQueue<>();   // min heap with at most k elements
        for (int el : nums) {
            pq.add(el);
            if (pq.size() > k) {
                pq.remove();       // remove the smallest: it cannot be among the k largest
            }
        }
        return pq.peek();          // the smallest of the k largest
    }
}
```

### The logic

- Keep only the `k` largest elements seen so far, in a **min heap**.
- When the heap has more than `k` elements, remove the top. It is smaller than `k` other elements, so it can never be the answer.
- At the end, the top is the smallest of the `k` largest, which is the `k`th largest.

![A min heap with only k elements](svgs/ka_min_logic.svg)

### Dry run 1 — Example 1

![Min heap dry run on Example 1](svgs/ka_min_dry1.svg)

### Dry run 2 — Example 2

![Min heap dry run on Example 2](svgs/ka_min_dry2.svg)

### Time and space complexity

- **Time:** `O(n log k)`, because the heap never has more than `k + 1` elements.
- **Space:** `O(k)`

## Approach 3 — quickselect

This code is added.

### Java code

```java
class Solution {
    public int kthLargestElement(int[] nums, int k) {
        int target = nums.length - k;          // index of the answer in sorted order
        int lo = 0, hi = nums.length - 1;
        Random rand = new Random();

        while (true) {
            int pivot = nums[lo + rand.nextInt(hi - lo + 1)];   // random pivot

            // 3-way partition of nums[lo..hi]:
            // [lo .. lt-1] < pivot,   [lt .. gt] == pivot,   [gt+1 .. hi] > pivot
            int lt = lo, i = lo, gt = hi;
            while (i <= gt) {
                if (nums[i] < pivot) swap(nums, lt++, i++);
                else if (nums[i] > pivot) swap(nums, i, gt--);
                else i++;
            }

            if (target < lt) hi = lt - 1;      // the answer is in the left part
            else if (target > gt) lo = gt + 1; // the answer is in the right part
            else return pivot;                 // target is inside the "== pivot" block
        }
    }

    private void swap(int[] nums, int i, int j) {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }
}
```

### The logic

- In the sorted array, the `k`th largest element is at index `target = n - k`.
- Choose a **pivot** and split the range into three parts: smaller than the pivot, equal to it, and larger than it. After this, the pivot block is at its final sorted place.
- If `target` is inside the pivot block, the pivot is the answer. Otherwise, continue **only** in the part that contains `target`.
- Quick sort would sort both parts. Quickselect needs only one part, so on average the work is `n + n/2 + n/4 + … ≈ 2n`.

![Quickselect: the idea](svgs/ka_qs_logic.svg)

**3-way partition** (`lt`, `i`, `gt`):
- `nums[i] < pivot`: swap with `lt`, then `lt++` and `i++`.
- `nums[i] > pivot`: swap with `gt`, then `gt--`. `i` stays, because the value that came from `gt` is not checked yet.
- `nums[i] == pivot`: `i++`.

![3-way partition step by step](svgs/ka_qs_partition.svg)

### Why a random pivot and a 3-way partition?

- **Random pivot:** a fixed pivot, for example always the first element, makes a sorted array take `O(n^2)`. A random pivot makes this very unlikely.
- **3-way partition:** with a 2-way partition, an array where all values are equal still takes `O(n^2)`, even with a random pivot. The 3-way partition puts all equal values into one block at once. Measured with 100 000 equal values: about 0.4 s with 3-way and 1.4 s with 2-way, and the 2-way time grows with `n^2`.

![Why a random pivot and a 3-way partition](svgs/ka_qs_why.svg)

### Dry run 1 — Example 1

For the dry run, the pivot is the middle element of the range. The code takes a random one, but the steps are the same.

![Quickselect dry run on Example 1](svgs/ka_qs_dry1.svg)

### Dry run 2 — Example 2

![Quickselect dry run on Example 2](svgs/ka_qs_dry2.svg)

### Time and space complexity

- **Time:** `O(n)` on average. In the worst case `O(n^2)`, but with a random pivot this almost never happens.
- **Space:** `O(1)`. The loop is iterative, so there is no recursion stack.
- **Note:** quickselect changes the order of `nums`. If the original order is needed, work on a copy.

### Which approach to use?

| Approach | Time | Space | Changes `nums`? |
|---|---|---|---|
| 1. Max heap with all elements | `O(n log n)` | `O(n)` | no |
| 2. Min heap with k elements | `O(n log k)` | `O(k)` | no |
| 3. Quickselect | `O(n)` average | `O(1)` | yes |

![Kth largest element edge cases](svgs/kaedge_cases.svg)

---

# Q2. LC 703 — Kth Largest Element in a Stream (Easy)

### Problem description

Implement a class `KthLargest` to find the `k`th largest number in a stream:

- `KthLargest(int k, int[] nums)` initializes the object with the integer `k` and the initial stream of numbers in `nums`.
- `int add(int val)` appends the integer `val` to the stream and returns the `k`th largest element in the stream.

It is the `k`th largest element in the sorted order, not the `k`th distinct element.

### Constraints

- `0 <= nums.length <= 10^4`
- `1 <= k <= nums.length + 1`
- `-10^4 <= nums[i], val <= 10^4`
- At most `10^4` calls will be made to `add`.

### Examples

**Example 1:** `[KthLargest(3, [1, 2, 3, 4]), add(5), add(2), add(7)]` → `[null, 3, 3, 4]`

- `add(5)`: stream = `[1, 2, 3, 4, 5]` → returns 3
- `add(2)`: stream = `[1, 2, 2, 3, 4, 5]` → returns 3
- `add(7)`: stream = `[1, 2, 2, 3, 4, 5, 7]` → returns 4

**Example 2:** `[KthLargest(2, [5, 5, 5, 5]), add(2), add(6), add(60)]` → `[null, 5, 5, 6]`

- `add(2)`: stream = `[5, 5, 5, 5, 2]` → returns 5
- `add(6)`: stream = `[5, 5, 5, 5, 2, 6]` → returns 5
- `add(60)`: stream = `[5, 5, 5, 5, 2, 6, 60]` → returns 6

![Kth largest in a stream: what it asks](svgs/ks_ask.svg)

### Java code

```java
class KthLargest {
    private int K;                                           // k
    private PriorityQueue<Integer> pq = new PriorityQueue<>();   // min heap

    // Constructor
    public KthLargest(int k, int[] nums) {
        K = k;
        for (int i = 0; i < nums.length; i++) {
            // if the size of the min heap is less than k
            if (pq.size() < K) pq.add(nums[i]);               // add the current element

            // else if the top element is smaller than the current element
            else if (nums[i] > pq.peek()) {
                pq.remove();                                  // remove the top element
                pq.add(nums[i]);                              // add the current element
            }
        }
    }

    public int add(int val) {
        // if the size of the heap is less than k
        if (pq.size() < K) {
            pq.add(val);
            return pq.peek();
        }

        // if the smallest element is less than the element to be added
        if (val > pq.peek()) {
            pq.remove();                                      // remove the top element
            pq.add(val);                                      // add the current element
        }

        return pq.peek();                                     // the kth largest element
    }
}
```

### The logic

`k` is fixed, so only the `k` largest numbers matter. Keep them in a **min heap**:
- If the heap has fewer than `k` numbers, just add the new one.
- If the new number is larger than the top, the top is not among the `k` largest any more. Remove it and add the new number.
- Otherwise, ignore the new number.

The top is the smallest of the `k` largest, so it is the `k`th largest.

**Why not a max heap?** Its top is the largest number. To read the `k`th largest, we would have to remove `k - 1` numbers first.

![A min heap of size k](svgs/ks_logic.svg)

**Example with k = 4 and the numbers 1 to 8:**
- The heap starts with `[1, 2, 3, 4]`, and the top is 1.
- 5 > 1, so the heap becomes `[2, 3, 4, 5]`, and the top is 2.
- 6 > 2, so `[3, 4, 5, 6]`, and the top is 3.
- 7 > 3, so `[4, 5, 6, 7]`, and the top is 4.
- 8 > 4, so `[5, 6, 7, 8]`, and the top is 5. 5 is the 4th largest.
- Then 10 and 11 come, and 5 and 6 are removed. The heap is `[7, 8, 10, 11]`, and 7 is the 4th largest.

### Dry run 1 — Example 1

![Stream dry run on Example 1](svgs/ks_dry1.svg)

### Dry run 2 — Example 2, equal values

![Stream dry run on Example 2](svgs/ks_dry2.svg)

### Dry run 3 — the example with 1 to 8, then 10 and 11

![Stream dry run with the numbers 1 to 8, 10 and 11](svgs/ks_dry3.svg)

### Time and space complexity

- **Constructor:** `O(n log k)`, where `n` is the length of `nums`. Each insert into a heap of at most `k` elements is `O(log k)`.
- **`add(val)`:** `O(log k)`. At most one remove and one insert.
- **Space:** `O(k)`

![Kth largest in a stream edge cases](svgs/ksedge_cases.svg)
