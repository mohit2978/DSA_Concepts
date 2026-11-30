# Stack and Queue Construction

## Before we start: public, protected, private

| Keyword | Think of it as | Who can access it |
|---|---|---|
| `public` | a file put on a **server** | everyone |
| `protected` | a file kept on **my PC** | the same class, the same package, and any class that `extends` it |
| `private` | a file in a **password protected folder** | only the variables and functions of the same class |

`protected` is mainly used in **inheritance** and **polymorphism**: if class `B` extends class `A`, then `B` can use the protected members of `A`.

![public, protected, private](svgs/12_access_modifiers.svg)

### Rules we follow while making a stack or queue

1. **All data members are `private`.** This is confidential information, so nobody outside should change it.
2. **Do all the exception handling.**
3. **Use OOPs as much as possible.** Divide the work into small functions, so that it is easy to update later.
4. **Only these are public:** `size()`, `isEmpty()`, `push(x)`, `pop()`, `top()`, and the constructors (a default one, and one with size as a parameter).

---

## Q1. Construct a Stack using an Array

### Question

Design a class `stack` with a **fixed size**, using an array. It follows **LIFO** (Last In, First Out).

- `stack()` makes a stack of default size `10`. `stack(int size)` makes a stack of the given size.
- `push(x)` puts `x` on the top. If the stack is full, throw `StackOverflow`.
- `pop()` removes and returns the top element. If the stack is empty, throw `StackISEmpty`.
- `top()` returns the top element without removing it. If the stack is empty, throw `StackISEmpty`.
- `size()` returns the number of elements. `isEmpty()` tells whether it is empty.

All operations should be `O(1)`.

**Example:**

```text
stack of size 3
push(10), push(20), push(30)    ->  10 20 30   (30 is at the top)
push(40)                        ->  StackOverflow
top()                           ->  30
pop(), pop(), pop()             ->  30, 20, 10
pop()                           ->  StackISEmpty
```

### Idea

- `tos` (top of stack) is the index of the top element. It is `-1` when the stack is empty.
- `NoOfElements` and `MaxCapacity` should always be kept. Then checking empty and full is very easy.
- A stack has only **two** exceptions: empty and overflow.

### Dry Run

![Stack using array](svgs/01_stack_using_array.svg)

### Java Code

```java
public class stack {
    private int[] arr;
    private int tos;
    private int NoOfElements;
    private int MaxCapacity;

    protected void intialize(int size) {
        this.arr = new int[size];
        this.tos = -1;
        this.NoOfElements = 0;
        this.MaxCapacity = size;
    }

    public stack() {
        intialize(10);
    }

    public stack(int size) {
        intialize(size);
    }

    protected int Capacity() {
        return this.MaxCapacity;
    }

    public int size() {
        return this.NoOfElements;
    }

    public boolean isEmpty() {
        return this.NoOfElements == 0;
    }

    protected void StackEmptyException() throws Exception {
        if (this.NoOfElements == 0)
            throw new Exception("StackISEmpty");
    }

    protected void StackOverflowException() throws Exception {
        if (this.NoOfElements == this.MaxCapacity)
            throw new Exception("StackOverflow");
    }

    protected void push_(int data){
        this.arr[++this.tos] = data;
        this.NoOfElements++;
    }

    public void push(int data) throws Exception{
        StackOverflowException();
        push_(data);
    }

    protected int top_() {
        return this.arr[this.tos];
    }

    public int top() throws Exception {
        StackEmptyException();
        return top_();
    }

    protected int pop_(){
        int rv = this.arr[this.tos];
        this.arr[this.tos] = 0;
        this.tos--;
        this.NoOfElements--;

        return rv;
    }

    public int pop() throws Exception{
        StackEmptyException();
        return pop_();
    }
}
```

### Why two functions: `push()` and `push_()`?

- `push_()`, `pop_()`, `top_()` have **only the logic**. Here we do not think about exceptions.
- `push()`, `pop()`, `top()` first check the exception, then call the logic function.
- The code becomes **modular**, so we can use the same piece again and again. Even a small check like "is it odd or even" is often kept in its own function.
- The `_` functions are `protected`, because `dynamicStack` (Q3) will extend this class and use them.

