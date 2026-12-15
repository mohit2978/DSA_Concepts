# Heap Implementation

1. Why a heap, and what a heap is
2. The array as a tree
3. `add` with upheapify, `remove` with downheapify
4. Why the height is `log n`
5. Building a heap from an array: `O(n log n)` or `O(n)`
6. Heap sort
7. Practice questions: build a min heap, change a key, implement a min / max heap, min heap to max heap

---

# Part 1. Why a heap?

| Data structure | Search | Insert | Delete | Min / Max |
|---|---|---|---|---|
| Unsorted array | `O(n)` | `O(1)` | `O(n)` | `O(n)` |
| Sorted array | `O(log n)` | `O(n)` | `O(n)` | `O(1)` |
| Linked list | `O(n)` | `O(1)` | `O(n)` | `O(n)` |
| **Heap** | `O(n)` | **`O(log n)`** | **`O(log n)`** for the top | **`O(1)`** |

- **Unsorted array:** insert at the end is `O(1)`. To delete a value, first search it (`O(n)`), then move the last element into its place.
- **Sorted array:** the minimum is at index 0, so it is `O(1)`. But insert and delete must **shift** the elements behind, which is `O(n)`.
- **Linked list:** insert at the head is `O(1)`. Search and delete need a walk through the list.
- **Heap:** the min (or max) is always at the top, and adding or removing the top is `O(log n)`.

> **Correction:** a heap is **not** sorted, so searching for any value is `O(n)`, not `O(log n)`. Deleting is `O(log n)` only for the top element. Use a heap when the minimum or maximum is needed again and again, for example for the kth largest or kth smallest element.

![Why a heap](svgs/hp_why.svg)

## What is a heap?

A **priority queue** is the idea: always give back the element with the highest priority. The usual way to build it is a **heap**. In Java, `PriorityQueue` is a heap inside.

**Rule for coding:** to understand or implement a heap, use an array. To solve problems, use Java's `PriorityQueue`.

A heap has two properties.

### Property 1: complete binary tree

- **Perfect binary tree:** all levels are completely full.
- **Complete binary tree:** all levels are full except possibly the last one, and the last level is filled **from the left**.

A heap is always a complete binary tree. So it can never become long and thin, and its height is always `O(log n)`.

![Complete and perfect binary trees](svgs/hp_cbt.svg)

### Property 2: heap order property

- **Min heap:** every parent is smaller than (or equal to) its children. A smaller value means a higher priority.
- **Max heap:** every parent is larger than (or equal to) its children.
- There is **no rule between the two children**. Either one can be the larger.

So the root always has the highest priority, and `peek()` is `O(1)`.

```
        a
       / \
      b   c
     / \ / \
    d  e f  g
```

`a` has a higher priority than `b` and `c`. `b` has a higher priority than `d` and `e`. `c` has a higher priority than `f` and `g`.

![The heap order property](svgs/hp_order.svg)

---

# Part 2. The array as a tree

The heap is stored in an array, **level by level, from left to right**:

```
Index: 0  1  2  3  4  5  6  7  8
Value: 10 20 30 40 50 60 70 80 90
```

```
                10⁰
              /      \
           20¹        30²
          /   \       /   \
        40³   50⁴   60⁵   70⁶
       /  \
     80⁷  90⁸
```

- Left child of `i`: `2i + 1`
- Right child of `i`: `2i + 2`
- Parent of `i`: `(i - 1) / 2` (integer division)

Filling level by level from left to right keeps the tree complete. A new element always goes to the **end** of the array.

![The array as a tree](svgs/hp_index.svg)

---

# Part 3. add and remove

## add: upheapify

1. Add the new element at the end of the array. The tree stays complete.
2. **upheapify:** as long as the element has a higher priority than its parent, swap it with the parent.

![add and upheapify](svgs/hp_add.svg)

