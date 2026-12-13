# Asteroid Collision, Largest Rectangle and Related Stack Questions

Five questions:
1. LC 735 Asteroid Collision
2. LC 84 Largest Rectangle in Histogram
3. LC 85 Maximal Rectangle
4. LC 221 Maximal Square
5. LC 402 Remove K Digits

---

# Q1. LC 735 — Asteroid Collision (Medium)

### Problem description

We are given an array `asteroids` of integers representing asteroids in a row.

For each asteroid, the absolute value represents its size, and the sign represents its direction (positive meaning right, negative meaning left). Each asteroid moves at the same speed.

Find out the state of the asteroids after all collisions. If two asteroids meet, the smaller one will explode. If both are the same size, both will explode. Two asteroids moving in the same direction will never meet.

### Constraints

- `2 <= asteroids.length <= 10^4`
- `-1000 <= asteroids[i] <= 1000`
- `asteroids[i] != 0`

### Examples

- **Example 1:** `asteroids = [5,10,-5]` → `[5,10]`. The 10 and -5 collide resulting in 10. The 5 and 10 never collide.
- **Example 2:** `asteroids = [8,-8]` → `[]`. The 8 and -8 collide, exploding each other.
- **Example 3:** `asteroids = [10,2,-5]` → `[10]`. The 2 and -5 collide resulting in -5. The 10 and -5 collide resulting in 10.

![Asteroid collision: what it asks](svgs/as_ask.svg)

### First attempt (wrong)

```java
class Solution {
    public int[] asteroidCollision(int[] asteroids) {
        List<Integer> stk = new ArrayList<>();
        stk.add(0);
        for (int i = 1; i < asteroids.length; i++) {
            int tos = asteroids[stk.get(stk.size() - 1)];
            int val = asteroids[i];
            while (stk.size() > 0 && tos * val < 0) {
                tos = Math.abs(tos);
                val = Math.abs(val);
                if (tos == val) {
                    stk.remove(stk.size() - 1);
                } else if (tos < val) {
                    stk.set(stk.size() - 1, i);
                }
                tos = asteroids[stk.get(stk.size() - 1)];
            }
            if (stk.size() == 0 || tos * val > 0) stk.add(i);
        }
        int[] res = new int[stk.size()];
        for (int i = 0; i < stk.size(); i++) {
            res[i] = asteroids[stk.get(i)];
        }
        return res;
    }
}
```

> **Why it fails (tested, 173/1504 correct):**
> - `tos * val < 0` is true for `+ then -` **and** for `- then +`. But `- then +` move away from each other. For `[-2, 1]` nothing is ever removed, so the loop never ends.
> - After the last pop, it reads `stk.get(-1)`, which throws an exception (`[8, -8]`).
> - `Math.abs()` removes the sign, so the direction is lost. For `[5, 10, -5]` the -5 is pushed.

![Why the first attempt is wrong](svgs/as_wrong.svg)

### Java code

```java
class Solution {
    public int[] asteroidCollision(int[] arr) {
        LinkedList<Integer> stk = new LinkedList<>();

        int n = arr.length;
        for (int ele : arr) {
            if (ele > 0) {
                stk.addFirst(ele);
                continue;
            }

            while (stk.size() != 0 && stk.getFirst() > 0 && stk.getFirst() < -ele)
                stk.removeFirst();
            if (stk.size() == 0 || stk.getFirst() < 0)
                stk.addFirst(ele);
            else if (stk.getFirst() == -ele)
                stk.removeFirst();

        }

        int[] ans = new int[stk.size()];
        int idx = stk.size() - 1;
        while (stk.size() != 0) {
            ans[idx--] = stk.getFirst();
            stk.removeFirst();
        }

        return ans;
    }
}
```

### The logic

The stack holds the asteroids that are still alive. There are four cases, and only one is a collision:

| Top of the stack | Incoming | Result |
|---|---|---|
| `+` | `+` | same direction, no collision |
| `-` | `-` | same direction, no collision |
| `-` | `+` | moving away from each other, no collision |
| `+` | `-` | **collision** |

So:
- **Incoming `+`:** always push.
- **Incoming `-`:**
  1. While the top is `+` and smaller than the incoming one, pop it (it explodes).
  2. If the stack is empty or the top is `-`, push the incoming one.
  3. If the top has the same size, pop it. Both explode, so do not push.
  4. If the top is bigger, the incoming one explodes. Do nothing.

