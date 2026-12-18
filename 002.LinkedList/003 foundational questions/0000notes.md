# Question 1: Middle of the Linked List (LeetCode 876) `[Easy]`

> **Companies:** Amazon (5), Apple (4), Adobe (4), Google (3), Microsoft (2), Facebook (2)  
> 📌 **Key Rule:** *Here we need the **2nd middle** for Even-length Linked Lists.*

#### Problem Statement
Given the `head` of a singly linked list, return the **middle node** of the linked list.

If the linked list has an **even number of nodes**, return the **second middle node**.

---

#### Examples

**Example 1 (Odd Length):**
```text
Input:  head = [1, 2, 3, 4, 5]
Output: [3, 4, 5]
Explanation: The list has 5 nodes (odd), so the single middle node is node 3 with value 3.
```

**Example 2 (Even Length — 2nd Middle):**
```text
Input:  head = [1, 2, 3, 4, 5, 6]
Output: [4, 5, 6]
Explanation: Since the list has 6 nodes (even), there are two middle nodes (3 and 4). We return the 2nd middle node (node 4).
```

---

#### Constraints:
* The number of nodes in the list is in the range `[1, 100]`.
* `1 <= Node.val <= 100`

#### The question (animated)

![Middle question](svgs/mid_question.svg)

---

#### 💡 Why two pointers find the middle

`slow` moves 1 node per step and `fast` moves 2. Both walk for the same time, and distance = speed × time, so when `fast` has covered the whole list, `slow` has covered exactly half of it.

![Why slow ends in the middle](svgs/mid_logic.svg)

**1st middle or 2nd middle?** Only the loop condition decides (for odd lengths both give the same node):

| Wanted | Loop condition | Used in |
|---|---|---|
| 2nd middle | `fast != null && fast.next != null` | this question, delete the middle node |
| 1st middle | `fast.next != null && fast.next.next != null` | palindrome, reorder list, sort list |

The order of the two checks matters: `fast != null` must come first, because `fast.next` on a null pointer throws a `NullPointerException`.

![1st middle or 2nd middle](svgs/mid_conditions.svg)

---

#### Java code
```java
class Solution {
    public ListNode middleNode(ListNode head) {
        if (head == null || head.next == null) return head;
        ListNode slow = head;
        ListNode fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        return slow;
    }
}
```

#### Dry run (animated)

Odd length, `[4,8,15,16,23,42,7,9,31]` (n = 9): returns 23.

![Dry run, odd length](svgs/mid_dry_odd.svg)

Even length, `[4,8,15,16,23,42,7,9,31,5]` (n = 10): returns 42, the 2nd middle.

![Dry run, even length](svgs/mid_dry_even.svg)

> **Complexity:**
> - **Time Complexity:** $O(N)$ ($N/2$ steps)
> - **Space Complexity:** $O(1)$

#### Edge cases

![Middle edge cases](svgs/midedge_cases.svg)

---

# Question 2: Delete the Middle Node of a Linked List (LeetCode 2095) `[Medium]`

> 📌 **Core Pattern:** **Two-Pointer (Slow & Fast)** + **Tracking `prev` / Dummy Node**

#### Problem Statement
You are given the `head` of a linked list. Delete the **middle node**, and return the `head` of the modified linked list.

The **middle node** of a linked list of size $n$ is the $\lfloor n / 2 \rfloor$-th node from the start using **0-based indexing**, where $\lfloor x \rfloor$ denotes the largest integer less than or equal to $x$.
- For $n = 1, 2, 3, 4, 5$, the middle nodes are index $0, 1, 1, 2, 2$ respectively.

#### Constraints
- The number of nodes in the list is in the range `[1, 10^5]`.
- `1 <= Node.val <= 10^5`

#### Examples
```text
Input:  head = [1,3,4,7,1,2,6]    Output: [1,3,4,1,2,6]
Input:  head = [1,2,3,4]          Output: [1,2,4]
Input:  head = [2,1]              Output: [2]
```

