# Q1 Remove duplicates from a sorted DLL

### Problem statement

Given a doubly linked list of size `n`, sorted in non-decreasing order, remove all duplicate nodes so that each value appears only once. Return the head of the changed doubly linked list.

### Constraints

* `1 <= n <= 10^5`
* `1 <= node.data <= 10^9`
* The linked list is sorted in non-decreasing order.

### Examples

```text
Input:  1 <-> 2 <-> 2 <-> 3 <-> 3 <-> 4
Output: 1 <-> 2 <-> 3 <-> 4
Explanation: the duplicates of 2 and 3 are removed, one node of each value stays.

Input:  1 <-> 1 <-> 1 <-> 1
Output: 1
Explanation: all 1s except the first one are removed.
```

![Remove duplicates question](svgs/rd_question.svg)

### Logic

The list is sorted, so equal values stand next to each other. Keep the first node of every group and unlink the others. In a DLL, unlinking a node `x` between `p` and `n` needs two links: `p.next = n` and, if `n` is not `null`, `n.prev = p`.

![How a node is removed from a DLL](svgs/rd_logic.svg)

All three versions below existed only in C++. They are now Java with the same logic. Java has no `delete`: a node that is not linked any more is freed by the garbage collector.

Node used:

```java
class ListNode {
    int val;
    ListNode next;
    ListNode prev;
    ListNode() {
        val = 0;
        next = null;
        prev = null;
    }
    ListNode(int data1) {
        val = data1;
        next = null;
        prev = null;
    }
    ListNode(int data1, ListNode next1, ListNode prev1) {
        val = data1;
        next = next1;
        prev = prev1;
    }
}
```

## Version 1: my approach (prev and curr)

`prev` is the first node of a group. `curr` walks over the group, and every node equal to `prev` is unlinked.

```java
class Solution {
    private void deleteNode(ListNode node, ListNode prevNode, ListNode nextNode) {
        prevNode.next = nextNode;
        if (nextNode != null) nextNode.prev = prevNode;
        node.next = null;   // C++: delete(node)
        node.prev = null;
    }

    public ListNode removeDuplicates(ListNode head) {
        if (head == null || head.next == null) return head;
        ListNode curr = head;
        while (curr != null) {
            ListNode prev = curr;
            curr = curr.next;
            while (curr != null && curr.val == prev.val) {
                ListNode storage = curr;
                curr = curr.next;
                deleteNode(storage, prev, curr);
            }
        }
        return head;
    }
}
```

![Dry run, version 1](svgs/rd_dry1.svg)

## Version 2: standard code (compare with the next node)

If `curr` and `curr.next` are equal, unlink `curr.next` and do **not** move `curr`, because the new next node can be equal again.

```java
class Solution {
    public ListNode removeDuplicates(ListNode head) {
        if (head == null) return null;

        ListNode curr = head;
        while (curr != null && curr.next != null) {
            if (curr.val == curr.next.val) {
                ListNode duplicate = curr.next;

                // Bridge the gap
                curr.next = duplicate.next;
                if (duplicate.next != null) {
                    duplicate.next.prev = curr;
                }

                duplicate.next = null; // C++: delete duplicate
                duplicate.prev = null;
                // Note: don't move 'curr' yet, need to check next node
            } else {
                curr = curr.next;
            }
        }
        return head;
    }
}
```

![Dry run, version 2](svgs/rd_dry2.svg)

## Version 3: skip the whole group at once

A suggestion to improve version 2: do not set `curr.next` again for every duplicate. First move `nextUnique` over all nodes with the same value, then link `curr` to the next unique node once.

```java
class Solution {
    public ListNode removeDuplicates(ListNode head) {
        if (head == null) return head;

        ListNode curr = head;

        while (curr != null) {
            ListNode nextUnique = curr.next;

            // 1. Skip all nodes that have the same value as curr
            while (nextUnique != null && nextUnique.val == curr.val) {
                ListNode temp = nextUnique;
                nextUnique = nextUnique.next;
                temp.next = null; // C++: delete temp
                temp.prev = null;
            }

            // 2. Reconnect curr to the next unique node found
            curr.next = nextUnique;
            if (nextUnique != null) {
                nextUnique.prev = curr;
            }

            // 3. Move curr to the next unique node
            curr = nextUnique;
        }

        return head;
    }
}
```

![Dry run, version 3](svgs/rd_dry3.svg)

### Complexity

All three versions have the same cost:

- **Time:** $O(n)$, every node is looked at once.
- **Space:** $O(1)$ extra.

Version 3 changes `curr.next` and the `prev` of the next node only once per group, while versions 1 and 2 change them once per deleted node.

### Edge cases

![Remove duplicates edge cases](svgs/rdedge_cases.svg)
