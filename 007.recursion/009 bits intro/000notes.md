# Recursion (Cryptarithmetic) and Bit Manipulation

1. Cryptarithmetic: SEND + MORE = MONEY with recursion
2. Bit basics: shifts, masks, `~x`, `-x`, `x & -x`, `x & (x - 1)`
3. Bit questions: LC 231, 342, 136, 268, 191, 338, 260
4. Tips: directions in a matrix, a matrix with one loop

---

# Part 1. Cryptarithmetic: SEND + MORE = MONEY

### Problem description

Give every letter a digit from 0 to 9 so that `SEND + MORE = MONEY` is a correct sum.
- Different letters get **different** digits, so at most 10 different letters are possible.
- No word may start with `0`, because `"0976"` would just be `976`.

The receiver of the numbers `9567, 1085, 10652` can decode them back into `SEND MORE MONEY`.


![Page 1](<006bitwise operation and recursion_231229_130956.jpg>)

![Page 2](<006bitwise operation and recursion_231229_130956(1).jpg>)

![Page 3](<006bitwise operation and recursion_231229_130956(2).jpg>)

![Page 4](<006bitwise operation and recursion_231229_130956(3).jpg>)

### Example

`9567 + 1085 = 10652` with `s=9, e=5, n=6, d=7, m=1, o=0, r=8, y=2`. This is the **only** solution.

![Cryptarithmetic: what it asks](svgs/cr_ask.svg)

### Java code

```java
public class Main {
    static String str1 = "send", str2 = "more", str3 = "money";
    static boolean[] isNumUsed = new boolean[10];   // is this digit already used?
    static int[] mapping = new int[26];              // character → digit

    public static void crypto() {
        String str = str1 + str2 + str3;
        int[] freq = new int[26];
        for (int i = 0; i < str.length(); i++) {
            freq[str.charAt(i) - 'a']++;
        }

        str = "";                                    // the unique characters
        for (int i = 0; i < 26; i++) {
            if (freq[i] > 0)
                str += (char) (i + 'a');
        }

        if (str.length() > 10)                       // only 10 digits exist
            return;

        System.out.println(crypto(str, 0));
    }

    private static int stringToNumber(String str) {
        int res = 0;
        for (int i = 0; i < str.length(); i++) {
            char ch = str.charAt(i);
            res = res * 10 + mapping[ch - 'a'];
        }

        return res;
    }

    private static boolean isValidMapping() {
        // no word may start with the digit 0
        if (mapping[str1.charAt(0) - 'a'] == 0 || mapping[str2.charAt(0) - 'a'] == 0
                || mapping[str3.charAt(0) - 'a'] == 0)
            return false;

        int num1 = stringToNumber(str1);
        int num2 = stringToNumber(str2);
        int num3 = stringToNumber(str3);

        return num1 + num2 == num3;
    }

    public static int crypto(String str, int idx) {
        if (idx == str.length()) {                   // every character has a digit
            if (isValidMapping()) {
                for (int i = 0; i < str.length(); i++) {
                    char ch = str.charAt(i);
                    System.out.print(ch + "=" + mapping[ch - 'a'] + ", ");
                }
                System.out.println();
                return 1;
            }

            return 0;
        }

        int count = 0;
        char ch = str.charAt(idx);
        for (int num = 0; num <= 9; num++) {
            if (!isNumUsed[num]) {
                isNumUsed[num] = true;
                mapping[ch - 'a'] = num;

                count += crypto(str, idx + 1);

                mapping[ch - 'a'] = 0;               // backtrack
                isNumUsed[num] = false;
            }
        }

        return count;
    }

    public static void main(String[] args) {
        crypto();
    }
}
```

**Output:**

```
d=7, e=5, m=1, n=6, o=0, r=8, s=9, y=2,
1
```

### The logic

1. **Collect the unique letters** with a frequency array of 26: `"demnorsy"`. If there are more than 10, no answer exists.
2. **`crypto(str, idx)`** gives the letter at `idx` every digit that is not used yet:
   - mark it as used (`isNumUsed[num] = true`) and store it (`mapping[ch - 'a'] = num`),
   - recurse for the next letter,
   - **undo both** afterwards (backtracking). Without the undo, later tries would see old digits.