#### The question (animated)

![Delete middle question](svgs/del_question.svg)

---

#### 💡 Core Intuition & Edge Cases
1. **Edge Case:** If the list has only 1 node ($n = 1$), deleting the middle node results in an empty list (`return null`).
2. **2nd Middle Target:** For even lengths (e.g., $n = 4$), we delete index $\lfloor 4/2 \rfloor = 2$ (the 3rd node). This matches the **2nd Middle** fast-slow condition:
   ```java
   while (fast != null && fast.next != null)
   ```
3. **Pointer Relinking:** We keep a `prev` pointer one step behind `slow`. When `fast` reaches the end, `prev.next = slow.next;` unlinks `slow`.

---

![Why we need prev](svgs/del_logic.svg)

---

#### Java code
```java
class Solution {
    public ListNode deleteMiddle(ListNode head) {
        if (head == null || head.next == null) return null;
        
        ListNode slow = head;
        ListNode fast = head;
        ListNode prev = null;
        
        while (fast != null && fast.next != null) {
            prev = slow;
            slow = slow.next;
            fast = fast.next.next;
        }
        
        // Unlink the middle node
        prev.next = slow.next;
        return head;
    }
}
```

#### Dry run (animated)

`[5,9,2,8,6,3,7,1,4,11]` (n = 10): index 5 (value 3) is removed.

![Dry run](svgs/del_dry.svg)

> **Complexity:**
> - **Time Complexity:** $O(N)$ single pass
> - **Space Complexity:** $O(1)$ in-place deletion

#### Edge cases

![Delete middle edge cases](svgs/deledge_cases.svg)

---

### 📌 Key Recap: Default Middle Condition for Multi-Step LL Problems
> In most multi-step problems (e.g., **Palindrome Linked List**, **Sort List / Merge Sort**, **Reorder List**), we need the **1st Middle** of Even-length lists:
> ```java
> while (fast.next != null && fast.next.next != null)
> ```

---

# Question 3: Reverse Linked List (LeetCode 206) `[Easy]`

> 📌 **Core Pattern:** **Three Pointers** (`prev`, `curr`, `storage`)

#### Problem Statement
Given the `head` of a singly linked list, reverse the list, and return the reversed list.

#### Constraints
- The number of nodes in the list is in the range `[0, 5000]`.
- `-5000 <= Node.val <= 5000`

#### Examples
```text
Input:  head = [1,2,3,4,5]    Output: [5,4,3,2,1]
Input:  head = [1,2]          Output: [2,1]
Input:  head = []             Output: []
```

#### The question (animated)

![Reverse question](svgs/rev_question.svg)

---

### 💡 Core Intuition & Why 3 Pointers Are Required
To reverse a singly linked list in-place ($O(N)$ time, $O(1)$ auxiliary space), we must reorient every `curr.next` pointer backwards.

#### The 3-Pointer Roles:
1. `prev` (`null` initially): Points to the previous node (becomes the target for `curr.next`).
2. `curr` (`head` initially): The node currently having its link inverted.
3. `storage` / `next`: **Temporary anchor** to hold the remaining list so it isn't lost when `curr.next` is severed.

#### The 4-Step Loop Mechanics:
```java
while (curr != null) {
    ListNode storage = curr.next; // 1. Save next node (prevent losing rest of LL)
    curr.next = prev;              // 2. Reverse current pointer backwards
    prev = curr;                    // 3. Move prev forward to curr
    curr = storage;                 // 4. Move curr forward to saved next node
}
return prev;                        // prev is the new head!
```

---

![The 4 steps and why 3 pointers](svgs/rev_logic.svg)

---

#### Java code
```java
class Solution {
    public ListNode reverseList(ListNode head) {
        ListNode prev = null;
        ListNode curr = head;
        
        while (curr != null) {
            ListNode storage = curr.next; // backup
            curr.next = prev;             // reverse link
            prev = curr;                  // move prev
            curr = storage;               // move curr
        }
        
        return prev;
    }
}
```

