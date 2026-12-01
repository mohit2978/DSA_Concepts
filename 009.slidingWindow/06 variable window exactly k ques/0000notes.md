# Q1. Smallest Window That Contains All Characters of the String Itself (GFG: Smallest Distinct Window)

## Question

Given a string, find the length of the smallest window that has **all the distinct characters of the given string**.

```text
Input:  aabcbcdbca
Output: 4
Explanation: Possible substrings = {aabcbcd, abcbcd, bcdbca, dbca....}.
             "dbca" is the shortest substring with all the distinct characters of the string.

Input:  aaab
Output: 2
Explanation: Possible substrings = {aaab, aab, ab}.
             "ab" is the shortest substring with all the distinct characters of the string.
```

**Constraints**

- `1 <= str.length <= 10^5`
- `str` has English letters

## Explanation

### What does the question ask?

![1a question](svgs/1a_question.svg)

### It is Minimum Window Substring again

![1b same](svgs/1b_same.svg)

### Meaning of freq and count

![1c freq](svgs/1c_freq.svg)

## Code (Java)

```java
class Solution {
    public String minWindow2(String s, int[] freq,int nt) {

        int ns = s.length();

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
    public int findSubString( String str) {
        // Your code goes here
        int cnt=0;
        int[] freq = new int[128];
        for(int i=0;i<str.length();i++){
            if(freq[str.charAt(i)]==0){
                freq[str.charAt(i)]++;
                cnt++;
            }
        }
        return minWindow2(str,freq,cnt).length();
    }
}
```

## Detailed Dry Runs

### Dry Run 1: "aabcbcdbca", answer 4

![1d dry1](svgs/1d_dry1.svg)

### Dry Run 2: "aaab", answer 2

![1e dry2](svgs/1e_dry2.svg)

## Edge Cases

### 1. Only one character

![1x one](svgs/1x_one.svg)

### 2. All the characters are the same

![1x same](svgs/1x_same.svg)

### 3. All are different: the whole string

![1x diff](svgs/1x_diff.svg)

### 4. The needed characters are at both ends

![1x ends](svgs/1x_ends.svg)

### 5. The best window is at the start

![1x start](svgs/1x_start.svg)

## Time Complexity: `O(n)`

![1y time](svgs/1y_time.svg)

## Space Complexity: `O(1)`

![1z space](svgs/1z_space.svg)

---

# Q2. Maximum Number of Vowels in a Substring of Given Length (LeetCode 1456)

Link--> https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/

## Question

Given a string `s` and an integer `k`, return the maximum number of vowel letters in any substring of `s` with length `k`.

**Vowel letters** in English are `'a'`, `'e'`, `'i'`, `'o'` and `'u'`.

```text
Input:  s = "abciiidef", k = 3
Output: 3
Explanation: The substring "iii" contains 3 vowel letters.

Input:  s = "aeiou", k = 2
Output: 2
Explanation: Any substring of length 2 contains 2 vowels.

Input:  s = "leetcode", k = 3
Output: 2
Explanation: "lee", "eet" and "ode" contain 2 vowels.
```

**Constraints**

- `1 <= s.length <= 10^5`
- `s` consists of lowercase English letters.
- `1 <= k <= s.length`

## Explanation

### What does the question ask?

![2a question](svgs/2a_question.svg)

### Why slide, and not count again?

![2b slide](svgs/2b_slide.svg)

### Two ways to write a fixed window

![2c two ways](svgs/2c_two_ways.svg)

## Code: way 1 (Sumeet Sir, Java)

```java
class Solution {
    public int maxVowels(String s, int k) {
        int len=0;
        int mxlen=0;
        for(int i=0;i<k;i++){
            char ch=s.charAt(i);
            if(ch=='a'||ch=='e'||ch=='i'||ch=='o'||ch=='u') len++;
            mxlen=Math.max(len,mxlen);
        }
        for(int i=k;i<s.length();i++){

            char ch1=s.charAt(i-k);
            if(ch1=='a'||ch1=='e'||ch1=='i'||ch1=='o'||ch1=='u') len--;
            char ch=s.charAt(i);
            if(ch=='a'||ch=='e'||ch=='i'||ch=='o'||ch=='u') len++;
            if(len==k) return len;
            mxlen=Math.max(len,mxlen);
        }
        return mxlen;
    }
}
```

