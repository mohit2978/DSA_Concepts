# Medium Patterns

## Q1. Zigzag Conversion (LeetCode 6)

https://leetcode.com/problems/zigzag-conversion/description/

The string `"PAYPALISHIRING"` is written in a zigzag pattern on a given number of rows, like this:

```
P   A   H   N
A P L S I I G
Y   I   R
```

Then it is read row by row: `"PAHNAPLSIIGYIR"`.

Write the code that takes a string and a number of rows and returns this conversion:

```
String convert(String s, int numRows)
```

### Constraints

- `1 <= s.length <= 1000`
- `s` consists of English letters (lower-case and upper-case), `','` and `'.'`
- `1 <= numRows <= 1000`

### Examples

**Example 1**
```
Input:  s = "PAYPALISHIRING", numRows = 3
Output: "PAHNAPLSIIGYIR"
```

**Example 2**
```
Input:  s = "PAYPALISHIRING", numRows = 4
Output: "PINALSIGYAHRPI"

P     I    N
A   L S  I G
Y A   H R
P     I
```

**Example 3**
```
Input:  s = "A", numRows = 1
Output: "A"
```

### The question as a picture

The letters go **down** the rows one by one, then **diagonally up** to the top row, then down again. The answer reads row 0 from left to right, then row 1, and so on.

![Zigzag question](svgs/zz_question.svg)

---

### Approach 1: one bucket per row + a bouncing row pointer

We don't need the 2D grid at all. A letter's column doesn't matter for the answer; only its **row** matters, and inside a row the letters keep their original order.

So:
- keep `numRows` StringBuilders, one per row;
- walk through `s` with a pointer `row` and a direction `dir` (+1 = going down, −1 = going up);
- append each letter to `rows[row]`;
- when `row` hits the top (0) set `dir = +1`; when it hits the bottom (`numRows − 1`) set `dir = −1`;
- at the end join the buckets from row 0 to the last row.

If `numRows == 1` the pointer would never move (and the bounce logic would break), and if `numRows >= s.length()` every letter sits in its own row in one column. In both cases the answer is `s` itself.

```java
class Solution {
    public String convert(String s, int numRows) {
        if (numRows == 1 || numRows >= s.length()) return s;

        StringBuilder[] rows = new StringBuilder[numRows];
        for (int r = 0; r < numRows; r++) rows[r] = new StringBuilder();

        int row = 0, dir = 1;                     // dir = +1 down, -1 up
        for (char ch : s.toCharArray()) {
            rows[row].append(ch);
            if (row == 0) dir = 1;                // top: turn down
            else if (row == numRows - 1) dir = -1; // bottom: turn up
            row += dir;
        }

        StringBuilder ans = new StringBuilder();
        for (StringBuilder sb : rows) ans.append(sb);
        return ans.toString();
    }
}
```

#### Logic (animated)

`"PAYPALISHIRING"` with 4 rows: each letter drops into the bucket the pointer is on, and the pointer bounces between row 0 and row 3.

![Approach 1 logic](svgs/zz_logic.svg)

#### Dry run on a long example

`s = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"` (26 letters), `numRows = 5` → `"AIQYBHJPRXZCGKOSWDFLNTVEMU"`.

![Approach 1 dry run](svgs/zz_dry.svg)

---

### Approach 2: jump by the cycle (no buckets)

Write the **indexes** in the zigzag instead of the letters. One "V" (down `numRows` letters, then up `numRows − 2` letters) has

```
cycle = 2 * numRows - 2
```

letters, and the shape repeats every `cycle` indexes. So for row `r`:

- the **vertical** letters are at `j = r, r + cycle, r + 2·cycle, ...`;
- the top row (r = 0) and the bottom row (r = numRows − 1) have only those;
- every middle row also has one **diagonal** letter per cycle, at `j + cycle − 2r` (going up from the bottom, it is `r` steps before the next cycle starts at `j − r + cycle`, so `j − r + cycle − r`).

`cycle = 2 * numRows - 2` as cycle has 2 elements in each row but 1st and last row does not have 2 elements just single elemnet there

