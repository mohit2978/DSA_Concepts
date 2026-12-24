# Rotate a Linked List

(LeetCode 61)

**Problem Statement:**
Given the head of a singly linked list, rotate the list to the right by `k` places.

For each rotation, the last node of the list moves to the front, and this process is repeated `k` times.

---

### Examples

**Example 1:**
* **Input:** `head = [1, 2, 3, 4, 5]`, `k = 2`
* **Output:** `[4, 5, 1, 2, 3]`
* **Explanation:**
    * Rotate 1: `[5, 1, 2, 3, 4]`
    * Rotate 2: `[4, 5, 1, 2, 3]`

**Example 2:**
* **Input:** `head = [0, 1, 2]`, `k = 4`
* **Output:** `[2, 0, 1]`
* **Explanation:**
    * Rotate 1: `[2, 0, 1]`
    * Rotate 2: `[1, 2, 0]`
    * Rotate 3: `[0, 1, 2]`
    * Rotate 4: `[2, 0, 1]`
    * **Note:** Rotating by $k=4$ on a list of length 3 is equivalent to rotating by $k \% 3 = 1$.

---

### Constraints
* $0 \le \text{Number of nodes} \le 10^5$
* $-10^9 \le \text{Node.val} \le 10^9$
* $0 \le k \le 2 \times 10^9$

---
![Rotate question](svgs/ro_question.svg)

---

### Logic

![Where to cut the list](svgs/ro_logic.svg)

Both codes below existed only in C++. They are now Java with the same logic.

Node used:

```java
class ListNode {
    int val;
    ListNode next;
    ListNode() {
        val = 0;
        next = null;
    }
    ListNode(int data1) {
        val = data1;
        next = null;
    }
    ListNode(int data1, ListNode next1) {
        val = data1;
        next = next1;
    }
}
```

## My solution

```java
class Solution {
    ListNode getNthFromEnd(ListNode head, int n) {

        ListNode first=head;
        while(n-- > 0){
            first=first.next;
        }
        ListNode sec=head;

        while(first != null){
            first=first.next;
            sec=sec.next;
        }

        return sec;
    }
    ListNode rotate (ListNode curr,ListNode prev,ListNode head){
        prev.next=null;
        ListNode temp=curr;
        while(temp.next!=null) temp=temp.next;
        temp.next=head;
        head=curr;
        return head;
    }

    public ListNode rotateRight(ListNode head, int k) {
        if(head==null ||head.next==null ||k==0) return head;
        int len=0;
        ListNode temp=head;
        while(temp!=null){
            len++;
            temp=temp.next;
        }
        if(k>len) k=k%len;
        if(k==0) return head;
        ListNode nthfromEnd= getNthFromEnd(head,k);

        ListNode curr=head;
        while(curr.next!=nthfromEnd) curr=curr.next;
        return rotate(nthfromEnd,curr,head);
    }
}
```

> **Bug:** `if(k>len)` must be `if(k>=len)`. For `k == len`, k is not reduced to 0. Then `getNthFromEnd` returns the head, and `while(curr.next!=nthfromEnd)` never finds a node whose next is the head. It walks to `null` and throws a `NullPointerException` (C++: a crash). Larger multiples such as `k = 2 * len` are fine, because they are larger than `len` and are reduced to 0. Example: `head = [1, 2, 3]`, `k = 3`.

![The bug for k equal to the length](svgs/ro_bug.svg)

# Logic Analysis: Rotate Right (The Multi-Pass Approach)

This solution uses a "find and cut" logic. Instead of treating the list as a circle, you find the exact node that needs to become the new head and the node that needs to become the new tail.

---

### 1. Component Breakdown

#### A. `getNthFromEnd(head, n)`
This is the **two-pointer gap** strategy (both pointers move at the same speed, one starts n nodes ahead).
* **The Gap**: You move the `first` pointer `n` steps ahead.
* **The Slide**: You then move `first` and `sec` together. When `first` hits the end (`null`), `sec` is exactly `n` nodes from the end.
* **Result**: This returns the node that will become the **New Head**.

