## Question 1. Find all occurrences of a pattern (brute force)

Given two strings, a text `txt` and a pattern `pat`, return the starting index of every occurrence of `pat` in `txt`. Occurrences may overlap. Indices are 0-based and returned in increasing order.

**Example 1**
Input: txt = "ababcabcababc", pat = "abc"
Output: [2, 5, 10]

**Example 2**
Input: txt = "aaaa", pat = "aa"
Output: [0, 1, 2]

**Example 3**
Input: txt = "abcd", pat = "xyz"
Output: []

**Constraints**
- 1 <= pat.length, txt.length <= 10^4 (brute force is fine at this size)
- Both strings contain lowercase English letters.

![String matching: what it asks](svgs/sm_question.svg)

### Logic

Try every start i from 0 to m − n (m = txt length, n = pat length). For each start, compare `txt[i + j]` with `pat[j]` for j = 0 .. n − 1. Stop at the first mismatch. If all n characters match, add i to the answer.

### Java

```java
import java.util.*;

public class Solution {
    public List<Integer> search(String pat, String txt) {
        int n = pat.length();
        int m = txt.length();

        List<Integer> ans = new ArrayList<>();

        for (int i = 0; i <= m - n; i++) {
            boolean flag = true;

            for (int j = 0; j < n; j++) {
                if (txt.charAt(i + j) != pat.charAt(j)) {
                    flag = false;
                    break;
                }
            }

            if (flag) ans.add(i);
        }

        return ans;
    }

    public static void main(String[] args) {
        String txt = "ababcabcababc";
        String pat = "abc";

        Solution sol = new Solution();
        List<Integer> ans = sol.search(pat, txt);

        System.out.print("The starting indices of all occurrences of " + pat + " in " + txt + " are: ");
        for (int it : ans) System.out.print(it + " ");
    }
}
```

**Output**

```text
The starting indices of all occurrences of abc in ababcabcababc are: 2 5 10
```

### Dry run

![Dry run: "ababcabcababc" and "abc"](svgs/sm_dry.svg)

### Complexity

- **Time:** O((M − N + 1) · N). The outer loop tries M − N + 1 starts, and each start compares up to N characters. In the worst case, such as txt = "aaaaaaab" and pat = "aaab", almost every start compares nearly all N characters. This is O(M · N) when N is small compared with M.
- **Space:** O(K) for the output list, where K is the number of occurrences; O(1) extra besides that.

![Worst case: txt = "aaaaaaab", pat = "aaab"](svgs/sm_worst.svg)

![Edge cases](svgs/smedge_cases.svg)
