![alt text](<Kmp algo_250701_234032_1.jpg>) 
![alt text](<Kmp algo_250701_234032_2.jpg>)
 ![alt text](<Kmp algo_250701_234032_3.jpg>)
  ![alt text](<Kmp algo_250701_234032_4.jpg>) 
  ![alt text](<Kmp algo_250701_234032_5.jpg>) 
  ![alt text](<Kmp algo_250701_234032_6.jpg>)
   ![alt text](<Kmp algo_250701_234032_7.jpg>)
    ![alt text](<Kmp algo_250701_234032_8.jpg>) 
    ![alt text](<Kmp algo_250701_234032_9.jpg>)
     ![alt text](<Kmp algo_250701_234032_10.jpg>)
      ![alt text](<Kmp algo_250701_234032_11.jpg>) 
      ![alt text](<Kmp algo_250701_234032_12.jpg>)

## Animated explanation (same examples as the pages above)

### 1. KMP / LPS array / prefix function

**LPS = Longest (proper) Prefix that is also a Suffix.**

- Create a prefix array of size n.
- `prefix[i]` = the length of the longest prefix of `s[0..i]` that is also a suffix of it.
- The whole string does not count, so `prefix[0]` is always 0. (With "a₀ a₁" you cannot use the whole string as both prefix and suffix and say 2.)
- Remember: the part `0..i` has length `i + 1`.

Example `s = "abcdabca"`: at index 6, `"abc"` is both the prefix and the suffix, so `prefix[6] = 3`.

![What LPS means](svgs/kmp_def.svg)

### 2. If `prefix[i] = x`, then `prefix[i-1]` is at least `x - 1`

- Example `s = "aabaabaaa"`: the 5 at index 7 needs a 4 at index 6, which needs a 3 at index 5.
- The value climbs by at most 1 per step.
- So we place `j = 0`, where the longest prefix starts, and `i = 1`, where the longest suffix starts.

![lps rises by at most 1](svgs/kmp_rule.svg)

### 3. Building the LPS array with `i` and `j` (`s = "abaabaababaab"`)

- **Match** (`s[i] == s[j]`): `lps[i] = j + 1` (the length of the longest prefix), then `i++`, `j++`.
- **No match:**
  - Do **not** put `j = 0` again.
  - Go to `j = lps[j-1]` and check again, as many times as needed.
  - If `j` reaches 0 and the letters still differ, `lps[i] = 0` and `i++`.
- `i` always moves. `j` moves forward only when there is a match.

In the code, `len` plays the role of `j`.

![LPS dry run](svgs/kmp_lps.svg)

**Final LPS:** `[0, 0, 1, 1, 2, 3, 4, 5, 6, 2, 3, 4, 5]`

### 4. Why `j = lps[j-1]` and not `j = 0`

At `i = 9`:

- `s[9] ≠ s[6]`, but there is still a 6-length prefix that is also a 6-length suffix (indices 3..8).
- At index 5 we put 3: the first 3 elements equal the last 3 of that prefix, `{0,1,2} = {3,4,5}` (S1 = S2).
- S2 is also the common area of the 6-length suffix, so the remaining part of the suffix (6..8) equals S1.
- So to compare the 9th element we come to index `S1 + 1` (j = 3). We do not want to match again from `j = 0`.

![Why j = lps[j-1]](svgs/kmp_why.svg)

### 5. Pattern search: `pat + "$" + txt`

Example: `pat = "abc"`, `txt = "xabcxabc"`.

- Concatenate both with a special symbol that occurs in neither, `'$'`, then build the LPS array.
- Because of `$`, no lps value can be more than 3 (`pat.length()`).
- Where `lps[i] == pat.length()`, the answer is in the text.
- In `"abc$xabcxabc"` we get 3 at indexes 7 and 11. Those are text indexes 3 and 7, where the matches **end**.
- The starting point is `i - 2 * pat.length()`:
  - the first `- pat.length()` gives where we are in the original string;
  - the second `- pat.length()` goes back to the start of the match.
- So the answer is `[1, 5]`.

![Pattern search](svgs/kmp_search.svg)

### Time and space

- **Time:** O(n + m).
  - `i` always moves forward.
  - `j` (or `len`) only moves +1 on a match, and every `j = lps[j-1]` step moves it back, so it can fall back only as far as it has climbed.
- **Space:** O(n + m) for `s = pat + "$" + txt` and the LPS array.

### Edge cases

![Edge cases](svgs/kmedge_cases.svg)



## AI code

It is easy to remember and same TC and SC!!
```cpp
class Solution {
    void computeLPS(vector<int>& lps, string s) {
        int len = 0;
        int i = 1;
        while (i < s.size()) {
            if (s[i] == s[len]) {
                len++;
                lps[i] = len;
                i++;
            } else {
                if (len != 0) {
                    len = lps[len - 1];
                } else {
                    lps[i] = 0;
                    i++;
                }
            }
        }
    }

   public:
    vector<int> search(string pat, string txt) {
        string s = pat + "$" + txt;
        int m = pat.size();
        int n = txt.size();
        vector<int> lps(s.size(), 0);
        computeLPS(lps, s);
        vector<int> ans;
        for (int i = m + 1; i < lps.size(); i++) {
            if (lps[i] == m) {
                ans.push_back(i - 2 * m);
            }
        }
        return ans;
    }
};
```
![alt text](Scanned_20260207-1607.jpg)

**Animated version of the page above:**

- S1 = the matched prefix `s[0..len-1]`, and S2 = the same letters ending just before `i`.
- `lps[len-1] = M` means S1 starts and ends with the same M letters, so S2 does too.
- `len = M` makes the first M letters the new S1, and the last M letters of S2 the new S2.

![Why len = lps[len-1]](svgs/kmp_general.svg)


### The Logic of the Two Parts

Actually, there is a tiny but vital detail to correct there. In **0-based indexing**, the two parts are split slightly differently than `len + 1`:

* **The Prefix:** From index `0` up to `len - 1`.
* **The Suffix:** The part ending at your current index `i`.

---


If the length of our current match is **`len`**, the characters are distributed like this:

1.  **The Prefix (`0` to `len - 1`)**:
    If `len = 3`, the matched prefix characters are at indices `0, 1, 2`. 
    The **next** character we want to check in the prefix is at **Index 3**.
    Notice: **The next index we need IS the current length (`len`).**

2.  **The Suffix**:
    This is the part of the string ending at your current position `i`. We are checking if the character at `s[i]` can extend the prefix match we already have.

---

### The Magic of 0-Based Indexing

this is the most beautiful trick of 0-based indexing. Because indices start at 0, the variable representing the length of your current match serves a dual purpose:

* **If you have matched 0 characters:** The next character you need to check is at **Index 0**.
* **If you have matched 1 character ("A"):** The next character you need to check is at **Index 1**.
* **If you have matched 2 characters ("AB"):** The next character you need to check is at **Index 2**.

---

### The "Length is Index" Rule

In string algorithms like KMP or building a prefix table, `len` is effectively saying:
> **"I am the length of the prefix we have matched so far, AND I am the index of the very next character we need to look at."**

---

### Why this is powerful:
1.  **Cleaner Code:** You don't need to do `len + 1` or `len - 1` constantly, which reduces "Off-by-One" errors.
2.  **Automatic Pointer Alignment:** When a match is found, the length naturally points to the next slot in the array.
3.  **Logical Symmetry:** The relationship between the count of items and the position of the next item remains constant.


Algo:
1. if match then len++ ,lps[i]=len as len  poins to next location which needs to be matched!!
2. if no match 

    1. if len!=0 len=lps[len-1] 
    2. lps[i++]=0