### Client code (how to use it)

```java
public class client {
    public static void main(String[] args) throws Exception {
        stack st = new stack();
        for (int i = 0; i < 10; i++) {
            st.push(i + 10);
        }

        while (st.size() != 0) {
            System.out.print(st.pop() + " ");
        }
    }
}
// Output: 19 18 17 16 15 14 13 12 11 10
```

`client.java` is in the **same folder** (package) as `stack.java`, so no `import` is needed.

### Simple stack in C++

```cpp
using namespace std;

class stack
{
private:
    int *arr;
    int tos;
    int NoOfElements;
    int MaxCapacity;

protected:
    void intialize(int size)
    {
        this->arr = new int[size];
        this->tos = -1;
        this->NoOfElements = 0;
        this->MaxCapacity = size;
    }

    void StackEmptyException()
    {
        if (this->NoOfElements == 0)
            throw("StackISEmpty");
    }

    void StackOverflowException()
    {
        if (this->NoOfElements == this->MaxCapacity)
            throw("StackOverflow");
    }

    void push_(int data)
    {
        this->arr[++this->tos] = data;
        this->NoOfElements++;
    }

    int top_()
    {
        return this->arr[this->tos];
    }

    int pop_()
    {
        int rv = this->arr[this->tos];
        this->arr[this->tos] = 0;
        this->tos--;
        this->NoOfElements--;

        return rv;
    }

public:
    stack()
    {
        intialize(10);
    }

    stack(int size)
    {
        intialize(size);
    }

    int size()
    {
        return this->NoOfElements;
    }

    bool isEmpty()
    {
        return this->NoOfElements == 0;
    }

    void push(int data)
    {
        StackOverflowException();
        push_(data);
    }

    int top()
    {
        StackEmptyException();
        return top_();
    }

    int pop()
    {
        StackEmptyException();
        return pop_();
    }
};

class dynamicStack : stack
{
};
```

**Complexity:** every operation is `O(1)` time. Space is `O(n)` for the array.

---

## Q2. Exception Handling (try / catch)

### Question

Write `divide(a, b)`. If `b` is `0`, the program should **not stop**: print `INFI` and return `-1`.

**Example:**

```text
divide(10, 2)  ->  5
divide(10, 0)  ->  prints INFI, returns -1
```

### Idea

- We use `try / catch` so that if one service fails, the other services **do not stop**. The `catch` block either solves the problem or blocks that service.
- `throw new Exception("message")` throws an exception with the message you write.
- `throws Exception` in the function definition says "this function may throw an exception".
- If `divide()` did **not** use try/catch, the exception would go outside it. Then we would have to write `public static int divide(int a, int b) throws Exception`.
- Because it uses try/catch, the exception stops there and `divide()` does not need `throws`.

### Dry Run

![Exception handling](svgs/02_exception_handling.svg)

### Java Code

```java
public class ExceptionDemo {
    public static int divideSolve(int a, int b) throws Exception {
        if (b == 0) {
            throw new Exception("CanNotDivideByZero");
        }
        return a / b;
    }

    public static int divide(int a, int b) {
        int ans = -1;

        try {
            ans = divideSolve(a, b);
        } catch (Exception e) {
            System.out.println("INFI");
        }

        return ans;
    }
}
```

---

## Q3. Dynamic Stack

### Question

The stack of Q1 has a **fixed size**. Make a `dynamicStack` that **extends** `stack` and:

- never overflows: when it is full, its size becomes **double**,
- also has a constructor that accepts an **array** and puts all its elements in the stack.

**Example:**

```text
dynamicStack of size 2
push(10), push(20)   ->  10 20      capacity 2 (full)
push(30)             ->  10 20 30   capacity 4
```

### Idea

Only `push()` changes. When `size() == Capacity()`:

1. Pop all the elements and save them in `temp`. The last element comes out first, so fill `temp` **from the end**.
2. Call `intialize(2 * n)` to make an array of double size.
3. Push the saved elements back, then push the new one.

