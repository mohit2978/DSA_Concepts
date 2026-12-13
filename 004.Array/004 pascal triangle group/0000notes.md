# Pascal's Triangle

Three questions:
1. Find the element at row `r` and column `c`
2. LC 119 Generate row `r`
3. LC 118 Generate the whole triangle

| Question | Main idea | Time |
|---|---|---|
| One element | `C(r-1, c-1)` with a short loop | `O(min(c, r-c))` |
| One row | make each element from the one before it | `O(r)` |
| Whole triangle | one row generator per row, or add the two elements above | `O(n^2)` |

`C(n, r)` means the same as ${}^nC_r$: the number of ways to choose `r` things out of `n`.

---

# The properties behind all three questions

### 1. How the triangle is built

The first and the last element of every row are 1. Every other element is the sum of the two elements above it.

![How Pascal's triangle is built](svgs/pt_build.svg)

### 2. Each element is a combination

With rows and columns counted from 1:

$$\text{Element}(r, c) = {}^{r-1}C_{c-1} = \frac{(r-1)!}{(c-1)! \cdot (r-c)!}$$

![Each element is a combination](svgs/pt_ncr.svg)

![Where the combination formula comes from](svgs/pt_formula.svg)

### 3. From one element to the next in the same row

$${}^nC_0 = 1 \qquad {}^nC_r = {}^nC_{r-1} \cdot \frac{n - r + 1}{r}$$

**Proof:**

$$\frac{{}^nC_r}{{}^nC_{r-1}} = \frac{(r-1)! \cdot (n-r+1)!}{r! \cdot (n-r)!} = \frac{n-r+1}{r}$$

So the next element needs only one multiplication and one division, `O(1)`.

![From one element to the next in the same row](svgs/pt_next.svg)

### 4. Pascal's identity: the sum of the two above

$${}^nC_r = {}^{n-1}C_{r-1} + {}^{n-1}C_r$$

Look at one fixed thing X. Either X is chosen (then choose `r-1` from the rest), or it is not chosen (then choose `r` from the rest).

![Why an element is the sum of the two above it](svgs/pt_sum.svg)

### 5. Symmetry: `r = min(r, n - r)`

$${}^nC_r = {}^nC_{n-r}$$

**Proof:**

$${}^nC_{n-r} = \frac{n!}{(n-r)! \cdot (n-(n-r))!} = \frac{n!}{(n-r)! \cdot r!} = {}^nC_r$$

`C(10, 8)` needs 8 steps, but `C(10, 2)` needs only 2 and gives the same value. The loop never needs more than `n / 2` steps.

![Symmetry: take r or leave n - r](svgs/pt_symmetry.svg)

---

# Q1. Find the element at row r and column c

### Problem description

Given two integers `r` and `c` (both counted from 1), return the value at the `r`-th row and `c`-th column of Pascal's Triangle.

### Constraints

- `1 <= c <= r <= 30`
- The answer fits in a 32-bit integer.

### Examples

- **Example 1:** `r = 4, c = 2` → `3`, because `C(3, 1) = 3`.
- **Example 2:** `r = 5, c = 3` → `6`, because `C(4, 2) = 6`.

![Find one element: what it asks](svgs/q1_ask.svg)

### Java code

```java
class Solution {
    private long nCr(int n, int r) {
        long res = 1;
        r = Math.min(r, n - r);
        for (int i = 1; i <= r; i++) {
            res = (res * (n - i + 1)) / i;
        }
        return res;
    }

    public int pascalTriangleI(int r, int c) {
        if (r == c || c == 1) return 1;
        return (int) nCr(r - 1, c - 1);
    }
}
```

### The logic

1. The position `(r, c)` is the combination `C(r-1, c-1)`.
2. By symmetry, use the smaller of `r` and `n - r`, so the loop is as short as possible.
3. Start with `res = 1` and walk along the row: `res = res * (n - i + 1) / i`.

![The logic: position, combination, short loop](svgs/q1_logic.svg)

**Multiply first, then divide.** If we divide first, integer division loses the fraction. In the tests, dividing first gave only 11 of 30 rows correctly. After multiplying, the division is always exact, because the result is `C(n, i)`, a whole number.

![Why multiply first and divide after](svgs/q1_order.svg)

### Dry run — Example 2

![Dry run for r = 5 and c = 3](svgs/q1_dry1.svg)

### Dry run — symmetry makes the loop shorter

![Dry run for r = 11 and c = 9](svgs/q1_dry2.svg)

### Time and space complexity

- **Time:** `O(min(c, r - c))`
- **Space:** `O(1)`

![Find one element edge cases](svgs/q1edge_cases.svg)

---

# Q2. LC 119 — Pascal's Triangle II: generate row r (Easy)

### Problem description

Given an integer `r` (counted from 1), return all the values in the `r`-th row of Pascal's Triangle in the correct order.

> **On LeetCode the row is counted from 0.** LC 119 gives `rowIndex`, and `rowIndex = 3` means `[1, 3, 3, 1]`. There, call `nCr(rowIndex)` without subtracting 1.

### Constraints

- `1 <= r <= 34` (on LeetCode: `0 <= rowIndex <= 33`)

### Examples

- **Example 1:** `r = 4` → `[1, 3, 3, 1]`
- **Example 2:** `r = 5` → `[1, 4, 6, 4, 1]`

![Generate one row: what it asks](svgs/q2_ask.svg)

### Java code

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    private List<Integer> nCr(int n) {
        long res = 1;
        List<Integer> resArr = new ArrayList<>();
        resArr.add(1);

        for (int i = 1; i <= n; i++) {
            res = (res * (n - i + 1)) / i;
            resArr.add((int) res);
        }

        return resArr;
    }

    public List<Integer> pascalTriangleII(int r) {
        return nCr(r - 1);
    }
}
```

### The logic

With `n = r - 1`, the row is `C(n, 0), C(n, 1), …, C(n, n)`.
- The first element is 1.
- Each next element is made from the one before it: `res = res * (n - i + 1) / i`.
- So one loop makes the whole row. The row above is not needed.

![The logic: make each element from the one before](svgs/q2_logic.svg)

**Why `res` is a `long`.** The elements fit in an `int` up to row 34, but `res * (n - i + 1)` **before** the division does not. With `int res`, the rows 31 to 34 are wrong.

![Why res is a long](svgs/q2_long.svg)

### Dry run — Example 2

![Dry run for r = 5](svgs/q2_dry.svg)

### Time and space complexity

- **Time:** `O(r)`
- **Space:** `O(1)` extra, without the output list.

![Generate one row edge cases](svgs/q2edge_cases.svg)

---

# Q3. LC 118 — Pascal's Triangle: generate the whole triangle (Easy)

### Problem description

Given an integer `n`, return the first `n` rows of Pascal's Triangle.

### Constraints

- `1 <= n <= 30`

### Examples

- **Example 1:** `n = 4` → `[[1], [1, 1], [1, 2, 1], [1, 3, 3, 1]]`
- **Example 2:** `n = 5` → `[[1], [1, 1], [1, 2, 1], [1, 3, 3, 1], [1, 4, 6, 4, 1]]`

![Generate the triangle: what it asks](svgs/q3_ask.svg)

## Method 1 — use the row generator of Q2 for every row

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    private List<Integer> nCr(int n) {
        long res = 1;
        List<Integer> resArr = new ArrayList<>();
        resArr.add(1);

        for (int i = 1; i <= n; i++) {
            res = (res * (n - i + 1)) / i;
            resArr.add((int) res);
        }

        return resArr;
    }

    public List<List<Integer>> pascalTriangleIII(int n) {
        List<List<Integer>> res = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            res.add(nCr(i));
        }
        return res;
    }
}
```