![The logic: only + then - can collide](svgs/as_logic.svg)

### Dry run

![Asteroid collision dry run](svgs/as_dry.svg)

### Time and space complexity

- **Time:** `O(n)`. Each asteroid is pushed once and popped at most once.
- **Space:** `O(n)` for the stack.

![Asteroid collision edge cases](svgs/asedge_cases.svg)

---

# Q2. LC 84 — Largest Rectangle in Histogram (Hard)

### Problem description

Given an array of integers `heights` representing the histogram's bar height where the width of each bar is `1`, return the area of the largest rectangle in the histogram.

### Constraints

- `1 <= heights.length <= 10^5`
- `0 <= heights[i] <= 10^4`

### Examples

- **Example 1:** `heights = [2,1,5,6,2,3]` → `10`. The largest rectangle covers bars 2 and 3 with height 5.
- **Example 2:** `heights = [2,4]` → `4`

![Largest rectangle in histogram: what it asks](svgs/lr_ask.svg)

### Java code — solution 1, next smaller on both sides

```java
class Solution {
  public int[] nextsmallertor(int[] heights) {
    int[] res = new int[heights.length];
    Stack<Integer> stk = new Stack<>();
    stk.push(0);
    // to right so move left to right
    for (int i = 1; i < heights.length; i++) {
      while (stk.size() > 0 && heights[stk.peek()] > heights[i]) {
        res[stk.peek()] = i;
        stk.pop();
      }
      stk.push(i);
    }
    while (stk.size() > 0) {
      res[stk.peek()] = heights.length;
      stk.pop();
    }
    return res;
  }

  public int[] nextsmallertol(int[] heights) {
    int[] res = new int[heights.length];
    Stack<Integer> stk = new Stack<>();
    stk.push(heights.length - 1);
    // to left so move right to left
    for (int i = heights.length - 1; i >= 0; i--) {
      while (stk.size() > 0 && heights[stk.peek()] > heights[i]) {
        res[stk.peek()] = i;
        stk.pop();
      }
      stk.push(i);
    }
    while (stk.size() > 0) {
      res[stk.peek()] = -1;
      stk.pop();
    }
    return res;
  }

  public int largestRectangleArea(int[] heights) {
    int[] res1 = nextsmallertor(heights);
    int[] res2 = nextsmallertol(heights);
    int mxarea = 0;
    for (int i = 0; i < heights.length; i++) {
      int area = 0;
      int width = res1[i] - res2[i] - 1;
      area = width * heights[i];
      if (area > mxarea) mxarea = area;
    }

    return mxarea;
  }
}
```

### Java code — solution 2, one pass

```java
class Solution {
    public int largestRectangleArea(int[] heights) {
        int n = heights.length;
        Stack<Integer> st = new Stack<>();
        st.push(-1);
        int maxArea = 0;

        int i = 0;
        while (i < n) {
            while (st.peek() != -1 && heights[st.peek()] >= heights[i]) {
                int idx = st.peek();
                st.pop();

                int h = heights[idx];
                int w = i - st.peek() - 1;
                maxArea = Math.max(maxArea, h * w);
            }

            st.push(i++);
        }

        while (st.peek() != -1) {
            int idx = st.peek();
            st.pop();

            int h = heights[idx];
            int w = n - st.peek() - 1;
            maxArea = Math.max(maxArea, h * w);
        }

        return maxArea;
    }
}
```

### The logic — solution 1

- Take each bar as the **height** of the rectangle. It can stretch left and right until the first **smaller** bar on each side.
- `width = (next smaller on the right) - (next smaller on the left) - 1`. Both walls are excluded.
- `area = width * height`. Keep the maximum.
- If there is no smaller bar, the right wall is `n` and the left wall is `-1`.

![The logic: each bar stretches until a smaller bar](svgs/lr_logic.svg)

### The logic — solution 2

The two walls can be found at the moment a bar is **popped**, so the two arrays are not needed.

**Which bar are the walls for?** For the bar that was **just popped** (`idx`), not for the current bar `i`:
- **Right wall = `i`.** The bar was popped because `heights[i]` is smaller (or equal).
- **Left wall = the new top of the stack.** The stack is increasing, so the bar below is the nearest smaller one on the left.
- `width = i - st.peek() - 1`

The `-1` at the bottom of the stack is the left wall when nothing smaller exists. When the loop ends, the bars still in the stack have no smaller bar on the right, so their right wall is `n`.