> **Correction of the old dry run:** in `[10, 20, 30, 40, 50, 60, 70, 80, 90]`, the new 5 goes to index 9. Its parent is index `(9 - 1) / 2 = 4`, which holds **50**, not 30. So 5 swaps with 50, then with 20, then with 10. The result is `[5, 10, 30, 40, 20, 60, 70, 80, 90, 50]`.

## remove: downheapify

1. Removing index 0 directly would shift all elements (`O(n)`). So **swap the first and the last element**, and remove the last one in `O(1)`.
2. **downheapify:** the new root breaks the heap order. Swap it with its child of the highest priority, as long as that child has a higher priority.

![remove and downheapify](svgs/hp_remove.svg)

> **Correction of the old dry run:** after `90` moves down to index 3, it still has a child: `80` at index 7. Because 80 < 90, one more swap is needed. The correct result is `[20, 40, 30, 80, 50, 60, 70, 90]`.

## Java code: a min heap with add and remove

```java
public static class PriorityQueue {
    ArrayList<Integer> data;

    public PriorityQueue() {
        data = new ArrayList<>();
    }

    public void swap(int i, int j) {
        int ith = data.get(i);
        int jth = data.get(j);
        data.set(i, jth);
        data.set(j, ith);
    }

    public void upheapify(int i) {
        if (i == 0) return;
        int pari = (i - 1) / 2;
        int pardata = data.get(pari);
        int cdata = data.get(i);
        if (pardata > cdata) {
            swap(i, pari);
            upheapify(pari);
        }
    }

    public void add(int val) {
        if (data.size() == 0) {
            data.add(val);
            return;
        }
        data.add(val);
        upheapify(data.size() - 1);
    }

    public void downheapify(int i) {
        int li = 2 * i + 1;
        int ri = 2 * i + 2;
        int priority = i;
        if (li < data.size() && data.get(li) < data.get(priority))
            priority = li;
        if (ri < data.size() && data.get(ri) < data.get(priority))
            priority = ri;
        if (priority != i) {
            swap(priority, i);
            downheapify(priority);
        }
    }

    public int remove() {
        swap(data.size() - 1, 0);
        int rval = data.remove(data.size() - 1);
        downheapify(0);
        return rval;
    }

    public int peek() {
        if (data.size() == 0) {
            System.out.println("Underflow");
            return -1;
        }
        return data.get(0);
    }

    public int size() {
        return data.size();
    }
}
```

The short form of `add`:

```java
public void add(int val) {
    data.add(val);
    upheapify();
}
```

This short form leaves out the index. In real code the call is `upheapify(data.size() - 1)`.

### Time and space complexity

| Function | Time |
|---|---|
| `peek()`, `size()` | `O(1)` |
| `add()` | `O(1)` to add at the end + `O(log n)` for upheapify = `O(log n)` |
| `remove()` | `O(1)` swap and remove + `O(log n)` for downheapify = `O(log n)` |

- **Space:** `O(n)` for the ArrayList.

![Min heap edge cases](svgs/hpedge_cases.svg)

---

# Part 4. Why the height is log n

Let `H` be the height (a single node has `H = 0`). Every level has twice as many nodes as the level above it:

- Level 0: $2^0 = 1$ node
- Level 1: $2^1 = 2$ nodes
- Level $h$: $2^h$ nodes

In a **perfect** binary tree, the number of nodes is

$$N = 2^0 + 2^1 + \dots + 2^H = 2^{H+1} - 1$$

Solving for $H$:

$$N + 1 = 2^{H+1} \quad\Rightarrow\quad H = \log_2(N + 1) - 1 \approx \log_2 N$$

So 1 000 000 nodes need only about 20 levels. `upheapify` and `downheapify` do at most one swap per level, so `add` and `remove` are `O(log n)`.

![Why the height is log n](svgs/hp_height.svg)

---

# Part 5. Building a heap from an array

## Method 1: top-down, add one element at a time

```java
public MyPriorityQueue(int[] arr) {
    data = new ArrayList<>();
    for (int val : arr) {
        add(val);
    }
}
```

Each `add` may move the new element up to the root. The leaves are the most nodes, and they may travel the longest way:

