# Sliding Window: Complete Pattern Guide

## Introduction

### What is a sliding window?

![0a what](svgs/0a_what.svg)

### Two types of sliding window

![0b types](svgs/0b_types.svg)

### Sliding window or two pointers?

![0c caterpillar](svgs/0c_caterpillar.svg)

### Which pattern? Signal words

![0d signals](svgs/0d_signals.svg)

### Common mistakes

![0e mistakes](svgs/0e_mistakes.svg)

---

# P1. Fixed window: maximum sum subarray of size k

## Question

Given an array `arr` and an integer `k`, find the maximum sum of any subarray of size `k`.

```text
Input:  arr = [2,1,5,1,3,2], k = 3
Output: 9
Explanation: [5,1,3] has the biggest sum.
```

**Constraints**

- `1 <= k <= arr.length`

## Code (Java)

```java
class Solution {
    public int maxSumSubarray(int[] arr, int k) {
        int n = arr.length, sum = 0;

        for (int i = 0; i < k; i++) sum += arr[i];      // first window
        int maxSum = sum;

        for (int r = k; r < n; r++) {
            sum += arr[r];          // add the new right element
            sum -= arr[r - k];      // remove the old left element
            maxSum = Math.max(maxSum, sum);
        }
        return maxSum;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [2,1,5,1,3,2], k = 3, answer 9

![1a dry1](svgs/1a_dry1.svg)

### Dry Run 2: [-1,-2,-3,-4], k = 2, answer -3

![1b dry2](svgs/1b_dry2.svg)

## Edge Cases

### 1. K = 1: the biggest element

![1x k1](svgs/1x_k1.svg)

### 2. K = n: only one window

![1x kn](svgs/1x_kn.svg)

### 3. The best window is the last one

![1x last](svgs/1x_last.svg)

## Time and Space: `O(n)` time, `O(1)` space

---

# P2. Longest window: Longest Substring Without Repeating Characters (LeetCode 3)

Link--> https://leetcode.com/problems/longest-substring-without-repeating-characters/

## Question

Given a string `s`, find the length of the **longest substring** without duplicate characters.

```text
Input:  s = "abcabcbb"
Output: 3
Explanation: The answer is "abc", with the length of 3.

Input:  s = "pwwkew"
Output: 3
```

**Constraints**

- `0 <= s.length <= 5 * 10^4`
- `s` consists of English letters, digits, symbols and spaces.

## Code (Java)

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        int[] freq = new int[128];
        int l = 0, maxLen = 0;

        for (int r = 0; r < s.length(); r++) {
            freq[s.charAt(r)]++;

            while (freq[s.charAt(r)] > 1) {   // shrink until no duplicate
                freq[s.charAt(l)]--;
                l++;
            }
            maxLen = Math.max(maxLen, r - l + 1);
        }
        return maxLen;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: "abcabcbb", answer 3

![2a dry1](svgs/2a_dry1.svg)

### Dry Run 2: "pwwkew", answer 3

![2b dry2](svgs/2b_dry2.svg)

## Edge Cases

### 1. All the same

![2x same](svgs/2x_same.svg)

### 2. All different

![2x diff](svgs/2x_diff.svg)

### 3. One character

![2x one](svgs/2x_one.svg)

## Time and Space: `O(n)` time, `O(1)` space

---

# P3. Count windows (at least): Number of Substrings Containing All Three Characters (LeetCode 1358)

Link--> https://leetcode.com/problems/number-of-substrings-containing-all-three-characters/

## Question

Given a string `s` consisting only of characters `a`, `b` and `c`, return the number of substrings containing **at least** one occurrence of all these characters `a`, `b` and `c`.

```text
Input:  s = "abcabc"
Output: 10

