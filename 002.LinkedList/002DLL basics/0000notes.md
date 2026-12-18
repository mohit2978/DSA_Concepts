# Doubly Linked List (DLL): basics

A **doubly linked list** is a linked list in which every node knows both neighbours:
- **`val`**: the data value;
- **`prev`**: the previous node (`null` if the node is the head);
- **`next`**: the next node (`null` if the node is the tail).

![Anatomy of a doubly linked list](svgs/d_anatomy.svg)

> All code on this page is a Java version of code that existed only in C++. In C++ a removed node must also be freed with `delete`; in Java the garbage collector does that once nothing points to the node.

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

### Why two links?

To delete a node (or insert before it) we need the node **before** it. A singly linked list has to search for it from the head; in a DLL it is simply `node.prev`.

![Why two links](svgs/d_vs_sll.svg)

The price: one more reference per node, and every change has to repair **both** directions.

---

# Building a DLL

## 1. Array to DLL

Given an array `nums`, build a doubly linked list with the same values and return its head.

```text
Input:  nums = [4,9,2,7,5,8,1]      Output: 4 <-> 9 <-> 2 <-> 7 <-> 5 <-> 8 <-> 1
```

**Version 1:** create `head` from `nums[0]`, then for the rest link `temp.prev = prev` (in the constructor) and `prev.next = temp`.

```java
public ListNode arrayToLinkedList1(int[] nums) {
    if (nums.length == 0) return null;
    ListNode head = new ListNode(nums[0]);
    ListNode prev = head;

    for (int i = 1; i < nums.length; i++) {
        ListNode temp = new ListNode(nums[i], null, prev);
        prev.next = temp;
        prev = temp;
    }

    return head;
}
```

![Array to DLL, version 1](svgs/d_build1.svg)

**Version 2:** start with a dummy node `-1`, so the first value needs no special code. At the end cut the dummy off in both directions.

```java
public ListNode arrayToLinkedList2(int[] nums) {
    ListNode tmpHead = new ListNode(-1);
    ListNode curr = tmpHead;
    for (int n : nums) {
        ListNode tmp = new ListNode(n);
        curr.next = tmp;
        tmp.prev = curr;
        curr = curr.next;
    }

    curr = tmpHead.next;
    curr.prev = null;
    tmpHead.next = null;
    return curr;
}
```

![Array to DLL, version 2](svgs/d_build2.svg)

> Version 2 does not work for an **empty array**: `curr` is `null` and `curr.prev` throws a `NullPointerException`. Adding `if (nums.length == 0) return null;` at the top fixes it.

---

# Deleting

## 2. Delete the head

Remove the first node and return the new head.

```text
Input:  10 <-> 20 <-> 30 <-> 40 <-> 50 <-> 60 <-> 70      Output: 20 <-> 30 <-> 40 <-> 50 <-> 60 <-> 70
```

1. `newHead = head.next`
2. `newHead.prev = null`
3. cut the old head off (`head.next = null`)

```java
public ListNode deleteHead1(ListNode head) {
    if (head == null || head.next == null) return null;

    ListNode prev = head;
    head = head.next;
    head.prev = null;
    prev.next = null;
    return head;
}
```

The same with a second variable name, without clearing `head.next`:

```java
public ListNode deleteHead2(ListNode head) {
    if (head == null || head.next == null) return null;
    ListNode newHead = head.next;
    newHead.prev = null;
    return newHead;
}
```

![deleteHead](svgs/d_delhead.svg)

## 3. Delete the tail

Remove the last node and return the head.

```text
Input:  10 <-> 20 <-> 30 <-> 40 <-> 50 <-> 60 <-> 70      Output: 10 <-> 20 <-> 30 <-> 40 <-> 50 <-> 60
```

**Version 1:** walk to the tail, then `tail.prev` is the new tail.

```java
public ListNode deleteTail1(ListNode head) {
    if (head == null || head.next == null) return null;

    ListNode tail = head;
    while (tail.next != null)
        tail = tail.next;

    ListNode newTail = tail.prev;
    newTail.next = null;
    tail.prev = null;

    return head;
}
```

