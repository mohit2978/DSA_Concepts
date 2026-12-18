# PriorityQueue (heap)

A `PriorityQueue` is a queue in which not the oldest element leaves first, but the one with the **highest priority**. By default a Java `PriorityQueue` is a **min-heap**: the smallest element has the highest priority.

| Operation | Meaning | Time |
|---|---|---|
| `add(x)` | insert an element | O(log n) |
| `peek()` | return the element with the highest priority, without removing it | O(1) |
| `remove()` | remove and return that element | O(log n) |
| `size()` | number of elements | O(1) |

![What a PriorityQueue does](svgs/pq_intro.svg)

## Basic demo

```java
import java.util.*;
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        PriorityQueue<Integer> pq = new PriorityQueue<>();
        pq.add(20);
        pq.add(40);
        pq.add(33);
        pq.add(57);
        pq.add(10);
        pq.add(67);

        System.out.println(pq.peek()); // 10 is o/p
    }
}
```

`pq.remove()` would now remove `10`. A second `pq.remove()` removes `20`, because after each removal the new minimum has the highest priority.

## How it works inside

The elements form a binary tree that is filled level by level, stored in an array: the children of index `i` are `2i + 1` and `2i + 2`, its parent is `(i - 1) / 2`. The only rule of a min-heap is: **every parent is smaller than or equal to its children**. So the minimum is always at the root, which makes `peek()` O(1).

**`add`**: put the new element in the next free place and swap it with its parent as long as it is smaller (sift up).

![How add works](svgs/pq_add.svg)

**`remove`**: the root leaves, the last element takes its place and is swapped with its **smaller child** as long as that child is smaller (sift down).

![How remove works](svgs/pq_remove.svg)

Both walk along one path of the tree, and a tree with n elements filled level by level has height about log n: O(log n).

> Only the root is guaranteed to be the minimum. The rest is **not** sorted: printing a `PriorityQueue` or looping over it with for-each does not give sorted order.

## Sort an array using a PriorityQueue

With an empty `pq`:

```java
int[] arr = {10, 57, 33, 44, 56, 11, 98};
for (int val : arr) {
    pq.add(val);      // n insertions, each O(log n) -> O(n log n)
}

while (pq.size() > 0) {
    System.out.println(pq.peek());
    pq.remove();       // n removals, each O(log n) -> O(n log n)
}
```

`n log n` (insertions) + `n log n` (removals) = `2n log n`, so this sorts the array in **O(n log n)** time, with O(n) extra space.

![Sorting with a PriorityQueue](svgs/pq_sort.svg)

## Making a max-heap

```java
PriorityQueue<Integer> pq = new PriorityQueue<>(Collections.reverseOrder());
```

Priority is decided by rank: by default the **smaller** value has the higher rank. `Collections.reverseOrder()` flips this, so the **maximum** element comes first: a max-heap.

![Min-heap and max-heap](svgs/pq_minmax.svg)

> A comparator such as `(a, b) -> b - a` does the same, but `b - a` can overflow for large values. `Collections.reverseOrder()` or `(a, b) -> Integer.compare(b, a)` is safe.

### Edge cases

![PriorityQueue edge cases](svgs/pqedge_cases.svg)

---

# Q. K Largest Elements / Kth Largest Element in an Array (LeetCode 215)

Given an array `arr` of `n` integers and a number `k`, print the `k` largest elements.

**LeetCode 215:** given an integer array `nums` and an integer `k`, return the **k-th largest** element in the array. It is the k-th largest element in the sorted order, not the k-th distinct element.

#### Constraints
- `1 <= k <= n <= 10^5`
- `-10^4 <= arr[i] <= 10^4`

#### Examples
```text
K largest elements:
Input:  arr = [10, 19, 3, 74, 86, 57, 24, 5, 11], k = 3      Output: 86, 74, 57

LeetCode 215:
Input:  nums = [3,2,1,5,6,4], k = 2                          Output: 5
Input:  nums = [3,2,3,1,2,4,5,5,6], k = 4                    Output: 4
```

![K largest elements question](svgs/kl_question.svg)

## Naive approach: max-heap of all elements

Put all `n` elements into a max-heap and remove `k` times.

- Time: O(n log n) to fill the heap + O(k log n) for the removals
- Space: O(n)

Code (added):