$$T(n) = 0 \cdot 2^0 + 1 \cdot 2^1 + 2 \cdot 2^2 + \dots + h \cdot 2^h = O(n \log n)$$

![Build a heap top-down](svgs/hb_top.svg)

## Method 2: bottom-up, downheapify from n/2 − 1 to 0

```java
public MyPriorityQueue(int[] arr) {
    data = new ArrayList<>();
    // for(int val: arr){
    //     add(val);
    // }

    // change it to add all values in O(n) instead of O(n log n)
    for (int val : arr) {
        data.add(val);
    }

    for (int i = data.size() / 2 - 1; i >= 0; i--) {
        downheapify(i);
    }
}
```

**Why does it work?**
- The array is already a complete tree. Only the order is wrong.
- The **leaves** are at the indexes `n/2` to `n - 1`. A single node is already a heap, so the leaves need no work.
- The last node with a child is at index `n/2 - 1`. Go from there **backwards** to 0. When `downheapify(i)` runs, both subtrees below `i` are already heaps.
- Starting from the root instead would not work, because the subtrees would not be heaps yet.

![Build a heap bottom-up](svgs/hb_bottom.svg)

**Why is it O(n)?** Most nodes are near the bottom and can move down only a few levels. Only the few nodes at the top can move the full height. With height `h`, there are $2^{h-k}$ nodes that can move down $k$ levels:

$$T(n) = 2^h \cdot 0 + 2^{h-1} \cdot 1 + 2^{h-2} \cdot 2 + \dots + 2^0 \cdot h$$

Multiply by 2 and subtract (shift and subtract):

$$T(n) = 2^h + 2^{h-1} + \dots + 2 - h = 2(2^h - 1) - h = O(n)$$

because $2^h \le n$.

![Why bottom-up is O(n)](svgs/hb_cost.svg)

| Strategy | Loop | Time | Reason |
|---|---|---|---|
| Top-down | `add` for every element | `O(n log n)` | `n` separate inserts |
| Bottom-up | `downheapify` from `n/2 - 1` to `0` | **`O(n)`** | leaves are skipped, most nodes move only a little |

## A general heap class (min or max)

```java
import java.util.ArrayList;

public class heap {
    private ArrayList<Integer> arr;
    private int size = 0;
    private boolean isMax = true;

    private void intialize(boolean isMax) {
        this.arr = new ArrayList<>();
        this.size = 0;
        this.isMax = isMax;
    }

    public heap() {
        intialize(true);
    }

    public heap(int[] arr, boolean isMax) { // O(n)
        intialize(isMax);
        for (int ele : arr)
            this.arr.add(ele);

        for (int i = this.arr.size() - 1; i >= 0; i--) {
            downHeapify(i);
        }

        this.size = arr.length;
    }

    // General Functions.

    public int size() {
        return this.size;
    }

    public boolean isEmpty() {
        return this.size == 0;
    }

    public void add(int data) { // O(logN)
        this.arr.add(data);
        this.size++;
        upheapify(this.size - 1);
    }

    public int remove() { // O(logN)
        int n = this.arr.size();
        int rv = this.arr.get(0);

        swap(0, n - 1);
        this.arr.remove(n - 1);
        this.size--;

        downHeapify(0);
        return rv;
    }

    public int peek() { // O(1)
        return this.arr.get(0);
    }

    private int compareTo(int a,int b){
        if(isMax){
            return this.arr.get(a) - this.arr.get(b);
        }else{
            return this.arr.get(b) - this.arr.get(a);
        }

    }

    private void swap(int i, int j) { // O(1)
        int ei = arr.get(i);
        int ej = arr.get(j);

        arr.set(i, ej);
        arr.set(j, ei);
    }

    private void upheapify(int ci) { // O(logn)
        int pi = (ci - 1) / 2;
        if (pi >= 0 && compareTo(ci,pi) > 0) {
            swap(pi, ci);
            upheapify(pi);
        }
    }

    private void downHeapify(int pi) { // O(logn)
        int maxIdx = pi;
        int lci = 2 * pi + 1;
        int rci = 2 * pi + 2;

        if (lci < this.arr.size() && compareTo(lci,maxIdx) > 0)
            maxIdx = lci;
        if (rci < this.arr.size() && compareTo(rci,maxIdx) > 0)
            maxIdx = rci;

        if (maxIdx != pi) {
            swap(maxIdx, pi);
            downHeapify(maxIdx);
        }
    }

}
```