![deleteTail, version 1](svgs/d_deltail1.svg)

**Version 2:** stop at the second last node, as in a singly linked list.

```java
public ListNode deleteTail2(ListNode head) {
    if (head == null || head.next == null) return null;
    ListNode tmp = head;
    while (tmp.next.next != null) {
        tmp = tmp.next;
    }
    ListNode node = tmp.next;
    node.prev = null;
    tmp.next = null;
    return head;
}
```

![deleteTail, version 2](svgs/d_deltail2.svg)

## 4. Delete the K-th element

Positions start at 1.

```text
Input:  10 <-> 20 <-> 30 <-> 40 <-> 50 <-> 60 <-> 70, k = 5      Output: 10 <-> 20 <-> 30 <-> 40 <-> 60 <-> 70
```

Walk to the node, remember both neighbours, and connect them with each other:
1. `previous.next = after`
2. `after.prev = previous` (only if `after` is not `null`)

```java
public ListNode deleteKthElement(ListNode head, int k) {
    if (k == 1) return deleteHead2(head);
    ListNode curr = head;
    for (int i = 1; i < k; i++) {
        curr = curr.next;
    }
    ListNode previous = curr.prev;
    ListNode after = curr.next;

    previous.next = after;
    if (after != null) after.prev = previous;

    curr.prev = null;
    curr.next = null;

    return head;
}
```

![deleteKthElement](svgs/d_delk.svg)

## 5. Delete a given node

Given a node's reference within a doubly linked list, remove that node while preserving the list's integrity. You are given **only the node's reference**, not the head of the list. It is guaranteed that the given node is not the head.

```text
Input:  10 <-> 20 <-> 30 <-> 40 <-> 50 <-> 60 <-> 70, node = 30      Output: 10 <-> 20 <-> 40 <-> 50 <-> 60 <-> 70
```

```java
public void deleteGivenNode(ListNode node) {
    ListNode previous = node.prev;
    ListNode after = node.next;

    if (previous != null) previous.next = after;
    if (after != null) after.prev = previous;

    node.next = null;
    node.prev = null;
}
```

![deleteGivenNode](svgs/d_delgiven.svg)

> In a **circular** doubly linked list the same two updates are enough: the previous node's `next` and the next node's `prev`. Neither neighbour is ever `null` there, and the circle stays closed.

---

# Inserting

## 6. Insert before the head

```text
Input:  2 <-> 3 <-> 4 <-> 5 <-> 6 <-> 7, X = 1      Output: 1 <-> 2 <-> 3 <-> 4 <-> 5 <-> 6 <-> 7
```

**Version 1:** the constructor sets `next`.

```java
public ListNode insertBeforeHead1(ListNode head, int X) {
    ListNode newHead = new ListNode(X, head, null);

    head.prev = newHead;

    return newHead;
}
```

**Version 2:** also works for an empty list.

```java
public ListNode insertBeforeHead2(ListNode head, int X) {
    ListNode node = new ListNode(X);
    if (head == null) return node;

    node.next = head;
    head.prev = node;
    head = node;
    return head;
}
```

![insertBeforeHead](svgs/d_inshead.svg)

> Version 1 throws a `NullPointerException` when `head == null` (`head.prev`).

## 7. Insert before the tail

```text
Input:  10 <-> 20 <-> 30 <-> 40 <-> 50 <-> 60, X = 99      Output: 10 <-> 20 <-> 30 <-> 40 <-> 50 <-> 99 <-> 60
```

Inserting between two nodes always sets **4 links**:
1. `prevNode.next = node`
2. `node.prev = prevNode`
3. `node.next = curr`
4. `curr.prev = node`

```java
public ListNode insertBeforeTail(ListNode head, int X) {
    ListNode node = new ListNode(X);
    if (head == null) return node;
    if (head.next == null) {
        node.next = head;
        head.prev = node;
        head = node;
        return head;
    }
    ListNode curr = head;
    while (curr.next != null) {
        curr = curr.next;
    }
    ListNode prevNode = curr.prev;
    prevNode.next = node;
    node.prev = prevNode;
    node.next = curr;
    curr.prev = node;
    return head;
}
```

