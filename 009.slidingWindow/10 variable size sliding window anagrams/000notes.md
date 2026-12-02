# Q1. Find All Anagrams in a String (LeetCode 438)

Link--> https://leetcode.com/problems/find-all-anagrams-in-a-string/

## Question

Given two strings `s` and `p`, return an array of all the start indices of `p`'s anagrams in `s`. You may return the answer in **any order**.

An **Anagram** is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.

### Examples

```text
Input:  s = "cbaebabacd", p = "abc"
Output: [0,6]
Explanation: The substring with start index = 0 is "cba", which is an anagram of "abc".
             The substring with start index = 6 is "bac", which is an anagram of "abc".

Input:  s = "abab", p = "ab"
Output: [0,1,2]
```

### Constraints

- `1 <= s.length, p.length <= 3 * 10^4`
- `s` and `p` consist of lowercase English letters.

## Explanation

### What does the question ask?

![1a question](svgs/1a_question.svg)

### The idea: count, and keep a valid counter

![1b idea](svgs/1b_idea.svg)

## First code (runtime error)

```java
class Solution {
    public List<Integer> findAnagrams(String s, String t) {
        List<Integer>res=new ArrayList<>();
        int[] tmp=new int[26];
        for(char ch:t.toCharArray()){
            tmp[ch-'a']++;
        }
        int i=0,j=0,valid=0;
        int[] smp=new int[26];
        while(j<t.length()){
            smp[s.charAt(j)-'a']++;          // crashes if t is longer than s
            if(smp[s.charAt(j)-'a']<=tmp[s.charAt(j)-'a']) valid++;
            j++;
        }
        if(valid==t.length()) res.add(i);

        for( ;j<s.length();j++){
            smp[s.charAt(i)-'a']--;
            if(smp[s.charAt(i)-'a']<tmp[s.charAt(i)-'a']) valid--;
            i++;
            char ch=s.charAt(j);
            smp[ch-'a']++;
            if(smp[ch-'a']<=tmp[ch-'a']) valid++;
            if(valid==t.length()) res.add(i);
        }
        return res;
    }
}
```

### First code: crash when t is longer than s

![1c crash](svgs/1c_crash.svg)

## My code (Java, 14 ms)

```java
class Solution {
    public List<Integer> findAnagrams(String s, String t) {
        List<Integer>res=new ArrayList<>();
        int[] tmp=new int[26];
        for(char ch:t.toCharArray()){
            tmp[ch-'a']++;
        }
        int valid=0;
        int[] smp=new int[26];
        for( int j=0;j<s.length();j++){
            char ch=s.charAt(j);
            smp[ch-'a']++;
            if(smp[ch-'a']<=tmp[ch-'a']) valid++;
            int relIdx=j-t.length() ;
            if(relIdx>=0){
                char relchar=s.charAt(relIdx);
                smp[s.charAt(relIdx)-'a']--;
                if(smp[relchar-'a']<tmp[relchar-'a']) valid--;
            }
            if(valid==t.length()) res.add(j-t.length()+1);

        }
        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: s = "cbaebabacd", p = "abc", answer [0,6]

![1d dry1](svgs/1d_dry1.svg)

### Dry Run 2: s = "abab", p = "ab", answer [0,1,2]

![1e dry2](svgs/1e_dry2.svg)

## Edge Cases

![1edge cases](svgs/1edge_cases.svg)

## Time Complexity: `O(n + m)`

- Counting `p` takes `m` steps.
- `j` walks over `s` once, and every letter is added once and removed once, so `n` steps.
- Each step is O(1): one array update and one comparison.

## Space Complexity: `O(1)`

- `tmp` and `smp` are arrays of 26, whatever the length of the strings.
- The result list is the answer, so it is not counted.

---

# Q2. Longest Substring Without Repeating Characters (LeetCode 3)

Link--> https://leetcode.com/problems/longest-substring-without-repeating-characters/

## Question

Given a string `s`, find the length of the **longest substring** without repeating characters.

### Examples

```text
Input:  s = "abcabcbb"
Output: 3
Explanation: The answer is "abc", with the length of 3.

Input:  s = "bbbbb"
Output: 1

