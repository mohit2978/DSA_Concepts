# Off-by-one errors: b − a + 1, b − a, b − a − 1

Sliding windows, loops and substrings are where off-by-one errors happen most often. Adding `+1` or `-1` until the sample passes is guessing. Instead, decide which ends of the range are counted, then pick the formula.

## 1. What each formula counts

For two integers a <= b:

| Range | Ends counted | Count | Example a = 2, b = 6 |
|---|---|---|---|
| `[a, b]` | both | **b − a + 1** | 2, 3, 4, 5, 6 → 5 |
| `[a, b)` or `(a, b]` | one | **b − a** | 2, 3, 4, 5 → 4 |
| `(a, b)` | neither | **b − a − 1** | 3, 4, 5 → 3 |

**b − a** is also the number of gaps (steps) from a to b. Rule: start from b − a, add 1 if both ends count, subtract 1 if neither does.

![b − a + 1, b − a, b − a − 1: what each one counts](svgs/ob_three.svg)

### Posts vs gaps

A fence from post 5 to post 7 is 2 metres long (gaps: 7 − 5 = 2) but has 3 posts (7 − 5 + 1 = 3). Window indices are posts; pointer moves and distances are gaps. Posts strictly between two markers: 7 − 5 − 1 = 1.

![Posts vs gaps](svgs/ob_fence.svg)

### How many times a loop runs

| Loop | Runs |
|---|---|
| `for (i = a; i <= b; i++)` | b − a + 1 |
| `for (i = a; i < b; i++)` | b − a |
| `for (i = a + 1; i <= b; i++)` | b − a |
| `for (i = a + 1; i < b; i++)` | b − a − 1 |

![How many times does a loop run?](svgs/ob_loops.svg)

### Where each formula shows up

- **b − a + 1:** window length with both pointers inclusive, `right − left + 1`. Number of windows of size k: starts 0 … n − k, so (n − k) − 0 + 1 = n − k + 1.
- **b − a:** half-open ranges. Java `s.substring(start, end)` and C++ iterator ranges have length `end − start`. Also the number of steps between two indices.
- **b − a − 1:** elements strictly between two indices i and j, for example the elements between two equal characters, or the number of choices for a middle index j with i < j < k.
- **end = start + len − 1:** the inclusive end index of a block of length len. Start 4, length 3 → indices 4, 5, 6.

![Where each formula shows up](svgs/ob_where.svg)

## 2. Window length: `right − left + 1`

With both `left` and `right` pointing at elements in the window, the length is `right − left + 1`. Check with the smallest case: `left = right = 2` is one element, and 2 − 2 + 1 = 1 (while 2 − 2 = 0 would be wrong).

### Fixed-size window (size k)

Problem: maximum sum of a subarray of size k. Check the length, not `right == k`: with k = 3 the first full window ends at index 2.

```cpp
int left = 0, right = 0;
while (right < N) {
    sum += arr[right];

    if (right - left + 1 == K) {
        ans = max(ans, sum);
        sum -= arr[left];
        left++;
    }

    right++;
}
```

Java (added, same logic):

```java
int left = 0, right = 0;
while (right < n) {
    sum += arr[right];

    if (right - left + 1 == k) {
        ans = Math.max(ans, sum);
        sum -= arr[left];
        left++;
    }

    right++;
}
```

![Fixed window (k = 3)](svgs/ob_fixed.svg)

### Variable-size window

Problem: longest subarray with sum <= target. Keep this order: add, shrink until valid, then measure, then expand. Measuring before shrinking, or after `right++`, gives the wrong length.

```cpp
int left = 0, right = 0, max_len = 0;
while (right < N) {
    sum += arr[right];

    while (sum > target && left <= right) {
        sum -= arr[left];
        left++;
    }

    max_len = max(max_len, right - left + 1);

    right++;
}
```

Java (added, same logic):

```java
int left = 0, right = 0, maxLen = 0;
while (right < n) {
    sum += arr[right];

    while (sum > target && left <= right) {
        sum -= arr[left];
        left++;
    }

    maxLen = Math.max(maxLen, right - left + 1);

    right++;
}
```

![Variable window](svgs/ob_variable.svg)

### Length ↔ index

