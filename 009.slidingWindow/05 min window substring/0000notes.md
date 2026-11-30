

# Q1. Longest Substring Without Repeating Characters (LeetCode 3) [Medium]

Link--> https://leetcode.com/problems/longest-substring-without-repeating-characters/

## Question

Given a string `s`, find the length of the **longest substring** without repeating characters.

### Examples

```text
Input:  s = "abcabcbb"     Output: 3     ("abc")
Input:  s = "bbbbb"        Output: 1     ("b")
Input:  s = "pwwkew"       Output: 3     ("wke")
```

In the last example `"pwke"` is **not** allowed. It skips a character, so it is a subsequence and not a substring. A substring must be continuous.

### Constraints

- `0 <= s.length <= 5 * 10^4`
- `s` has English letters, digits, symbols and spaces.

## Why a sliding window?

- **Brute force:** check every substring. Even with a set for each start, it is `O(n^2)` (`O(n^3)` if every substring is checked again from the beginning).
- **Observation 1:** if a window has a repeated character, every **bigger** window containing it also has that repeat. So growing it further is useless.
- **Observation 2:** every start **up to the old copy** of that character is also useless. So we can move the start forward and never come back.

Both pointers only move forward. That is why it is `O(n)`.

![Why a sliding window works](svgs/01_why_sliding_window.svg)

---

## Approach 1: HashMap (jump the start directly)

The map stores `character -> index just after its last place` (`j + 1`). When a character repeats, `i` can **jump** directly there, instead of moving one step at a time.

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int n = s.length(), ans = 0;
        Map<Character, Integer> map = new HashMap<>();
        for (int j = 0, i = 0; j < n; j++) {
            if (map.containsKey(s.charAt(j))) {
                i = Math.max(map.get(s.charAt(j)), i);
            }
            ans = Math.max(ans, j - i + 1);
            map.put(s.charAt(j), j + 1);
        }
        return ans;
    }
}
```

### Dry Run

![LC 3 using HashMap](svgs/02_lc3_hashmap_dry_run.svg)

### Why `Math.max(map.get(ch), i)`?

The map still remembers characters that are already **outside** the window, because we never remove them. Without `Math.max`, such an old value would move `i` **back**.

For `s = "abba"`, the last `a` has the old value `1`, but `i` is already `2`:

**Without `Math.max` (wrong, gives 3):**

![Without Math.max](svgs/03_lc3_why_math_max_wrong.svg)

**With `Math.max` (correct, gives 2):**

![With Math.max](svgs/04_lc3_why_math_max_right.svg)

### Complexity

- **Time:** `O(n)`. `j` visits each character once, and each map operation is `O(1)` on average.
- **Space:** `O(min(n, number of different characters))` for the map.

---

## Approach 2: Frequency array (better)

Use `int[] freq = new int[128]` in place of the HashMap. The index is the ASCII code, and 128 places cover all the characters of this question (letters, digits, symbols, spaces).

**What does `count` mean?**

| `count` | Meaning |
|---|---|
| `0` | all characters in the window are unique |
| `1` | some character is repeated |

`count` can only be `0` or `1`, because we fix the window immediately after it becomes bad.

**Steps:**

1. Take `s[ei]`. If its `freq` was already `1`, it becomes `2`: repeated, so `count++`.
2. While `count > 0`, remove `s[si]` from the left. When a `freq` goes from `2` to `1`, the repeat is gone, so `count--`.
3. Now the window is unique, so update `len`.

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        if (s.length() <= 1)
            return s.length();

        int n = s.length(), si = 0, ei = 0, count = 0, len = 0;
        int[] freq = new int[128]; // vector<int> freq(128,0);

        while (ei < n) {
            if (freq[s.charAt(ei)] == 1)
                count++;
            freq[s.charAt(ei)]++;
            ei++;

            while (count > 0) {
                if (freq[s.charAt(si)] == 2)
                    count--;
                freq[s.charAt(si)]--;
                si++;
            }

            len = Math.max(len, ei - si);
        }

        return len;
    }
}
```