![One pass: which bar are the two walls for?](svgs/lr_walls.svg)

**Equal bars:** they are popped too (`>=`). The area of the earlier equal bar is too small at that moment, but the **last** equal bar gets the full width, so the maximum is still correct.

### Dry run — solution 1

![Largest rectangle dry run with two arrays](svgs/lr_two_dry.svg)

### Dry run — solution 2, Example 1

![Largest rectangle one-pass dry run on Example 1](svgs/lr_one_dry.svg)

### Dry run — solution 2, a longer example with equal bars

`heights = [8, 6, 5, 6, 7, 7, 7, 7, 6, 5, 4, 2, 10, 7, 6, 8]` → `50` (height 5 over bars 0 to 9).

![Largest rectangle one-pass dry run on 16 bars](svgs/lr_big_dry.svg)

### Time and space complexity

| | Solution 1 | Solution 2 |
|---|---|---|
| Time | `O(n)`: two stack passes + one loop | `O(n)`: one pass, at most `2n` pushes and pops |
| Space | `O(n)`: two arrays + a stack | `O(n)`: only a stack |

![Largest rectangle edge cases](svgs/lredge_cases.svg)

---

# Q3. LC 85 — Maximal Rectangle (Hard)

### Problem description

Given a `rows x cols` binary `matrix` filled with `0`'s and `1`'s, find the largest rectangle containing only `1`'s and return its area.

### Constraints

- `rows == matrix.length`, `cols == matrix[i].length`
- `1 <= rows, cols <= 200`
- `matrix[i][j]` is `'0'` or `'1'`.

### Examples

- **Example 1:** `matrix = [["1","0","1","0","0"],["1","0","1","1","1"],["1","1","1","1","1"],["1","0","0","1","0"]]` → `6`
- **Example 2:** `matrix = [["0"]]` → `0`
- **Example 3:** `matrix = [["1"]]` → `1`

![Maximal rectangle: what it asks](svgs/mr_ask.svg)

### Java code

```java
class Solution {
    public int[] nextsmallertor(int [] heights){
        int[] res=new int[heights.length];
        Stack<Integer>stk=new Stack<>();
        stk.push(0);
        //to right so move left to right
        for(int i=1;i<heights.length;i++){
            while(stk.size()>0&&heights[stk.peek()]>heights[i]){
                res[stk.peek()]=i;
                stk.pop();
            }
            stk.push(i);
            
        }
        while(stk.size()>0){
              res[stk.peek()]=heights.length;
              stk.pop();
          }
        return res;
    }
    public int[] nextsmallertol(int [] heights){
        int[] res=new int[heights.length];
        Stack<Integer>stk=new Stack<>();
        stk.push(heights.length-1);
        //to left so move right to left
        for(int i=heights.length-1;i>=0;i--){
            while(stk.size()>0&&heights[stk.peek()]>heights[i]){
                res[stk.peek()]=i;
                stk.pop();
            }
            stk.push(i);
            
        }
          while(stk.size()>0){
              res[stk.peek()]=-1;
              stk.pop();
          }
        return res;
    }
    public int largestRectangleArea(int[] heights) {
        int[] res1=nextsmallertor(heights);
        int[] res2=nextsmallertol(heights);
        int mxarea=0;
        for(int i=0;i<heights.length;i++){
            int area=0;
            int width=res1[i]-res2[i]-1;
            area=width*heights[i];
            if(area>mxarea)
                mxarea=area;
        }
        
      return mxarea;  
    }
    public int maximalRectangle(char[][] matrix) {
        int m=matrix.length;
        int n=matrix[0].length;
        int []arr=new int[n];
        int res=-(int)1e7;
        for(int i=0;i<m;i++){
            for(int j=0;j<n;j++){
                if(matrix[i][j]=='1') arr[j]=arr[j]+1;
                else arr[j]=0;
            }
            res=Math.max(res,largestRectangleArea(arr));
        }
        return res;
    }
}
```

The helper `largestRectangleArea` is solution 1 of LC 84. The one-pass solution 2 also works here.

### The logic

- To find a rectangle, fix one side and look at the rest. Here, fix the **base** at one row.
- For that base, the height of each column is the number of `1`s going up without a gap. This is a **histogram**, so use LC 84.
- Every rectangle has some row as its base, so do this for all rows and keep the maximum.
- **The heights do not need to be counted again for each row:** if the cell is `1`, `arr[j] = arr[j] + 1`. If it is `0`, `arr[j] = 0`.

