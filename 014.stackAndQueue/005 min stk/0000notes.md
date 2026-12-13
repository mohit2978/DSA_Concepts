# Remove Duplicate Letters and Min Stack

Three questions:
1. LC 316 Remove Duplicate Letters
2. LC 1081 Smallest Subsequence of Distinct Characters (the same question as Q1)
3. LC 155 Min Stack

---

# Q1. LC 316 — Remove Duplicate Letters (Medium)

### Problem description

Given a string `s`, remove duplicate letters so that every letter appears once and only once. You must make sure your result is **the smallest in lexicographical order** among all possible results.

### Constraints

- `1 <= s.length <= 10^4`
- `s` consists of lowercase English letters.

### Examples

- **Example 1:** `s = "bcabc"` → `"abc"`
- **Example 2:** `s = "cbacdcbc"` → `"acdb"`

![Remove duplicate letters: what it asks](svgs/rd_ask.svg)

### First attempt — TreeSet (wrong)

```java
class Solution {
    public String removeDuplicateLetters(String s) {
        Set<Character> set = new TreeSet<>();
        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);
            set.add(ch);
        }
        StringBuilder sb = new StringBuilder();
        var it = set.iterator();
        while (it.hasNext()) {
            sb.append(it.next());
        }
        return sb.toString();
    }
}
```

> **Why it fails (tested, 540/1505 correct):** a `TreeSet` sorts the letters. But letters can only be **deleted**, not moved. For `"cbacdcbc"` it returns `"abcd"`, which is not possible, because the only `d` comes before the last `b`. The answer is `"acdb"`. The question asks for the smallest **possible** order, not the sorted order.

![Why sorting with a TreeSet is wrong](svgs/rd_wrong.svg)

### Java code

```java
class Solution {
    public String removeDuplicateLetters(String s) {
        int n = s.length();
        StringBuilder st = new StringBuilder();
        boolean[] vis = new boolean[26];
        int[] freq = new int[26];

        for (int i = 0; i < n; i++)
            freq[s.charAt(i) - 'a']++;

        for (int i = 0; i < n; i++) {
            char ch = s.charAt(i);
            freq[ch - 'a']--;
            if (vis[ch - 'a'])
                continue;

            while (st.length() != 0 && st.charAt(st.length() - 1) > ch && freq[st.charAt(st.length() - 1) - 'a'] > 0) {
                char rch = st.charAt(st.length() - 1); // st.peek();
                vis[rch - 'a'] = false;
                st.deleteCharAt(st.length() - 1); // st.pop();
            }

            vis[ch - 'a'] = true;
            st.append(ch);
        }

        return st.toString();
    }
}
```

### The logic

This is the same idea as LC 402 Remove K Digits: a smaller letter should come first, so it pops the bigger ones before it. Here there are two extra rules.

- **`freq[ch]`** = how many more of this letter are still coming. Count all letters first, and subtract 1 at each step.
- **`vis[ch]`** = is this letter in the stack now?

For each letter `ch`:
1. `freq[ch]--`.
2. If `vis[ch]` is true, skip it, because the stack already has one.
3. While the top is **bigger** than `ch` **and** `freq[top] > 0`, pop the top and set its `vis` to false. It comes again later, so it can be added again.
4. Push `ch` and set `vis[ch] = true`.

**If `freq[top] == 0`, the top stays**, even if it is bigger. It is the last one of that letter, and every letter must appear once.

The `StringBuilder` is used as the stack, so at the end it is already the answer.

![The logic: pop only if the letter comes again](svgs/rd_logic.svg)

### Dry run

![Remove duplicate letters dry run on cbacdcbc](svgs/rd_dry.svg)

### Time and space complexity

- **Time:** `O(n)`. Each character is pushed at most once and popped at most once.
- **Space:** `O(1)`. `freq` and `vis` have 26 cells, and the stack holds at most 26 letters (and it is the output).

**Array or HashMap?** A `HashMap` insert or delete is `O(1)` on average, but a single operation can be slower in the worst case when many keys collide. For 26 letters, an `int[26]` is always `O(1)`, and it is simpler.

![Remove duplicate letters edge cases](svgs/rdedge_cases.svg)

---

# Q2. LC 1081 — Smallest Subsequence of Distinct Characters (Medium)

### Problem description

Given a string `s`, return the **lexicographically smallest subsequence** of `s` that contains all the distinct characters of `s` exactly once.

### Constraints

- `1 <= s.length <= 1000`
- `s` consists of lowercase English letters.

### Examples

- **Example 1:** `s = "bcabc"` → `"abc"`
- **Example 2:** `s = "cbacdcbc"` → `"acdb"`

![Smallest subsequence of distinct characters: what it asks](svgs/ss_ask.svg)

### Java code

The same code as Q1. Only the method name is different.

```java
class Solution {
    public String smallestSubsequence(String s) {
        int n = s.length();
        StringBuilder st = new StringBuilder();
        boolean[] vis = new boolean[26];
        int[] freq = new int[26];

        for (int i = 0; i < n; i++)
            freq[s.charAt(i) - 'a']++;

        for (int i = 0; i < n; i++) {
            char ch = s.charAt(i);
            freq[ch - 'a']--;
            if (vis[ch - 'a'])
                continue;

            while (st.length() != 0 && st.charAt(st.length() - 1) > ch && freq[st.charAt(st.length() - 1) - 'a'] > 0) {
                char rch = st.charAt(st.length() - 1); // st.peek();
                vis[rch - 'a'] = false;
                st.deleteCharAt(st.length() - 1); // st.pop();
            }

            vis[ch - 'a'] = true;
            st.append(ch);
        }

        return st.toString();
    }
}
```