### Dry Run

![LC 3 using a frequency array](svgs/05_lc3_freq_dry_run.svg)

### Why is the length `ei - si`, without `+ 1`?

`ei++` is done **before** calculating the length, so `ei` is one step ahead. The window is `[si, ei)`: `si` is included, `ei` is **not**.

```text
[si, ei)   ->  length = ei - si          (Approach 2)
[i, j]     ->  length = j - i + 1        (Approach 1, both included)
```

### Why update `len` only after the inner `while`?

While `count > 0` the window has a repeated character, so it is not a valid answer.

### Complexity

- **Time:** `O(n)`. There is a loop inside a loop, but `si` and `ei` **each move at most `n` times in total**, so it is at most `2n` steps.
- **Space:** `O(128) = O(1)`. An array is also faster than a HashMap: no hashing and no `Character` / `Integer` objects.

---

# Q2. Longest Substring with At Most Two Distinct Characters (LeetCode 159) [Medium]

Link--> https://leetcode.com/problems/longest-substring-with-at-most-two-distinct-characters/

## Question

Given a string `s`, return the length of the longest substring that has **at most 2 different** characters.

### Examples

```text
Input:  s = "eceba"        Output: 3     ("ece")
Input:  s = "ccaabbb"      Output: 5     ("aabbb")
```

## Idea

It is the same sliding window. Only the meaning of `count` changes:

| | Q1 (no repeat) | Q2 (at most 2 distinct) |
|---|---|---|
| `count` is | is some character repeated? | how many **different** characters are in the window |
| `count++` when | `freq` goes `1 -> 2` | `freq` goes `0 -> 1` (a new character enters) |
| `count--` when | `freq` goes `2 -> 1` | `freq` goes `1 -> 0` (a character is completely gone) |
| Window is bad when | `count > 0` | `count > 2` |

### Why does `count` work?

![Why count works](svgs/07_why_count_distinct.svg)

## Code

```java
class Solution {
    public int lengthOfLongestSubstringTwoDistinct(String s) {
        if (s.length() <= 2)
            return s.length();

        int n = s.length(), si = 0, ei = 0, len = 0, count = 0;
        int[] freq = new int[128];

        while (ei < n) {
            if (freq[s.charAt(ei++)]++ == 0)
                count++;

            while (count > 2) {
                if (freq[s.charAt(si++)]-- == 1)
                    count--;
            }

            len = Math.max(len, ei - si);
        }

        return len;
    }
}
```

`freq[s.charAt(ei++)]++ == 0` does three things in one line: it **compares** the old frequency with `0`, then **increases** the frequency, and also moves `ei`.

## Dry Run

![LC 159](svgs/06_lc159_dry_run.svg)

## Complexity

- **Time:** `O(n)`. `si` and `ei` each move at most `n` times.
- **Space:** `O(128) = O(1)`.

---

# Q3. Longest Substring with At Most K Distinct Characters (LeetCode 340) [Medium]

Link--> https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/

## Question

Given a string `s` and an integer `k`, return the length of the longest substring that has **at most `k` different** characters.

### Examples

```text
Input:  s = "eceba", k = 2     Output: 3     ("ece")
Input:  s = "aa", k = 1        Output: 2     ("aa")
```

### Constraints

- `1 <= s.length <= 5 * 10^4`
- `0 <= k <= 50`

## Idea

It is Q2 with `k` in place of `2`. Remove the `s.length() <= 2` check, because it is not correct for every `k` (for example `s = "ab"`, `k = 1` should give `1`).

```java
class Solution {
    public int lengthOfLongestSubstringKDistinct(String s, int k) {
        int n = s.length(), si = 0, ei = 0, len = 0, count = 0;
        int[] freq = new int[128];

        while (ei < n) {
            if (freq[s.charAt(ei++)]++ == 0)
                count++;

            while (count > k) {
                if (freq[s.charAt(si++)]-- == 1)
                    count--;
            }

            len = Math.max(len, ei - si);
        }

        return len;
    }
}
```