BFS / DFS does not work here, because it only finds connected cells, not rectangles.

![The logic: each row is the base of a histogram](svgs/mr_logic.svg)

### Dry run

![Maximal rectangle dry run](svgs/mr_dry.svg)

### Time and space complexity

- **Time:** `O(rows * cols)`. Each row costs `O(cols)` to update the heights and `O(cols)` for the histogram.
- **Space:** `O(cols)` for the heights and the stack.

![Maximal rectangle edge cases](svgs/mredge_cases.svg)

---

# Q4. LC 221 — Maximal Square (Medium)

### Problem description

Given an `m x n` binary `matrix` filled with `0`'s and `1`'s, find the largest square containing only `1`'s and return its area.

### Constraints

- `m == matrix.length`, `n == matrix[i].length`
- `1 <= m, n <= 300`
- `matrix[i][j]` is `'0'` or `'1'`.

### Examples

- **Example 1:** `matrix = [["1","0","1","0","0"],["1","0","1","1","1"],["1","1","1","1","1"],["1","0","0","1","0"]]` → `4`
- **Example 2:** `matrix = [["0","1"],["1","0"]]` → `1`
- **Example 3:** `matrix = [["0"]]` → `0`

![Maximal square: what it asks](svgs/ms_ask.svg)

### Java code — stack

The same code as LC 85. Only two lines inside `largestRectangleArea` change: `val = Math.min(width, heights[i])` and `area = val * val`.

```java
class Solution {
    public int[] nextsmallertor(int [] heights){
        int[] res=new int[heights.length];
        Stack<Integer>stk=new Stack<>();
        stk.push(0);
        //to right so move left to right
        for(int i=1;i<heights.length;i++){
            while(stk.size()>0&&heights[stk.peek()]>heights[i]){
                res[stk.peek()]=i;
                stk.pop();
            }
            stk.push(i);
            
        }
        while(stk.size()>0){
              res[stk.peek()]=heights.length;
              stk.pop();
          }
        return res;
    }
    public int[] nextsmallertol(int [] heights){
        int[] res=new int[heights.length];
        Stack<Integer>stk=new Stack<>();
        stk.push(heights.length-1);
        //to left so move right to left
        for(int i=heights.length-1;i>=0;i--){
            while(stk.size()>0&&heights[stk.peek()]>heights[i]){
                res[stk.peek()]=i;
                stk.pop();
            }
            stk.push(i);
            
        }
          while(stk.size()>0){
              res[stk.peek()]=-1;
              stk.pop();
          }
        return res;
    }
    public int largestRectangleArea(int[] heights) {
        int[] res1=nextsmallertor(heights);
        int[] res2=nextsmallertol(heights);
        int mxarea=0;
        for(int i=0;i<heights.length;i++){
            int area=0;
            int width=res1[i]-res2[i]-1;
            int val=Math.min(width,heights[i]);
            area=val*val;
            if(area>mxarea)
                mxarea=area;
        }
        
      return mxarea;  
    }
    public int maximalSquare(char[][] matrix) {
        int m=matrix.length;
        int n=matrix[0].length;
        int []arr=new int[n];
        int res=-(int)1e7;
        for(int i=0;i<m;i++){
            for(int j=0;j<n;j++){
                if(matrix[i][j]=='1') arr[j]=arr[j]+1;
                else arr[j]=0;
            }
            res=Math.max(res,largestRectangleArea(arr));
        }
        return res;
    }
}
```

### Java code — DP

```java
class Solution {
    public int maximalSquare(char[][] matrix) {
        int max = 0, n = matrix.length, m = matrix[0].length;
        int mat[][] = new int[n][m];
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {
                if (i == 0 || j == 0 || matrix[i][j] == '0')
                    mat[i][j] = Integer.parseInt(String.valueOf(matrix[i][j]));
                else
                    mat[i][j] = Math.min(Math.min(mat[i - 1][j - 1], mat[i - 1][j]), mat[i][j - 1]) + 1;
                if (mat[i][j] > max)
                    max = mat[i][j];
            }
        }
        return max * max;
    }
}
```

### The logic — stack

- For each bar, LC 84 gives a rectangle `height × width` full of `1`s.
- The biggest square inside it has side **`min(height, width)`**, so the area is `side * side`.

![The logic: side = min(height, width)](svgs/ms_logic.svg)