#### Dry run (animated)

`[3,8,1,9,4,7,2,6]` → `[6,2,7,4,9,1,8,3]`

![Dry run](svgs/rev_dry.svg)

> **Complexity:**
> - **Time Complexity:** $O(N)$ single pass
> - **Space Complexity:** $O(1)$ in-place reversal

#### Edge cases

![Reverse edge cases](svgs/revedge_cases.svg)

---

# Question 4: Merge Two Sorted Lists (LeetCode 21) `[Easy]`

> 📌 **Core Pattern:** **Dummy Node Pattern** + **In-Place Two-Pointer Splicing**

#### Problem Statement
You are given the heads of two sorted linked lists `list1` and `list2`. Merge the two lists into one **sorted** list by splicing together the nodes of the first two lists. Return the *head of the merged linked list*.

#### Constraints
- The number of nodes in both lists is in the range `[0, 50]`.
- `-100 <= Node.val <= 100`
- Both `list1` and `list2` are sorted in non-decreasing order.

#### Examples
```text
Input:  list1 = [1,2,4], list2 = [1,3,4]    Output: [1,1,2,3,4,4]
Input:  list1 = [], list2 = []              Output: []
Input:  list1 = [], list2 = [0]             Output: [0]
```

#### The question (animated)

![Merge question](svgs/mrg_question.svg)

---

#### 💡 Core Intuitions:
1. **The Dummy Node Pattern (`ListNode dummy = new ListNode(-1)`):**
   - In problems where we don't know beforehand which list will provide the **first node (Head)**, we create a temporary `dummy` node.
   - We maintain a moving pointer `prev = dummy` to stitch the nodes in sorted order.
   - At the end, `dummy.next` points directly to the real merged head!
2. **$O(1)$ Remainder Splicing:**
   - When one list runs out (`c1 == null` or `c2 == null`), we do not need a loop to copy the rest.
   - Since both lists are already sorted, we simply attach the entire remaining non-null list in $O(1)$:
     ```java
     prev.next = (c1 != null) ? c1 : c2;
     ```

---

![Why a dummy node](svgs/mrg_logic.svg)

---

#### Java code
```java
class Solution {
    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
        if (list1 == null || list2 == null) {
            return (list1 != null) ? list1 : list2;
        }

        ListNode dummy = new ListNode(-1);
        ListNode prev = dummy;

        ListNode c1 = list1;
        ListNode c2 = list2;

        while (c1 != null && c2 != null) {
            if (c1.val <= c2.val) {
                prev.next = c1;
                c1 = c1.next;
            } else {
                prev.next = c2;
                c2 = c2.next;
            }
            prev = prev.next;
        }

        prev.next = (c1 != null) ? c1 : c2;

        return dummy.next;
    }
}
```

#### Dry run (animated)

`list1 = [1,4,4,9,12,20]`, `list2 = [2,4,7,10,11]` → `[1,2,4,4,4,7,9,10,11,12,20]`

![Dry run](svgs/mrg_dry.svg)

> **Complexity:**
> - **Time Complexity:** $O(N + M)$ single pass over both lists
> - **Space Complexity:** $O(1)$ in-place node relinking (optimal)

#### Edge cases

![Merge edge cases](svgs/mrgedge_cases.svg)

---

# Question 5: Palindrome Linked List (LeetCode 234) `[Easy / Medium Pattern]`

> 📌 **Core Pattern:** **1st Mid** ➔ **Reverse 2nd Half** ➔ **Simultaneous Compare** ➔ **Restore Original List**

#### Problem Statement
Given the `head` of a singly linked list, return `true` if it is a palindrome or `false` otherwise.

#### Constraints
- The number of nodes in the list is in the range `[1, 10^5]`.
- `0 <= Node.val <= 9`

**Examples:**
- Input: `head = [1, 2, 2, 1]` $\to$ Output: `true`
- Input: `head = [1, 2, 3, 2, 1]` $\to$ Output: `true`
- Input: `head = [1, 2]` $\to$ Output: `false`