![insertBeforeTail](svgs/d_instail.svg)

## 8. Insert before a given node

Only the node's reference is given.

```text
Input:  10 <-> 20 <-> 30 <-> 40 <-> 50 <-> 60, node = 40, X = 99      Output: 10 <-> 20 <-> 30 <-> 99 <-> 40 <-> 50 <-> 60
```

```java
// O(1): remember to change the pointers of both the next and the previous node;
// both can be reached from the current node
public void insertBeforeGivenNode(ListNode node, int X) {
    ListNode prevNode = node.prev;
    ListNode newNode = new ListNode(X);
    if (prevNode != null) prevNode.next = newNode;
    newNode.next = node;
    newNode.prev = prevNode;
    node.prev = newNode;
}
```

![insertBeforeGivenNode](svgs/d_insgiven.svg)

> If the given node is the head, the new node becomes the first node, but the function returns nothing: the caller has to move its own `head` (`head = head.prev`).

## 9. Insert before the K-th position

```text
Input:  10 <-> 20 <-> 30 <-> 40 <-> 50 <-> 60, X = 99, K = 4      Output: 10 <-> 20 <-> 30 <-> 99 <-> 40 <-> 50 <-> 60
```

```java
public ListNode insertBeforeKthPosition(ListNode head, int X, int K) {
    if (K == 1) return insertBeforeHead2(head, X);
    ListNode node = new ListNode(X);
    ListNode curr = head;
    for (int i = 1; i < K; i++) {
        curr = curr.next;
    }
    ListNode prevNode = curr.prev;
    prevNode.next = node;
    node.prev = prevNode;
    node.next = curr;
    curr.prev = node;
    return head;
}
```

![insertBeforeKthPosition](svgs/d_insk.svg)

---

# Using it

All functions above are methods of one class `Solution`.

```java
static void printLL(ListNode head) {
    while (head != null) {
        System.out.print(head.val + " ");
        head = head.next;
    }
    System.out.println();
}

public static void main(String[] args) {
    int[] nums = {2, 3, 4, 5};
    Solution sol = new Solution();

    ListNode head = sol.arrayToLinkedList1(nums);
    System.out.print("Original List: ");
    printLL(head);                                // 2 3 4 5

    head = sol.insertBeforeHead1(head, 1);
    System.out.print("Modified list: ");
    printLL(head);                                // 1 2 3 4 5
}
```

---

# Complexity and quick reference

| Operation | Time | Extra space | Important pointers |
|---|---|---|---|
| `arrayToLinkedList` | O(n) | O(1) besides the list | `prev.next = temp`, `temp.prev = prev` |
| `deleteHead` | O(1) | O(1) | `newHead.prev = null` |
| `deleteTail` | O(n) | O(1) | `newTail = tail.prev`, `newTail.next = null` |
| `deleteKthElement` | O(k) | O(1) | walk to k, then connect both neighbours |
| `deleteGivenNode` | O(1) | O(1) | `previous.next = after`, `after.prev = previous` |
| `insertBeforeHead` | O(1) | O(1) | `node.next = head`, `head.prev = node`, return `node` |
| `insertBeforeTail` | O(n) | O(1) | walk to the tail, then set 4 links |
| `insertBeforeGivenNode` | O(1) | O(1) | read `node.prev` first, then set 4 links |
| `insertBeforeKthPosition` | O(K) | O(1) | walk K − 1 steps, then set 4 links |

With a stored `tail` pointer, `deleteTail` and `insertBeforeTail` would be O(1).

### Edge cases

![Edge cases](svgs/dedge_cases.svg)

> **Not checked by the code:** `k` (or `K`) larger than the length of the list throws a `NullPointerException`.

> Tested: every function matches an `ArrayList` check on 2000 random lists, reading the result forwards **and** backwards, so that both `next` and `prev` are verified.