- Window `[left, right]` as a substring: C++ `s.substr(left, right - left + 1)` (start, length); Java `s.substring(left, right + 1)` (start, exclusive end).
- From start and length to the inclusive end: `end = start + length − 1`.

## 3. Windows of size k: `n − k` vs `n − k + 1`

- **Last valid start:** `n − k`. For "HELLO" (n = 5) and k = 3: starts 0 ("HEL"), 1 ("ELL"), 2 ("LLO"); start 3 would run past the end.
- **Number of windows:** `n − k + 1` (starts 0 … n − k, both counted).
- **Loop:** `i <= n − k`, or equivalently `i < n − k + 1`.

```cpp
for (int i = 0; i <= (int)s.size() - k; i++) { }

for (int i = 0; i < (int)s.size() - k + 1; i++) { }
```

Java (added):

```java
for (int i = 0; i <= s.length() - k; i++) { }

for (int i = 0; i < s.length() - k + 1; i++) { }
```

Quick check with n = k = 3 ("ABC"): there is exactly one window, at start 0. `i <= 0` runs once (correct); `i < 0` never runs (wrong).

![Windows of size k](svgs/ob_windows.svg)

## 4. Q 1461. Check If a String Contains All Binary Codes of Size K

Given a binary string `s` and an integer `k`, return `true` if every binary code of length `k` is a substring of `s`. Otherwise, return `false`.

**Example 1:** `s = "00110110", k = 2` → `true`. The codes "00", "01", "10" and "11" are found at indices 0, 1, 3 and 2.

**Example 2:** `s = "0110", k = 1` → `true`. Both "0" and "1" appear.

**Example 3:** `s = "0110", k = 2` → `false`. "00" does not appear.

**Constraints:**

* `1 <= s.length <= 5 * 10^5`
* `s[i]` is either `'0'` or `'1'`.
* `1 <= k <= 20`

```cpp
class Solution {
public:
    bool hasAllCodes(string s, int k) {
        if(s.size()<k) return false;
        unordered_set<string> set;
        for(int i=0;i<=s.size()-k;i++){
           set.insert( s.substr(i,k));
        }
        return set.size()==(1<<k);
    }
};
```

Java (added, same logic):

```java
class Solution {
    public boolean hasAllCodes(String s, int k) {
        if (s.length() < k) return false;
        Set<String> set = new HashSet<>();
        for (int i = 0; i <= s.length() - k; i++) {
            set.add(s.substring(i, i + k));
        }
        return set.size() == (1 << k);
    }
}
```

My first version used `i < s.size() - k`, which skips the last window. For "00110" with k = 2 the last window "10" appears only there, so that version returns false instead of true.

![LC 1461: "00110110", k = 2](svgs/ob_1461.svg)

**Complexity:** O((n − k + 1) · k) time, because each of the n − k + 1 windows builds a substring of length k; O(2^k · k) space for the set.

> **C++ unsigned trap:** `s.size()` is unsigned (`size_t`). If `s.size() < k`, then `s.size() - k` does not become negative; it wraps to a huge number and the loop runs out of bounds. Either check `n < k` first (as the code above does) or cast: `(int)s.size() - k`.

![Edge cases](svgs/obedge_cases.svg)

## 5. When an off-by-one shows up in an interview

1. **Say it.** "This looks like an off-by-one; let me trace a tiny example to check whether my ends are inclusive or exclusive."
2. **Trace the smallest input.** With `left = right = 0`, does the window have 0 or 1 element? If the code says `right − left` = 0 but index 0 holds an element, you need `+1`.
3. **Check the transition points.** Does `right` start at 0 or 1? Is the loop `right < n` or `right <= n`? For size k, should the check be `length == k` or `length > k`?
4. **Use posts and gaps.** Counting indices from i to j (posts) is j − i + 1; the distance (gaps) is j − i.
5. **Change one thing at a time.** Adding `+1` to the length and also switching `<` to `<=` usually creates a new bug. Change one, then re-trace.

**Can r − l + 1 be used everywhere?** Yes, if you keep one rule: both `left` and `right` always point at elements of the window (`[left, right]` inclusive). Then the length is always `right − left + 1` and the last index is `n − 1`. Use `b − a` only for half-open ranges and distances, and `b − a − 1` only for "strictly between".