Input:  s = "abcba"
Output: 5
```

**Constraints**

- `3 <= s.length <= 5 * 10^4`
- `s` only consists of `a`, `b` or `c` characters.

## Explanation

### Why count += n - r ?

![3a why](svgs/3a_why.svg)

### N - r or r - l + 1 ?

![3b compare](svgs/3b_compare.svg)

## Code (Java)

```java
class Solution {
    public int numberOfSubstrings(String s) {
        int n = s.length(), l = 0, count = 0;
        int[] freq = new int[3];

        for (int r = 0; r < n; r++) {
            freq[s.charAt(r) - 'a']++;

            while (freq[0] > 0 && freq[1] > 0 && freq[2] > 0) {
                count += n - r;                 // all extensions to the right are valid
                freq[s.charAt(l) - 'a']--;
                l++;
            }
        }
        return count;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: "abcba", answer 5

![3c dry1](svgs/3c_dry1.svg)

### Dry Run 2: "abcabc", answer 10

![3d dry2](svgs/3d_dry2.svg)

## Edge Cases

### 1. One letter is missing

![3x none](svgs/3x_none.svg)

### 2. Exactly "abc"

![3x min](svgs/3x_min.svg)

### 3. The window becomes valid only at the end

![3x late](svgs/3x_late.svg)

## Time and Space: `O(n)` time, `O(1)` space

---

# P4. Minimum window: Minimum Window Substring (LeetCode 76)

Link--> https://leetcode.com/problems/minimum-window-substring/

## Question

Given two strings `s` and `t`, return the **minimum window substring** of `s` such that every character in `t` (including duplicates) is included in the window. If there is no such substring, return the empty string `""`.

```text
Input:  s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"

Input:  s = "a", t = "aa"
Output: ""
```

**Constraints**

- `1 <= s.length, t.length <= 10^5`
- `s` and `t` consist of uppercase and lowercase English letters.

## Code (Java)

```java
class Solution {
    public String minWindow(String s, String t) {
        int[] need = new int[128], have = new int[128];
        int required = 0;
        for (char c : t.toCharArray())
            if (need[c]++ == 0) required++;

        int formed = 0, l = 0, minLen = Integer.MAX_VALUE, start = 0;
        for (int r = 0; r < s.length(); r++) {
            char c = s.charAt(r);
            have[c]++;
            if (need[c] > 0 && have[c] == need[c]) formed++;

            while (formed == required) {         // shrink while the window is valid
                if (r - l + 1 < minLen) {
                    minLen = r - l + 1;
                    start = l;
                }
                char d = s.charAt(l);
                have[d]--;
                if (need[d] > 0 && have[d] < need[d]) formed--;
                l++;
            }
        }
        return minLen == Integer.MAX_VALUE ? "" : s.substring(start, start + minLen);
    }
}
```

## Detailed Dry Runs

### Dry Run 1: s = "ADOBECODEBANC", t = "ABC", answer "BANC"

![4a dry1](svgs/4a_dry1.svg)

### Dry Run 2: s = "aa", t = "aa"

![4b dry2](svgs/4b_dry2.svg)

## Edge Cases

### 1. T is not inside s

![4x none](svgs/4x_none.svg)

### 2. S == t

![4x same](svgs/4x_same.svg)

### 3. T has repeated letters

![4x dup](svgs/4x_dup.svg)

## Time and Space: `O(n)` time, `O(1)` space

---

# P5. Exactly k: Subarrays with K Different Integers (LeetCode 992)

Link--> https://leetcode.com/problems/subarrays-with-k-different-integers/

## Question

Given an integer array `nums` and an integer `k`, return the number of subarrays with **exactly** `k` different integers.

```text
Input:  nums = [1,2,1,2,3], k = 2
Output: 7

Input:  nums = [1,2,1,3,4], k = 3
Output: 3
```

**Constraints**

- `1 <= nums.length <= 2 * 10^4`
- `1 <= nums[i], k <= nums.length`

## Explanation

### Why exactly(k) = atMost(k) - atMost(k - 1) ?

![5a why](svgs/5a_why.svg)

## Code (Java)

```java
class Solution {
    private int atMost(int[] arr, int k) {
        HashMap<Integer, Integer> freq = new HashMap<>();
        int l = 0, count = 0;

        for (int r = 0; r < arr.length; r++) {
            freq.put(arr[r], freq.getOrDefault(arr[r], 0) + 1);

            while (freq.size() > k) {             // more than k distinct
                freq.put(arr[l], freq.get(arr[l]) - 1);
                if (freq.get(arr[l]) == 0) freq.remove(arr[l]);
                l++;
            }
            count += r - l + 1;                   // all windows ending at r
        }
        return count;
    }

    public int subarraysWithKDistinct(int[] arr, int k) {
        return atMost(arr, k) - atMost(arr, k - 1);
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [1,2,1,2,3], k = 2, answer 7

![5b dry1](svgs/5b_dry1.svg)

### Dry Run 2: [1,2,1,3,4], k = 3, answer 3

![5c dry2](svgs/5c_dry2.svg)

## Edge Cases

### 1. K = 1

![5x k1](svgs/5x_k1.svg)

### 2. K bigger than distinct values

![5x big](svgs/5x_big.svg)

## Time and Space: `O(n)` time, `O(k)` space

---

# P6. Sliding Window Maximum (LeetCode 239)

Link--> https://leetcode.com/problems/sliding-window-maximum/

## Question

You are given an array of integers `nums` and a window of size `k` which moves from the very left to the very right. Return the maximum of every window.

```text
Input:  nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3,3,5,5,6,7]
```

**Constraints**

- `1 <= nums.length <= 10^5`
- `1 <= k <= nums.length`

## Explanation

### Why a deque? Why r - k + 1 ?

![6a why](svgs/6a_why.svg)

## Code (Java)

```java
class Solution {
    public int[] maxSlidingWindow(int[] arr, int k) {
        ArrayDeque<Integer> dq = new ArrayDeque<>();      // stores INDEXES
        int[] result = new int[arr.length - k + 1];
        int idx = 0;

        for (int r = 0; r < arr.length; r++) {
            if (!dq.isEmpty() && dq.peekFirst() < r - k + 1)
                dq.pollFirst();                           // outside the window

            while (!dq.isEmpty() && arr[dq.peekLast()] < arr[r])
                dq.pollLast();                            // smaller ones are useless

            dq.offerLast(r);

            if (r >= k - 1)
                result[idx++] = arr[dq.peekFirst()];
        }
        return result;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [1,3,-1,-3,5,3,6,7], k = 3

![6b dry1](svgs/6b_dry1.svg)

### Dry Run 2: [9,8,7,6], k = 2 (decreasing)

![6c dry2](svgs/6c_dry2.svg)

## Edge Cases

### 1. K = 1: every element

![6x k1](svgs/6x_k1.svg)

### 2. Equal values

![6x eq](svgs/6x_eq.svg)

## Time and Space: `O(n)` time, `O(k)` space

---

# P7. Longest subarray with sum <= k: the template, and while or if

## Question

Given an array of **non-negative** integers `arr` and an integer `k`, find the length of the longest subarray whose sum is `<= k`.

```text
Input:  arr = [1,2,1,3,2], k = 4
Output: 3
Explanation: [1,2,1] has sum 4.
```

**Constraints**

- `arr[i] >= 0`

## Explanation

### The generic variable window (from the pages)

![7a template](svgs/7a_template.svg)

### While or if?

![7d compare](svgs/7d_compare.svg)

## Generic template

```java
int varSizeAlgo(int[] arr) {
    int n = arr.length, l = 0, res = 0;
    // some property of the window, for example a sum or a frequency array

    for (int r = 0; r < n; r++) {
        // 1. add arr[r] to the window

        while (/* the window does not satisfy the condition */) {
            // 2. remove arr[l] from the window
            l++;
        }

        // 3. res = some computation on (l, r)
    }
    return res;
}
```

## Code with while (Java)

```java
class Solution {
    public int largestSubarraySum(int[] arr, int k) {
        int n = arr.length, l = 0, sum = 0, mxLength = 0;

        for (int r = 0; r < n; r++) {
            sum += arr[r];                  // expand

            while (sum > k) {               // shrink while not valid
                sum -= arr[l];
                l++;
            }

            if (sum <= k)
                mxLength = Math.max(mxLength, r - l + 1);
        }
        return mxLength;
    }
}
```

## Code with if (Java)

```java
class Solution {
    public int largestSubarraySum(int[] arr, int k) {
        int n = arr.length, l = 0, sum = 0, mxLength = 0;

        for (int r = 0; r < n; r++) {
            sum += arr[r];                  // expand

            if (sum > k) {                  // shrink only ONE step
                sum -= arr[l];
                l++;
            }

            if (sum <= k)
                mxLength = Math.max(mxLength, r - l + 1);
        }
        return mxLength;
    }
}
```

## Detailed Dry Runs

### Dry Run 1 (while): [1,2,1,3,2], k = 4

![7b while](svgs/7b_while.svg)

### Dry Run 2 (if): the same array

![7c if](svgs/7c_if.svg)

### Dry Run 3 (while): [1,2,3,4,5], k = 7

![7e dry3](svgs/7e_dry3.svg)

### Dry Run 4 (if): [2,1,5,1,3,2], k = 7

![7f dry4](svgs/7f_dry4.svg)

## Edge Cases

### 1. Only one element is small enough

![7x small](svgs/7x_small.svg)

### 2. The whole array

![7x all](svgs/7x_all.svg)

## Time and Space: `O(n)` time, `O(1)` space



# P8. Count subarrays with sum exactly k

## Question

Given an array of **non-negative** integers `arr` and an integer `k`, count the subarrays whose sum is exactly `k`.

```text
Input:  arr = [1,2,3], k = 3
Output: 2
Explanation: [1,2] and [3].
```

**Constraints**

- `arr[i] >= 0`

## Explanation

### Why can one window not count sum == k?

![8a why](svgs/8a_why.svg)

## Code (Java)

```java
class Solution {
    private int atMost(int[] arr, int k) {
        if (k < 0) return 0;            // no subarray has a sum <= -1
        int l = 0, sum = 0, count = 0;

        for (int r = 0; r < arr.length; r++) {
            sum += arr[r];
            while (sum > k) {
                sum -= arr[l];
                l++;
            }
            count += r - l + 1;         // all windows ending at r
        }
        return count;
    }

    public int exactlyK(int[] arr, int k) {   // arr has no negative numbers
        return atMost(arr, k) - atMost(arr, k - 1);
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [1,2,3], k = 3, answer 2

![8b dry1](svgs/8b_dry1.svg)

### Dry Run 2: [1,0,1,0,1], k = 2, answer 4

![8c dry2](svgs/8c_dry2.svg)

## Edge Cases

### 1. K = 0 with zeros

![8x zero](svgs/8x_zero.svg)

### 2. No subarray

![8x none](svgs/8x_none.svg)

## Time and Space: `O(n)` time, `O(1)` space

---

# P9. Maximum Points You Can Obtain from Cards (LeetCode 1423)

Link--> https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/

## Question

There are several cards **arranged in a row**, and each card has an associated number of points. The points are given in the integer array `cardPoints`.

In one step, you can take one card from either the **beginning** or the **end** of the row. You must take exactly `k` cards.

Your score is the sum of the points of the cards you have taken. Return the **maximum score** you can obtain.

```text
Input:  cardPoints = [1,2,3,4,5,6,1], k = 3
Output: 12
Explanation: Take the three cards on the right: 1 + 6 + 5 = 12.

Input:  cardPoints = [2,2,2], k = 2
Output: 4

Input:  cardPoints = [9,7,7,9,7,7,9], k = 7
Output: 55
```

**Constraints**

- `1 <= cardPoints.length <= 10^5`
- `1 <= cardPoints[i] <= 10^4`
- `1 <= k <= cardPoints.length`

## Explanation

### The greedy trap: [10,1,100,1], k = 2

![9a greedy](svgs/9a_greedy.svg)

### Two correct ideas

![9b ideas](svgs/9b_ideas.svg)

## Wrong code: greedy

```java
class Solution {
    public int maxScore(int[] arr, int k) {
        int n = arr.length;
        if (k == n) return Arrays.stream(arr).sum();
        int i = 0, j = n - 1, sum = 0;
        while (i <= j) {
            if (k == 0) return sum;
            int val = (arr[i] > arr[j]) ? arr[i] : arr[j];
            sum += val;
            if (val == arr[i]) i++;
            else j--;
            k--;
        }
        return sum;
    }
}
```

## Correct code: prefix and suffix (Java)

```java
class Solution {
    public int maxScore(int[] cardPoints, int k) {
        int n = cardPoints.length, lSum = 0, rSum = 0;

        for (int i = 0; i < k; i++) lSum += cardPoints[i];   // all k from the left
        int maxScore = lSum;

        int rightIndex = n - 1;
        for (int i = k - 1; i >= 0; i--) {                  // move one card to the right side
            lSum -= cardPoints[i];
            rSum += cardPoints[rightIndex];
            rightIndex--;
            maxScore = Math.max(maxScore, lSum + rSum);
        }
        return maxScore;
    }
}
```

## Correct code: minimum middle window (Java)

```java
class Solution {
    public int maxScore(int[] cardPoints, int k) {
        int n = cardPoints.length, w = n - k, total = 0, sum = 0;
        for (int x : cardPoints) total += x;
        if (w == 0) return total;

        for (int i = 0; i < w; i++) sum += cardPoints[i];   // middle block of size n - k
        int minMiddle = sum;
        for (int r = w; r < n; r++) {
            sum += cardPoints[r] - cardPoints[r - w];
            minMiddle = Math.min(minMiddle, sum);
        }
        return total - minMiddle;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [1,2,3,4,5,6,1], k = 3, answer 12

![9c dry1](svgs/9c_dry1.svg)

### Dry Run 2: [10,1,100,1], k = 2, answer 101

![9d dry2](svgs/9d_dry2.svg)

## Edge Cases

### 1. K = n: take everything

![9x all](svgs/9x_all.svg)

### 2. All the same

![9x same](svgs/9x_same.svg)

### 3. K = 1

![9x k1](svgs/9x_k1.svg)

## Time and Space: `O(k)` time, `O(1)` space