## Code: way 2 (Rajneesh, Java)

```java
class Solution {
    public static boolean isVowel(Character ch) {
        return ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u';
    }

    public int maxVowels(String s, int k) {

        // HashSet<Character> set = new HashSet<>();
        // set.add('a');
        // set.add('e');
        // set.add('i');
        // set.add('o');
        // set.add('u');

        int n = s.length(), si = 0, ei = 0, vowelCount = 0, maxVowelCount = 0;
        while (ei < n) {
            if (isVowel(s.charAt(ei++)))
                vowelCount++;

            if (ei - si == k) {
                maxVowelCount = Math.max(maxVowelCount, vowelCount);
                if (isVowel(s.charAt(si++)))
                    vowelCount--;
            }
        }

        return maxVowelCount;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: "abciiidef", k = 3 (way 2)

![2d dry1](svgs/2d_dry1.svg)

### Dry Run 2: "leetcode", k = 3 (way 2)

![2e dry2](svgs/2e_dry2.svg)

### Dry Run 3: "abciiidef", k = 3 (way 1)

![2f dry3](svgs/2f_dry3.svg)

### Dry Run 4: "aeiou", k = 2 (way 1, early return)

![2g dry4](svgs/2g_dry4.svg)

## Edge Cases

### 1. K = 1

![2x k1](svgs/2x_k1.svg)

### 2. K = length: only one window

![2x kn](svgs/2x_kn.svg)

### 3. No vowel at all

![2x none](svgs/2x_none.svg)

### 4. Every character is a vowel

![2x all](svgs/2x_all.svg)

### 5. The best window is the last one

![2x last](svgs/2x_last.svg)

## Time Complexity: `O(n)`

![2y time](svgs/2y_time.svg)

## Space Complexity: `O(1)`

![2z space](svgs/2z_space.svg)

---

# Q3. Longest Substring with At Most K Distinct Characters (LeetCode 340)

Link--> https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/

## Question

Given a string `s` and an integer `k`, return the length of the longest substring of `s` that contains at most `k` **distinct** characters.

```text
Input:  s = "eceba", k = 2
Output: 3
Explanation: The substring is "ece" with length 3.

