# Stack using a queue, and queue using stacks

## Stack using q

### Problem statement

Implement a last-in-first-out (LIFO) stack with a queue. The class `QueueStack` has `push(x)`, `pop()`, `top()` and `isEmpty()`.

```text
Input:  push(3), push(7), pop(), top(), isEmpty()
Output: 7, 3, false
```

![Stack using a queue question](svgs/sq_question.svg)

The C++ codes below existed only in C++; a Java version with the same logic is added after each.

### Pop efficient pop() in O(1)

```cpp
class QueueStack {
    queue<int>q;
   // queue<int>helperQ;
public:
    QueueStack() {
    }
    
    void push(int x) {
        int s = q.size(); 
        q.push(x); 
        for (int i = 0; i < s; i++) {
            q.push(q.front()); 
            q.pop(); 
        }
    }
    
    int pop() {
        int val=q.front();
        q.pop();
        return val;
    }
    
    int top() {
        return q.front();
    }
    
    bool isEmpty() {
        return q.size()==0;
    }
};

```
**Java (added):**

```java
class QueueStack {
    Queue<Integer> q = new LinkedList<>();

    public QueueStack() {
    }

    public void push(int x) {
        int s = q.size();
        q.add(x);
        for (int i = 0; i < s; i++) {
            q.add(q.peek());
            q.poll();
        }
    }

    public int pop() {
        int val = q.peek();
        q.poll();
        return val;
    }

    public int top() {
        return q.peek();
    }

    public boolean isEmpty() {
        return q.size() == 0;
    }
}
```

Here push takes $O(n)$ time and pop takes $O(1)$ time.

![Dry run, pop-efficient](svgs/sq_dry_pop.svg)

### Push efficient: push in O(1) time

```cpp
class QueueStack {
    queue<int>q;
   // queue<int>helperQ;
public:
    QueueStack() {
    }
    
    void push(int x) {
        
        q.push(x); 

    }
    
    int pop() {
    int s = q.size()-1; 
        for (int i = 0; i < s; i++) {
            q.push(q.front()); 
            q.pop(); 
        }
        int val=q.front();
        q.pop();
        return val;
    }
    
    int top() {
         int s = q.size()-1; 
        for (int i = 0; i < s; i++) {
            q.push(q.front()); 
            q.pop(); 
        }
        int val = q.front();
        // IMPORTANT: Move the top element to the back to maintain order
        q.push(q.front());
        q.pop();
        return val;
    }
    
    bool isEmpty() {
        return q.size()==0;
    }
};
```


**Java (added):**

```java
class QueueStack {
    Queue<Integer> q = new LinkedList<>();

    public QueueStack() {
    }

    public void push(int x) {
        q.add(x);
    }

    public int pop() {
        int s = q.size() - 1;
        for (int i = 0; i < s; i++) {
            q.add(q.peek());
            q.poll();
        }
        int val = q.peek();
        q.poll();
        return val;
    }

    public int top() {
        int s = q.size() - 1;
        for (int i = 0; i < s; i++) {
            q.add(q.peek());
            q.poll();
        }
        int val = q.peek();
        // IMPORTANT: Move the top element to the back to maintain order
        q.add(q.peek());
        q.poll();
        return val;
    }

    public boolean isEmpty() {
        return q.size() == 0;
    }
}
```

![Dry run, push-efficient](svgs/sq_dry_push.svg)

# Stack vs. Queue Implementation: Logical Constraints

In technical interviews, understanding the structural properties of linear data structures is key. Here is the corrected logical comparison between simulating a Stack with a Queue and vice versa.

---

### The Fundamental Comparison

1.  **Stack using 1 Queue: POSSIBLE** Because a Queue is **circular** in nature. You can `push(q.front())` and then `pop()` to "rotate" the elements. This allows you to move the $N-1$ older elements out of the way to reach the newest one at the back, bringing it to the "exit" (front).

2.  **Queue using 1 Stack: IMPOSSIBLE (without a helper)** Because a Stack is a **linear dead-end**. To reach the bottom element (the first-in/Queue front), you must `pop()` everything above it. Without a second stack (or the implicit recursion stack) to hold those elements, they are permanently lost.

---

### Summary Table for Notes

| Goal | Source | Method | Why it works / fails |
| :--- | :--- | :--- | :--- |
| **Implement Stack** | **1 Queue** | **Rotation** | **Possible**: You can cycle the front to the back to reach the "last-in" element. |
| **Implement Queue** | **1 Stack** | **None** | **Impossible**: You cannot move the top to the bottom. You must reverse the order twice. |

---


![Why one stack is not enough](svgs/sq_why.svg)

### Interview explanation

> "A Queue has two open ends (front and back), which allows us to treat it like a circle by rotating elements until the desired one is at the front. A Stack has only one open end (the top), making it a linear dead-end. You cannot move an element from the top to the bottom without another container to hold the elements in between."

