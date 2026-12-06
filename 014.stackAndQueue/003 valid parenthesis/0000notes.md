# Valid parentheses and stack questions

Questions in this file:

1. [LeetCode 20: Valid Parentheses](#q1-leetcode-20-valid-parentheses)
2. [LeetCode 946: Validate Stack Sequences](#q2-leetcode-946-validate-stack-sequences)
3. [LeetCode 1249: Minimum Remove to Make Valid Parentheses](#q3-leetcode-1249-minimum-remove-to-make-valid-parentheses)
4. [LeetCode 32: Longest Valid Parentheses](#q4-leetcode-32-longest-valid-parentheses)

## Ways to build a stack in Java

All four types below work as a stack. The codes in this file use each of them.

| Type | push | top | pop | size |
|---|---|---|---|---|
| `Stack<Integer>` | `push(x)` | `peek()` | `pop()` | `size()` |
| `LinkedList<Integer>` | `addFirst(x)` | `getFirst()` | `removeFirst()` | `size()` |
| `ArrayList<Integer>` | `add(x)` | `get(size()-1)` | `remove(size()-1)` | `size()` |
| `ArrayDeque<Integer>` | `addFirst(x)` / `push(x)` | `getFirst()` / `peek()` | `removeFirst()` / `pop()` | `size()` |

- With `LinkedList` and `ArrayDeque`, the top of the stack is the **first** element. The **last** element is the oldest one, at the bottom.
- `ArrayDeque` keeps its items in an array and grows that array by itself when it fills up. It is usually the fastest choice.
- `LinkedList` stores one node per item and grows for as long as memory lasts.
- **Push indexes, not characters.** From an index you can always read the character with `s.charAt(idx)`, and the index also tells you *where* that character was. Q3 and Q4 need that position.
- **Check before you look at the top.** `getFirst()` or `peek()` on an empty stack throws an exception. Always check `size() != 0` first, or push a sentinel such as `-1` so the stack is never empty (Q4).

### Side note: what `static` means and how a program sits in memory

- Writing `static` before a function means it belongs to the file or class itself, not to one object.
- Compiling produces a second file:
  - C++: `.cpp` → `.exe`;
  - Java: `.java` → `.class`.
- When the program runs, its memory is split into parts:
  - **Text**: the compiled code.
  - **Static / global data**: static and global variables, in an initialised part and an uninitialised part.
  - **Stack**: function calls and local variables.
  - **Heap**: objects created with `new`.

---

# Q1. LeetCode 20: Valid Parentheses

Given a string `s` containing just the characters `'('`, `')'`, `'{'`, `'}'`, `'['` and `']'`, determine if the input string is valid.

An input string is valid if:

1. Open brackets must be closed by the same type of brackets.
2. Open brackets must be closed in the correct order.
3. Every close bracket has a corresponding open bracket of the same type.

**Example 1:** `s = "()"` → `true`

**Example 2:** `s = "()[]{}"` → `true`

**Example 3:** `s = "(]"` → `false`

**Constraints:**

- `1 <= s.length <= 10^4`
- `s` consists of parentheses only `'()[]{}'`.

### Idea

The bracket that closes must match the **most recently opened** bracket that is still open. "Most recent first" is exactly what a stack gives you.

- An open bracket is pushed.
- A close bracket pops the top, and the two must be the same type.
- The string is invalid if:
  - a close bracket arrives when the stack is empty (too many closes);
  - the popped top is a different type;
  - the stack is not empty at the end (too many opens).

### Approach 1: map trick (Java)

Each open bracket gets a negative number and its close bracket the same positive number:

- `(` = -1 and `)` = +1;
- `{` = -2 and `}` = +2;
- `[` = -3 and `]` = +3.

So:

- `value < 0` means the bracket opens.
- Two brackets are a pair exactly when `value(top) + value(close) == 0`.

```java
class Solution {
    public boolean isValid(String s) {
        Map<Character, Integer> myMap = new HashMap<>() {{
                put('(',-1);
                put('{',-2);
                put('[',-3);
                put(')',1);
                put('}',2);
                put(']',3);
        }};

        LinkedList<Character>stk=new LinkedList<>();

        for(int i=0;i<s.length();i++){
            char ch=s.charAt(i);
            if(myMap.get(ch)<0) stk.addFirst(ch);
            else{
                if(stk.size()==0) return false;
                char top=stk.removeFirst();
                if(myMap.get(top)+myMap.get(ch)!=0) return false;
            }
        }
        return stk.size()==0;
    }
}
```

### Approach 2: if-else checks (Java)

This is the same stack logic, written with plain comparisons. It adds two early exits:

- If the **first** character is a closing bracket, it can never be matched → `false`.
- If the **last** character is an opening bracket, it can never be closed → `false`.

```java
// 20
public boolean isValid(String str) {
    if (str.length() == 0)
        return true;
    int n = str.length();
    if (str.charAt(0) == ')' || str.charAt(0) == ']' || str.charAt(0) == '}')
        return false;
    if (str.charAt(n - 1) == '(' || str.charAt(n - 1) == '[' || str.charAt(n - 1) == '{')
        return false;

    Stack<Character> st = new Stack<>();
    for (int i = 0; i < n; i++) {
        char ch = str.charAt(i);
        if (ch == '(' || ch == '[' || ch == '{')
            st.push(ch);
        else {
            if (st.size() == 0) // more no of closing brackets
                return false;
            else if (ch == ')' && st.peek() != '(')
                return false;
            else if (ch == ']' && st.peek() != '[')
                return false;
            else if (ch == '}' && st.peek() != '{')
                return false;
            else
                st.pop();
        }
    }

    return st.size() == 0; // st.size() != 0; // means No of Opening Brackets
}
```

`st.size() == 0` inside the loop means a closing bracket arrived with nothing open before it: there are more closing brackets than opening ones.

### Dry run

The animation runs `"{[()]}"` (valid) and then `"([)]"` (wrong order). The small number under each character is its map value.

![Q1 dry run](svgs/va_dry.svg)

### Time and space

- **Time:** O(n). Each character is pushed or popped once.
- **Space:** O(n). In the worst case the whole string is open brackets, all on the stack.

### Edge cases

![Q1 edge cases](svgs/vaedge_cases.svg)

---

# Q2. LeetCode 946: Validate Stack Sequences

Given two integer arrays `pushed` and `popped`, each with distinct values, return `true` if this could have been the result of a sequence of push and pop operations on an initially empty stack, or `false` otherwise.

**Example 1:** `pushed = [1,2,3,4,5]`, `popped = [4,5,3,2,1]` → `true`

push(1), push(2), push(3), push(4), pop() → 4, push(5), pop() → 5, pop() → 3, pop() → 2, pop() → 1.

**Example 2:** `pushed = [1,2,3,4,5]`, `popped = [4,3,5,1,2]` → `false`

1 cannot be popped before 2.

**Constraints:**

- `1 <= pushed.length <= 1000`
- `0 <= pushed[i] <= 1000`
- All the elements of `pushed` are unique.
- `popped.length == pushed.length`
- `popped` is a permutation of `pushed`.

### Idea

Simulate the stack:

- `i` points at the next value in `popped` that we still need to pop.
- Walk through `pushed`, pushing each value. After **every** push, pop while the top equals `popped[i]`, moving `i` forward each time.
- Never pop early: a value that is not the next one to pop must wait on the stack, because a later pop may need it.
- At the end the answer is `i == n`, meaning every value in `popped` was matched in order.

Worked through on example 1:

- `popped[0] = 4`, so push 1, 2, 3, 4; then 4 is on top and gets popped.
- `popped[1] = 5` is not on top, so push 5 and pop it.
- 3, 2, 1 are now on top one after another, so pop them.

### First attempt (wrong)

```java
class Solution {
    public boolean validateStackSequences(int[] pushed, int[] popped) {
        int j=0;
        LinkedList<Integer>stk=new LinkedList<>();
        stk.addFirst(-1);
        for(int i=0;i<pushed.length;){
            if(stk.size()==1||stk.getFirst()!=popped[j]){
                while(i<pushed.length && stk.getFirst()!=popped[j]){
                    stk.addFirst(pushed[i]);
                    i++;
                }
            }
            stk.removeFirst();
            j++;
        }
        return stk.size()==1;
    }
}
```

- The `-1` is pushed first so that `getFirst()` never runs on an empty stack.
- The real problem is that the `for` loop is driven by pushes. Once the last value is pushed (`i == pushed.length`), the loop ends even though pops are still waiting.
- On example 1 it stops with 3, 2, 1 still on the stack and returns `false`. Random testing found 1,712 wrong answers in 4,000 tests.

![Why the first attempt fails](svgs/vbw_dry.svg)

### Correct code (Java)

```java
class Solution {
    public boolean validateStackSequences(int[] pushed, int[] popped) {
        LinkedList<Integer>stk=new LinkedList<>();
        int i=0;
        int n=popped.length;
        for(int val:pushed){
            stk.addFirst(val);
            while(stk.size()!=0 &&stk.getFirst()==popped[i]){
                stk.removeFirst();
                i++;
            }
        }
        return i==n;
    }
}
```

- `stk.size() != 0` must be checked **before** `getFirst()`. After a few pops the stack can become empty, and `getFirst()` on an empty list throws.
- The return value must be `i == n`: every popped value was matched. `stk.size() == 0` gives the same answer.
- Writing `i != n` returns the opposite answer every time.

### Dry run

The animation runs example 1 (true), then example 2 (false). `val` walks along `pushed`, and `i` walks along `popped`.

![Q2 dry run](svgs/vb_dry.svg)

### Time and space

- **Time:** O(n). Each value is pushed once and popped at most once, so the inner `while` runs at most n times in total.
- **Space:** O(n) for the stack.

### Edge cases

![Q2 edge cases](svgs/vbedge_cases.svg)

---

# Q3. LeetCode 1249: Minimum Remove to Make Valid Parentheses

Given a string `s` of `'('`, `')'` and lowercase English characters.

Your task is to remove the minimum number of parentheses (`'('` or `')'`, in any positions) so that the resulting parentheses string is valid, and return **any** valid string.

Formally, a parentheses string is valid if and only if:

- it is the empty string, contains only lowercase characters, or
- it can be written as `AB` (`A` concatenated with `B`), where `A` and `B` are valid strings, or
- it can be written as `(A)`, where `A` is a valid string.

**Example 1:** `s = "lee(t(c)o)de)"` → `"lee(t(c)o)de"` (`"lee(t(co)de)"` and `"lee(t(c)ode)"` would also be accepted)

**Example 2:** `s = "a)b(c)d"` → `"ab(c)d"`

**Example 3:** `s = "))(("` → `""` (an empty string is also valid)

**Constraints:**

- `1 <= s.length <= 10^5`
- `s[i]` is either `'('`, `')'`, or a lowercase English letter.

### Idea

The brackets to remove are exactly the ones that never find a partner. The work is in two passes.

**Pass 1: find the unmatched brackets.** Push the **index** of each bracket:

- `(` → push its index.
- `)` → if the top of the stack is a `(`, they pair up, so pop. Otherwise this `)` has no partner, so push its index too.
- Letters are ignored.

At the end the stack holds only the indexes of unmatched brackets.

**Pass 2: rebuild the string.** Walk the string with `i` and skip every index that is in the stack.

- The bottom of the stack holds the smallest index, and the indexes increase towards the top.
- So a second pointer `j` can walk the stack from the bottom, moving forward each time `i == stk[j]`.
- Removing only the unmatched brackets is the minimum possible, because every one of them breaks validity on its own.

### Approach 1: ArrayList as the stack (Java)

```java
class Solution {
    public String minRemoveToMakeValid(String s) {
        StringBuilder sb=new StringBuilder();
        List<Integer>stk=new ArrayList<>();
        for(int i=0;i<s.length();i++){
            char ch=s.charAt(i);
            if(ch=='(') stk.add(i);
            else if(ch==')'){
                if(stk.size()==0) {
                    stk.add(i);
                    continue;
                }
                char tos=s.charAt(stk.get(stk.size()-1));
                if(ch==tos) stk.add(i);
                else stk.remove(stk.size()-1);
            }
        }
        int j=0;
        for(int i=0;i<s.length();i++){
            if(j<stk.size() && i==stk.get(j)){
                j++;
                continue;
            }
            sb.append(s.charAt(i));
        }
        return sb.toString();
    }
}
```

- `if (stk.size() == 0)` handles a `)` that arrives when nothing is open, such as both `)` in `"))(("`.
- `j < stk.size()` must be checked before `stk.get(j)`. Once every removed index has been passed, `get(j)` would go out of range.

### Approach 2: ArrayDeque as the stack (Java)

The logic is the same. The top is `getFirst()`, and the bottom (smallest index) is `getLast()`, so pass 2 removes items from the bottom end.

```java
// 1249
public String minRemoveToMakeValid(String s) {
    ArrayDeque<Integer> st = new ArrayDeque<>();
    int n = s.length();
    for (int i = 0; i < n; i++) {
        char ch = s.charAt(i);
        if (ch == '(')
            st.addFirst(i);
        else if (ch == ')') {
            if (st.size() != 0 && s.charAt(st.getFirst()) == '(')
                st.removeFirst();
            else
                st.addFirst(i);
        }
    }

    StringBuilder ans = new StringBuilder();
    for (int i = 0; i < n; i++) {
        if (st.size() != 0 && st.getLast() == i) {
            st.removeLast();
            continue;
        }

        ans.append(s.charAt(i));
    }

    return ans.toString();
}
```

The condition `st.size() != 0 && s.charAt(st.getFirst()) == '('` does both checks in one line:

- the stack is not empty;
- the top is an opening bracket.

### Dry run

`s = "(a))b(c)d("` has an extra `)` at index 3 and an extra `(` at index 9.

- **Pass 1** fills the stack with `[3, 9]`.
- **Pass 2** skips indexes 3 and 9. `j` is the arrow on the stack.

![Q3 dry run](svgs/vc_dry.svg)

### Time and space

- **Time:** O(n), one pass to fill the stack and one pass to rebuild.
- **Space:** O(n) for the stack and the answer.

### Edge cases

![Q3 edge cases](svgs/vcedge_cases.svg)

---

# Q4. LeetCode 32: Longest Valid Parentheses

Given a string containing just the characters `'('` and `')'`, return the length of the longest valid (well-formed) parentheses **substring**.

**Example 1:** `s = "(()"` → `2` (the longest valid substring is `"()"`)

**Example 2:** `s = ")()())"` → `4` (the longest valid substring is `"()()"`)

**Example 3:** `s = ""` → `0`

**Constraints:**

- `0 <= s.length <= 3 * 10^4`
- `s[i]` is `'('` or `')'`.

### What the question asks

**Substring** means one block of characters that are next to each other. Two valid pieces separated by a bad character are two separate answers, not one.

![What the question asks](svgs/vdw_dry.svg)

### Wrong code (answers a different question)

This code counts how many brackets get a partner: the length minus the unmatched ones. That is the longest valid **subsequence**, not substring.

```java
class Solution {
    private int helper(String s){
        LinkedList<Integer>stk=new LinkedList<>();
        for(int i=0;i<s.length();i++){
            char ch=s.charAt(i);
            if(ch=='(') stk.addFirst(i);
            else{
                if (stk.size() != 0 && s.charAt(stk.getFirst()) == '(')
                    stk.removeFirst();
                else stk.addFirst(i);
            }
        }
        return stk.size();
    }
    public int longestValidParentheses(String s) {
        return s.length()-helper(s);
    }
}
```

- For `"()(()"` it returns 4, but the answer is 2.
- Random testing found 1,224 wrong answers in 4,000 tests.

### Idea: keep a "wall" index under every valid run

- Push `-1` first. The stack holds the indexes of brackets that are not matched yet.
- Whatever index sits on top is the position **just before** the valid run that ends at `i`. Call it the wall.
- When `s[i] == ')'` and the top is a `(`:
  - pop it; the new top is the wall;
  - the valid run is everything after the wall up to `i`, that is the range `(wall, i]`;
  - its length is `i - wall`.
- In every other case push `i`:
  - a `(` waits for its partner;
  - a `)` with no partner becomes the new wall.

### Why `i - top` (half-open range) and not `i - x + 1`

Range lengths:

- `(a, b] = b - a`
- `[a, b] = b - a + 1`
- `(a, b) = b - a - 1`

Another option is to compute `[open index, i]` = `i - open + 1` first and then pop. That measures only the **innermost pair** each time.

Example: `s = "()(())"`. With that option:

- at i = 1 the range `[0, 1]` has length 2;
- at i = 4 the range `[3, 4]` has length 2;
- at i = 5 the range `[2, 5]` has length 4.

The best it finds is 4, but the whole string is one valid block of length 6.

Popping **first** and measuring from the element below works better:

- After the pop, everything between the new top and `i` has already been matched.
- Valid runs that touch each other join on their own: `(a, b] + (b, c] = (c - b) + (b - a) = c - a`.
- So a run like `"()"` followed by `"(())"` is measured as one block of 6.

### Code (Java, `Stack`)

```java
class Solution {
    public int longestValidParentheses(String s) {
        int n = s.length();
        Stack<Integer> st = new Stack<>();
        st.push(-1);
        int len = 0;
        for (int i = 0; i < n; i++) {
            if (st.peek() != -1 && s.charAt(st.peek()) == '(' && s.charAt(i) == ')') {
                st.pop();
                len = Math.max(len, i - st.peek());
            } else {
                st.push(i);
            }
        }

        return len;
    }
}
```

### Code (Java, `LinkedList`)

The logic is the same. Because `-1` is always at the bottom, the stack is never empty, so there is no `size() == 0` check: `st.getFirst() != -1` replaces it.

```java
class Solution {
    public int longestValidParentheses(String s) {
        int n = s.length();
        LinkedList<Integer> st = new LinkedList<>();
        st.addFirst(-1);
        int len = 0;
        for (int i = 0; i < n; i++) {
            if (st.getFirst() != -1 && s.charAt(st.getFirst()) == '(' && s.charAt(i) == ')') {
                st.removeFirst();
                len = Math.max(len, i - st.getFirst());
            } else {
                st.addFirst(i);
            }
        }

        return len;
    }
}
```

### Dry run

`s = ")()(())("`, answer 6.

- The `)` at index 0 becomes a wall.
- At i = 6, `"()"` and `"(())"` join into one run `(0, 6]`.

![Q4 dry run](svgs/vd_dry.svg)

### Time and space

- **Time:** O(n). Each index is pushed and popped at most once.
- **Space:** O(n) for the stack.

### New code: mark the bad indexes, then find the longest run

This is the other method: unmatched indexes are marked 0 and everything else 1, and the answer is the longest block of 1s.

- Every unmatched bracket breaks the string.
- Between two breaks, everything is matched and therefore valid.

```java
class Solution {
    public int longestValidParentheses(String s) {
        int n = s.length();
        boolean[] bad = new boolean[n];
        ArrayDeque<Integer> st = new ArrayDeque<>();
        for (int i = 0; i < n; i++) {
            if (s.charAt(i) == '(') st.push(i);
            else if (!st.isEmpty()) st.pop();
            else bad[i] = true;
        }
        while (!st.isEmpty()) bad[st.pop()] = true;
        int best = 0, run = 0;
        for (int i = 0; i < n; i++) {
            if (bad[i]) run = 0;
            else best = Math.max(best, ++run);
        }
        return best;
    }
}
```

![Mark method dry run](svgs/vdm_dry.svg)

- **Time:** O(n).
- **Space:** O(n) for `bad` and the stack.

### New code (better space): two counters, O(1) space

Scan left to right and count `open` and `close`:

- When `open == close`, the part since the last reset is valid, with length `2 * close`.
- When `close > open`, a `)` has no partner, so reset both counters to 0.

This misses runs where `open` stays ahead, such as `"(()"`. A second scan from right to left, with the roles swapped, catches those.

```java
class Solution {
    public int longestValidParentheses(String s) {
        int open = 0, close = 0, best = 0, n = s.length();
        for (int i = 0; i < n; i++) {
            if (s.charAt(i) == '(') open++; else close++;
            if (open == close) best = Math.max(best, 2 * close);
            else if (close > open) open = close = 0;
        }
        open = close = 0;
        for (int i = n - 1; i >= 0; i--) {
            if (s.charAt(i) == '(') open++; else close++;
            if (open == close) best = Math.max(best, 2 * open);
            else if (open > close) open = close = 0;
        }
        return best;
    }
}
```

![Two counters dry run](svgs/vdc_dry.svg)

- **Time:** O(n), two passes.
- **Space:** O(1).

### Edge cases

![Q4 edge cases](svgs/vdedge_cases.svg)

---

## Handwritten pages

![page 1](<003class 3 valid parenthesis and ques_231121_163402.jpg>)
![page 2](<003class 3 valid parenthesis and ques_231121_163402(1).jpg>)
![page 3](<003class 3 valid parenthesis and ques_231121_163402(2).jpg>)
![page 4](<003class 3 valid parenthesis and ques_231121_163402(3).jpg>)
![page 5](<003class 3 valid parenthesis and ques_231121_163402(4).jpg>)
![page 6](<003class 3 valid parenthesis and ques_231121_163402(5).jpg>)
![page 7](<003class 3 valid parenthesis and ques_231121_163402(6).jpg>)
![page 8](<003class 3 valid parenthesis and ques_231121_163402(7).jpg>)
![page 9](<003class 3 valid parenthesis and ques_231121_163402(8).jpg>)
![page 10](<003class 3 valid parenthesis and ques_231121_163402(9).jpg>)
![page 11](<003class 3 valid parenthesis and ques_231121_163402(10).jpg>)
![page 12](<003class 3 valid parenthesis and ques_231121_163402(11).jpg>)
![page 13](<003class 3 valid parenthesis and ques_231121_163402(12).jpg>)
![page 14](<003class 3 valid parenthesis and ques_231121_163402(13).jpg>)
![page 15](<003class 3 valid parenthesis and ques_231121_163402(14).jpg>)
![page 16](<003class 3 valid parenthesis and ques_231121_163402(15).jpg>)