## Dry Run

![LC 340](svgs/08_lc340_dry_run.svg)

### Why `while (count > k)` and not `if`?

With `while`, the window is **always valid** when we update `len`.

The codes below use `if`, and they also give the correct answer. With `if`, the window never becomes smaller: it only **slides**, keeping the best length found so far. It grows only when the window is valid, so a bad window can never increase the answer. `while` is easier to understand and works for other questions too.

## Complexity

- **Time:** `O(n)`. `si` and `ei` each move at most `n` times.
- **Space:** `O(128) = O(1)`. With a HashMap it is `O(k)`.


## Mycode

```cpp
/*
Given a string s and an integer k.Find the length of the longest substring with at most k distinct characters.


Examples:
Input : s = "aababbcaacc" , k = 2

Output : 6

Explanation : The longest substring with at most two distinct characters is "aababb".

The length of the string 6.

Input : s = "abcddefg" , k = 3

Output : 4

Explanation : The longest substring with at most three distinct characters is "bcdd".

The length of the string 4.

Input : s = "abccab" , k = 4

Output:
6
*/


#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int kDistinctChar(string& s, int k) {
        unordered_map<char,int>mp;
        int n=s.size();
        int res=0;
        int l=0;
        for(int r=0;r<n;r++){
            mp[s[r]]++;
            if(mp.size()>k){
                mp[s[l]]--;
                if(mp[s[l]]==0) mp.erase(s[l]);
                l++;
            }
           res=max(res,r-l+1);
        }
        return res;
    }
};
```

## Striver code

```java
import java.util.*;

class Solution {

    public int kDistinctChar(String s, int k) {
        

        int n = s.length();  
        int maxLen = 0;  

        HashMap<Character, Integer> mpp = new HashMap<>();
        
        int l = 0, r = 0;
        
        while(r < n){
            char charR = s.charAt(r);
            mpp.put(charR, mpp.getOrDefault(charR, 0) + 1);
            if(mpp.size() > k){
                char charL = s.charAt(l);
                mpp.put(charL, mpp.get(charL) - 1);
                if(mpp.get(charL) == 0){
                    mpp.remove(charL);
                }
                l++;
            }
            if(mpp.size() <= k){
                maxLen = Math.max(maxLen, r - l + 1);
            }
            
            r++;
        }
        
        // Return the maximum length
        return maxLen;
    }

    public static void main(String[] args) {
        String s = "aaabbccd";  
        int k = 2;
        
        // Create an instance of Solution class
        Solution sol = new Solution();
        
        int length = sol.kDistinctChar(s, k);
        
        // Print the result
        System.out.println("Maximum length of substring with at most " + k + " distinct characters: " + length);
    }
}

```

---

# Q4. Minimum Window Substring (LeetCode 76) [Hard]

Link--> https://leetcode.com/problems/minimum-window-substring/

## Question

Given two strings `s` and `t`, return the **smallest** substring of `s` that contains **every character of `t`, including duplicates**. If there is no such substring, return `""`. The answer is unique.

### Examples

```text
Input:  s = "ADOBECODEBANC", t = "ABC"     Output: "BANC"
Input:  s = "a", t = "a"                   Output: "a"
Input:  s = "a", t = "aa"                  Output: ""      (two 'a' are needed)
```

### Constraints

- `m == s.length`, `n == t.length`
- `1 <= m, n <= 10^5`
- `s` and `t` have uppercase and lowercase English letters.

**Follow up:** can you do it in `O(m + n)`?

## Idea

1. **Expand:** move `ei` until the window has everything. Now it is **valid**.
2. **Shrink:** move `si` while it is still valid, and save the smallest window.
3. When dropping a character **breaks** the window, go back to step 1.