```java
public static void kLargest(int[] arr, int k) {
    PriorityQueue<Integer> pq = new PriorityQueue<>(Collections.reverseOrder());
    for (int val : arr) {
        pq.add(val);                       // n log n
    }
    for (int i = 0; i < k; i++) {
        System.out.print(pq.remove() + " ");   // k log n
    }
}
```

![Naive approach](svgs/kl_naive.svg)

We want something better: **O(n log k)** time and **O(k)** space. For that the priority queue must never hold more than `k` elements.

## Optimized approach: min-heap of size k

Keep a **min-heap with the k largest elements seen so far**. The smallest of those `k` is on top, and it is the only one a new element has to beat:
- new element > `peek()`: remove the minimum and add the new element;
- otherwise: skip it, there are already `k` elements that are at least as large.

In short: throw the small ones out, keep collecting the bigger ones.

![Why a min-heap for the largest elements](svgs/kl_logic.svg)

### Code

```java
import java.io.*;
import java.util.*;

public class Main {
    public static void main(String[] args) throws Exception {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int n = Integer.parseInt(br.readLine());
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = Integer.parseInt(br.readLine());
        }

        int k = Integer.parseInt(br.readLine());

        PriorityQueue<Integer> pq = new PriorityQueue<>();
        for (int i = 0; i < k; i++) {
            pq.add(arr[i]);              // k log k
        }
        for (int i = k; i < arr.length; i++) {
            int val = pq.peek();
            if (val < arr[i]) {
                pq.remove();
                pq.add(arr[i]);
            }
        }                                  // (n-k) log k
        while (pq.size() > 0) {
            System.out.println(pq.peek());
            pq.remove();                   // k log k
        }
    }
}
```

`k log k` (fill) + `(n-k) log k` (scan) + `k log k` (print) = `(n+k) log k`. Since `k <= n`, this is **O(n log k)**. Space: O(k).

### Dry run (animated)

`arr = [10, 19, 3, 74, 86, 57, 24, 5, 11]`, `k = 3`

![Dry run, k = 3](svgs/kl_dry.svg)

This code prints the elements in **increasing** order: 57, 74, 86.

## Variant: output in decreasing order

If the output must go from the largest to the smallest, put the removed elements into an `ArrayList` and print it from the end to the front:

```java
public static void solve(int n, int[] arr, int k) {
    PriorityQueue<Integer> pq = new PriorityQueue<>();
    for (int i = 0; i < k; i++) {
        pq.add(arr[i]);
    }
    for (int i = k; i < arr.length; i++) {
        int val = pq.peek();
        if (val < arr[i]) {
            pq.remove();
            pq.add(arr[i]);
        }
    }
    ArrayList<Integer> al = new ArrayList<>();
    while (pq.size() > 0) {
        al.add(pq.peek());
        pq.remove();
    }
    for (int i = al.size() - 1; i >= 0; i--) {
        System.out.print(al.get(i) + " ");
    }
}
```

![Printing in decreasing order](svgs/kl_order.svg)

## LeetCode 215: accepted solution

The k-th largest element is the smallest of the k largest ones, so it is simply `pq.peek()` at the end.

```java
class Solution {
    public int findKthLargest(int[] arr, int k) {
        PriorityQueue<Integer> pq = new PriorityQueue<>();
        for (int i = 0; i < k; i++) {
            pq.add(arr[i]);
        }
        for (int i = k; i < arr.length; i++) {
            int val = pq.peek();
            if (val < arr[i]) {
                pq.remove();
                pq.add(arr[i]);
            }
        }
        return pq.peek();
    }
}
```

### Dry run (animated)

`nums = [3,2,3,1,2,4,5,5,6]`, `k = 4` → 4

![Dry run with duplicates](svgs/kl_dry_dup.svg)

## Comparison

| Approach | Time | Extra space |
|---|---|---|
| Sort the array | O(n log n) | depends on the sort |
| Max-heap of all elements | O(n log n + k log n) | O(n) |
| **Min-heap of size k** | O(n log k) | O(k) |
| Quick select (only the k-th largest) | O(n) on average, O(n²) in the worst case | O(1) when written with a loop |

Because `k <= n`, O(n log k) is never worse than O(n log n), and much better when `k` is small.

### Edge cases

![K largest edge cases](svgs/kledge_cases.svg)

---

> Tested: all solutions match sorting on 2000 random arrays, and the heap trees in the pictures match the real `java.util.PriorityQueue`.