**Notes on this class:**
- The constructor starts the loop at `size - 1`. This is correct, but the loop over the leaves does nothing. Starting at `size / 2 - 1` is enough.
- `remove()` and `peek()` on an empty heap throw an exception.
- `compareTo` subtracts two values. This can overflow for very large or very small values. For example, after adding `Integer.MIN_VALUE` and `5` to the max heap, `peek()` returned `-2147483648`. `Integer.compare(a, b)` is always safe.

![Build heap edge cases](svgs/hbedge_cases.svg)

---

# Part 6. Heap sort

### Java code

```java
public class HeapSort {
    // isMax = true  → max heap → ascending order
    // isMax = false → min heap → descending order
    static boolean compareTo(int a, int b, boolean isMax) {
        if (isMax)
            return a > b;
        else
            return a < b;
    }

    static void downheapify(int pi, int[] arr, int li, boolean isMax) {
        int targetIdx = pi;
        int lci = 2 * pi + 1;
        int rci = 2 * pi + 2;

        if (lci <= li && compareTo(arr[lci], arr[targetIdx], isMax))
            targetIdx = lci;
        if (rci <= li && compareTo(arr[rci], arr[targetIdx], isMax))
            targetIdx = rci;

        if (pi != targetIdx) {
            int temp = arr[pi];
            arr[pi] = arr[targetIdx];
            arr[targetIdx] = temp;
            downheapify(targetIdx, arr, li, isMax);
        }
    }

    static void heapSort(int[] arr, boolean isMax) {
        int n = arr.length;

        // 1. build the heap: from the last non-leaf node (n/2 - 1) up to the root
        for (int i = n / 2 - 1; i >= 0; i--) {
            downheapify(i, arr, n - 1, isMax);
        }

        // 2. extraction: move the root to the end, shrink the heap, repair it
        int li = n - 1;
        while (li >= 0) {
            int temp = arr[0];
            arr[0] = arr[li];
            arr[li] = temp;
            li--;
            downheapify(0, arr, li, isMax);
        }
    }

    public static void main(String[] args) {
        int[] arr = {10, 20, 30, -2, -3, -4, 5, 6, 7, 8, 9, 22, 11, 13};
        heapSort(arr, true);                              // ascending
        System.out.println(java.util.Arrays.toString(arr));
    }
}
```

### The logic

1. **Build** a heap bottom-up in `O(n)`.
2. **Extraction:** swap the root with the last element of the heap. This element is now **locked** at its final place. Make the heap one smaller (`li--`), and repair it with `downheapify(0)`. Repeat.

| Heap type | Moved to the back | Final order |
|---|---|---|
| Max heap (`isMax = true`) | the largest | ascending |
| Min heap (`isMax = false`) | the smallest | descending |

> **Correction:** the old text said "assume a min heap", but the code uses `isMax = true`, a **max** heap, and sorts in ascending order.

**The locking effect** on `[30, 20, 10]`:
1. Swap 30 and 10: `[10, 20, | 30]`. 30 is locked.
2. Downheapify 10: `[20, 10, | 30]`.
3. Swap 20 and 10: `[10, | 20, 30]`. 20 is locked.
4. Result: `[10, 20, 30]`.

A heap is only partly ordered. To get a fully sorted array, the largest element is swapped to the end again and again, and the rest is made a heap again.

### Dry run

![Heap sort dry run](svgs/hs_dry.svg)

### Time and space complexity

- **Time:** `O(n)` to build + `n` extractions × `O(log n)` = `O(n log n)`
- **Space:** `O(log n)` for the recursion of `downheapify`. No second array is needed.
- Heap sort is **not stable**: equal values can change their order.