#### B. `rotate(curr, prev, head)`
This is the "Surgery" phase.
* **Cut**: `prev.next = null` cuts the link, creating the **New Tail**.
* **Connect**: It traverses from `curr` to the old tail and connects it to the old `head`.
* **Update**: Returns `curr` as the new starting point of the list.

#### C. `rotateRight(head, k)`
The "Control Tower" logic.
* **Edge Cases**: Handles empty lists, single nodes, or $k=0$ immediately.
* **Length & Modulo**: Finds the length to handle $k > len$ (using $k = k \% len$).
* **Finding the Cut**: Uses `getNthFromEnd` to find the new head, and then uses a `while` loop to find the node right before it (`curr`) to perform the cut.

---

### 2. Dry run ($N = 10$, $k = 13$)

![Dry run, my solution](svgs/ro_dry_mine.svg)

---

### 3. Summary

| Feature | Analysis |
| :--- | :--- |
| **Logic Type** | "Search and Cut" (Multi-Pass) |
| **Time Complexity** | $O(N)$ — You traverse for length, then for the Nth node, then for the node before it, then for the tail. |
| **Space Complexity** | $O(1)$ — Only pointer manipulation, no extra memory. |
| **Strengths** | Very modular; uses the `getNthFromEnd` pattern, a common interview favorite. |
| **Bug** | crashes for `k == len` (see above). |
| **Weaknesses** | Performs multiple passes over the list. The "Circular" method (connecting tail to head first) is slightly more concise. |

---

### 4. Pro-Tip for the Interview
The interviewer might ask: **"Your `rotate` function searches for the tail again. Could you have found the tail earlier?"**
* **Answer**: "Yes! During the first length-calculation pass, I could store the tail pointer. This would save one $O(N)$ traversal inside the `rotate` function."


### Optimal Approach Intuition
1. **Find the Length**: Traverse the list to find its length ($L$) and the tail node.
2. **Handle Large K**: If $k \ge L$, the effective rotations needed are $k \% L$. If $k \% L = 0$, the list remains unchanged.
3. **Make it Circular**: Connect the tail node to the head node to create a circular linked list.
4. **Find the New Tail**: The new tail will be at the $(L - k)^{th}$ node from the start.
5. **Break the Circle**: Set the `next` of the $(L - k)^{th}$ node as the new head and set the $(L - k)^{th}$ node's `next` to `null`.


```java
class Solution {
    public ListNode rotateRight(ListNode head, int k) {
        if (head == null || head.next == null || k == 0) return head;

        // 1. Find length and the ACTUAL tail node
        int len = 1; // Start at 1 because we stop at the last node
        ListNode tail = head;
        while (tail.next != null) {
            len++;
            tail = tail.next;
        }

        // 2. Handle cases where k >= len
        k = k % len;
        if (k == 0) return head;

        // 3. Connect tail to head to make a circle
        tail.next = head;

        // 4. Find the new tail: it's at (len - k) steps from head
        // To get to the new tail, we jump (len - k - 1) times
        // as we can see in my solution: kth from end means (len - k)th from beginning
        int stepsToNewTail = len - k;
        ListNode newTail = head;
        for (int i = 0; i < stepsToNewTail - 1; i++) {
            newTail = newTail.next;
        }

        // 5. Set the new head and break the circle
        ListNode newHead = newTail.next;
        newTail.next = null;

        return newHead;
    }
}
```

![Dry run, optimal](svgs/ro_dry_opt.svg)

### Complexity

| Approach | Time | Space |
| :-- | :-- | :-- |
| My solution | $O(N)$, four walks | $O(1)$ |
| Circle and cut | $O(N)$, two walks | $O(1)$ |

### Edge cases

![Rotate edge cases](svgs/roedge_cases.svg)