### The logic

`nCr(i)` makes row `i + 1` in one loop. Call it for `i = 0` to `n - 1`. Every row is made on its own, from left to right.

![Method 1: make every row on its own](svgs/q3_m1.svg)

## Method 2 — dynamic programming: use the row above

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<List<Integer>> pascalTriangleIII(int n) {
        List<List<Integer>> res = new ArrayList<>();
        int size = 2;

        for (int i = 1; i <= n; i++) {
            if (i == 1) {
                List<Integer> firstRow = new ArrayList<>();
                firstRow.add(1);
                res.add(firstRow);
            } else {
                List<Integer> v = new ArrayList<>();
                for (int k = 0; k < size; k++) v.add(0);
                v.set(0, 1);
                v.set(size - 1, 1);

                List<Integer> prevRow = res.get(res.size() - 1);
                for (int j = 1; j < size - 1; j++) {
                    v.set(j, prevRow.get(j) + prevRow.get(j - 1));
                }
                res.add(v);
                size++;
            }
        }
        return res;
    }
}
```

### The logic

- Row `i` has `i` elements. The first and the last are 1.
- Every inner element: `v[j] = prevRow[j] + prevRow[j-1]`, the two elements above it.
- Only additions are used, so there is no large product and no `long` is needed.

![Method 2: make a row from the row above](svgs/q3_m2.svg)

### Dry run of method 2 — Example 2

![Dry run of method 2 for n = 5](svgs/q3_dry.svg)

### Time and space complexity (both methods)

- **Time:** `O(n^2)`, because there are `1 + 2 + … + n = n(n+1)/2` elements and each takes `O(1)`.
- **Space:** `O(1)` extra, without the output.

![Generate the triangle edge cases](svgs/q3edge_cases.svg)
