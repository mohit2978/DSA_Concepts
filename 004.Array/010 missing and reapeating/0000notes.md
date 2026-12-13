# Find the Repeating and Missing Number

| Approach | Idea | Time | Space |
|---|---|---|---|
| 1. Count | frequency array | `O(n)` | `O(n)` |
| 2. Math | sum and sum of squares | `O(n)` | `O(1)` |
| 3. Bits | XOR and two groups | `O(n)` | `O(1)` |

---

# Q1. Find the repeating and missing number

### Problem description

Given an integer array `nums` of size `n` containing values from `[1, n]`. Each value appears exactly once in the array, except for `A`, which appears **twice**, and `B`, which is **missing**.

Return the values `A` and `B` as an array of size 2, where `A` is at index 0 and `B` is at index 1.

**Note:** you are not allowed to modify the original array.

### Constraints

- `n == nums.length`
- `2 <= n <= 10^5`
- `1 <= nums[i] <= n`

### Examples

- **Example 1:** `nums = [3, 5, 4, 1, 1]` → `[1, 2]`. 1 appears two times and 2 is missing.
- **Example 2:** `nums = [1, 2, 3, 6, 7, 5, 7]` → `[7, 4]`. 7 appears two times and 4 is missing.

![Repeating and missing number: what it asks](svgs/mr_ask.svg)

---

## Approach 1 — count every number

### Java code

```java
class Solution {
    public int[] findMissingRepeatingNumbers(int[] arr) {
        int n = arr.length;
        int[] freq = new int[n + 1];          // index 0 is not used
        for (int el : arr) freq[el]++;

        int repeating = -1, missing = -1;
        for (int i = 1; i <= n; i++) {
            if (freq[i] == 2) repeating = i;
            else if (freq[i] == 0) missing = i;
        }
        return new int[]{repeating, missing};
    }
}
```

### The logic

- Count how often each number appears. Then go through 1 to `n`:
  - count 2 → repeating
  - count 0 → missing
- The values are only 1 to `n`, so an **array** is better than a HashMap. Its size is `n + 1`, so that the value is directly the index.

![Approach 1: count every number](svgs/mr_freq.svg)

### Dry run — Example 2

![Approach 1 dry run on Example 2](svgs/mr_freq_dry.svg)

### Time and space complexity

- **Time:** `O(n)`, two loops (`2n` steps).
- **Space:** `O(n)` for the frequency array.

---

## Approach 2 — math: sum and sum of squares

### Java code

```java
class Solution {
    public int[] findMissingRepeatingNumbers(int[] arr) {
        long n = arr.length;                  // long, not int
        long sn = (n * (n + 1)) / 2;                      // sum of 1..n
        long s2n = (n * (n + 1) * (2 * n + 1)) / 6;       // sum of the squares of 1..n
        long s = 0;
        long s2 = 0;
        for (int el : arr) {
            s += el;
            s2 += (long) el * (long) el;
        }
        long xmY = s - sn;                    // x - y
        long xaY = (s2 - s2n) / xmY;          // x + y

        long x = (xmY + xaY) / 2;             // repeating
        long y = xaY - x;                     // missing
        return new int[]{(int) x, (int) y};
    }
}
```

### The logic

Let `x` be the repeating number and `y` the missing number. Compare the array with 1, 2, …, n. All other numbers cancel out:

1. Sum: `s - sn = x - y`
2. Sum of squares: `s2 - s2n = x² - y² = (x - y)(x + y)`
3. Divide the second by the first: `x + y = (s2 - s2n) / (s - sn)`. This is never a division by 0, because `x` and `y` are different.
4. `x = ((x - y) + (x + y)) / 2`
5. `y = (x + y) - x`

with `sn = n(n+1)/2` and `s2n = n(n+1)(2n+1)/6`.

![Approach 2: two sums give two equations](svgs/mr_math.svg)

![Approach 2: solve the two equations](svgs/mr_solve.svg)

### Why `n` must be a `long`

| Type in Java | Size | Holds about |
|---|---|---|
| `int` | 32 bit | `2 * 10^9` |
| `long` | 64 bit | `9 * 10^18` |

- The largest number in the code is `n * (n+1) * (2n+1)`. For `n = 10^5` it is about `2 * 10^15`, so it needs a `long`.
- With `int n`, the product is calculated as an `int` **first** and only then stored in the `long`. The overflow has already happened. Tested: the result is wrong from `n = 1024`.
- With `long n`, the whole calculation uses `long`. It is safe up to `n = 1 664 510`, far above the limit.
- In C++ the matching type is `long long`. The size of `long` there depends on the system, so do not use it for this.

![Why n must be a long](svgs/mr_long.svg)

### Dry run 1 — Example 1

![Math dry run on Example 1](svgs/mr_math_dry1.svg)

