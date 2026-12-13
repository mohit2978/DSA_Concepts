# Array and String Basics — Majority Element, Sorted Squares, Scanline

Seven questions:
1. LC 2810 Faulty Keyboard
2. LC 925 Long Pressed Name
3. LC 977 Squares of a Sorted Array
4. LC 169 Majority Element (more than `n / 2`)
5. LC 229 Majority Element II (more than `n / 3`)
6. Majority Element with `n / k`
7. Range Addition (scanline / difference array)

---

# Q1. LC 2810 — Faulty Keyboard (Easy)

### Problem description

Your laptop keyboard is faulty. Whenever you type the character `'i'`, it **reverses** the string that you have written so far, and the `'i'` itself is not written. Typing other characters works as expected.

You are given a 0-indexed string `s`, and you type each character of `s`. Return the final string on your laptop screen.

### Constraints

- `1 <= s.length <= 100`
- `s` consists of lowercase English letters.
- `s[0] != 'i'`

### Examples

- **Example 1:** `s = "string"` → `"rtsng"`
- **Example 2:** `s = "poiinter"` → `"ponter"`

![Faulty keyboard: what it asks](svgs/fk_ask.svg)

### Java code

```java
class Solution {
    private void reverse(StringBuilder s, int si, int ei) {
        while (si < ei) {
            char temp = s.charAt(si);
            s.setCharAt(si, s.charAt(ei));
            s.setCharAt(ei, temp);
            si++;
            ei--;
        }
    }

    public String finalString(String s) {
        StringBuilder res = new StringBuilder();
        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);
            if (ch == 'i') {
                reverse(res, 0, res.length() - 1);
            } else {
                res.append(ch);
            }
        }
        return res.toString();
    }
}
```

### The logic

- Any letter except `i` → append it to `res`.
- The letter `i` → reverse `res` in place with two pointers: swap the two ends and move both pointers inwards.

![The logic: append, or reverse in place](svgs/fk_logic.svg)

### Dry run — Example 1

![Faulty keyboard dry run on string](svgs/fk_dry1.svg)

### Dry run — Example 2

![Faulty keyboard dry run on poiinter](svgs/fk_dry2.svg)

### Time and space complexity

- **Time:** `O(n^2)` in the worst case. Each `i` costs a reverse of the whole string so far.
- **Space:** `O(1)` extra, besides the answer.

![Faulty keyboard edge cases](svgs/fkedge_cases.svg)

---

# Q2. LC 925 — Long Pressed Name (Easy)

### Problem description

Your friend is typing a `name` into a keyboard. Sometimes, when typing a character `c`, the key might get **long pressed**, and the character will be typed 1 or more times.

You examine the `typed` characters of the keyboard. Return `true` if it is possible that it was your friend's name, with some characters (possibly none) being long pressed.

### Constraints

- `1 <= name.length, typed.length <= 1000`
- `name` and `typed` consist of only lowercase English letters.

### Examples

- **Example 1:** `name = "alex"`, `typed = "aaleex"` → `true`. `'a'` and `'e'` were long pressed.
- **Example 2:** `name = "saeed"`, `typed = "ssaaedd"` → `false`. `'e'` must be pressed twice, but it was typed only once.

![Long pressed name: what it asks](svgs/lp_ask.svg)

### Java code

```java
class Solution {
    public boolean isLongPressedName(String s1, String s2) {
        if (s1.length() > s2.length()) return false;
        int i = 0;
        int j = 0;
        while (i < s1.length() && j < s2.length()) {
            if (s1.charAt(i) == s2.charAt(j)) {
                i++;
                j++;
            } else if (i > 0 && s2.charAt(j) == s1.charAt(i - 1)) {
                j++;
            } else {
                return false;
            }
        }
        if (i != s1.length()) return false;
        while (j < s2.length()) {
            if (s2.charAt(j) != s1.charAt(i - 1)) return false;
            j++;
        }
        return true;
    }
}
```

### The logic