#### The question (animated)

![Palindrome question](svgs/pal_question.svg)

---

#### 💡 Why Do We Reverse the 2nd Half?
In arrays or strings, we can check for a palindrome using two pointers starting from `start = 0` and `end = n - 1` moving inward (`start++`, `end--`). 
However, in a singly linked list, **we cannot traverse backwards from the end**. 

To overcome this limitation in $O(1)$ space:
1. Find the **1st Middle** node using `while(fast.next != null && fast.next.next != null)`.
2. Disconnect and **reverse the 2nd half** starting at `mid.next`.
3. Compare the 1st half (`head`) and the reversed 2nd half (`nhead`) node-by-node.
4. **Restore the original list** before returning to maintain good engineering practice (zero side-effects).

---

![Why we reverse the second half](svgs/pal_logic.svg)

---

#### Java code
```java
class Solution {
    private ListNode midNode(ListNode head) {
        if (head == null || head.next == null) return head;
        ListNode slow = head;
        ListNode fast = head;
        while (fast.next != null && fast.next.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        return slow;
    }

    private ListNode reverseList(ListNode head) {
        ListNode prev = null;
        ListNode curr = head;
        while (curr != null) {
            ListNode forw = curr.next;
            curr.next = prev;
            prev = curr;
            curr = forw;
        }
        return prev;
    }

    public boolean isPalindrome(ListNode head) {
        if (head == null || head.next == null) return true;

        // 1. Find 1st middle and isolate 2nd half
        ListNode mid = midNode(head);
        ListNode nhead = mid.next;
        mid.next = null;

        // 2. Reverse 2nd half
        nhead = reverseList(nhead);

        // 3. Compare values
        ListNode curr1 = head;
        ListNode curr2 = nhead;
        boolean res = true;

        while (curr1 != null && curr2 != null) {
            if (curr1.val != curr2.val) {
                res = false;
                break;
            }
            curr1 = curr1.next;
            curr2 = curr2.next;
        }

        // 4. Restore the original list
        nhead = reverseList(nhead);
        mid.next = nhead;

        return res;
    }
}
```

#### Dry run (animated)

A palindrome of odd length, `[7,3,9,1,5,1,9,3,7]` → `true`:

![Dry run, true](svgs/pal_dry_true.svg)

One value is different, `[7,3,9,1,1,9,4,7]` → `false`, and the list is still restored:

![Dry run, false](svgs/pal_dry_false.svg)

> **Complexity:**
> - **Time Complexity:** $O(N)$ (Find Mid $\approx N/2$ + Reverse $\approx N/2$ + Compare $\approx N/2$ + Restore $\approx N/2 = O(N)$)
> - **Space Complexity:** $O(1)$ in-place pointer modifications

#### Edge cases

![Palindrome edge cases](svgs/paledge_cases.svg)

---

# Question 6: Reorder List (LeetCode 143) `[Medium]`

> 📌 **Core Pattern:** **1st Mid** ➔ **Reverse 2nd Half** ➔ **Alternating Dummy Merge**

#### Problem Statement
You are given the head of a singly linked-list. The list can be represented as:
$$L_0 \to L_1 \to \dots \to L_{n - 1} \to L_n$$

Reorder the list to be in the following form:
$$L_0 \to L_n \to L_1 \to L_{n - 1} \to L_2 \to L_{n - 2} \to \dots$$

You may not modify the values in the list's nodes. Only nodes themselves may be changed.

#### Constraints
- The number of nodes in the list is in the range `[1, 5 * 10^4]`.
- `1 <= Node.val <= 1000`

**Examples:**
- Input: `head = [1, 2, 3, 4]` $\to$ Output: `[1, 4, 2, 3]`
- Input: `head = [1, 2, 3, 4, 5]` $\to$ Output: `[1, 5, 2, 4, 3]`