### Dry run 2 — Example 2

![Math dry run on Example 2](svgs/mr_math_dry2.svg)

### Dry run 3

![Math dry run on [8, 2, 3, 1, 5, 6, 7, 8]](svgs/mr_math_dry3.svg)

### Time and space complexity

- **Time:** `O(n)`, one loop.
- **Space:** `O(1)`

---

## Approach 3 — bits: XOR and two groups

### Java code

```java
class Solution {
    public int[] findMissingRepeatingNumbers(int[] arr) {
        int n = arr.length;

        // step 1: xr = repeating ^ missing
        int xr = 0;
        for (int i = 0; i < n; i++) {
            xr ^= arr[i];
            xr ^= (i + 1);
        }

        // step 2: the rightmost set bit of xr
        int num = (xr & ~(xr - 1));

        // step 3: split all numbers into two groups by this bit
        int zero = 0, one = 0;
        for (int i = 0; i < n; i++) {
            if ((num & arr[i]) == 0) zero ^= arr[i];
            else one ^= arr[i];
        }
        for (int i = 1; i <= n; i++) {
            if ((num & i) == 0) zero ^= i;
            else one ^= i;
        }

        // step 4: which of the two is the repeating number?
        int cnt = 0;
        for (int i = 0; i < n; i++) {
            if (arr[i] == zero) cnt++;
        }
        if (cnt == 2) return new int[]{zero, one};

        return new int[]{one, zero};
    }
}
```

### The logic

**Step 1: XOR everything.** `a ^ a = 0` and `a ^ 0 = a`, so pairs of equal numbers disappear. XOR all array elements and all numbers 1 to `n`. What is left is `xr = repeating ^ missing`.

![Step 1: XOR everything](svgs/mr_xor.svg)

**Step 2: find the rightmost set bit of `xr`.** A 1 in `xr` is a place where the two numbers have **different** bits. `num = xr & ~(xr - 1)` keeps only the rightmost 1:
- `xr - 1`: the rightmost 1 becomes 0, the zeros behind it become 1, and the left side stays the same.
- `~(xr - 1)`: the rightmost 1 is back, behind it are zeros, and the left side is the opposite of `xr`.
- `&` of the two: only the rightmost 1 is left.

![Step 2: find the rightmost set bit](svgs/mr_bit.svg)

**Step 3: split into two groups.** Put all array elements and all numbers 1 to `n` into the group `zero` or `one`, depending on this bit, and XOR each group. Equal numbers go into the same group and cancel out. The repeating and the missing number go into different groups. So `zero` and `one` are the two numbers.

**Step 4: which one is which?** The bit does not tell us. Count `zero` in the array: 2 times means it is the repeating number. Otherwise it is the missing one.

![Steps 3 and 4: two groups, then count](svgs/mr_group.svg)

**What if both numbers have the same last bit?** For example 1 (`01`) and 3 (`11`) in `[2, 5, 4, 1, 1]`. This is no problem: `num` is not always the last bit. It is taken from `xr`, and `xr` has a 1 only where the two numbers differ. Here `xr = 10`, so the second bit is used.

![What if both numbers end with 1](svgs/mr_samebit.svg)

### Dry run 1 — Example 1, every step

![XOR dry run on Example 1](svgs/mr_xor_dry1.svg)

### Dry run 2 — Example 2

![XOR dry run on Example 2](svgs/mr_xor_dry2.svg)

### Dry run 3 — both numbers end with 1, and `zero` is the repeating number

![XOR dry run on [2, 5, 4, 1, 1]](svgs/mr_xor_dry3.svg)

### Time and space complexity

- **Time:** `O(n)`, four loops one after another.
- **Space:** `O(1)`. There is also no danger of overflow.

![Repeating and missing number edge cases](svgs/mredge_cases.svg)

---

# Handwritten pages

> **Two corrections to these pages:**
> - Page 2: `y = (a - b) / 2` has the wrong sign. It must be `y = (b - a) / 2`. The other formula there, `y = b - x`, is correct.
> - Page 3: in `~(xr - 1)`, the bits to the right of the rightmost set bit are all **0**, not 1. The example on the same page, `0100111000`, shows it correctly.

![Page 1](Scanned_20251210-2105-01.jpg)

![Page 2](Scanned_20251210-2105-02.jpg)

![Page 3](Scanned_20251210-2105-03.jpg)

![Page 4](Scanned_20251210-2105-04.jpg)

![Page 5](Scanned_20251210-2105-05.jpg)

### Screenshots about `int` and `long long`

> **Correction:** the second screenshot says `long long` is safe for `n` up to about `10^9`. For `n * (n+1) * (2n+1)` the real limit is about `1.66 * 10^6`. This is still enough here.

![Why int fails](image.png)

![Why long long fixes it](image-1.png)