3. **`idx == str.length()`**: every letter has a digit, so check the sum with `isValidMapping()`.

![One letter at a time, every free digit](svgs/cr_logic.svg)

**`isValidMapping`:**
- No word may start with the digit 0.
- `stringToNumber` builds each number: `res = res * 10 + digit`.
- Valid if `num1 + num2 == num3`.

![Checking one complete mapping](svgs/cr_valid.svg)

> **Tested:** the program finds exactly 1 solution. Without the "no leading 0" check there are 25 solutions, all with `m = 0`. The list of 25 in the handwritten pages is this second case.

### Time and space complexity

- **Time:** with `k` unique letters, `10 · 9 · … · (10 - k + 1)` complete mappings are checked, each in `O(length of the words)`. For 8 letters this is 1 814 400 mappings.
- **Space:** `O(k)` for the recursion, plus the two fixed arrays.

![Cryptarithmetic edge cases](svgs/credge_cases.svg)

---

# Part 2. Bit basics

An `int` has 32 bits, a `long` has 64 bits. The bits are numbered from the **right**, starting at 0. To reach bit 5, shift a 1 there: `1 << 5`.

```java
class Bits {
    public static int leftShift(int x) {
        return x << 1;
    }

    public static int rightShift(int x) {
        return x >> 1;
    }

    public static int setTrue(int x, int idx) {
        int mask = 1 << idx;
        return x | mask;
    }

    public static int setFalse(int x, int idx) {
        int mask = ~(1 << idx);
        return x & mask;
    }

    public static int multiplyBy2(int num, int pow) {
        return (num << pow);
    }

    public static int divideBy2(int num, int pow) {
        return (num >> pow);
    }

    public static boolean isEven(int x) {
        return (x & 1) == 0;
    }
}
```

### Shifts

- `x << p` = `x * 2^p`, and `x >> p` = `x / 2^p`.
- **Careful:** for negative numbers `>>` rounds **down**: `-7 >> 1 = -4`, but `-7 / 2 = -3`.
- `>>>` fills with 0 from the left (no sign). It exists only in Java; in C++ use an `unsigned int`.

![Shifting bits](svgs/bt_shift.svg)

### Set, clear and test a bit

- **Set** bit `idx`: `x | (1 << idx)`
- **Clear** bit `idx`: `x & ~(1 << idx)`
- **Even?** `(x & 1) == 0`: the last bit decides.

![Set, clear and test a bit](svgs/bt_set.svg)

### ~x, −x, x & −x, x & (x − 1)