**Why shrink while valid?** A bigger window with the same start can never be a better answer. Only removing from the left can make it smaller.

**Why break a valid window at all?** To look for a smaller one further ahead. The best window found so far is already saved.

---

## Approach 1: Two HashMaps

This solution uses a **variable length sliding window + two pointers + HashMap**. Sliding window is not only an array topic, and HashMap is not a separate topic: here they are used together. The word **substring** (or subarray, or window) in a question is a hint that a sliding window **may** work.

**Two phases, again and again:**

| Phase | Pointer | When | What happens |
|---|---|---|---|
| **Acquire** | `j++` | `valid < t.length()` | put `s[j]` in `smp`. If it is useful, `valid++` |
| **Release** | `i++` | `valid == t.length()` | save the window if it is smaller, then remove `s[i]` from `smp`. If it was needed, `valid--` |

**When is a character useful?** Only when we still need it. If `t` needs one `c` and the window already has one, the second `c` is extra. A character that is not in `t` is never useful, but it stays in the window, because a substring must be continuous.

- `tmp`: how many of each character `t` needs.
- `smp`: how many of each character the window has.
- `valid`: how many characters of `t` are matched. The window is complete when `valid == t.length()`.
- `i` is one step **before** the window, so the window is `[i + 1, j]`.

```java
class Solution {
    public String minWindow(String s, String t) {
        String res = "";
        Map<Character, Integer> tmp = new HashMap<>();
        for (char ch : t.toCharArray()) {
            tmp.put(ch, tmp.getOrDefault(ch, 0) + 1);
        }
        Map<Character, Integer> smp = new HashMap<>();
        int i = -1;
        int valid = 0;
        for (int j = 0; j < s.length(); j++) {
            char ch = s.charAt(j);
            smp.put(ch, smp.getOrDefault(ch, 0) + 1);
            if (smp.getOrDefault(ch, 0) <= tmp.getOrDefault(ch, 0)) valid++;
            while (i < j && valid == t.length()) {
                String ans = s.substring(i + 1, j + 1);
                if (res.length() == 0 || ans.length() < res.length()) res = ans;
                i++;
                char chr = s.charAt(i);
                smp.put(chr, smp.get(chr) - 1);
                if (smp.getOrDefault(chr, 0) < tmp.getOrDefault(chr, 0)) valid--;
            }
        }
        return res;
    }
}
```

### Understand the code

| Line | Meaning |
|---|---|
| `tmp.put(ch, ...)` | how many of each character `t` needs |
| `int i = -1` | `i` is just before the window, so the window is `[i + 1, j]` |
| `smp.put(ch, ... + 1)` | acquire `s[j]` |
| `if (smp <= tmp) valid++` | the new count is within the need, so this character is useful |
| `while (i < j && valid == t.length())` | everything is found, so start releasing |
| `s.substring(i + 1, j + 1)` | the window. The second value is not included |
| `smp.put(chr, ... - 1)` | release `s[i]` |
| `if (smp < tmp) valid--` | now it is less than the need, so a needed character is gone |

#### Why `<=` in one place and `<` in the other?

In both places `smp` is changed **before** comparing. While acquiring, reaching exactly the need is still useful (`<=`). While releasing, being equal means there is still enough, so only `<` means something is missing.

![Why <= and <](svgs/15_lc76_why_le_and_lt.svg)

### Dry Run 1: `s = "badbcacaddcbbcabdacbcaa"`, `t = "abbaac"`

`t` needs `a 3, b 2, c 1`, so `valid` must become `6`.

![Acquire and release dry run](svgs/14_lc76_acquire_release_dry_run.svg)

### Dry Run 2: `s = "ADOBECODEBANC"`, `t = "ABC"`

![LC 76 using two HashMaps](svgs/10_lc76_two_maps_dry_run.svg)

### Complexity