We cannot use `arr` or `tos` here because they are `private`. We use only the `protected` and `public` functions of the parent.

### Dry Run

![Dynamic stack](svgs/03_dynamic_stack.svg)

### Java Code

```java
public class dynamicStack extends stack {

    public dynamicStack() {
        super();
    }

    public dynamicStack(int size) {
        super(size);
    }

    public dynamicStack(int[] arr) {
        int n = arr.length;
        super.intialize(2 * n);

        for (int ele : arr)
            super.push_(ele);
    }

    @Override
    public void push(int data) throws Exception{
        if (super.size() == super.Capacity()) {
            int n = super.size();
            int[] temp = new int[n];
            int i = n - 1;
            while (super.size() != 0)
                temp[i--] = super.pop_();

            super.intialize(2 * n);

            for (int ele : temp)
                super.push_(ele);
        }

        super.push(data);
    }

}
```

**Complexity:** `push()` is `O(1)` on average (amortized). Only the push that resizes is `O(n)`. Other operations are `O(1)`.

### Things to remember

- **Private members** of the parent cannot be used in the child, and the parent's **constructor is not inherited**. So we write our own constructors and call `super()`.
- **`size()`** first searches in the class itself, then in the parent class. **`super.size()`** searches directly in the parent class.
- **`@Override` is optional, but write it.** Suppose you write `puSh` by mistake. Without `@Override` there is no error, and `puSh` becomes a new function. With `@Override` you get an error immediately.

### Static and non-static

- From a **static** function we can directly call only **static** functions.
- `main()` is static. To call a non-static function from it, first make an **object** of that class.

```java
class Solution {
    public void f1() {
    }
}

class Implementation {
    public static void main(String[] args) {
        Solution sol = new Solution();
        sol.f1();   // called using the object
    }
}
```

If `Solution` is an **inner class** of `Implementation`, `main()` cannot directly make its object. Make it a `static class`, then it works:

```java
class Implementation {
    static class Solution {
        public void f1() {
        }
    }

    public static void main(String[] args) {
        Solution sol = new Solution();
        sol.f1();
    }
}
```

---

# Adapters

An adapter means making one data structure **using another one**.

## Q4. Stack using Linked List

### Question

Construct a stack using your **own** linked list (do not use the LinkedList of Java Collections). `push`, `pop` and `top` should be `O(1)`.

**Example:**

```text
push(10), push(20), push(30)
pop()  ->  30
top()  ->  20   (head.data)
```

### Idea

- The top of the stack is the **head** of the list.
- `push` is `addFirst`, `pop` is `removeFirst`, `top` is `head.data`.
- There is no overflow, because a linked list has no fixed size.

### Dry Run

![Stack using linked list](svgs/04_stack_using_linked_list.svg)

### Java Code

```java
public class stack {
    private class ListNode {
        int data = 0;
        ListNode next = null;

        public ListNode(int data) {
            this.data = data;
        }
    }

    private ListNode head = null;
    private ListNode tail = null;
    private int NoOfElements = 0;

    private void addFirst(ListNode node) {
        if (this.head == null) {
            this.head = node;
            this.tail = node;
        } else {
            node.next = this.head;
            this.head = node;
        }
    }

    private ListNode removeFirst() {
        ListNode rn = this.head;
        if (this.head == this.tail) {
            this.head = null;
            this.tail = null;
        } else {
            this.head = rn.next;
        }

        rn.next = null;
        return rn;
    }

    public int size() {
        return this.NoOfElements;
    }

    public boolean isEmpty() {
        return this.NoOfElements == 0;
    }

    protected void StackEmptyException() throws Exception {
        if (this.NoOfElements == 0)
            throw new Exception("StackISEmpty");
    }

    public void push(int data) {
        ListNode node = new ListNode(data);
        addFirst(node);
        this.NoOfElements++;
    }

    protected int top_() {
        return this.head.data;
    }

    public int top() throws Exception{
        StackEmptyException();
        return top_();
    }

    protected int pop_(){
       ListNode node = removeFirst();
       this.NoOfElements--;
       return node.data;
    }

    public int pop() throws Exception{
        StackEmptyException();
        return pop_();
    }

}
```