![Heap sort edge cases](svgs/hsedge_cases.svg)

---

# Part 7. Practice questions

## Q1. Build a min heap

### Problem description

Given an array of `n` integers, rearrange it **in place** so that it becomes a **min heap**.

### Constraints

- `1 <= nums.length <= 10^5`
- `-10^5 <= nums[i] <= 10^5`

### Examples

- **Example 1:** `nums = [4, 10, 3, 5, 1]` → `[1, 4, 3, 5, 10]`
- **Example 2:** `nums = [9, 7, 5, 3, 1, 8, 6]` → `[1, 3, 5, 9, 7, 8, 6]`

Other correct min heaps are also accepted.

### Java code

```java
class Solution {
    // true if a must be above b
    private boolean compareTo(int a, int b, boolean isMax) {
        if (isMax)
            return a > b;
        else
            return a < b;
    }

    private void downheapify(int pi, int[] arr, int li, boolean isMax) {
        int targetIdx = pi;
        int lci = 2 * pi + 1;
        int rci = 2 * pi + 2;

        if (lci <= li && compareTo(arr[lci], arr[targetIdx], isMax))
            targetIdx = lci;
        if (rci <= li && compareTo(arr[rci], arr[targetIdx], isMax))
            targetIdx = rci;

        if (pi != targetIdx) {
            int temp = arr[pi];
            arr[pi] = arr[targetIdx];
            arr[targetIdx] = temp;
            downheapify(targetIdx, arr, li, isMax);
        }
    }

    public void buildMinHeap(int[] nums) {
        int n = nums.length;
        for (int i = n / 2 - 1; i >= 0; i--) {
            downheapify(i, nums, n - 1, false);
        }
    }
}
```

### The logic

Bottom-up, as in Part 5: `downheapify` from `n/2 - 1` down to `0`. With `isMax = false`, `compareTo` asks "is it smaller?".

The dry run of Example 2 is the bottom-up SVG in Part 5.

### Time and space complexity

- **Time:** `O(n)`
- **Space:** `O(log n)` for the recursion

## Q2. Heapify: change a value in a min heap

### Problem description

Given an array `nums` that is a **min heap**, an index `ind` and a value `val`, set `nums[ind] = val` and rearrange the array so that it is a min heap again.

### Constraints

- `1 <= nums.length <= 10^5`
- `0 <= ind < nums.length`
- `-10^5 <= nums[i], val <= 10^5`

### Examples

- **Example 1:** `nums = [1, 4, 5, 5, 7, 6], ind = 5, val = 2` → `[1, 4, 2, 5, 7, 5]`
- **Example 2:** `nums = [1, 4, 5, 5, 7, 6], ind = 0, val = 8` → `[4, 5, 5, 8, 7, 6]`

### Java code

```java
class Solution {
    private void swap(int[] arr, int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }

    private void upheapify(int idx, int[] arr) {
        int pidx = (idx - 1) / 2;
        if (pidx >= 0 && arr[pidx] > arr[idx]) {
            swap(arr, pidx, idx);
            upheapify(pidx, arr);
        }
    }

    private void downheapify(int idx, int[] arr) {
        int n = arr.length;
        int residx = idx;
        int lidx = 2 * idx + 1;
        int ridx = 2 * idx + 2;
        if (lidx < n && arr[residx] > arr[lidx]) {
            residx = lidx;
        }
        if (ridx < n && arr[residx] > arr[ridx]) {
            residx = ridx;
        }
        if (residx != idx) {
            swap(arr, residx, idx);
            downheapify(residx, arr);
        }
    }

    public void heapify(int[] nums, int ind, int val) {
        int oldVal = nums[ind];
        nums[ind] = val;
        if (oldVal > nums[ind]) upheapify(ind, nums);   // smaller now → move up
        else downheapify(ind, nums);                     // larger now  → move down
    }
}
```

### The logic