- `~x` (1's complement): every bit is flipped.
- `-x` (2's complement) = `~x + 1`.
- `x & -x`: only the **lowest set bit** is left. This is used in LC 260.
- `x & (x - 1)`: the lowest set bit is **removed**. This is used in LC 231, 191 and 338.

![x & -x and x & (x - 1)](svgs/bt_tricks.svg)

**Why bit operations count as O(1):** adding two numbers costs (digits of x) + (digits of y), and multiplying costs (digits of x) · (digits of y). For an `int`, the number of digits is fixed (32 bits), so these operations are `O(1)`.

---

# Part 3. Bit questions

## LC 231 — Power of Two (Easy)

**Problem description:** given an integer `n`, return `true` if it is a power of two.

**Constraints:** `-2^31 <= n <= 2^31 - 1`

**Examples:** `n = 1` → `true` (2⁰), `n = 16` → `true`, `n = 3` → `false`

```java
class Solution {
    public boolean isPowerOfTwo(int n) {
        return n > 0 && (n & (n - 1)) == 0;
    }
}
```

**The logic:** a power of two has exactly **one** set bit. `n & (n - 1)` removes the lowest set bit, so the result is 0 only if there was one bit. `n > 0` excludes 0 and negative numbers.

![Power of Two](svgs/pt_logic.svg)

**Time and space complexity:** `O(1)` and `O(1)`

![Power of Two edge cases](svgs/ptedge_cases.svg)

## LC 342 — Power of Four (Easy)

**Problem description:** given an integer `n`, return `true` if it is a power of four.

**Constraints:** `-2^31 <= n <= 2^31 - 1`

**Examples:** `n = 16` → `true`, `n = 5` → `false`, `n = 1` → `true`

```java
class Solution {
    public boolean isPowerOfTwo(int n) {
        return n > 0 && (n & (n - 1)) == 0;
    }

    public boolean isPowerOfFour(int n) {
        if (!isPowerOfTwo(n))
            return false;
        // for c++. unsigned int N = n;
        int count = 0;
        while (n != 0) {
            if ((n & 1) == 0)
                count++;
            n >>>= 1; // only for java, cpp N >>=1;
        }
    
        return (count & 1) == 0;
    }
}
```

**The logic:** `4^k = 2^(2k)`, so a power of four is a power of two with an **even** number of zeros after its one set bit. The loop counts the 0 bits with `n >>>= 1` until `n` is 0. In C++ use `unsigned int N = n;` and `N >>= 1`.

![Power of Four](svgs/pf_logic.svg)

**Time and space complexity:** `O(32) = O(1)` and `O(1)`

![Power of Four edge cases](svgs/pfedge_cases.svg)

## LC 136 — Single Number (Easy)

**Problem description:** every element of `nums` appears twice except for one. Find that single one, in linear time and constant extra space.

**Constraints:** `1 <= nums.length <= 3 * 10^4`, `-3 * 10^4 <= nums[i] <= 3 * 10^4`

**Examples:** `[2, 2, 1]` → `1`, `[4, 1, 2, 1, 2]` → `4`

```java
class Solution {
    public int singleNumber(int[] nums) {
        int ans = 0;
        for (int ele : nums) {
            ans ^= ele;
        }
    
        return ans;
    
    }
}
```

**The logic:** `a ^ a = 0` and `a ^ 0 = a`. XOR everything: the pairs cancel out, in any order, and the single number is left.

![Single Number dry run](svgs/sn_dry.svg)

**Time and space complexity:** `O(n)` and `O(1)`

![Single Number edge cases](svgs/snedge_cases.svg)

## LC 268 — Missing Number (Easy)

**Problem description:** `nums` contains `n` distinct numbers from the range `[0, n]`. Return the only number of the range that is missing.

**Constraints:** `n == nums.length`, `1 <= n <= 10^4`, `0 <= nums[i] <= n`, all numbers are unique.

**Examples:** `[3, 0, 1]` → `2`, `[0, 1]` → `2`, `[9, 6, 4, 2, 3, 5, 7, 0, 1]` → `8`

```java
class Solution {
    public int missingNumber(int[] nums) {
        int n = nums.length, ans = n, i = 0;
        while (i < n) {
            ans ^= nums[i] ^ (i++);
    
        }
        return ans;
    }
}
```

**The logic:** XOR all numbers **and** all indexes `0 … n - 1`. Start with `ans = n`, because the index `n` does not exist. Every present number meets its equal and cancels out, and the missing number is left. Unlike the sum formula, this cannot overflow.

![Missing Number dry run](svgs/mn_dry.svg)

**Time and space complexity:** `O(n)` and `O(1)`

![Missing Number edge cases](svgs/mnedge_cases.svg)

## LC 191 — Number of 1 Bits (Easy)

**Problem description:** given a positive integer `n`, return the number of set bits in its binary representation (the Hamming weight).

**Constraints:** `1 <= n <= 2^31 - 1`

**Examples:** `n = 11` → `3` (1011), `n = 128` → `1`, `n = 2147483645` → `30`

**Way 1 — test every bit:**

```java
class Solution {
    public int hammingWeight_1(int n) {
        int count = 0, i = 0;
        while (i < 32) {
            if ((n & (1 << i)) != 0)
                count++;
            i++;
        }
    
        return count;
    }
}
```

**Way 2 — look at the last bit, then shift:**

```java
class Solution {
    public int hammingWeight_2(int n) {
        int count = 0, i = 0;
        while (n != 0) {
            if ((n & 1) != 0)
                count++;
            n >>>= 1;
        }
    
        return count;
    }
}
```

**Way 3 — remove the lowest set bit:**

```java
class Solution {
    public int hammingWeight_3(int n) {
        int count = 0;
        while (n != 0) {
            count++;
            n = (n & (n - 1));
        }
    
        return count;
    }
}
```

**The logic:**
- Way 1 always needs 32 steps.
- Way 2 needs as many steps as the position of the highest set bit. `>>>` also handles negative numbers.
- Way 3 needs only as many steps as there are set bits.

![Number of 1 Bits: three ways](svgs/hw_logic.svg)

**Time and space complexity:** at most `O(32) = O(1)`, and `O(1)`

![Number of 1 Bits edge cases](svgs/hwedge_cases.svg)

## LC 338 — Counting Bits (Easy)

**Problem description:** given an integer `n`, return an array `ans` of length `n + 1` where `ans[i]` is the number of 1 bits of `i`.

**Constraints:** `0 <= n <= 10^5`

**Examples:** `n = 2` → `[0, 1, 1]`, `n = 5` → `[0, 1, 1, 2, 1, 2]`

### First solution — DP with i >> 1

```java
class Solution {
    public int[] countBits(int n) {
        int[] v = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            if (i % 2 == 0) v[i] = v[i >> 1];          // even: the same bits as i / 2, shifted
            else v[i] = v[i >> 1] + 1;                 // odd: one more 1 at the end
        }
        return v;
    }
}
```

`i >> 1` is `i` without its last bit, so it has the same bits. If `i` is odd, its last bit was a 1, so add 1.

### Second solution — DP with i & (i − 1)

```java
class Solution {
    public int[] countBits(int n) {
        int[] ans = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            ans[i] = ans[i & (i - 1)] + 1;
        }
    
        return ans;
    
    }
}
```

**The logic:** `i & (i - 1)` removes the lowest set bit of `i`. So it has exactly one 1 bit less, and it is a **smaller** number whose answer is already known: `ans[i] = ans[i & (i - 1)] + 1`. For example, 67 & 66 = 66: if 66 has `p` set bits, 67 has `p + 1`.

![Counting Bits dry run](svgs/cb_dry.svg)

**Time and space complexity:** `O(n)`, and `O(1)` extra without the output.

![Counting Bits edge cases](svgs/cbedge_cases.svg)

## LC 260 — Single Number III (Medium)

**Problem description:** in `nums`, exactly two elements appear only once and all others appear exactly twice. Find the two elements. The answer can be in any order. Use linear time and constant extra space.

**Constraints:** `2 <= nums.length <= 3 * 10^4`, `-2^31 <= nums[i] <= 2^31 - 1`

**Examples:** `[1, 2, 1, 3, 2, 5]` → `[3, 5]`, `[-1, 0]` → `[-1, 0]`, `[0, 1]` → `[1, 0]`

```java
class Solution {
    public int[] singleNumber(int[] nums) {
        int xor = 0;
        for(int ele : nums) xor ^= ele;
        int mask = xor & (-xor);
        
        int a = 0, b = 0;
        for(int ele : nums){
            if((ele & mask) == 0) a ^= ele;
            else b ^= ele;
        }
        
        return new int[]{a,b};
    }
}
```

**The logic:**
1. XOR everything: `x = a ^ b`. A 1 bit in `x` is a bit where `a` and `b` differ.
2. `mask = x & (-x)` is the lowest such bit.
3. Split all numbers by this bit. Equal numbers land in the same group, while `a` and `b` land in different groups.
4. XOR each group: one gives `a`, the other `b`.

![Single Number III dry run](svgs/s3_dry.svg)

**Time and space complexity:** `O(n)` and `O(1)`

![Single Number III edge cases](svgs/s3edge_cases.svg)

## To do: LC 287 — Find the Duplicate Number (Medium)

`nums` has `n + 1` integers in the range `[1, n]`, and one number is repeated, possibly more than twice. Find it without changing the array, with `O(1)` extra space. Bit tricks do not work here, because the duplicate can appear more than twice. It is solved with the **slow-fast pointer** technique of linked lists, after the linked list chapter.

## The original class

All the methods above were in one class, `l005_bits`. **This class does not compile**, because it has two methods `singleNumber(int[] nums)`, one for LC 136 and one for LC 260. Java does not allow two methods with the same name and the same parameters, even if the return types are different. In the sections above each solution is in its own `Solution` class. To keep everything in one class, rename one of them, for example `singleNumberIII`.

---

# Part 4. Tips

### Directions in a matrix

The 8 neighbours of `(i, j)`: row `-1` is up, row `+1` is down, column `-1` is left, column `+1` is right. A direction array such as `int[][] dir = {{-1,0}, {1,0}, {0,-1}, {0,1}};` replaces many `if` statements.

![Directions in a matrix](svgs/tp_dir.svg)

### Recursion

In recursion, always check **where** a call goes, so that no wrong call is made.

### Print an n × m matrix with one loop

```java
int n = 3, m = 4;
int[][] arr = {{1, 2, 3, 4}, {5, 6, 7, 8}, {9, 10, 11, 12}};
for (int i = 0; i < n * m; i++) {
    int r = i / m;          // row
    int c = i % m;          // column
    System.out.print(arr[r][c] + " ");
}
```

`r = i / m` and `c = i % m`, where `m` is the number of columns.

![Print an n by m matrix with one loop](svgs/tp_grid.svg)


### The original code

```java
public class l005_bits {

    public static int leftShift(int x) {
        return x << 1;
    }

    public static int rightShift(int x) {
        return x >> 1;
    }

    public static int setTrue(int x, int idx) {
        int mask = 1 << idx;
        return x | mask;
    }

    public static int setFalse(int x, int idx) {
        int mask = ~(1 << idx);
        return x & mask;
    }

    public static int multiplyBy2(int num, int pow) {
        return (num << pow);
    }

    public static int divideBy2(int num, int pow) {
        return (num >> pow);
    }

    public static boolean isEven(int x) {
        return (x & 1) == 0;
    }

    // 231
    public boolean isPowerOfTwo(int n) {
        return n > 0 && (n & (n - 1)) == 0;
    }

    // 342
    public boolean isPowerOfFour(int n) {
        if (!isPowerOfTwo(n))
            return false;
        // for c++. unsigned int N = n;
        int count = 0;
        while (n != 0) {
            if ((n & 1) == 0)
                count++;
            n >>>= 1; // only for java, cpp N >>=1;
        }

        return (count & 1) == 0;
    }

    // 136
    public int singleNumber(int[] nums) {
        int ans = 0;
        for (int ele : nums) {
            ans ^= ele;
        }

        return ans;

    }

    // 268
    public int missingNumber(int[] nums) {
        int n = nums.length, ans = n, i = 0;
        while (i < n) {
            ans ^= nums[i] ^ (i++);

        }
        return ans;
    }

    // 191

    public int hammingWeight_1(int n) {
        int count = 0, i = 0;
        while (i < 32) {
            if ((n & (1 << i)) != 0)
                count++;
            i++;
        }

        return count;
    }

    public int hammingWeight_2(int n) {
        int count = 0, i = 0;
        while (n != 0) {
            if ((n & 1) != 0)
                count++;
            n >>>= 1;
        }

        return count;
    }

    public int hammingWeight_3(int n) {
        int count = 0;
        while (n != 0) {
            count++;
            n = (n & (n - 1));
        }

        return count;
    }

    // 338
    public int[] countBits(int n) {
        int[] ans = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            ans[i] = ans[i & (i - 1)] + 1;
        }

        return ans;

    }

    //260
    public int[] singleNumber(int[] nums) {
        int xor = 0;
        for(int ele : nums) xor ^= ele;
        int mask = xor & (-xor);
        
        int a = 0, b = 0;
        for(int ele : nums){
            if((ele & mask) == 0) a ^= ele;
            else b ^= ele;
        }
        
        return new int[]{a,b};
    }

    //287 -> after linkedlist
    
}
```