Two pointers: `i` in `name` and `j` in `typed`.
1. The letters are equal → a match → `i++`, `j++`.
2. Not equal, but `typed[j] == name[i - 1]` → a long press of the previous letter → only `j++`.
3. Otherwise → `false`.

At the end:
- `name` must be completely used (`i == name.length()`).
- The rest of `typed` may only repeat the last letter of `name`.

![The logic: a match, a long press, or wrong](svgs/lp_logic.svg)

### Dry run — Example 1

![Long pressed name dry run on Example 1](svgs/lp_dry1.svg)

### Dry run — Example 2

![Long pressed name dry run on Example 2](svgs/lp_dry2.svg)

### Time and space complexity

- **Time:** `O(n + m)`, the lengths of the two strings.
- **Space:** `O(1)`

![Long pressed name edge cases](svgs/lpedge_cases.svg)

---

# Q3. LC 977 — Squares of a Sorted Array (Easy)

### Problem description

Given an integer array `nums` sorted in **non-decreasing** order, return an array of the squares of each number sorted in non-decreasing order.

### Constraints

- `1 <= nums.length <= 10^4`
- `-10^4 <= nums[i] <= 10^4`
- `nums` is sorted in non-decreasing order.

### Examples

- **Example 1:** `nums = [-4,-1,0,3,10]` → `[0,1,9,16,100]`
- **Example 2:** `nums = [-7,-3,2,3,11]` → `[4,9,9,49,121]`

![Squares of a sorted array: what it asks](svgs/sq_ask.svg)

### Java code

```java
class Solution {
    public int[] sortedSquares(int[] nums) {
        int [] res=new int[nums.length];
        int i=0;
        int j=nums.length-1;
        int resptr=j;
        while(i<=j){
            int sqi=nums[i]*nums[i];
            int sqj=nums[j]*nums[j];
            if(sqi>sqj){
                res[resptr]=sqi;
                i++;
            }
            else{
                res[resptr]=sqj;
                j--;
                
            }
            resptr--;
        }
        return res;
    }
}
```

### The logic

- The **largest** square is always at one of the two ends, because the numbers farthest from 0 are there.
- Use `i` at the left end and `j` at the right end. Compare the two squares.
- Write the larger one at the **back** of `res` (`resptr`), and move that pointer inwards.

![The logic: fill the result from the back](svgs/sq_logic.svg)

### Dry run — Example 1

![Sorted squares dry run on Example 1](svgs/sq_dry1.svg)

### Dry run — Example 2

![Sorted squares dry run on Example 2](svgs/sq_dry2.svg)

### Time and space complexity

- **Time:** `O(n)`, one pass. Squaring and sorting would be `O(n log n)`.
- **Space:** `O(1)` extra, besides the answer.

![Sorted squares edge cases](svgs/sqedge_cases.svg)

---

# Q4. LC 169 — Majority Element (Easy)

### Problem description

Given an array `nums` of size `n`, return the majority element. The majority element is the element that appears **more than** `⌊n / 2⌋` times. You may assume that the majority element always exists in the array.

The code below also works without this guarantee: it returns `-1` if there is no majority element.

### Constraints

- `n == nums.length`
- `1 <= n <= 5 * 10^4`
- `-10^9 <= nums[i] <= 10^9`

### Examples

- **Example 1:** `nums = [3,2,3]` → `3`
- **Example 2:** `nums = [2,2,1,1,1,2,2]` → `2`

![Majority element: what it asks](svgs/m1_ask.svg)

### Java code — Boyer–Moore voting

```java
class Solution {
    public int majorityElement(int[] nums) {
        int n = nums.length;
        int count = 1;
        int v = nums[0];

        // Phase 1: Find candidate
        for (int i = 1; i < n; i++) {
            if (nums[i] == v) {
                count++;
            } else {
                count--;
                if (count == 0) {
                    count = 1;
                    v = nums[i];
                }
            }
        }

        // Phase 2: Verification
        int cnt1 = 0;
        for (int i = 0; i < n; i++) {
            if (nums[i] == v) {
                cnt1++;
            }
        }

        return (cnt1 > (n / 2)) ? v : -1;
    }
}
```