Input:  s = "pwwkew"
Output: 3
Explanation: The answer is "wke". "pwke" is a subsequence and not a substring.
```

### Constraints

- `0 <= s.length <= 5 * 10^4`
- `s` consists of English letters, digits, symbols and spaces.

## Explanation

### Brute force

![2a brute](svgs/2a_brute.svg)

## Brute force (Java)

```java
class Solution {
    public int longestNonRepeatingSubstring(String s) {
        int n = s.length();
        int maxLen = 0;
        for (int i = 0; i < n; i++) {
            int[] hash = new int[256];
            for (int j = i; j < n; j++) {
                if (hash[s.charAt(j)] == 1) break;
                hash[s.charAt(j)] = 1;
                int len = j - i + 1;
                maxLen = Math.max(maxLen, len);
            }
        }
        return maxLen;
    }
}
```

## Wrong code

```java
class Solution {
    public int longestNonRepeatingSubstring(String s) {
        Map<Character, Integer> mp = new HashMap<>();
        int n = s.length();
        int res = 0;
        int l = 0;
        for (int r = 0; r < n; r++) {
            if (!mp.containsKey(s.charAt(r))) mp.put(s.charAt(r), 1);   // must be added in every case
            else {
                while (s.charAt(l) != s.charAt(r)) {                      // this condition is wrong too
                    mp.put(s.charAt(l), mp.get(s.charAt(l)) - 1);
                    l++;
                }
            }
            res = Math.max(res, r - l + 1);
        }
        return res;
    }
}
```

### Two mistakes in the first code

![2b mistakes](svgs/2b_mistakes.svg)

### Dry run of the wrong code: "abcabcbb"

![2c wrong](svgs/2c_wrong.svg)

## Correct code (Java)

```java
class Solution {
    public int longestNonRepeatingSubstring(String s) {
        Map<Character, Integer> mp = new HashMap<>();
        int n = s.length();
        int res = 0;
        int l = 0;
        for (int r = 0; r < n; r++) {
            mp.put(s.charAt(r), mp.getOrDefault(s.charAt(r), 0) + 1);
            while (mp.get(s.charAt(r)) > 1) {
                mp.put(s.charAt(l), mp.get(s.charAt(l)) - 1);
                l++;
            }
            res = Math.max(res, r - l + 1);
        }
        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run 1 (correct): "abcabcbb", answer 3

![2d dry1](svgs/2d_dry1.svg)

### Dry Run 2: "cadbzabcd", answer 5

![2e dry2](svgs/2e_dry2.svg)

### Dry Run 3: "pwwkew", answer 3

![2f dry3](svgs/2f_dry3.svg)

## Edge Cases

![2edge cases](svgs/2edge_cases.svg)

## Time Complexity: `O(n)`

- Brute force is O(n^2): every start `i` scans forward with `j`.
- In the window, `r` moves n times and `l` moves at most n times in total, so about 2n steps.
- Map get and put are O(1) on average.

## Space Complexity: `O(1)`

- The map holds at most one entry per different character, at most 256.
- That does not grow with `n`.

---

# Q3. Check if Two Strings are K-Anagrams (GFG)

## Question

Given two strings of lowercase alphabets and a value `K`, find whether the two strings are K-anagrams of each other or not.

Two strings are called K-anagrams if both of the below conditions are true:

1. Both have the same number of characters.
2. Two strings can become anagram by changing **at most K** characters in a string.

### Examples

```text
Input:  str1 = "fodr", str2 = "gork", k = 2
Output: 1
Explanation: Can change fd to gk.
```

### Constraints

- `1 <= length of String <= 10^5`
- `1 <= K <= length of String`

## Explanation

### What does the question ask?

![3a question](svgs/3a_question.svg)

## My first thought (wrong)

```java
class Solution {
    boolean areKAnagrams(String s1, String s2, int k) {
        if(s1.length()!=s2.length()) return false;
        int[] mp1=new int[26];
        int[] mp2=new int[26];
        for(char ch:s1.toCharArray()){
            mp1[ch-'a']++;
        }
        for(char ch:s2.toCharArray()){
            mp2[ch-'a']++;
        }
        int ans=0;
        for(int i=0;i<26;i++){
            if(mp1[i]!=mp2[i]){
                ans+=Math.abs(mp1[i]-mp2[i]);
            }
        }
        return ans==k?true:false;
    }
}
```

### My first thought (wrong)

![3b wrong](svgs/3b_wrong.svg)

## Correct code (Java)

```java
class Solution {
    boolean areKAnagrams(String s1, String s2, int k) {
        if(s1.length()!=s2.length()) return false;
        int[] mp=new int[26];
        for(int i=0;i<s1.length();i++){
            mp[s1.charAt(i)-'a']++;
            mp[s2.charAt(i)-'a']--;
        }
        int ans=0;
        for(int i=0;i<26;i++){
            if(mp[i]>0){
                ans+=mp[i];
            }
        }
        return ans<=k;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: "fodr", "gork", k = 2, answer true

![3c dry1](svgs/3c_dry1.svg)

### Dry Run 2: "abbccdd", "aabbbce" (the page), k = 3

![3d dry2](svgs/3d_dry2.svg)

## Edge Cases

![3edge cases](svgs/3edge_cases.svg)

## Time Complexity: `O(n)`

- One loop over the `n` letters adds +1 and -1.
- One loop over the 26 letters adds the positive counts.
- O(n + 26) = O(n).

## Space Complexity: `O(1)`

- Only one array of 26 counts.

---

# Q4. Smallest Subarray With All Occurrences of a Most Frequent Element (GFG)

## Question

Given an array `A`. Let `X` be an element in the array which has the maximum frequency. The task is to find the smallest sub segment of the array which also has `X` as the maximum frequency element.

**Note:** If two or more elements have the same frequency (i.e., maximum frequency) and the same sub segment size, then print the sub segment which occurs first in the array.

### Examples

```text
Input:  A[] = {1, 4, 3, 3, 5, 5}
Output: 3 3

Input:  A[] = {1, 2, 2, 3, 1}
Output: 2 2
Explanation: 1 and 2 both appear two times. The smallest window for 1 is the whole array,
             and the smallest window for 2 is {2, 2}. So {2, 2} is the output.
```

### Constraints

- Expected time `O(N)`, expected auxiliary space `O(N)`

## Explanation

### What does the question ask?

![4a question](svgs/4a_question.svg)

### The idea: store [count, first index]

![4b idea](svgs/4b_idea.svg)

## My code (Java)

```java
class Solution {
    ArrayList<Integer> smallestSubsegment(int a[], int n)
    {
        ArrayList<Integer>res=new ArrayList<>();
        Map<Integer,int[]>mp=new HashMap<>();
        int freq=0,si=-1,ei=-1;
        for(int i=0;i<a.length;i++){
            if(mp.containsKey(a[i])==false){
                mp.put(a[i],new int[2]);
                mp.get(a[i])[1]=i;
                mp.get(a[i])[0]=1;
            }
            else mp.get(a[i])[0]++;
            int currFreq=mp.get(a[i])[0];
            if(currFreq>freq ){
                freq=currFreq;
                si=mp.get(a[i])[1];
                ei=i;
            }else if(currFreq==freq && i-mp.get(a[i])[1]<ei-si){
                si=mp.get(a[i])[1];
                ei=i;
            }
        }
        for(int i=si;i<=ei;i++){
            res.add(a[i]);
        }
        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [1,4,3,3,5,5], answer [3,3]

![4c dry1](svgs/4c_dry1.svg)

### Dry Run 2: [1,2,2,3,1], answer [2,2]

![4d dry2](svgs/4d_dry2.svg)

### Dry Run 3: [2,1,3,1,1,3,3] (from the page idea)

![4e dry3](svgs/4e_dry3.svg)

## Edge Cases

![4edge cases](svgs/4edge_cases.svg)

## Time Complexity: `O(n)`

- One pass over the array.
- Each step does one map lookup and a few comparisons, O(1) on average.
- The last loop copies the answer window, at most n elements.

## Space Complexity: `O(n)`

- The map has one entry `[count, first index]` for every different element, up to n.

---

# Q5. Fruit Into Baskets (LeetCode 904)

Link--> https://leetcode.com/problems/fruit-into-baskets/

## Question

You are visiting a farm that has a single row of fruit trees arranged from left to right. The trees are represented by an integer array `fruits` where `fruits[i]` is the **type** of fruit the `i`-th tree produces.

You want to collect as much fruit as possible. However, the owner has some strict rules that you must follow:

- You only have **two** baskets, and each basket can only hold a **single type** of fruit. There is no limit on the amount of fruit each basket can hold.
- Starting from any tree of your choice, you must pick **exactly one fruit** from **every** tree (including the start tree) while moving to the right. The picked fruits must fit in one of your baskets.
- Once you reach a tree with fruit that cannot fit in your baskets, you must stop.

Given the integer array `fruits`, return the **maximum** number of fruits you can pick.

### Examples

```text
Input:  fruits = [1,2,1]
Output: 3

Input:  fruits = [0,1,2,2]
Output: 3
Explanation: We can pick from trees [1,2,2].

Input:  fruits = [1,2,3,2,2]
Output: 4
Explanation: We can pick from trees [2,3,2,2].
```

### Constraints

- `1 <= fruits.length <= 10^5`
- `0 <= fruits[i] < fruits.length`

## Explanation

### The idea: longest subarray with at most 2 distinct values

![5a idea](svgs/5a_idea.svg)

## My code before the explanation (wrong)

```java
class Solution {
    public int totalFruit(int[] fruits) {
        Map<Integer,Integer>mp=new HashMap<>();
        int i=-1;
        int res=0;
        for(int j=0;j<fruits.length;j++){
            int f=fruits[j];
            mp.put(f,mp.getOrDefault(f,0)+1);
            if(mp.size()>2){
                i++;
                if(j-i-1>res) res=j-i-1;
            }
            while(mp.size()>2){
                i++;
                int val=fruits[i];
                mp.remove(val);
                while(fruits[i]==val && i<j-1) i++;
            }


        }
        return res;
    }
}
```

### My first code (before the explanation): the page array

![5b wrong](svgs/5b_wrong.svg)

### Why the first code fails

![5c why](svgs/5c_why.svg)

## Accepted code (Java)

```java
class Solution {
    public int totalFruit(int[] fruits) {
        Map<Integer,Integer>mp=new HashMap<>();
        int i=-1;
        int res=0;
        for(int j=0;j<fruits.length;j++){
            int f=fruits[j];
            mp.put(f,mp.getOrDefault(f,0)+1);
            while(i<j && mp.size()>2){
                i++;
                mp.put(fruits[i],mp.get(fruits[i])-1);
                if(mp.get(fruits[i])==0) mp.remove(fruits[i]);

            }
            if(j-i>res) res=j-i;

        }
        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run 1 (accepted code): the page array

![5d dry1](svgs/5d_dry1.svg)

### Dry Run 2: [1,2,3,2,2], answer 4

![5e dry2](svgs/5e_dry2.svg)

### Dry Run 3: [0,1,2,2], answer 3

![5f dry3](svgs/5f_dry3.svg)

## Edge Cases

![5edge cases](svgs/5edge_cases.svg)

## Time Complexity: `O(n)`

- `j` moves n times.
- `i` only moves forward, at most n times in total, so the inner while is not O(n^2).

## Space Complexity: `O(1)`

- The map never holds more than 3 types (2, plus 1 for a moment before shrinking).

---

# Q6. Replace the Substring for Balanced String (LeetCode 1234)

Link--> https://leetcode.com/problems/replace-the-substring-for-balanced-string/

## Question

You are given a string `s` of length `n` containing only four kinds of characters: `'Q'`, `'W'`, `'E'` and `'R'`.

A string is said to be **balanced** if each of its characters appears `n / 4` times where `n` is the length of the string.

Return the minimum length of the substring that can be replaced with **any** other string of the same length to make `s` **balanced**. If `s` is already **balanced**, return `0`.

### Examples

```text
Input:  s = "QWER"
Output: 0

Input:  s = "QQWE"
Output: 1

Input:  s = "QQQW"
Output: 2
```

### Constraints

- `n == s.length`
- `4 <= n <= 10^5`
- `n` is a multiple of `4`.
- `s` contains only `'Q'`, `'W'`, `'E'` and `'R'`.

## Explanation

### The idea (the pages start it, folder 08 has the full notes)

![6a idea](svgs/6a_idea.svg)

## Code (Java, the same as folder 08)

```java
class Solution {
    public int balancedString(String s) {
        int len=s.length();
        int occur=len/4;

        int [] mp1=new int[26];
        for(char ch:s.toCharArray()){
            mp1[ch-'A']++;
        }
        int reqd=0;
        for(char ch:"QWER".toCharArray()){
            int freq=mp1[ch-'A'];
            if(freq>occur) {
                mp1[ch-'A']-=occur;
                reqd+=mp1[ch-'A'];
            }
            else mp1[ch-'A']=0;
        }
        if(reqd==0) return 0;
        int ans=0;
        int[] mp2=new int[26];
        int j=-1;
        int count=0;
        for(int i=0;i<s.length();i++){
            char chi=s.charAt(i);
            mp2[chi-'A']++;
            if(mp2[chi-'A']<=mp1[chi-'A']) count++;
            while(j<i && count==reqd){
                if( ans==0) ans=i-j;
                else ans=Math.min(i-j,ans);
                j++;
                char chr=s.charAt(j);
                mp2[chr-'A']--;
                if(mp2[chr-'A']<mp1[chr-'A']) count--;
            }
        }
        return ans;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: "QQWE", answer 1

![6b dry1](svgs/6b_dry1.svg)

### Dry Run 2: "QQQW", answer 2

![6c dry2](svgs/6c_dry2.svg)

## Edge Cases

![6edge cases](svgs/6edge_cases.svg)

## Time Complexity: `O(n)`

- Counting the letters: n steps.
- `i` moves n times and `j` at most n times in total.

## Space Complexity: `O(1)`

- `mp1` and `mp2` are arrays of 26.

---

# Q7. Number of Substrings Containing All Three Characters (LeetCode 1358)

Link--> https://leetcode.com/problems/number-of-substrings-containing-all-three-characters/

## Question

Given a string `s` consisting only of characters `'a'`, `'b'` and `'c'`, return the number of substrings containing **at least** one occurrence of all these characters `'a'`, `'b'` and `'c'`.

### Examples

```text
Input:  s = "abcba"
Output: 5
Explanation: "abc", "abcb", "abcba", "bcba", "cba".

Input:  s = "ccabcc"
Output: 8

Quiz: s = "abccba"   →   7
```

### Constraints

- `3 <= s.length <= 5 * 10^4`
- `s` consists only of `'a'`, `'b'` or `'c'` characters.

## Explanation

### Why count += n - r ?

![7a why](svgs/7a_why.svg)

### Another way: lastSeen (the hint)

![7b last](svgs/7b_last.svg)

## Brute force (Java)

```java
class Solution {
    public int numberOfSubstrings(String s) {
        int count = 0;
        int n = s.length();
        for (int i = 0; i < n; i++) {
            int[] freq = new int[3];          // a, b, c counts
            for (int j = i; j < n; j++) {
                freq[s.charAt(j) - 'a']++;
                if (freq[0] > 0 && freq[1] > 0 && freq[2] > 0)   // all three present
                    count++;
            }
        }
        return count;
    }
}
```

## Optimal: sliding window (Java)

```java
class Solution {
    public int numberOfSubstrings(String s) {
        int n = s.length();
        int count = 0;
        int[] freq = new int[3];
        int l = 0;
        for (int r = 0; r < n; r++) {
            freq[s.charAt(r) - 'a']++;               // expand right
            while (freq[0] > 0 && freq[1] > 0 && freq[2] > 0) {
                count += (n - r);                    // [l..r], [l..r+1] ... [l..n-1] are valid
                freq[s.charAt(l) - 'a']--;           // shrink left
                l++;
            }
        }
        return count;
    }
}
```

## Optimal: lastSeen (Java, from the hint)

```java
class Solution {
    public int numberOfSubstrings(String s) {
        int[] lastSeen = {-1, -1, -1};
        int count = 0;
        for (int i = 0; i < s.length(); i++) {
            lastSeen[s.charAt(i) - 'a'] = i;
            int m = Math.min(lastSeen[0], Math.min(lastSeen[1], lastSeen[2]));
            count += 1 + m;                          // starts 0 ... m all work
        }
        return count;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: "abcba", answer 5

![7c dry1](svgs/7c_dry1.svg)

### Dry Run 2: "ccabcc", answer 8

![7d dry2](svgs/7d_dry2.svg)

### Dry Run 3 (quiz): "abccba", answer 7

![7e dry3](svgs/7e_dry3.svg)

### Dry Run 4 (lastSeen): "abccba", answer 7

![7f dry4](svgs/7f_dry4.svg)

## Edge Cases

![7edge cases](svgs/7edge_cases.svg)

## Time Complexity: `O(n)`

- Brute force is O(n^2).
- Window: `r` moves n times and `l` at most n times, about 2n steps.
- `lastSeen`: one pass, n steps, each O(1).

## Space Complexity: `O(1)`

- `freq` or `lastSeen` holds only 3 numbers.

---

# Old handwritten pages

Everything above covers these pages. Delete this section together with the jpg files after checking.

![alt text](<004variable size sliding window-map_240508_003646(8).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(9).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(10).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(11).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(12).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(13).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(14).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(15).jpg>) ![alt text](<02 longest reapeating_250711_225039.jpg>) ![alt text](<004variable size sliding window-map_240508_003646(22).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(23).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(24).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(25).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(26).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(27).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(28).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(29).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(30).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(31).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(32).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(33).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(34).jpg>) ![alt text](<004variable size sliding window-map_240508_003646(35).jpg>)