Input:  s = "aa", k = 1
Output: 2
Explanation: The substring is "aa" with length 2.
```

**Constraints**

- `1 <= s.length <= 5 * 10^4`
- `0 <= k <= 50`

## Explanation

### What does the question ask?

![3a question](svgs/3a_question.svg)

### The template: at most k

![3b template](svgs/3b_template.svg)

### Why if (s.length() <= k) return s.length() ?

![3c short](svgs/3c_short.svg)

## Code (Java)

```java
class Solution {
    public int lengthOfLongestSubstringKDistinct(String s, int k) {
        if (s.length() <= k)
            return s.length();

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

## Detailed Dry Runs

### Dry Run 1: "eceba", k = 2

![3d dry1](svgs/3d_dry1.svg)

### Dry Run 2: "aa", k = 1

![3e dry2](svgs/3e_dry2.svg)

### Dry Run 3: "aabacbebebe", k = 3

![3f dry3](svgs/3f_dry3.svg)

## Edge Cases

### 1. K = 0: nothing is allowed

![3x k0](svgs/3x_k0.svg)

### 2. Length <= k

![3x short](svgs/3x_short.svg)

### 3. All characters are the same

![3x same](svgs/3x_same.svg)

### 4. All are different, k = 1

![3x diff](svgs/3x_diff.svg)

### 5. The whole string is valid

![3x all](svgs/3x_all.svg)

## Time Complexity: `O(n)`

![3y time](svgs/3y_time.svg)

## Space Complexity: `O(1)`

![3z space](svgs/3z_space.svg)

---

# Q4. Subarrays with K Different Integers (LeetCode 992)

Link--> https://leetcode.com/problems/subarrays-with-k-different-integers/

## Question

Given an integer array `nums` and an integer `k`, return the number of **good subarrays** of `nums`.

A **good array** is an array where the number of different integers in that array is exactly `k`.

- For example, `[1,2,3,1,2]` has `3` different integers: `1`, `2` and `3`.

A **subarray** is a **contiguous** part of an array.

```text
Input:  nums = [1,2,1,2,3], k = 2
Output: 7
Explanation: Subarrays formed with exactly 2 different integers:
             [1,2], [2,1], [1,2], [2,3], [1,2,1], [2,1,2], [1,2,1,2]

Input:  nums = [1,2,1,3,4], k = 3
Output: 3
Explanation: Subarrays formed with exactly 3 different integers:
             [1,2,1,3], [2,1,3], [1,3,4]
```

**Constraints**

- `1 <= nums.length <= 2 * 10^4`
- `1 <= nums[i], k <= nums.length`

## Explanation

### What does the question ask?

![4a question](svgs/4a_question.svg)

### Why can one window not count exactly k?

![4b why not](svgs/4b_why_not.svg)

### The trick: exactly(k) = atMost(k) - atMost(k - 1)

![4c trick](svgs/4c_trick.svg)

### Why ans += ei - si ?

![4d why length](svgs/4d_why_length.svg)

### After dropping, new subarrays also come

![4e after drop](svgs/4e_after_drop.svg)

### HashMap or frequency array?

![4f map array](svgs/4f_map_array.svg)

## Code: HashMap (Java)

```java
class Solution {
    // Count all subarrays with atMost k Different Integers.
    public int atMostKDistinct(int[] arr, int k) {
        HashMap<Integer, Integer> freq = new HashMap<>();
        int n = arr.length, si = 0, ei = 0, ans = 0;

        while (ei < n) {
            freq.put(arr[ei], freq.getOrDefault(arr[ei], 0) + 1);
            ei++;
            while (freq.size() > k) {

                freq.put(arr[si], freq.get(arr[si]) - 1);
                if (freq.get(arr[si]) == 0) {
                    freq.remove(arr[si]);
                }
                si++;
            }

            ans += ei - si;
        }

        return ans;
    }

    public int subarraysWithKDistinct(int[] arr, int k) {
        return atMostKDistinct(arr, k) - atMostKDistinct(arr, k - 1);
    }
}
```

## Code: frequency array (Java)

```java
class Solution {
    public int atMostKDistinct_02(int[] arr, int k) {
        int[] freq = new int[20000 + 1];
        int n = arr.length, si = 0, ei = 0, count = 0, ans = 0;

        while (ei < n) {
            if (freq[arr[ei++]]++ == 0)
                count++;

            while (count > k) {
                if (freq[arr[si++]]-- == 1)
                    count--;
            }
            ans += ei - si;
        }

        return ans;
    }

    public int subarraysWithKDistinct(int[] arr, int k) {
        return atMostKDistinct_02(arr, k) - atMostKDistinct_02(arr, k - 1);
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [1,2,1,2,3], k = 2, answer 7

![4g dry1](svgs/4g_dry1.svg)

### Dry Run 2: [1,2,1,3,4], k = 3, answer 3

![4h dry2](svgs/4h_dry2.svg)

### Dry Run 3, part 1: the 15 elements of the pages, atMost(4)

![4i dry3 atmost4](svgs/4i_dry3_atmost4.svg)

### Dry Run 3, part 2: the same array, atMost(3). Exactly 4 = 72 - 54 = 18

![4j dry3 atmost3](svgs/4j_dry3_atmost3.svg)

## Edge Cases

### 1. Only one element

![4x one](svgs/4x_one.svg)

### 2. All the same, k = 1

![4x same](svgs/4x_same.svg)

### 3. K is bigger than the different integers

![4x big](svgs/4x_big.svg)

### 4. All are different, k = 2

![4x diff](svgs/4x_diff.svg)

### 5. K = n

![4x kn](svgs/4x_kn.svg)

### 6. K = 1 calls atMost(0)

![4x k1](svgs/4x_k1.svg)

## Time Complexity: `O(n)`

![4y time](svgs/4y_time.svg)

## Space Complexity: `O(k) with HashMap, O(max value) with array`

![4z space](svgs/4z_space.svg)

---

# Q5. Count Number of Nice Subarrays (LeetCode 1248)

Link--> https://leetcode.com/problems/count-number-of-nice-subarrays/

## Question

Given an array of integers `nums` and an integer `k`. A continuous subarray is called **nice** if there are `k` odd numbers on it.

Return the number of **nice** sub-arrays.

```text
Input:  nums = [1,1,2,1,1], k = 3
Output: 2
Explanation: The only sub-arrays with 3 odd numbers are [1,1,2,1] and [1,2,1,1].

Input:  nums = [2,4,6], k = 1
Output: 0
Explanation: There are no odd numbers in the array.

Input:  nums = [2,2,2,1,2,2,1,2,2,2], k = 2
Output: 16
```

**Constraints**

- `1 <= nums.length <= 50000`
- `1 <= nums[i] <= 10^5`
- `1 <= k <= nums.length`

## Explanation

### What does the question ask?

![5a question](svgs/5a_question.svg)

### From 992 to 1248

![5b compare](svgs/5b_compare.svg)

### How does (x & 1) find odd numbers?

![5c bit](svgs/5c_bit.svg)

### Why if (k < 0) return 0 ?

![5d guard](svgs/5d_guard.svg)

## Code (Java, LeetCode submission)

```java
class Solution {
    public int atMostOdd(int[] arr, int k) {
        int n = arr.length, si = 0, ei = 0, count = 0, ans = 0;
        while (ei < n) {
            if ((arr[ei++] & 1) != 0)
                count++;

            while (count > k) {
                if ((arr[si++] & 1) != 0)
                    count--;
            }

            ans += ei - si;
        }

        return ans;
    }
    public int numberOfSubarrays(int[] nums, int k) {
        return atMostOdd(nums, k) - atMostOdd(nums, k - 1);
    }
}
```

## Code with the `k < 0` check (Java)

On LeetCode the function name must be `numberOfSubarrays`.

```java
class Solution {
        public int atMostOdd(int[] arr, int k) {
         if(k<0) return 0;   
        int n = arr.length, si = 0, ei = 0, count = 0, ans = 0;
        while (ei < n) {
            if ((arr[ei++] & 1) != 0)
                count++;

            while (count > k) {
                if ((arr[si++] & 1) != 0)
                    count--;
            }

            ans += ei - si;
        }

        return ans;
    }
    public int numberOfOddSubarrays(int[] nums, int k) {
        
        return atMostOdd(nums, k) - atMostOdd(nums, k - 1);
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [1,1,2,1,1], k = 3, answer 2

![5e dry1](svgs/5e_dry1.svg)

### Dry Run 2: [2,4,6], k = 1, answer 0

![5f dry2](svgs/5f_dry2.svg)

### Dry Run 3: [2,2,2,1,2,2,1,2,2,2], k = 2, answer 16

![5g dry3](svgs/5g_dry3.svg)

## Edge Cases

### 1. One odd element

![5x one](svgs/5x_one.svg)

### 2. Only even numbers

![5x even](svgs/5x_even.svg)

### 3. Only odd numbers

![5x odd](svgs/5x_odd.svg)

### 4. K is bigger than the odd numbers

![5x big](svgs/5x_big.svg)

### 5. Even numbers on both sides of one odd

![5x around](svgs/5x_around.svg)

## Time Complexity: `O(n)`

![5y time](svgs/5y_time.svg)

## Space Complexity: `O(1)`

![5z space](svgs/5z_space.svg)

---

# Old handwritten pages

Everything below is already covered above. Delete this section together with the jpg files.

![alt text](<003fixed and variable window exactly k ques_231123_032644.jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(1).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(2).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(3).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(4).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(5).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(6).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(7).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(8).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(9).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(10).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(11).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(12).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(13).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(14).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(15).jpg>) ![alt text](<003fixed and variable window exactly k ques_231123_032644(16).jpg>)