### The logic

"Delete duplicate letters" and "pick a subsequence with every distinct letter once" mean the same thing. So the logic of Q1 works without any change.

### Dry run

![Smallest subsequence dry run on bcabc](svgs/ss_dry.svg)

### Time and space complexity

- **Time:** `O(n)`
- **Space:** `O(1)`, at most 26 letters

![Smallest subsequence edge cases](svgs/ssedge_cases.svg)

---

# Q3. LC 155 — Min Stack (Medium)

### Problem description

Design a stack that supports push, pop, top, and retrieving the minimum element in **constant time**.

Implement the `MinStack` class:
- `MinStack()` initializes the stack object.
- `void push(int val)` pushes the element `val` onto the stack.
- `void pop()` removes the element on the top of the stack.
- `int top()` gets the top element of the stack.
- `int getMin()` retrieves the minimum element in the stack.

You must implement a solution with `O(1)` time complexity for each function.

### Constraints

- `-2^31 <= val <= 2^31 - 1`
- Methods `pop`, `top` and `getMin` will always be called on **non-empty** stacks.
- At most `3 * 10^4` calls will be made to `push`, `pop`, `top`, and `getMin`.

### Examples

- **Example 1:** `push(-2)`, `push(0)`, `push(-3)`, then:
  - `getMin()` → `-3`
  - `pop()`
  - `top()` → `0`
  - `getMin()` → `-2`

![Min stack: what it asks](svgs/mn_ask.svg)

### First version — `int val` (wrong for large numbers)

```java
class MinStack {
    long min;
    Stack<Long> stk;

    public MinStack() {
        stk = new Stack<>();
        min = 0;
    }

    public void push(int value) {
        if (stk.size() == 0) {
            stk.push((long) value);
            min = value;
            return;
        }
        if (value >= min)
            stk.push((long) value);
        else {
            stk.push(2L * value - min);
            min = value;
        }
    }

    public void pop() {
        int val = (int) (long) stk.peek();   // BUG: the encoded value may not fit in an int
        if (val >= min)
            stk.pop();
        else {
            int prevMin = (int) (2 * min - val);
            stk.pop();
            min = prevMin;
        }
    }

    public int top() {
        int val = (int) (long) stk.peek();   // BUG: the same here
        if (val >= min)
            return val;
        else {
            return (int) min;
        }
    }

    public int getMin() {
        return (int) min;
    }
}
```

> **Why it fails:** the stored value `2 * value - min` may not fit in an `int`, so it is cut off when it is read back into `int val`. For `push(10)`, `push(-2147483648)`, `top()` returns `-10`. In the tests it was correct for all small values, but for only 1111 of 1501 cases with very large values.

![Why int val breaks for large numbers](svgs/mn_overflow.svg)

### Java code — one stack, `O(1)` extra space

`val` and `min` are `long`. The cast to `int` happens only when returning.

```java
class MinStack {
    long min;
    Stack<Long> stk;

    public MinStack() {
        stk = new Stack<>();
        min = 0;
    }

    public void push(int value) {
        long val = value;

        if (stk.isEmpty()) {
            stk.push(val);
            min = val;
            return;
        }

        if (val >= min) {
            stk.push(val);
        } else {
            // Encode: 2 * val - min  (always smaller than the new min)
            stk.push(2 * val - min);
            min = val;
        }
    }

    public void pop() {
        if (stk.isEmpty()) return;

        long val = stk.pop();

        if (val < min) {
            // Encoded value: restore the previous min
            min = 2 * min - val;
        }
        // If val >= min, it was a normal push, so min does not change
    }

    public int top() {
        if (stk.isEmpty()) return -1;

        long val = stk.peek();

        if (val < min) {
            // Encoded value: the real top is the current min
            return (int) min;
        }
        return (int) val;
    }

    public int getMin() {
        return (int) min;
    }
}
```

### The logic

**The problem:** when a new minimum arrives, we must also remember the **old** minimum, because it must come back after the pop. The simple way is a second stack with the minimum at every level, which needs `O(n)` extra space.

**The trick:** hide the old minimum inside the pushed value.

| Operation | Normal value (`val >= min`) | New minimum (`val < min`) |
|---|---|---|
| **push** | store `val` | store `2 * val - min`, then `min = val` |
| **top** | return the stored value | return `min` |
| **pop** | just pop | `min = 2 * min - stored`, then pop |

**Why does the flag work?**
- For a new minimum, `val < min`, so `val - min < 0`.
- Add `val` to both sides: `2 * val - min < val`.
- `val` is the new `min`. So the stored number is always **smaller than the new `min`**.
- A normal value is never smaller than `min`. So `top < min` means "this is an encoded value".

![The logic: hide the old minimum in the pushed value](svgs/mn_encode.svg)

**How does the old minimum come back?**
- `stored = 2 * min - oldMin`, where `min` is the current minimum.
- So `oldMin = 2 * min - stored`.

![The logic: getting the old minimum back](svgs/mn_decode.svg)

### Dry run 1 — Example 1

![Min stack dry run on Example 1](svgs/mn_dry1.svg)

### Dry run 2 — push 3, 5, 2, 1, then pop

![Min stack dry run with two encoded values](svgs/mn_dry2.svg)

### Time and space complexity

| | Time per call | Extra space (besides the stack itself) |
|---|---|---|
| Two stacks | `O(1)` | `O(n)` for the second stack |
| One stack + `min` | `O(1)` | `O(1)` |

![Min stack edge cases](svgs/mnedge_cases.svg)