In a min heap:
- The new value is **smaller** than the old one, so it can only move **up**: use `upheapify`.
- The new value is **larger** than the old one, so it can only move **down**: use `downheapify`.

Only one direction is ever needed.

![changeKey: up or down](svgs/hc_dry.svg)

### Time and space complexity

- **Time:** `O(log n)`
- **Space:** `O(log n)` for the recursion

![changeKey edge cases](svgs/hcedge_cases.svg)

## Q3. Implement a min heap

### Problem description

Implement a min heap with these functions:
- `initializeHeap()`: start with an empty heap.
- `insert(key)`: add `key`.
- `changeKey(index, new_val)`: set the value at `index` to `new_val`.
- `extractMin()`: remove the minimum.
- `isEmpty()`: `true` if the heap is empty.
- `getMin()`: return the minimum.
- `heapSize()`: return the number of elements.

### Example

`insert(5), insert(3), insert(8), insert(1), getMin(), extractMin(), changeKey(1, 0), getMin(), heapSize()` → `getMin()` returns 1, the second `getMin()` returns 0, and `heapSize()` returns 3.

### Java code

```java
class Solution {
    private ArrayList<Integer> heap = new ArrayList<>();

    private void swap(int i, int j) {
        int temp = heap.get(i);
        heap.set(i, heap.get(j));
        heap.set(j, temp);
    }

    private void upheapify(int idx) {
        int pidx = (idx - 1) / 2;
        if (pidx >= 0 && heap.get(pidx) > heap.get(idx)) {
            swap(pidx, idx);
            upheapify(pidx);
        }
    }

    private void downheapify(int idx) {
        int n = heap.size();
        int residx = idx;
        int lidx = 2 * idx + 1;
        int ridx = 2 * idx + 2;
        if (lidx < n && heap.get(residx) > heap.get(lidx)) {
            residx = lidx;
        }
        if (ridx < n && heap.get(residx) > heap.get(ridx)) {
            residx = ridx;
        }
        if (residx != idx) {
            swap(residx, idx);
            downheapify(residx);
        }
    }

    private void heapify(int ind, int val) {
        int oldVal = heap.get(ind);
        heap.set(ind, val);
        if (oldVal > heap.get(ind)) upheapify(ind);
        else downheapify(ind);
    }

    private void add(int val) {
        heap.add(val);
        upheapify(heapSize() - 1);
    }

    private void remove() {
        if (heapSize() == 0) return;
        if (heapSize() == 1) {
            heap.remove(heap.size() - 1);
            return;
        }
        int idx = heapSize() - 1;
        swap(0, idx);
        heap.remove(heap.size() - 1);
        downheapify(0);
    }

    public void initializeHeap() {
    }

    public void insert(int key) {
        add(key);
    }

    public void changeKey(int index, int new_val) {
        heapify(index, new_val);
    }

    public void extractMin() {
        remove();
    }

    public boolean isEmpty() {
        return heap.size() == 0;
    }

    public int getMin() {
        if (isEmpty() == true) return -(100000 + 1);
        return heap.get(0);
    }

    public int heapSize() {
        return heap.size();
    }
}
```

### The logic

The same `upheapify` and `downheapify` as in Part 3, and `changeKey` as in Q2. `getMin()` on an empty heap returns `-(10^5 + 1)`, a value that cannot be in the heap.

![Implement a min heap: a sequence of calls](svgs/hc_impl.svg)

### Time and space complexity

| Function | Time |
|---|---|
| `getMin`, `isEmpty`, `heapSize`, `initializeHeap` | `O(1)` |
| `insert`, `extractMin`, `changeKey` | `O(log n)` |

- **Space:** `O(n)`

## Q4. Implement a max heap

The same as Q3, but with `extractMax()` and `getMax()`. Every comparison is the other way round: a parent must be **larger** than its children, a **larger** new value moves up in `changeKey`, and a smaller one moves down.

### Java code