#### The question (animated)

![Reorder question](svgs/reo_question.svg)

---

#### 💡 Algorithm & Intuition:
1. **Find 1st Middle:** Split list into two halves `h1` and `h2`:
   - E.g., `[1, 2, 3, 4, 5]` $\to$ `h1 = [1, 2, 3]` and `mid.next = null`.
2. **Reverse 2nd Half:**
   - `h2 = reverse([4, 5]) = [5, 4]`.
3. **Alternating Merge:**
   - We need to attach 1st node from `h1`, then 1st from `h2`, 2nd from `h1`, 2nd from `h2`...
   - Using a `dummy` node:
     - `dummy.next = h1; h1 = h1.next; dummy = dummy.next;`
     - `dummy.next = h2; h2 = h2.next; dummy = dummy.next;`
   - Since `h1` is always equal to or 1 node longer than `h2`, the loop condition is simply `while (h2 != null)`.
   - After the loop, attach the remaining `h1` node: `dummy.next = h1;`.

---

![Front half + reversed back half](svgs/reo_logic.svg)

---

#### Java code
```java
class Solution {
    private ListNode mid(ListNode head) {
        if (head == null || head.next == null) return head;
        ListNode slow = head;
        ListNode fast = head;
        while (fast.next != null && fast.next.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        return slow;
    }

    private ListNode reverse(ListNode head) {
        ListNode prev = null;
        ListNode curr = head;
        while (curr != null) {
            ListNode forward = curr.next;
            curr.next = prev;
            prev = curr;
            curr = forward;
        }
        return prev;
    }

    public void reorderList(ListNode head) {
        if (head == null || head.next == null) return;

        ListNode midnode = mid(head);
        ListNode midnext = midnode.next;
        midnode.next = null;

        ListNode h2 = reverse(midnext);
        ListNode h1 = head;
        ListNode dummy = new ListNode(-1);
        ListNode tmp = dummy;

        while (h2 != null) {
            tmp.next = h1;
            h1 = h1.next;
            tmp = tmp.next;

            tmp.next = h2;
            h2 = h2.next;
            tmp = tmp.next;
        }

        tmp.next = h1;
        head = dummy.next;
    }
}
```

#### Dry run (animated)

`[1,2,3,4,5,6,7,8,9]` → `[1,9,2,8,3,7,4,6,5]`

![Dry run](svgs/reo_dry.svg)

> **Complexity:**
> - **Time Complexity:** $O(N)$
> - **Space Complexity:** $O(1)$ in-place

#### Edge cases

![Reorder edge cases](svgs/reoedge_cases.svg)

---

# Question 7: Sort List / Merge Sort on Linked List (LeetCode 148) `[Medium]`

> 📌 **Core Pattern:** **Divide & Conquer (Merge Sort)** + **1st Mid Split** + **Merge Two Sorted Lists**

#### Problem Statement
Given the `head` of a linked list, return the list after sorting it in **ascending order**.
Solve it in $O(N \log N)$ time complexity and $O(\log N)$ or $O(1)$ memory.

#### Constraints
- The number of nodes in the list is in the range `[0, 5 * 10^4]`.
- `-10^5 <= Node.val <= 10^5`

**Examples:**
- Input: `head = [4, 2, 1, 3]` $\to$ Output: `[1, 2, 3, 4]`
- Input: `head = [-1, 5, 3, 4, 0]` $\to$ Output: `[-1, 0, 3, 4, 5]`

#### The question (animated)

![Sort question](svgs/srt_question.svg)

---

#### 💡 Intuition & Why Merge Sort is King for Linked Lists:
- Arrays require $O(N)$ extra space for merging because elements must be copied into a temporary buffer.
- Linked Lists, however, can be merged **in-place in $O(1)$ auxiliary space** simply by rearranging pointers!
- **Crucial Invariant:** We **MUST** find the **1st Middle** (`fast.next != null && fast.next.next != null`). If you use 2nd middle on a 2-node list `[1, 2]`, `mid` is `2`, leaving `l1 = [1, 2]` and `l2 = []`, causing an **infinite recursion stack overflow**.

