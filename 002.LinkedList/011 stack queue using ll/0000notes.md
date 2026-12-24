# Stack and queue using a linked list

| Q | Question | Main idea |
| :-- | :-- | :-- |
| 1 | [Stack using a linked list](#q1-stack-using-a-linked-list) | the head is the top: addFirst and removeFirst |
| 2 | [Queue using a linked list](#q2-queue-using-a-linked-list) | add at the tail, remove at the head |
| - | [Why removeLast is the bottleneck](#why-removelast-is-the-bottleneck) | singly vs doubly linked list |

All the code of the own implementations existed only in C++. It is now Java with the same logic. Java has no `delete`: a node that is not linked any more is freed by the garbage collector. Where the C++ code deleted a node, the Java code only unlinks it.

Node used by the own implementations:

```java
class ListNode {
    int val;
    ListNode next;
    ListNode(int x) {
        this.next = null;
        this.val = x;
    }
}
```

---

# Q1 Stack using a linked list

### Problem statement

Implement a last-in-first-out (LIFO) stack with a linked list. The class `LinkedListStack` has these methods:

- `void push(int x)`: puts `x` on top of the stack.
- `int pop()`: removes the top element and returns it.
- `int top()`: returns the top element without removing it.
- `boolean isEmpty()`: returns `true` if the stack is empty, otherwise `false`.

### Constraints

- at most 100 calls in total
- $1 \le x \le 100$
- in the own implementation, `pop` and `top` on an empty stack return -1

### Example

```text
Input:  ["LinkedListStack", "push", "push", "pop", "top", "isEmpty"]
        [[], [3], [7], [], [], []]
Output: [null, null, null, 7, 3, false]
```

![Stack question](svgs/st_question.svg)

### Logic

Use the **head** of the list as the top of the stack. Then `push` is `addFirst` and `pop` is `removeFirst`, and both are $O(1)$.

![Why the top is the head](svgs/st_logic.svg)

### Version 1: with Java's `LinkedList` class

```java

class LinkedListStack {
    LinkedList<Integer>ll;
    public LinkedListStack() {
        ll=new LinkedList<>();
    }

    public void push(int x) {
       ll.addFirst(x);
    }

    
    public int pop() {
        int val=this.top();
      ll.removeFirst();
      return val;
    }

    public int top() {
       return ll.getFirst();
    }

    public boolean isEmpty() {
        return ll.size()==0;
    }
}

```

`getFirst` throws a `NoSuchElementException` on an empty list, so `pop` and `top` must only be called on a non-empty stack here.

### Version 2: own linked list

Now we write the list functions ourselves. Three helpers are needed:

```java
    ListNode th = null, tt = null;
    int size = 0;

    private void addFirst(ListNode node) {
        if (th == null)
            th = tt = node;
        else {
            node.next = th;
            th = node;
        }
        size++;
    }

    private void addLast(int val) {
        ListNode node = new ListNode(val);
        if (th == null)
            th = tt = node;
        else {
            tt.next = node;
            tt = node;
        }
        size++;
    }

    private int removeFirst() {
        if (th == null) return -1; // empty

        ListNode temp = th;
        int val = temp.val;

        if (th == tt) {
            // only one node exists
            th = tt = null;
        } else {
            // more nodes exist
            th = th.next;
        }

        temp.next = null; // unlink (C++: delete temp)
        size--;           // always decrement size
        return val;
    }
```

> In the old notes this block mixed Java and C++ (`ListNode` and `Node`, `nullptr`, `->`, `delete`) and would not compile in either language. Above is the same logic in plain Java. `size++` was missing in `addFirst` and `addLast` and is added, as in the full classes below.

The stack uses `addFirst` and `removeFirst`:

```java
class LinkedListStack {
    private ListNode th;
    private ListNode tt;
    private int size;

    private void addFirst(ListNode node) {
        if (th == null) {
            th = node;
            tt = node;
        } else {
            node.next = th;
            th = node;
        }
        size++;
    }

    private int getFirst() {
        return th.val;
    }

    private int removeFirst() {
        if (th == null) return -1; // Stack is empty

        ListNode temp = th;
        int val = temp.val;

        if (th == tt) {
            // Case: Only one node exists
            th = tt = null;
        } else {
            // Case: Multiple nodes exist
            th = th.next;
        }

        temp.next = null; // C++: delete temp
        size--;           // Always decrement size
        return val;
    }

    private int sizeFun() {
        return size;
    }

    public LinkedListStack() {
        th = tt = null;
        this.size = 0;
    }

    public void push(int x) {
        addFirst(new ListNode(x));
    }

    public int pop() {
        return removeFirst();
    }

    public int top() {
        if (isEmpty() == true) return -1;
        return getFirst();
    }

    public boolean isEmpty() {
        return sizeFun() == 0;
    }
}
```

![Stack dry run](svgs/st_dry.svg)

### How the correct version was found

The first submission:

```java
class LinkedListStack {
    private ListNode th;
    private ListNode tt;
    private int size;

    private void addFirst(ListNode node) {
        if (th == null) {
            th = node;
            tt = node;
        } else {
            node.next = th;
            th = node;
        }
        size++;
    }

    private int getFirst() {
        return th.val;
    }

    private int removeFirst() {
        if (th == null) return -1;
        int val = th.val;
        ListNode temp = th;
        th = th.next;
        temp.next = null; // C++: delete(temp)
        size--;
        return val;
    }

    private int sizeFun() {
        return size;
    }

    public LinkedListStack() {
        th = tt = null;
        this.size = 0;
    }

    public void push(int x) {
        addFirst(new ListNode(x));
    }

    public int pop() {
        return removeFirst();
    }

    public int top() {
        return getFirst();
    }

    public boolean isEmpty() {
        return sizeFun() == 0;
    }
}
```

**Problem:** when the list has only one node and it is removed, `th` becomes `null`, but `tt` still points to the removed node. In C++ that is a dangling pointer to freed memory. In Java the old node is not freed while `tt` still points to it. Also, `top()` on an empty stack crashes, because `getFirst()` reads `th.val` while `th` is `null`.

![The bug of the first submission](svgs/st_bug.svg)

The next try:

```java
    private int removeFirst() {
        if (th == null) return -1;
        int val = th.val;
        size--;
        if (th == tt) {
            th = tt = null;
            return val;
        }
        ListNode temp = th;
        th = th.next;
        temp.next = null; // C++: delete(temp)
        return val;
    }
```

Review: in the `th == tt` block the last node is never freed with `delete`, so the C++ version leaks that node. `size--` is fine here, because it runs before the `if`. In Java there is no leak: once `th` and `tt` are `null`, nothing points to the node and the garbage collector frees it.

The final `removeFirst` (used in the class above) handles both cases and then frees the node and decrements `size` in one place:

```java
private int removeFirst() {
    if (th == null) return -1; // Stack is empty

    ListNode temp = th;
    int val = temp.val;

    if (th == tt) {
        // Case: Only one node exists
        th = tt = null;
    } else {
        // Case: Multiple nodes exist
        th = th.next;
    }

    temp.next = null; // C++: delete temp (always free the memory)
    size--;           // Always decrement size
    return val;
}
```

### Complexity

- **Time:** $O(1)$ for every operation.
- **Space:** $O(n)$ for $n$ elements.

### Edge cases

![Stack edge cases](svgs/stedge_cases.svg)

---

# Q2 Queue using a linked list

### Problem statement

Implement a first-in-first-out (FIFO) queue with a linked list. The class `LinkedListQueue` has these methods:

- `void push(int x)`: adds `x` at the back of the queue.
- `int pop()`: removes the front element and returns it.
- `int peek()`: returns the front element without removing it.
- `boolean isEmpty()`: returns `true` if the queue is empty, otherwise `false`.

### Constraints

- at most 100 calls in total
- $1 \le x \le 100$
- in the own implementation, `pop` and `peek` on an empty queue return -1

### Example

```text
Input:  ["LinkedListQueue", "push", "push", "pop", "peek", "isEmpty"]
        [[], [3], [7], [], [], []]
Output: [null, null, null, 3, 7, false]
```

![Queue question](svgs/qu_question.svg)

### Logic

Add at the **tail** (`addLast`, $O(1)$ with the `tt` pointer) and remove at the **head** (`removeFirst`, $O(1)$).

![Why add at the tail](svgs/qu_logic.svg)

### Version 1: with Java's `LinkedList` class

```java

class LinkedListQueue {
    LinkedList<Integer>ll;
    public LinkedListQueue() {
        ll=new LinkedList<>();
    }

    public void push(int x) {
       ll.addLast(x);
    }

    public int pop() {
        int val=this.peek();
      ll.removeFirst();
      return val;
    }

    public int peek() {
       return ll.getFirst();
    }

    public boolean isEmpty() {
        return ll.size()==0;
    }
}

```

### Version 2: own linked list

```java
class LinkedListQueue {
    private ListNode th;
    private ListNode tt;
    private int size;

    private void addLast(int val) {
        ListNode node = new ListNode(val);
        if (th == null)
            th = tt = node;
        else {
            tt.next = node;
            tt = node;
        }
        size++;
    }

    private int removeFirst() {
        if (th == null) return -1; // Queue is empty

        ListNode temp = th;
        int val = temp.val;

        if (th == tt) {
            // Case: Only one node exists
            th = tt = null;
        } else {
            // Case: Multiple nodes exist
            th = th.next;
        }

        temp.next = null; // C++: delete temp
        size--;           // Always decrement size
        return val;
    }

    private int getLast() {
        if (size == 0) return -1;
        return th.val;
    }

    public LinkedListQueue() {
        th = tt = null;
        this.size = 0;
    }

    public void push(int x) {
        addLast(x);
    }

    public int pop() {
        return removeFirst();
    }

    public int peek() {
        return getLast();
    }

    public boolean isEmpty() {
        return size == 0;
    }
}
```

> `getLast()` returns `th.val`, the **front** of the queue. That is the right value for `peek`, but `getFront` would be a better name.

![Queue dry run](svgs/qu_dry.svg)

### Cleaning up at the end

The C++ version also had a destructor that deletes all nodes when the queue object is destroyed. Java has no destructors: the garbage collector frees the nodes when the queue is not used any more. To empty a queue on purpose, the same loop works as a `clear()` method:

```java
    public void clear() {
        while (th != null) {
            ListNode temp = th;
            th = th.next;
            temp.next = null; // C++: delete temp
        }
        tt = null;
        size = 0;
    }
```

### Complexity

- **Time:** $O(1)$ for every operation, and $O(n)$ for `clear()`.
- **Space:** $O(n)$ for $n$ elements.

### Edge cases

![Queue edge cases](svgs/quedge_cases.svg)

---

# Why removeLast is the bottleneck

`removeLast()` is never used, neither in the stack nor in the queue. This is on purpose.

A common interview trick question: does a `tail` pointer make `removeLast` an $O(1)$ operation? The answer depends on the **direction** of the links.

### 1. Singly linked list with tail: $O(N)$

To remove the last node, you must:

1. Remove the current tail.
2. Set the `next` of the node **before** the tail (the second-to-last node) to `null`.
3. Move the `tail` pointer to this second-to-last node.

In a singly linked list the links only go forward. The `tail` pointer knows where the last node is, but it can not look back to the second-to-last node. So you have to walk from the head through the whole list to find it.

### 2. Doubly linked list with tail: $O(1)$

Every node has a `prev` pointer, so `tail.prev` is the second-to-last node. No walk is needed.

![removeLast in a singly and a doubly linked list](svgs/rl_compare.svg)

> "In a singly linked list, a tail pointer is only half of the solution. It gives $O(1)$ insertion at the end, but removal at the end is still $O(N)$, because the node before the tail can only be found by walking the list. For $O(1)$ on both, use a doubly linked list."

### Time complexity

| Operation | Singly LL (+ tail) | Doubly LL (+ tail) |
| :--- | :--- | :--- |
| **Insert at front** | $O(1)$ | $O(1)$ |
| **Insert at last** | $O(1)$ | $O(1)$ |
| **Remove from front** | $O(1)$ | $O(1)$ |
| **Remove from last** | **$O(N)$** | **$O(1)$** |