### Using the LinkedList of Java Collections

It is a **doubly** linked list.

```java
import java.util.LinkedList;

public class stackUsingLL {
    private LinkedList<Integer> ll = new LinkedList<>();

    public void push(int data) {
        ll.addFirst(data); // push_front(data)
    }

    public int top() {
        return ll.getFirst(); // front();
    }

    public int pop() {
        return ll.removeFirst(); // pop_front();
    }
}
```

**Complexity:** every operation is `O(1)` time. Space is `O(n)` for the nodes.

---

## Q5. Queue using Linked List

### Question

Construct a queue using your own linked list. A queue is **FIFO** (First In, First Out). `push`, `pop` and `top` (front) should be `O(1)`.

**Example:**

```text
push(10), push(20), push(30)
pop()  ->  10
top()  ->  20
```

### Idea

- `push` is `addLast`, `pop` is `removeFirst`, `top` is `head.data`.
- We do not use `removeLast()`, because it is `O(n)` in a singly linked list: we must walk to the second last node. `addFirst()`, `removeFirst()` and `addLast()` are all `O(1)`.

### Dry Run

![Queue using linked list](svgs/05_queue_using_linked_list.svg)

### Java Code

```java
public class queue {
    private class ListNode {
        int data = 0;
        ListNode next = null;

        public ListNode(int data) {
            this.data = data;
        }
    }

    private ListNode head = null;
    private ListNode tail = null;
    private int NoOfElements = 0;

    private void addLast(ListNode node) {
        if (this.head == null) {
            this.head = node;
            this.tail = node;
        } else {
            this.tail.next = node;
            this.tail = node;
        }
    }

    private ListNode removeFirst() {
        ListNode rn = this.head;
        if (this.head == this.tail) {
            this.head = null;
            this.tail = null;
        } else {
            this.head = rn.next;
        }

        rn.next = null;
        return rn;
    }

    public int size() {
        return this.NoOfElements;
    }

    public boolean isEmpty() {
        return this.NoOfElements == 0;
    }

    protected void QueueEmptyException() throws Exception {
        if (this.NoOfElements == 0)
            throw new Exception("QueueISEmpty");
    }

    public void push(int data) {
        ListNode node = new ListNode(data);
        addLast(node);
        this.NoOfElements++;
    }

    protected int top_() {
        return this.head.data;
    }

    public int top() throws Exception{
        QueueEmptyException();
        return top_();
    }

    protected int pop_(){
       ListNode node = removeFirst();
       this.NoOfElements--;
       return node.data;
    }

    public int pop() throws Exception{
        QueueEmptyException();
        return pop_();
    }

}
```

**Complexity:** every operation is `O(1)` time. Space is `O(n)` for the nodes.

### Very important trick to remember

The linked list functions have the **opposite** name:

![LIFO FIFO trick](svgs/13_lifo_fifo_linked_list_trick.svg)

---

## Q6. Stack using Queues

Link--> https://leetcode.com/problems/implement-stack-using-queues/

### Question

Make a **stack** using only queues. A queue gives us `size()`, `empty()`, `push()`, `pop()`, `front()`. Make these stack functions: `size()`, `empty()`, `push()`, `pop()`, `top()`.

**Example:**

```text
push(10), push(20), push(30)
top()  ->  30
pop()  ->  30
pop()  ->  20
```

There are two types. Both use **2 queues**:

| Type | push | pop | top |
|---|---|---|---|
| **Pop efficient** | `O(n)` | `O(1)` | `O(1)` |
| **Push efficient** | `O(1)` | `O(n)` | `O(n)` |

### Type 1: Pop efficient

**Idea:** keep the newest element at the **front** of `q1`. For `push(x)`, put `x` in the empty `q2`, move everything from `q1` behind it, then swap the two queues.

#### Dry Run

![Stack using queues, pop efficient](svgs/06_stack_using_queues_pop_efficient.svg)

#### Java Code