**A common mistake** is to count a bar only when `width == height`. A `2 × 3` rectangle is not a square, but it **contains** a `2 × 2` square. On Example 1 that version returns 1 instead of 4 (tested: 1023/1204 correct).

![Why width == height is wrong](svgs/ms_wrong.svg)

### The logic — DP

- `mat[i][j]` = the side of the biggest square whose **bottom-right** corner is `(i, j)`.
- Ask the three neighbours (top-left, top, left) how big their squares are. Only the **minimum** is available on all three sides, and the current cell extends it by 1:
  `mat[i][j] = min(top-left, top, left) + 1`
- If the cell is `0`, the value is 0. In the first row and first column, the cell keeps its own value.
- The same idea works from the other corner, with the right, down and diagonal neighbours and the loops going backwards.

![The logic (DP): min of three neighbours + 1](svgs/ms_dp_logic.svg)

### Dry run — stack

![Maximal square dry run with the stack version](svgs/ms_stack_dry.svg)

### Dry run — DP

![Maximal square dry run with the DP version](svgs/ms_dp_dry.svg)

### Time and space complexity

| | Stack | DP |
|---|---|---|
| Time | `O(m * n)`, several passes per row | `O(m * n)`, one simple pass, faster in practice |
| Space | `O(n)` | `O(m * n)` for `mat` |

![Maximal square edge cases](svgs/msedge_cases.svg)

---

# Q5. LC 402 — Remove K Digits (Medium)

### Problem description

Given string `num` representing a non-negative integer, and an integer `k`, return the smallest possible integer after removing `k` digits from `num`.

### Constraints

- `1 <= k <= num.length <= 10^5`
- `num` consists of only digits.
- `num` does not have any leading zeros except for the zero itself.

### Examples

- **Example 1:** `num = "1432219"`, `k = 3` → `"1219"`. Remove the three digits 4, 3 and 2.
- **Example 2:** `num = "10200"`, `k = 1` → `"200"`. Remove the leading 1. The output must not contain leading zeroes.
- **Example 3:** `num = "10"`, `k = 2` → `"0"`. Remove all the digits, and it is left with nothing, which is 0.

![Remove K digits: what it asks](svgs/rk_ask.svg)

### Java code

```java
class Solution {
    public String removeKdigits(String num, int k) {
        if (k == num.length()) return "0";
        ArrayList<Character> st = new ArrayList<>();

        for (int i = 0; i < num.length(); i++) {
            char ch = num.charAt(i);
            while (st.size() != 0 && st.get(st.size() - 1) > ch && k > 0) {
                st.remove(st.size() - 1);
                k--;
            }
            st.add(ch);
        }

        while (k-- > 0) {
            st.remove(st.size() - 1);
        }

        StringBuilder ans = new StringBuilder();
        boolean flag = false;
        for (Character ch : st) {
            if (ch == '0' && !flag) {
                continue;
            }

            flag = true;
            ans.append(ch);
        }

        String res = ans.toString();
        return res.length() == 0 ? "0" : res;
    }
}
```

### The logic

- Removing the biggest digits (9, 8, 7, …) is **wrong**. In `"1432219"` the answer keeps the 9 and removes 4, 3 and 2.
- The digits on the left are worth the most, so the **first** digits must become small.
  - Digits going **up** (`"1234567"`, `k = 3`): remove the last 3 → `"1234"`.
  - Digits going **down** (`"7654321"`, `k = 3`): remove the first 3 → `"4321"`.
- **Rule:** if the previous digit is bigger than the current digit, remove the **previous** digit. A stack remembers the previous digits.
- If `k` is still more than 0 at the end, remove digits from the end.
- `flag` stays `false` until the first non-zero digit, so leading zeros are skipped. If nothing is left, return `"0"`.

![The logic: remove a digit when the next one is smaller](svgs/rk_logic.svg)

### Dry run — Example 1

![Remove K digits dry run on 1432219](svgs/rk_dry1.svg)

### Dry run — Example 2 (leading zero)

![Remove K digits dry run on 10200](svgs/rk_dry2.svg)

### Dry run — digits going up (removed from the end)

![Remove K digits dry run on 123456](svgs/rk_dry3.svg)

### Time and space complexity

- **Time:** `O(n)`. Each digit is pushed once and removed at most once.
- **Space:** `O(n)` for the stack and the answer.

![Remove K digits edge cases](svgs/rkedge_cases.svg)