### The logic

**Phase 1 — find a candidate.** Let two **different** elements cancel each other. The majority element has more than half of the places, so it cannot be cancelled completely.
- `v` is the candidate, and `count` is the number of votes it still has.
- Same value → `count++`. Different value → `count--`.
- When `count` becomes 0, the current element becomes the new candidate with `count = 1`.

**Phase 2 — verify.** If no majority exists, some candidate is still left at the end. So count `v` again, and accept it only if it appears more than `n / 2` times.

> **Note:** the usual version waits for the next element before it chooses a new candidate. This one chooses at once. It is also correct (tested on all 4280 small arrays and on longer random ones).

![The logic: Boyer-Moore voting](svgs/m1_logic.svg)

### Dry run — Example 2

![Majority element dry run on Example 2](svgs/m1_dry1.svg)

### Dry run — no majority element

![Majority element dry run without a majority](svgs/m1_dry2.svg)

### Time and space complexity

- **Time:** `O(n)`, two passes.
- **Space:** `O(1)`. A `HashMap` would also work in `O(n)` time, but needs `O(n)` space.

![Majority element edge cases](svgs/m1edge_cases.svg)

---

# Q5. LC 229 — Majority Element II (Medium)

### Problem description

Given an integer array of size `n`, find all elements that appear **more than** `⌊n / 3⌋` times.

### Constraints

- `1 <= nums.length <= 5 * 10^4`
- `-10^9 <= nums[i] <= 10^9`

### Examples

- **Example 1:** `nums = [3,2,3]` → `[3]`
- **Example 2:** `nums = [1]` → `[1]`
- **Example 3:** `nums = [1,2]` → `[1,2]`

![Majority element II: what it asks](svgs/m2_ask.svg)

### Java code

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<Integer> majorityElement(int[] arr) {
        int v1 = arr[0], c1 = 1;
        int v2 = arr[0], c2 = 0;

        for (int i = 1; i < arr.length; i++) {
            if (arr[i] == v1) {
                c1++;
            } else if (arr[i] == v2) {
                c2++;
            } else {
                if (c1 == 0) {
                    v1 = arr[i];
                    c1 = 1;
                } else if (c2 == 0) {
                    v2 = arr[i];
                    c2 = 1;
                } else {
                    c1--;
                    c2--;
                }
            }
        }

        // Verification phase
        c1 = 0;
        c2 = 0;
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == v1) c1++;
            else if (arr[i] == v2) c2++;
        }

        List<Integer> res = new ArrayList<>();
        if (c1 > arr.length / 3) res.add(v1);
        if (c2 > arr.length / 3) res.add(v2);
        return res;
    }
}
```

### The logic

**At most two answers:** three elements with more than `n / 3` each would need more than `n` places.

So keep **two** candidates, `(v1, c1)` and `(v2, c2)`. For each element, check **in this order**:
1. equal to `v1` → `c1++`
2. equal to `v2` → `c2++`
3. `c1 == 0` → the first slot is free → `v1 = arr[i]`, `c1 = 1`
4. `c2 == 0` → the second slot is free → `v2 = arr[i]`, `c2 = 1`
5. otherwise → three different values cancel each other → `c1--`, `c2--`

The two "equal" checks must come first. Otherwise the same value could sit in both slots.

At the end, count both candidates again and keep only those with more than `n / 3`.

![The logic: two candidates, cancel in threes](svgs/m2_logic.svg)

### Dry run

![Majority element II dry run](svgs/m2_dry.svg)

### Time and space complexity

- **Time:** `O(n)`, two passes.
- **Space:** `O(1)`

![Majority element II edge cases](svgs/m2edge_cases.svg)

---

# Q6. Majority Element with `n / k`

### Problem description

Given an array `arr` of size `n` and an integer `k`, find all elements that appear **more than** `⌊n / k⌋` times.

### Constraints

- `n >= 1`, `k >= 1`

### Examples

- **Example 1:** `arr = [3,1,2,2,1,2,3,3]`, `k = 4` → `[2,3]`. `n / k = 2`, and both 2 and 3 appear 3 times.
- **Example 2:** `arr = [1,2,3,4]`, `k = 2` → `[]`

![Majority element with n / k: what it asks](svgs/mk_ask.svg)

### Java code — HashMap

```java
import java.util.*;