```java
import java.util.LinkedList;

class MyStack {
    LinkedList<Integer> q1;
    LinkedList<Integer> q2;

    public MyStack() {
        q1 = new LinkedList<>();
        q2 = new LinkedList<>();
    }

    public void push(int x) {
        q2.addLast(x);
        while (q1.size() > 0) {
            q2.addLast(q1.pollFirst());
        }
        LinkedList<Integer> temp = q2;
        q2 = q1;
        q1 = temp;
    }

    public int pop() {
        return q1.pollFirst();
    }

    public int top() {
        return q1.getFirst();
    }

    public int size() {
        return q1.size();
    }

    public boolean empty() {
        return q1.size() == 0;
    }
}
```

### Type 2: Push efficient

**Idea:** `push` simply adds at the back of `q1`. The newest element is then the **last** one. For `pop`, move everything except the last to `q2`, take the last one, then swap. `top` is the same, but the last one is kept (added to `q2`).

#### Dry Run

![Stack using queues, push efficient](svgs/07_stack_using_queues_push_efficient.svg)

#### Java Code

```java
import java.util.LinkedList;

class MyStack {
    LinkedList<Integer> q1 = new LinkedList<>();
    LinkedList<Integer> q2 = new LinkedList<>();

    // moves everything except the last element, and returns the last element
    private int takeLast() {
        while (q1.size() > 1) {
            q2.addLast(q1.pollFirst());
        }
        return q1.pollFirst();
    }

    private void swap() {
        LinkedList<Integer> temp = q1;
        q1 = q2;
        q2 = temp;
    }

    public void push(int x) {
        q1.addLast(x);
    }

    public int pop() {
        int rv = takeLast();
        swap();
        return rv;
    }

    public int top() {
        int rv = takeLast();
        q2.addLast(rv); // top does not remove, so keep it
        swap();
        return rv;
    }

    public int size() {
        return q1.size();
    }

    public boolean empty() {
        return q1.size() == 0;
    }
}
```

---

## Q7. Queue using Stacks

Link--> https://leetcode.com/problems/implement-queue-using-stacks/

### Question

Make a **queue** using only stacks. `push` and `pop` both should be `O(1)` (on average). Make: `push()`, `pop()`, `peek()` (front), `size()`, `empty()`.

**Example:**

```text
push(10), push(20), push(30)
pop()     ->  10
push(40)
pop()     ->  20
pop()     ->  30
pop()     ->  40
```

### Idea

Use two stacks, `in` and `out`.

- `push(x)` always goes to `in`.
- `pop()` always takes from `out`. If `out` is **empty**, first move everything from `in` to `out`. Moving **reverses** the order, so the oldest element comes to the top.
- Move **only when `out` is empty**, otherwise the order breaks.

**Why is it `O(1)`?** Each element is pushed at most twice and popped at most twice. One `pop` may be `O(n)`, but on average each operation is `O(1)` (amortized).

### Dry Run

![Queue using two stacks](svgs/08_queue_using_two_stacks.svg)

### Java Code

```java
import java.util.ArrayDeque;

class MyQueue {
    // ArrayDeque is used only as a stack: push, pop, peek
    private ArrayDeque<Integer> in = new ArrayDeque<>();
    private ArrayDeque<Integer> out = new ArrayDeque<>();

    private void move() {
        if (out.isEmpty()) {
            while (!in.isEmpty()) {
                out.push(in.pop());
            }
        }
    }

    public void push(int x) {
        in.push(x);
    }

    public int pop() {
        move();
        return out.pop();
    }

    public int peek() {
        move();
        return out.peek();
    }

    public int size() {
        return in.size() + out.size();
    }

    public boolean empty() {
        return in.isEmpty() && out.isEmpty();
    }
}
```

---

# Queue using Array

## Q8. Construct a Queue using an Array (Circular Queue)

Similar question--> https://leetcode.com/problems/design-circular-queue/

### Question

Design a class `queue` with a **fixed size**, using an array. It follows **FIFO**. `push`, `pop` and `front` should be `O(1)`. If it is full, `push` throws `QueueOverflow`. If it is empty, `pop` and `front` throw `QueueISEmpty`.

**Example:**