---

### Final Implementation Tip
When implementing a **Stack using 1 Queue**, you can choose between:
* **Pop-optimized**: $O(N)$ push (rotate during push), $O(1)$ pop/top.
* **Push-optimized**: $O(1)$ push, $O(N)$ pop/top (rotate during access).

> The old notes had these two names swapped. "Push-optimized" means push is the cheap operation.

### Edge cases

![Stack using a queue edge cases](svgs/sqedge_cases.svg)

# Queue using stack

### Problem statement

Implement a first-in-first-out (FIFO) queue with stacks. The class `StackQueue` has `push(x)`, `pop()`, `peek()` and `isEmpty()`; `pop` and `peek` return -1 on an empty queue.

```text
Input:  push(4), push(2), push(3), pop(), peek()
Output: 4, 2
```

### Logic

One stack can not be used here, because a stack is a dead end. A queue could simulate a stack with one queue, because a queue has both ends open. So **two stacks** are used. Stack is LIFO: values enter at the end and leave from the same end.

**Way 1: push is O(n).** For a queue using stacks we always push the new value to the **bottom** of `s1`, so that the oldest value stays on top:

1. move everything from `s1` to `s2`;
2. push `x` to `s1`;
3. move everything back from `s2` to `s1`.

For example after `push(4)`, `push(2)`, `push(3)` the stack `s1` holds `3, 2, 4` from bottom to top, so `pop()` gives 4, as a queue (FIFO) should. `pop()` and `front()` are simple, just $O(1)$; only `push()` has to be remembered.

## O(n) push approach

![Dry run, O(n) push](svgs/qs_dry_push.svg)
```cpp
class StackQueue {
    stack<int> s1;
    stack<int> s2;

   public:
    StackQueue() {}

    void push(int x) {
        int s = s1.size();
        for (int i = 0; i < s; i++) {
            s2.push(s1.top());
            s1.pop();
        }
        s1.push(x);
        for (int i = 0; i < s; i++) {
            s1.push(s2.top());
            s2.pop();
        }
    }

    int pop() {
        if (s1.size() == 0) return -1;
        int val = s1.top();
        s1.pop();
        return val;
    }

    int peek() {
        if (s1.size() == 0) return -1;
        return s1.top();
    }

    bool isEmpty() { return s1.size() == 0; }
};
```

**Java (added):**

```java
class StackQueue {
    Stack<Integer> s1 = new Stack<>();
    Stack<Integer> s2 = new Stack<>();

    public StackQueue() {}

    public void push(int x) {
        int s = s1.size();
        for (int i = 0; i < s; i++) {
            s2.push(s1.peek());
            s1.pop();
        }
        s1.push(x);
        for (int i = 0; i < s; i++) {
            s1.push(s2.peek());
            s2.pop();
        }
    }

    public int pop() {
        if (s1.size() == 0) return -1;
        int val = s1.peek();
        s1.pop();
        return val;
    }

    public int peek() {
        if (s1.size() == 0) return -1;
        return s1.peek();
    }

    public boolean isEmpty() { return s1.size() == 0; }
}
```

## O(1) push approach (amortized)

Now push should be $O(1)$, so pop and front pay instead:

- `push(x)`: push `x` to `s1`.
- `pop()`: if `s2` is not empty, `s2.pop()`. Otherwise move all elements from `s1` to `s2`, then `s2.pop()`.
- `front()`: if `s2` is not empty, `s2.top()`. Otherwise move all elements from `s1` to `s2`, then `s2.top()`.

A single `pop()` or `front()` can be $O(n)$, but every value moves from `s1` to `s2` only once, so over many operations they are $O(1)$ on average (amortized).

Code added (the pages had only the idea):

```java
class StackQueue {
    Stack<Integer> s1 = new Stack<>();
    Stack<Integer> s2 = new Stack<>();

    public void push(int x) {
        s1.push(x);
    }

    private void moveIfNeeded() {
        if (s2.isEmpty()) {
            while (!s1.isEmpty()) s2.push(s1.pop());
        }
    }

    public int pop() {
        moveIfNeeded();
        if (s2.isEmpty()) return -1;
        return s2.pop();
    }

    public int peek() {
        moveIfNeeded();
        if (s2.isEmpty()) return -1;
        return s2.peek();
    }

    public boolean isEmpty() { return s1.isEmpty() && s2.isEmpty(); }
}
```

![Dry run, O(1) push](svgs/qs_dry_amortized.svg)

| Approach | push | pop / front |
| :-- | :-- | :-- |
| O(n) push | $O(n)$ | $O(1)$ |
| O(1) push | $O(1)$ | $O(1)$ amortized, $O(n)$ worst case for one call |

### Edge cases

![Queue using stacks edge cases](svgs/qsedge_cases.svg)