Read row by row this way and you build the answer directly.

```java
class Solution {
    public String convert(String s, int numRows) {
        if (numRows == 1 || numRows >= s.length()) return s;

        int n = s.length(), cycle = 2 * numRows - 2;
        StringBuilder ans = new StringBuilder();

        for (int r = 0; r < numRows; r++) {
            for (int j = r; j < n; j += cycle) {
                ans.append(s.charAt(j));                         // vertical letter
                int diag = j + cycle - 2 * r;
                if (r != 0 && r != numRows - 1 && diag < n) {
                    ans.append(s.charAt(diag));                  // diagonal letter
                }
            }
        }
        return ans.toString();
    }
}
```

#### Where does `diag = j + cycle - 2 * r` come from?

We stand on the vertical letter at index `j` in row `r` and want the index of the diagonal letter in the **same row**. We know two things: moving one step along the zigzag changes the index by 1, and two neighbouring tops (row 0) are exactly `cycle` indexes apart.

**Way 1: go through the next top**

| Step | Index | Reason |
|---|---|---|
| start | `j` | vertical letter in row `r` |
| go up `r` steps | `j - r` | the top of this V is `r` rows above |
| jump to the next top | `j - r + cycle` | the shape repeats every `cycle` indexes |
| walk back `r` steps | `j - r + cycle - r` | from that top, row `r` on the diagonal is `r` steps earlier |

```
diag = j - r + cycle - r
     = j + cycle - 2 * r
```

So the `2 * r` is one `r` to reach the top of this V, plus one `r` to come back from the next top.

Example (`numRows = 5`, `cycle = 8`, `r = 2`, `j = 2`): top = 0, next top = 8, back 2 → **6**. The formula gives 2 + 8 − 4 = 6.

![Why diag = j + cycle - 2r](svgs/zz_diag_why.svg)

**Way 2: count the steps down and up**

From row `r`, the bottom row is `numRows - 1 - r` steps down. Coming back up to row `r` on the diagonal takes the same number of steps:

```
gap = 2 * (numRows - 1 - r)
    = (2 * numRows - 2) - 2 * r
    = cycle - 2 * r

diag = j + gap = j + cycle - 2 * r
```

Each row lower saves one step down and one step up, so the gap shrinks by 2 per row: 6, 4, 2 for rows 1, 2, 3.

![Same formula by counting steps](svgs/zz_diag_steps.svg)

**Why the `if` is needed**

- `r = 0`: the gap is `cycle`, so `diag = j + cycle`. That is the next vertical letter, which the loop adds anyway.
- `r = numRows - 1`: the gap is 0, so `diag = j`. That is the letter just added.
- `diag < n`: the last V may be cut short, so its diagonal letter may not exist.

Without the first two checks, letters in the top and bottom rows would be added twice.

![Why the top and bottom rows are skipped](svgs/zz_diag_ends.svg)

#### Logic (animated)

Indexes 0 … 13 with 4 rows (cycle = 6): first the cycles are marked, then each row collects its vertical (green) and diagonal (orange) indexes.

![Approach 2 logic](svgs/zz_cycle.svg)

#### Dry run on a long example

Same input as before: 26 letters, `numRows = 5`, cycle = 8.

![Approach 2 dry run](svgs/zz_dry2.svg)

---

### Time and space complexity

| | Time | Extra space |
|---|---|---|
| Approach 1 (buckets) | O(n): each letter is appended once, then one join | O(n) for the buckets (plus the answer) |
| Approach 2 (cycle jumps) | O(n): each index is visited exactly once | O(1) besides the answer string |

Here n = `s.length()`. The early return also keeps it O(n) when `numRows` is larger than n (no empty buckets to create in approach 1).

### Edge cases

![Zigzag edge cases](svgs/zzedge_cases.svg)

> Tested: both approaches give the expected answers for all three examples and the 26-letter example, and match a brute force that fills the real 2D grid on 3000 random strings (lengths 1 to 1000, `numRows` 1 to 1000).