```text
queue of size 10
push 10, 20, ... 90
pop() six times   ->  10 20 30 40 50 60
push(110)         ->  stored at index 9, back becomes 0
push(120)         ->  stored at index 0 (free place is reused)
```

### Idea

- **`front`** is always at the element we have to **delete next**.
- **`back`** is always at the place where the **next element will be inserted**.
- After some pops, `back` can go **out of bound** even though there is free space at the start. So we bring it back with `%`:

```text
back  = (back + 1)  % MaxCapacity
front = (front + 1) % MaxCapacity
```

- `front == back` can mean empty **or** full. We do not need to worry about it, because we keep `NoOfElements`.

### Dry Run

![Queue using array](svgs/09_queue_using_array_circular.svg)

### Dry Run of `display()`

Elements are printed from `front`, so the index is `(front + i) % MaxCapacity` for `0 <= i < NoOfElements`.

![Queue display](svgs/10_queue_display.svg)

### Java Code

```java
public class queue {
    private int[] arr;
    private int NoOfElements;
    private int MaxCapacity;
    private int front;
    private int back;

    protected void intialize(int size) {
        this.arr = new int[size];
        this.front = this.back = 0;
        this.NoOfElements = 0;
        this.MaxCapacity = size;
    }

    public queue() {
        intialize(10);
    }

    public queue(int size) {
        intialize(size);
    }

    protected int Capacity() {
        return this.MaxCapacity;
    }

    public int size() {
        return this.NoOfElements;
    }

    public boolean isEmpty() {
        return this.NoOfElements == 0;
    }

    public void display() {
        
        for (int i = 0; i < this.NoOfElements; i++) {
            int idx = (this.front + i) % this.MaxCapacity;
            System.out.print(this.arr[idx] + " ");
        }

    }

    protected void QueueEmptyException() throws Exception {
        if (this.NoOfElements == 0)
            throw new Exception("QueueISEmpty");
    }

    protected void QueueOverflowException() throws Exception {
        if (this.NoOfElements == this.MaxCapacity)
            throw new Exception("QueueOverflow");
    }

    protected void push_(int data) {
        this.arr[this.back] = data;
        this.back = (++this.back % this.MaxCapacity);
        this.NoOfElements++;
    }

    public void push(int data) throws Exception {
        QueueOverflowException();
        push_(data);
    }

    protected int front_() {
        return this.arr[this.front];
    }

    public int front() throws Exception {
        QueueEmptyException();
        return front_();
    }

    protected int pop_() {
        int rv = this.arr[this.front];
        this.arr[this.front] = 0;
        this.front = (++this.front % this.MaxCapacity);
        this.NoOfElements--;

        return rv;
    }

    public int pop() throws Exception {
        QueueEmptyException();
        return pop_();
    }

}
```

**Complexity:** `push`, `pop`, `front` are `O(1)`. `display` is `O(n)`. Space is `O(n)`.

---

## Q9. Dynamic Queue

### Question

Make a `dynamicQueue` that extends the `queue` of Q8. When `NoOfElements == Capacity`, its size becomes **double**.

**Example:**

```text
capacity 3, queue: 20 30 40   (full)
push(50)  ->  20 30 40 50     capacity 6
```

### Idea

It is the same as the dynamic stack, with **one difference**: a queue pops the **oldest** element first, so `temp` is filled **from the start**. After `intialize`, `front` and `back` are `0` again.

### Dry Run

![Dynamic queue](svgs/11_dynamic_queue.svg)

### Java Code

```java
public class dynamicQueue extends queue {

    public dynamicQueue() {
        super();
    }

    public dynamicQueue(int size) {
        super(size);
    }

    @Override
    public void push(int data) throws Exception {
        if (super.size() == super.Capacity()) {
            int n = super.size();
            int[] temp = new int[n];
            for (int i = 0; i < n; i++)
                temp[i] = super.pop_();

            super.intialize(2 * n);

            for (int ele : temp)
                super.push_(ele);
        }

        super.push(data);
    }

}
```

**Complexity:** `push()` is `O(1)` on average (amortized). Other operations are `O(1)`.

> **Double Ended Queue (Deque):** here we can push and pop at **both** ends, front and back.