---

![Merge sort and the 1st middle](svgs/srt_logic.svg)

---

#### Java code
```java
class Solution {
    private ListNode mid(ListNode head) {
        if (head == null || head.next == null) return head;
        ListNode slow = head;
        ListNode fast = head;
        while (fast.next != null && fast.next.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        return slow;
    }

    private ListNode merge(ListNode l1, ListNode l2) {
        if (l1 == null || l2 == null) return (l1 != null) ? l1 : l2;
        ListNode dummy = new ListNode(-1);
        ListNode prev = dummy;

        while (l1 != null && l2 != null) {
            if (l1.val <= l2.val) {
                prev.next = l1;
                l1 = l1.next;
            } else {
                prev.next = l2;
                l2 = l2.next;
            }
            prev = prev.next;
        }
        prev.next = (l1 != null) ? l1 : l2;
        return dummy.next;
    }

    public ListNode sortList(ListNode head) {
        if (head == null || head.next == null) return head;

        ListNode midnode = mid(head);
        ListNode mnext = midnode.next;
        midnode.next = null;

        ListNode l1 = sortList(head);
        ListNode l2 = sortList(mnext);

        return merge(l1, l2);
    }
}
```

#### Dry run (animated)

`[7,3,8,1,6,2,5,4]`: the whole recursion, every split and every merge.

![Dry run, recursion](svgs/srt_dry.svg)

The last merge, `[1,3,7,8]` and `[2,4,5,6]`, node by node:

![Dry run, last merge](svgs/srt_merge.svg)

> **Complexity:**
> - **Time Complexity:** $O(N \log N)$
> - **Space Complexity:** $O(\log N)$ recursive call stack
> - Splitting and merging touch all $N$ nodes on each of the $\log N$ levels.

#### Edge cases

![Sort edge cases](svgs/srtedge_cases.svg)

---

# Question 8: Partition List (LeetCode 86) `[Medium]`

> 📌 **Core Pattern:** **Two-Dummy Sentinels** (`< x` and `≥ x`) + **Tail Nullification**

#### Problem Statement
Given the `head` of a linked list and a value `x`, partition it such that all nodes **less than** `x` come before nodes **greater than or equal to** `x`.
You should **preserve the original relative order** of the nodes in each of the two partitions.

#### Constraints
- The number of nodes in the list is in the range `[0, 200]`.
- `-100 <= Node.val <= 100`
- `-200 <= x <= 200`

**Examples:**
- Input: `head = [1, 4, 3, 2, 5, 2], x = 3` $\to$ Output: `[1, 2, 2, 4, 3, 5]`
- Input: `head = [2, 1], x = 2` $\to$ Output: `[1, 2]`

#### The question (animated)

![Partition question](svgs/par_question.svg)

---

#### 💡 Intuition & Pitfall:
1. Maintain two dummy chains:
   - `dummy1` tracks all nodes with `val < x`.
   - `dummy2` tracks all nodes with `val >= x`.
2. As we iterate through `curr`, link node to `dummy1` or `dummy2` and advance `curr`.
3. ⚠️ **The Cycle Trap:** Always set `dummy2.next = null` at the end! If the last node in the original list went to `dummy1`, `dummy2`'s tail still holds a reference pointing back to it, causing an **infinite loop**.
4. Bridge the chains: `dummy1.next = h2.next;` and return `h1.next`.

---

![Two chains and the cycle trap](svgs/par_logic.svg)

---