class Solution {
    public List<Integer> majorityElementK(int[] arr, int k) {
        int n = arr.length;
        Map<Integer, Integer> freq = new HashMap<>();
        for (int x : arr) {
            freq.put(x, freq.getOrDefault(x, 0) + 1);
        }
        List<Integer> res = new ArrayList<>();
        for (Map.Entry<Integer, Integer> entry : freq.entrySet()) {
            if (entry.getValue() > n / k) {
                res.add(entry.getKey());
            }
        }
        return res;
    }
}
```

### The logic

There can be at most `k - 1` answers.
- **Way 1, HashMap** (the code above): count every value, then collect the values with `count > n / k`.
- **Way 2, Boyer–Moore with `k - 1` candidates:** the same idea as Q5. When a value matches no candidate and no slot is free, take one vote from **every** candidate. Verify all candidates at the end.

![The logic: at most k - 1 answers](svgs/mk_logic.svg)

### Dry run

![Majority element with n / k dry run](svgs/mk_dry.svg)

### Time and space complexity

| Way | Time | Space |
|---|---|---|
| HashMap | `O(n)` on average | `O(n)` in the worst case, one entry per different value |
| `k - 1` candidates | `O(n * k)` with a simple array of candidates | `O(k)` |

![Majority element with n / k edge cases](svgs/mkedge_cases.svg)

---

# Q7. Range Addition — Scanline / Difference Array

### Problem description

An array of size `N` is filled with zeros. There are `Q` updates `[L, R, val]`. Each one adds `val` to all elements from index `L` to index `R` (both included). Return the final array after all updates.

### Constraints

- `0 <= L <= R < N`
- `val` may be negative.

### Examples

- **Example 1:** `N = 6`, `updates = [[1,3,2],[2,4,3],[0,2,-2]]` → `[-2, 0, 3, 5, 3, 0]`

![Range addition: what it asks](svgs/sl_ask.svg)

### Java code

```java
import java.util.Arrays;

public class ScanlineAlgorithm {
    public static void getSumInRange(int[] vec, int n, int[][] updates) {
        for (int[] v : updates) {
            int s = v[0];
            int e = v[1];
            int val = v[2];
            vec[s] += val;
            if (e + 1 < n) {
                vec[e + 1] -= val;
            }
        }
    }

    public static void getPrefixSum(int[] v) {
        for (int i = 1; i < v.length; i++) {
            v[i] = v[i - 1] + v[i];
        }
    }

    public static void main(String[] args) {
        int n = 6;
        int[] v = new int[n];
        int[][] updates = {
            {1, 3, 2},
            {2, 4, 3},
            {0, 2, -2}
        };

        getSumInRange(v, n, updates);
        getPrefixSum(v);
        System.out.println("Final Array: " + Arrays.toString(v));
    }
}
```

### The logic

Changing every element for every update costs `O(Q * N)`. Instead, mark only where each change **starts** and where it **ends**:
- `diff[L] += val` → from here on, everything gets `+val`.
- `diff[R + 1] -= val` → from here on, it is over. Skip this if `R + 1` is outside the array.

After all updates, the **prefix sum** turns the marks into the real values: `diff[i] = diff[i - 1] + diff[i]`.

![The logic: a difference array](svgs/sl_logic.svg)

### Dry run

![Range addition dry run](svgs/sl_dry.svg)

### Time and space complexity

- **Time:** `O(Q + N)`. Two cells per update, and one prefix-sum pass.
- **Space:** `O(1)` extra. The result array itself holds the marks.

![Range addition edge cases](svgs/sledge_cases.svg)