```java
class Solution {
    private ArrayList<Integer> heap = new ArrayList<>();

    private void swap(int i, int j) {
        int temp = heap.get(i);
        heap.set(i, heap.get(j));
        heap.set(j, temp);
    }

    private void upheapify(int idx) {
        int pidx = (idx - 1) / 2;
        if (pidx >= 0 && heap.get(pidx) < heap.get(idx)) {
            swap(pidx, idx);
            upheapify(pidx);
        }
    }

    private void downheapify(int idx) {
        int n = heap.size();
        int residx = idx;
        int lidx = 2 * idx + 1;
        int ridx = 2 * idx + 2;
        if (lidx < n && heap.get(residx) < heap.get(lidx)) {
            residx = lidx;
        }
        if (ridx < n && heap.get(residx) < heap.get(ridx)) {
            residx = ridx;
        }
        if (residx != idx) {
            swap(residx, idx);
            downheapify(residx);
        }
    }

    private void heapify(int ind, int val) {
        int oldVal = heap.get(ind);
        heap.set(ind, val);
        if (oldVal < heap.get(ind)) upheapify(ind);
        else downheapify(ind);
    }

    private void add(int val) {
        heap.add(val);
        upheapify(heapSize() - 1);
    }

    private void remove() {
        if (heapSize() == 0) return;
        if (heapSize() == 1) {
            heap.remove(heap.size() - 1);
            return;
        }
        int idx = heapSize() - 1;
        swap(0, idx);
        heap.remove(heap.size() - 1);
        downheapify(0);
    }

    public void initializeHeap() {
    }

    public void insert(int key) {
        add(key);
    }

    public void changeKey(int index, int new_val) {
        heapify(index, new_val);
    }

    public void extractMax() {
        remove();
    }

    public boolean isEmpty() {
        return heap.size() == 0;
    }

    public int getMax() {
        if (isEmpty() == true) return -(100000 + 1);
        return heap.get(0);
    }

    public int heapSize() {
        return heap.size();
    }
}
```

### Time and space complexity

The same as Q3.

## Q5. Convert a min heap into a max heap

### Problem description

Given an array of `n` integers that is a **min heap**, rearrange it so that it becomes a **max heap**. In a max heap, every node is greater than or equal to its children. The root is at index 0, and the children of index `i` are at `2i + 1` and `2i + 2`.

### Constraints

- `1 <= arr.length <= 10^5`
- `1 <= arr[i] <= 10^6`

### Examples

- **Example 1:** `arr = [4, 10, 3, 5, 1]` → `[10, 5, 3, 4, 1]`. This input is not a min heap, but the code works for **any** array.
- **Example 2:** `arr = [1, 3, 5, 4, 6, 13, 10, 9, 8, 15, 17]` → `[17, 15, 13, 9, 6, 5, 10, 4, 8, 3, 1]`

> In the old file, this description and these examples were written under the "Heapify" question. They belong to this question: the code here produces exactly these outputs.

### Java code

```java
class Solution {
    private void downheapify(int idx, int[] heap) {
        int n = heap.length;
        int residx = idx;
        int lidx = 2 * idx + 1;
        int ridx = 2 * idx + 2;
        if (lidx < n && heap[residx] < heap[lidx]) {
            residx = lidx;
        }
        if (ridx < n && heap[residx] < heap[ridx]) {
            residx = ridx;
        }
        if (residx != idx) {
            int temp = heap[residx];
            heap[residx] = heap[idx];
            heap[idx] = temp;
            downheapify(residx, heap);
        }
    }

    public int[] minToMaxHeap(int[] nums) {
        int n = nums.length;
        for (int i = n / 2 - 1; i >= 0; i--) {
            downheapify(i, nums);
        }
        return nums;
    }
}
```

### The logic

The min heap order does not help for a max heap. So simply **build a max heap bottom-up**: `downheapify` from `n/2 - 1` down to 0, always swapping with the **larger** child.

![Min heap to max heap](svgs/hm_dry.svg)

### Time and space complexity

- **Time:** `O(n)`
- **Space:** `O(log n)` for the recursion

![Min heap to max heap edge cases](svgs/hmedge_cases.svg)