#### Java code
```java
class Solution {
    public ListNode partition(ListNode head, int x) {
        if (head == null || head.next == null) return head;

        ListNode dummy1 = new ListNode(-101); // < x
        ListNode dummy2 = new ListNode(-102); // >= x
        ListNode h1 = dummy1;
        ListNode h2 = dummy2;
        ListNode curr = head;

        while (curr != null) {
            if (curr.val < x) {
                dummy1.next = curr;
                curr = curr.next;
                dummy1 = dummy1.next;
                dummy1.next = null;
            } else {
                dummy2.next = curr;
                curr = curr.next;
                dummy2 = dummy2.next;
                dummy2.next = null;
            }
        }

        dummy1.next = h2.next;
        return h1.next;
    }
}
```

#### Dry run (animated)

`[6,1,8,3,5,2,9,4,7,0]`, `x = 5` → `[1,3,2,4,0,6,8,5,9,7]`

![Dry run](svgs/par_dry.svg)

> **Complexity:**
> - **Time Complexity:** $O(N)$ single pass
> - **Space Complexity:** $O(1)$ in-place relinking

#### Edge cases

![Partition edge cases](svgs/paredge_cases.svg)

---

# Question 9: Segregate Odd and Even Nodes in Linked List / Odd Even Linked List (LeetCode 328) `[Medium]`

> 📌 **Core Pattern:** **Index Parity Partitioning** (`Odd Indices` then `Even Indices`)

#### Problem Statement
Given the `head` of a singly linked list, group all the nodes with **odd indices** together followed by the nodes with **even indices**, and return the reordered list.

The **first** node is considered odd (index 1), the **second** node is even (index 2), and so on.
Note that the relative order inside both the odd and even groups must remain as it was in the input.

Solve it in $O(1)$ extra space complexity and $O(N)$ time complexity.

#### Constraints
- The number of nodes in the list is in the range `[0, 10^4]`.
- `-10^6 <= Node.val <= 10^6`

**Examples:**
- Input: `head = [1, 2, 3, 4, 5]` $\to$ Output: `[1, 3, 5, 2, 4]`
- Input: `head = [2, 1, 3, 5, 6, 4, 7]` $\to$ Output: `[2, 3, 6, 7, 1, 5, 4]`

#### The question (animated)

![Odd even question](svgs/oe_question.svg)

---

#### 💡 Intuition

The positions alternate odd, even, odd, even. So deal the nodes like cards into two chains, always adding at the end (this keeps the original order), and at the end join the odd tail to the first even node.

![Deal the nodes into two chains](svgs/oe_logic.svg)

---

#### Java code
```java
class Solution {
    public ListNode oddEvenList(ListNode head) {
        if (head == null || head.next == null) return head;

        ListNode dummy1 = new ListNode(-101); // Odd index chain
        ListNode dummy2 = new ListNode(-102); // Even index chain
        ListNode h1 = dummy1;
        ListNode h2 = dummy2;
        ListNode curr = head;

        while (curr != null) {
            dummy1.next = curr;
            curr = curr.next;
            dummy1 = dummy1.next;
            dummy1.next = null;

            if (curr != null) {
                dummy2.next = curr;
                curr = curr.next;
                dummy2 = dummy2.next;
                dummy2.next = null;
            }
        }

        dummy1.next = h2.next;
        return h1.next;
    }
}
```

#### Dry run (animated)

`[8,3,5,9,1,7,4,6,2]` → `[8,5,1,4,2,3,9,7,6]`

![Dry run](svgs/oe_dry.svg)

#### Version 2: one node per step with an index counter

> Java version of a solution that existed only in C++: same result, slightly different loop.

Here `index % 2` decides the chain. Links are not cleared inside the loop, so at the end the even tail may still point to an odd node: `h2.next = null` is required, otherwise the list has a cycle.

```java
class Solution {
    public ListNode oddEvenList(ListNode head) {
        if (head == null || head.next == null) return head;

        ListNode odd = new ListNode(-1);
        ListNode even = new ListNode(-1);
        ListNode h1 = odd;
        ListNode h2 = even;
        ListNode curr = head;
        int index = 1;

        while (curr != null) {
            if (index % 2 != 0) {
                h1.next = curr;
                h1 = h1.next;
            } else {
                h2.next = curr;
                h2 = h2.next;
            }
            curr = curr.next;
            index++;
        }

        h1.next = even.next;
        h2.next = null;

        return odd.next;
    }
}
```