- **Time:** `O(m^2 + n)` in the worst case, because `substring` copies the characters every time inside the loop. Without it, the pointers alone are `O(m + n)`.
- **Space:** `O(m)` for the substrings. The maps hold only different letters, so they are `O(1)`.

---

## Approach 2: One frequency array (optimal)

Only one array and one `count`:

| `freq[ch]` | Meaning |
|---|---|
| `> 0` | this many are still **needed** |
| `= 0` | **exactly enough** in the window |
| `< 0` | this many are **extra** in the window |

`count` = how many characters of `t` are **still needed**. It starts from `t.length()`, and `count == 0` means the window is valid.

- **Take `s[ei]`:** if `freq > 0`, it was needed, so `count--`. Then always `freq--`.
- **Drop `s[si]`:** if `freq == 0`, it was exactly enough and now one is missing, so `count++`. Then always `freq++`.

### Why does one array work?

![Why one freq array works](svgs/09_lc76_why_negative_freq.svg)

### Code (expanded form)

```java
class Solution {
    public String minWindow2(String s, String t) {

        int ns = s.length(), nt = t.length();
        if (ns < nt)
            return "";
        int[] freq = new int[128];
        for (int i = 0; i < nt; i++)
            freq[t.charAt(i)]++;

        int si = 0, ei = 0, count = nt, len = (int) 1e9, gsi = 0;
        while (ei < ns) {
            if (freq[s.charAt(ei)] > 0)
                count--;
            freq[s.charAt(ei)]--;
            ei++;

            while (count == 0) {
                if (ei - si < len) {
                    len = ei - si;
                    gsi = si;
                }

                if (freq[s.charAt(si)] == 0)
                    count++;
                freq[s.charAt(si)]++;
                si++;
            }
        }

        return len == (int) 1e9 ? "" : s.substring(gsi, gsi + len);
    }
}
```

The short form of the same code is at the end of this question. There, `freq[s.charAt(ei++)]-- > 0` **first compares** the old value, then decreases it, and moves `ei`.

### Dry Run 1: `s = "AZFBABECODEBANC"`, `t = "ABC"`

![LC 76 dry run](svgs/11_lc76_dry_run_page.svg)

Here `ABEC` and `BANC` **both** have length `4`. The code uses `<`, so it keeps the first one and returns `ABEC`. LeetCode guarantees a unique answer, so this tie never happens there.

### Dry Run 2: `s = "ADOBECODEBANC"`, `t = "ABC"`

![LC 76 LeetCode example](svgs/12_lc76_dry_run_leetcode.svg)

### Dry Run 3: duplicates in `t`, `s = "BAACAB"`, `t = "AAB"`

![LC 76 with duplicates](svgs/13_lc76_dry_run_duplicates.svg)

### Why save `len` and `gsi`, not the string?

Saving two integers is `O(1)`. The string is made only **once**, at the end. `s.substring(gsi, gsi + len)` gives `len` characters starting from `gsi`. The second value is not included, so the last index is `gsi + len - 1`.

### Complexity

- **Time:** `O(m + n)`. `t` is read once, and `si` and `ei` each move at most `m` times.
- **Space:** `O(128) = O(1)`, apart from the answer.


```java
class Solution {
   public String minWindow(String s, String t) {

        int ns = s.length(), nt = t.length();
        if (ns < nt)
            return "";
        int[] freq = new int[128];
        for (int i = 0; i < nt; i++)
            freq[t.charAt(i)]++;

        int si = 0, ei = 0, count = nt, len = (int) 1e9, gsi = 0;

        while (ei < ns) {
            if (freq[s.charAt(ei++)]-- > 0)
                count--;

            while (count == 0) {
                if (ei - si < len) {
                    len = ei - si;
                    gsi = si;
                }

                if (freq[s.charAt(si++)]++ == 0)
                    count++;
            }
        }

        return len == (int) 1e9 ? "" : s.substring(gsi, gsi + len);
    }
}
```






