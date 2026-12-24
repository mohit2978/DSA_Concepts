# Linked List: extra practice and core interview questions

| Q | Question | Main idea |
| :-- | :-- | :-- |
| 1 | [Sort a list of 0s, 1s and 2s](#question-1-sort-a-linked-list-of-0s-1s-and-2s) | three lists with dummy nodes |
| 2 | [Add 1 to a number](#question-2-add-1-to-a-number-represented-as-a-linked-list) | the carry comes from the end |
| 3 | [Segregate even and odd values](#question-3-segregate-even-and-odd-nodes-by-value) | two lists with dummy nodes |
| 4 | [Detect and remove a loop](#question-4-detect-and-remove-a-loop) | Floyd, then stop one step before the loop start |
| 5 | [Is the list circular?](#question-5-check-if-a-linked-list-is-circular) | walk until `next == head` |
| 6 | [Intersection of two sorted lists](#question-6-intersection-of-two-sorted-linked-lists) | two pointers, as in merging |

Nodes used below:

```java
class ListNode {            // Questions 1 to 3
    int val;
    ListNode next;
    ListNode(int val) { this.val = val; }
}

class Node {                // Questions 4 to 6
    int data;
    Node next;
    Node(int data) { this.data = data; }
}
```

---

# Question 1: Sort a linked list of 0s, 1s and 2s

(GFG) [Medium]

### Problem statement

Given a linked list of $N$ nodes where each node contains only `0`, `1` or `2`, sort the list so that all 0s come first, then all 1s, then all 2s.

### Constraints

- $1 \le N \le 10^6$
- `Node.val` is 0, 1 or 2

### Example

```text
Input:  1 -> 2 -> 0 -> 1 -> 2 -> 0 -> 1
Output: 0 -> 0 -> 1 -> 1 -> 1 -> 2 -> 2
```

![Sort 0 1 2 question](svgs/sz_question.svg)

### Approach 1: brute force (count and overwrite)

Count the 0s, 1s and 2s in a first pass. In a second pass, write `c0` zeros, then `c1` ones, then `c2` twos into the nodes.

```java
class Solution {
    public ListNode sortList(ListNode head) {
        int c0 = 0, c1 = 0, c2 = 0;
        ListNode temp = head;

        while (temp != null) {
            if (temp.val == 0) c0++;
            else if (temp.val == 1) c1++;
            else if (temp.val == 2) c2++;
            temp = temp.next;
        }

        temp = head;
        while (temp != null) {
            if (c0 > 0) {
                temp.val = 0;
                c0--;
            } else if (c1 > 0) {
                temp.val = 1;
                c1--;
            } else if (c2 > 0) {
                temp.val = 2;
                c2--;
            }
            temp = temp.next;
        }

        return head;
    }
}
```

![Dry run, count and overwrite](svgs/sz_dry_count.svg)

### Approach 2: optimal (one pass, three dummy nodes)

Instead of overwriting values, move every node to the end of one of three lists (`zeroHead`, `oneHead`, `twoHead`). At the end, join the three lists. This is one pass, and only the three dummy nodes are extra.

```java
class Solution {
    public ListNode sortList(ListNode head) {
        if (head == null || head.next == null) return head;

        ListNode zeroHead = new ListNode(-1);
        ListNode oneHead = new ListNode(-1);
        ListNode twoHead = new ListNode(-1);

        ListNode zero = zeroHead;
        ListNode one = oneHead;
        ListNode two = twoHead;

        ListNode curr = head;
        while (curr != null) {
            ListNode nextNode = curr.next;
            if (curr.val == 0) {
                zero.next = curr;
                zero = zero.next;
            } else if (curr.val == 1) {
                one.next = curr;
                one = one.next;
            } else if (curr.val == 2) {
                two.next = curr;
                two = two.next;
            }
            curr.next = null;
            curr = nextNode;
        }

        // Reconnect chains
        zero.next = (oneHead.next != null) ? oneHead.next : twoHead.next;
        one.next = twoHead.next;
        two.next = null;

        return zeroHead.next;
    }
}
```

![Dry run, three dummy nodes](svgs/sz_dry_dummy.svg)

### Complexity

| Approach | Time | Space |
| :-- | :-- | :-- |
| Count and overwrite | $O(N)$, two passes | $O(1)$ |
| Three dummy nodes | $O(N)$, one pass | $O(1)$, only 3 dummy nodes |

The first approach changes the **values**. If the values belong to bigger objects, or changing the data is not allowed, use the second one, which only changes the links.

### Edge cases

![Sort 0 1 2 edge cases](svgs/szedge_cases.svg)

---

# Question 2: Add 1 to a number represented as a linked list

(LeetCode 369 / GFG) [Medium]

### Problem statement

A number $N$ is stored in a linked list with one digit per node. The most significant digit is at the head and the least significant digit is at the tail. Add 1 to the number and return the head of the changed list.

### Constraints

- $1 \le$ number of nodes $\le 10^5$
- every node holds a digit 0 to 9
- the number has no leading zeros, except the number 0 itself

### Examples

```text
Input:  1 -> 2 -> 9 -> 9        Output: 1 -> 3 -> 0 -> 0
Input:  9 -> 9 -> 9             Output: 1 -> 0 -> 0 -> 0
```

![Add 1 question](svgs/ad_question.svg)

### Logic

![Where the carry comes from](svgs/ad_logic.svg)

### Approach 1: iterative (reverse, add 1 with carry, reverse back)

```java
class Solution {
    private ListNode reverse(ListNode head) {
        ListNode curr = head, prev = null;
        while (curr != null) {
            ListNode nextTemp = curr.next;
            curr.next = prev;
            prev = curr;
            curr = nextTemp;
        }
        return prev;
    }

    public ListNode addOne(ListNode head) {
        if (head == null) return new ListNode(1);

        ListNode h = reverse(head);
        ListNode curr = h, prev = null;
        int carry = 1;

        while (curr != null && carry > 0) {
            int sum = curr.val + carry;
            curr.val = sum % 10;
            carry = sum / 10;
            prev = curr;
            curr = curr.next;
        }

        if (carry > 0) {
            prev.next = new ListNode(carry);
        }

        return reverse(h);
    }
}
```

![Dry run, iterative](svgs/ad_dry_iter.svg)

### Approach 2: recursion (carry on the way back)

```java
class Solution {
    private int addHelper(ListNode node) {
        if (node == null) return 1; // Base case: carry 1

        int carry = addHelper(node.next);
        int sum = node.val + carry;
        node.val = sum % 10;
        return sum / 10;
    }

    public ListNode addOne(ListNode head) {
        int carry = addHelper(head);
        if (carry > 0) {
            ListNode newHead = new ListNode(carry);
            newHead.next = head;
            return newHead;
        }
        return head;
    }
}
```

![Dry run, recursion](svgs/ad_dry_rec.svg)

### Complexity

| Approach | Time | Space |
| :-- | :-- | :-- |
| Iterative | $O(N)$: reverse, add, reverse | $O(1)$ |
| Recursive | $O(N)$: one walk down and back | $O(N)$ call stack |

For $10^5$ nodes the recursion is deep enough to risk a `StackOverflowError`. The iterative version is the safer one.

### Edge cases

![Add 1 edge cases](svgs/adedge_cases.svg)

---

# Question 3: Segregate even and odd nodes (by value)

(GFG) [Medium]

### Problem statement

Given a singly linked list, change it so that all even numbers come before all odd numbers. The order inside the even group and inside the odd group must stay the same as in the original list.

### Constraints

- $0 \le N \le 10^6$
- $0 \le \text{Node.data} \le 10^6$

### Example

```text
Input:  1 -> 7 -> 2 -> 6 -> 3 -> 5 -> 4 -> null
Output: 2 -> 6 -> 4 -> 1 -> 7 -> 3 -> 5 -> null
Explanation: the even values (2, 6, 4) come first in their old order, then the odd values (1, 7, 3, 5).
```

![Segregate even odd question](svgs/eo_question.svg)

### Logic

The same idea as the optimal approach of Question 1, with two dummy nodes instead of three. Every node is appended to the even list or to the odd list. Then the end of the even list is joined to the start of the odd list.

### Code

```java
class Solution {
    public static ListNode segregateEvenOdd(ListNode head) {
        ListNode even = new ListNode(-1);
        ListNode h1 = even;
        ListNode odd = new ListNode(-1);
        ListNode h2 = odd;
        ListNode curr = head;

        while (curr != null) {
            if (curr.val % 2 == 0) {
                even.next = curr;
                curr = curr.next;
                even = even.next;
            } else {
                odd.next = curr;
                curr = curr.next;
                odd = odd.next;
            }
        }

        even.next = h2.next;
        odd.next = null;
        return h1.next;
    }
}
```

`odd.next = null` is needed. The last odd node can still point to a node that is now in the even list, and that would make a cycle.

![Segregate even odd dry run](svgs/eo_dry.svg)

### Complexity

- **Time:** $O(N)$, one pass.
- **Space:** $O(1)$, only the links change.

### Edge cases

![Segregate even odd edge cases](svgs/eoedge_cases.svg)

---

# Question 4: Detect and remove a loop

(GFG) [Hard]

### Problem statement

You are given a singly linked list of integers. Find out if it contains a loop (cycle). If it does, remove the loop by setting the `next` of the last node to `null`, and return `true`. Otherwise return `false`.

### Constraints

- $1 \le N \le 10^5$
- the loop, if there is one, can start at any node, including the head

### Example

```text
Input:  3 -> 8 -> 1 -> 6 -> 5 -> 9 -> 2 -> 7 -> 4 -> 10 -> 11 -> 12, and 12 points back to 5
Output: true, and now 12 -> null
```

![Detect and remove loop question](svgs/lo_question.svg)

### Logic

1. **Phase 1, Floyd's detection:** `slow` moves 1 step and `fast` moves 2 steps. If they meet at `meetingPoint`, there is a loop.
2. **Phase 2, special case `meetingPoint == head`:** this happens when the loop starts at the head, so the whole list is circular. Here `slow` (set to `head`) and `meetingPoint` are already the same node, so the general loop below would not stop at the right place. Walk `curr` from `head` until `curr.next == head`. That is the last node, so set `curr.next = null`.
3. **Phase 3, general case:** set `slow = head` and keep `meetingPoint` where they met. Move both one step at a time while `meetingPoint.next != slow.next`. When they stop, `meetingPoint` is the **last node**, whose `next` is the loop start. Set `meetingPoint.next = null`.

Why does phase 3 work? The steps from the head to the loop start are the same as the steps from the meeting point to the loop start, plus some full rounds.

![Why both pointers meet at the loop start](svgs/lo_logic.svg)

### Code

```java
class Solution {
    private static Node detectCycle(Node head) {
        if (head == null || head.next == null) return null;
        Node slow = head;
        Node fast = head;

        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) return slow;
        }
        return null;
    }

    public static boolean detectAndRemoveCycle(Node head) {
        if (head == null || head.next == null) return false;

        Node meetingPoint = detectCycle(head);
        if (meetingPoint == null) return false;

        // Edge Case: Whole linked list is circular (meetingPoint == head)
        if (meetingPoint == head) {
            Node curr = head;
            while (curr.next != head) {
                curr = curr.next;
            }
            curr.next = null;
            return true;
        }

        // Standard Case: Stop ONE step before cycle entry
        Node slow = head;
        while (meetingPoint.next != slow.next) {
            meetingPoint = meetingPoint.next;
            slow = slow.next;
        }
        meetingPoint.next = null;
        return true;
    }
}
```

Loop starting in the middle:

![Dry run, loop in the middle](svgs/lo_dry.svg)

Loop starting at the head:

![Dry run, loop at the head](svgs/lo_dry_head.svg)

### Complexity

- **Time:** $O(N)$. Floyd's detection is $O(N)$, and finding the last node is $O(N)$ too.
- **Space:** $O(1)$.

### Edge cases

![Detect and remove loop edge cases](svgs/loedge_cases.svg)

---

# Question 5: Check if a linked list is circular

(GFG) [Basic / Easy]

### Problem statement

Given `head`, the head of a singly linked list, find out if the list is circular. A linked list is circular if it does not end with `null` and its last node points back to `head`. An empty linked list counts as circular.

### Constraints

- $0 \le N \le 10^5$

### Examples

```text
Input:  1 -> 2 -> 3 -> 4 -> 5, and 5 points back to 1     Output: true
Input:  1 -> 2 -> 3 -> 4 -> 5 -> null                     Output: false
```

![Circular list question](svgs/ci_question.svg)

### Code

```java
class Solution {
    public boolean isCircular(Node head) {
        if (head == null) return true; // An empty linked list is considered circular

        Node curr = head;
        while (curr != null) {
            if (curr.next == head) return true;
            curr = curr.next;
        }
        return false;
    }
}
```

![Circular list dry run](svgs/ci_dry.svg)

> **Careful:** if the list has a loop that does **not** go back to the head (for example `1 -> 2 -> 3 -> 4 -> 2`), `curr` never becomes `null` and never sees `head`. The `while` loop then runs forever. The GFG version only gives lists that end with `null` or go back to the head, so the code above passes there. For any list, use Floyd first.

### Version for any list (added)

```java
class Solution {
    public boolean isCircularSafe(Node head) {
        if (head == null) return true;
        Node slow = head, fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) break;
        }
        if (fast == null || fast.next == null) return false; // ends with null

        // there is a loop: circular only if head is inside the loop
        Node curr = slow;
        do {
            if (curr == head) return true;
            curr = curr.next;
        } while (curr != slow);
        return false;
    }
}
```

### Complexity

- **Time:** $O(N)$. It walks until `null` or back to `head`.
- **Space:** $O(1)$.

### Edge cases

![Circular list edge cases](svgs/ciedge_cases.svg)

---

# Question 6: Intersection of two sorted linked lists

(GFG) [Easy]

### Problem statement

Given two linked lists sorted in increasing order, create a new list with the values that are in both lists. The new list must use its own nodes, and the original lists must not be changed.

### Constraints

- $1 \le \text{size of lists} \le 5000$
- $1 \le \text{Node.data} \le 1000$

### Example

```text
Input:  L1 = 1 -> 2 -> 3 -> 4 -> 6
        L2 = 2 -> 4 -> 6 -> 8
Output: 2 -> 4 -> 6
Explanation: 2, 4 and 6 are in both lists.
```

![Intersection question](svgs/in_question.svg)

### Logic

This works like merging two sorted lists. Compare the two current values:

- equal: copy the value into the new list and move both pointers
- otherwise: move the pointer with the smaller value, because that value can not appear in the other list any more

### Code

```java
class Solution {
    public static Node findIntersection(Node head1, Node head2) {
        Node h1 = head1;
        Node h2 = head2;

        Node dummy = new Node(-1);
        Node res = dummy;

        while (h1 != null && h2 != null) {
            if (h1.data == h2.data) {
                res.next = new Node(h1.data);
                res = res.next;
                h1 = h1.next;
                h2 = h2.next;
            } else if (h1.data < h2.data) {
                h1 = h1.next;
            } else {
                h2 = h2.next;
            }
        }

        return dummy.next;
    }
}
```

![Intersection dry run](svgs/in_dry.svg)

### Complexity

- **Time:** $O(N + M)$, where $N$ and $M$ are the lengths of the two lists.
- **Space:** $O(\min(N, M))$ for the new list.

### Edge cases

![Intersection edge cases](svgs/inedge_cases.svg)