`[8,3,5,9,1,7,4,6]` → `[8,5,1,4,3,9,7,6]`, with the real links after every step:

![Dry run of version 2](svgs/oe_dry_index.svg)

> **Complexity:**
> - **Time Complexity:** $O(N)$
> - **Space Complexity:** $O(1)$ (both versions)

#### Edge cases

![Odd even edge cases](svgs/oeedge_cases.svg)

---

# Question 10: Unfold of Reorder Linked List (Inverse of Reorder List) `[Important Interview Question]`

> 📌 **Core Pattern:** **Parity Partition** ➔ **Reverse 2nd List** ➔ **Stitch**

#### Problem Statement
Given a linked list that was produced by **Reorder List** ($L_0 \to L_n \to L_1 \to L_{n-1} \to \dots$), restore and unfold it back into its original sequential order ($L_0 \to L_1 \to L_2 \to \dots \to L_n$).

#### Constraints
- The list is a valid output of Reorder List. (This is not a LeetCode problem, so there are no official limits; the code is O(n).)

**Examples:**
- Input: `1 -> 7 -> 2 -> 6 -> 3 -> 5 -> 4 -> null`
- Output: `1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> null`

#### The question (animated)

![Unfold question](svgs/unf_question.svg)

---

#### 💡 Algorithm & Intuition:
1. **Odd/Even Index Extraction:**
   - List 1 (Odd positions): `1 -> 2 -> 3 -> 4` (collected in `dummy1`).
   - List 2 (Even positions): `7 -> 6 -> 5` (collected in `dummy2`).
2. **Reverse List 2:**
   - `reverseList(7 -> 6 -> 5)` yields `5 -> 6 -> 7`.
3. **Stitch List 1 and Reversed List 2:**
   - Connect the tail of List 1 to the head of the reversed List 2:
     ```java
     dummy1.next = reverseList(h2.next);
     ```
   - Result: `1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> null`!

---

![Undo the steps of Reorder List](svgs/unf_logic.svg)

---

#### Java code
```java
public class Solution {
    public static ListNode reverseList(ListNode head) {
        if (head == null || head.next == null) return head;
        ListNode curr = head;
        ListNode prev = null;
        ListNode storage = null;
        while (curr != null) {
            storage = curr.next;
            curr.next = prev;
            prev = curr;
            curr = storage;
        }
        return prev;
    }

    public static void unfold(ListNode head) {
        if (head == null || head.next == null) return;
        ListNode dummy1 = new ListNode(-101);
        ListNode dummy2 = new ListNode(-102);
        ListNode h1 = dummy1;
        ListNode h2 = dummy2;
        ListNode curr = head;

        while (curr != null) {
            dummy1.next = curr;
            curr = curr.next;
            dummy1 = dummy1.next;
            dummy1.next = null;

            if (curr != null) {
                dummy2.next = curr;
                curr = curr.next;
                dummy2 = dummy2.next;
                dummy2.next = null;
            }
        }

        dummy1.next = reverseList(h2.next);
        head = h1.next;
    }
}
```

> `unfold` returns nothing, and that is fine: the first node stays the first node, so the caller's `head` is still correct. The last line `head = h1.next` only changes the local variable.

#### Dry run (animated)

`[1,10,2,9,3,8,4,7,5,6]` → `[1,2,3,4,5,6,7,8,9,10]`

![Dry run](svgs/unf_dry.svg)

> **Complexity:**
> - **Time Complexity:** $O(N)$
> - **Space Complexity:** $O(1)$ in-place modification

#### Edge cases

![Unfold edge cases](svgs/unfedge_cases.svg)

---

> Tested: every Java solution on this page matches a simple array-based check on 2000 random lists (with duplicates, odd and even lengths, and empty lists where allowed), including that no result contains a cycle and that the palindrome check restores the list.
