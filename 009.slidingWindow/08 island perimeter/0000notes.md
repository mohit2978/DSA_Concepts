# Q1. Replace the Substring for Balanced String (LeetCode 1234)

Link--> https://leetcode.com/problems/replace-the-substring-for-balanced-string/

## Question

You are given a string `s` of length `n` containing only four kinds of characters: `'Q'`, `'W'`, `'E'` and `'R'`.

A string is said to be **balanced** if each of its characters appears `n / 4` times where `n` is the length of the string.

Return the minimum length of the substring that can be replaced with **any** other string of the same length to make `s` **balanced**. If `s` is already **balanced**, return `0`.

```text
Input:  s = "QWER"
Output: 0
Explanation: s is already balanced.

Input:  s = "QQWE"
Output: 1
Explanation: We need to replace a 'Q' to 'R', so that "RQWE" (or "QRWE") is balanced.

Input:  s = "QQQW"
Output: 2
Explanation: We can replace the first "QQ" to "ER".
```

**Constraints**

- `n == s.length`
- `4 <= n <= 10^5`
- `n` is a multiple of `4`.
- `s` contains only `'Q'`, `'W'`, `'E'` and `'R'`.

## Explanation

### What does balanced mean?

![1a balanced](svgs/1a_balanced.svg)

### The question becomes: smallest window with the extra ones

![1b becomes](svgs/1b_becomes.svg)

### Minimum Window Substring again

![1c same](svgs/1c_same.svg)

### Why store 0 when the frequency is small?

![1d zero](svgs/1d_zero.svg)

### I - j   or   i - j + 1 ?

![1e length](svgs/1e_length.svg)

## Code (Java, 6 ms)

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

### Dry Run 1: "QQQW", answer 2

![1f dry1](svgs/1f_dry1.svg)

### Dry Run 2: "QQWE", answer 1

![1f dry2](svgs/1f_dry2.svg)

### Dry Run 3: "QWER", answer 0

![1f dry3](svgs/1f_dry3.svg)

### Dry Run 4: "QWQQ", answer 2

![1f dry4](svgs/1f_dry4.svg)

### Dry Run 5: "WQWRQQQW", answer 3

![1f dry5](svgs/1f_dry5.svg)

### Dry Run 6: n = 20, the counts of the page

![1f dry6](svgs/1f_dry6.svg)

## Edge Cases

### 1. All the characters are the same

![1x same](svgs/1x_same.svg)

### 2. Balanced, n = 8

![1x bal](svgs/1x_bal.svg)

### 3. The extra ones are far from each other

![1x end](svgs/1x_end.svg)

### 4. The extra ones are together

![1x mid](svgs/1x_mid.svg)

## Time Complexity: `O(n)`

![1y time](svgs/1y_time.svg)

## Space Complexity: `O(1)`

![1z space](svgs/1z_space.svg)

---

# Q2. Minimum Size Subarray Sum (LeetCode 209)

Link--> https://leetcode.com/problems/minimum-size-subarray-sum/

## Question

Given an array of positive integers `nums` and a positive integer `target`, return the **minimal length** of a subarray whose sum is greater than or equal to `target`. If there is no such subarray, return `0` instead.

**Follow up:** If you have figured out the `O(n)` solution, try coding another solution of which the time complexity is `O(n log(n))`.

```text
Input:  target = 7, nums = [2,3,1,2,4,3]
Output: 2
Explanation: The subarray [4,3] has the minimal length under the problem constraint.

Input:  target = 4, nums = [1,4,4]
Output: 1

Input:  target = 11, nums = [1,1,1,1,1,1,1,1]
Output: 0
```

**Constraints**

- `1 <= target <= 10^9`
- `1 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^4`

## Explanation

### What does the question ask?

![2a question](svgs/2a_question.svg)

### Why does the window work?

![2b why](svgs/2b_why.svg)

### Why j < i in the while loop?

![2c jlti](svgs/2c_jlti.svg)

### Acquire-release: minimum or maximum?

![2d min max](svgs/2d_min_max.svg)

## My code (Java, 1 ms)

```java
class Solution {
    public int minSubArrayLen(int target, int[] nums) {
        int i=0,j=0,sum=0,res=0;
        while(j<nums.length){
            sum+=nums[j];
            if(sum>=target){
                while(sum>=target && i<=j){
                    int len=j-i+1;
                    res=(res==0?len:Math.min(len,res));
                    sum-=nums[i++];
                }
            }
            j++;
        }
        return res;
    }
}
```

## Sumeet Sir's code (Java, acquire-release)

```java
class Solution {
    public int minSubArrayLen(int target, int[] nums) {
        int res = 0;
        int sum = 0;
        int j = -1;
        for(int i = 0; i < nums.length; i++){
            sum += nums[i];

            while(j < i && sum >= target){
                if(res == 0){
                    res = i - j;
                } else {
                    res = Math.min(res, i - j);
                }

                j++;
                sum -= nums[j];
            }
        }

        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run 1 (Sumeet Sir): target = 7, [2,3,1,2,4,3]

![2e dry1](svgs/2e_dry1.svg)

### Dry Run 2 (my code): target = 4, [1,4,4]

![2f dry2](svgs/2f_dry2.svg)

### Dry Run 3 (Sumeet Sir): target = 11, eight 1s

![2g dry3](svgs/2g_dry3.svg)

### Dry Run 4 (my code): target = 7, [2,3,1,2,4,3]

![2h dry4](svgs/2h_dry4.svg)

## Follow up: O(n log n)

The page has only the idea, so these two codes are new.

### Code: prefix sum + binary search (Java)

```java
class Solution {
    public int minSubArrayLen(int target, int[] nums) {
        int n = nums.length, res = 0;
        int[] prefix = new int[n + 1];          // prefix[i] = sum of the first i elements
        for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] + nums[i];

        for (int start = 0; start < n; start++) {
            int need = prefix[start] + target, lo = start + 1, hi = n, pos = -1;
            while (lo <= hi) {                  // first place with prefix >= need
                int mid = (lo + hi) / 2;
                if (prefix[mid] >= need) {
                    pos = mid;
                    hi = mid - 1;
                } else {
                    lo = mid + 1;
                }
            }
            if (pos == -1) break;               // later starts have even less
            res = (res == 0) ? pos - start : Math.min(res, pos - start);
        }
        return res;
    }
}
```

### Code: binary search on the length, Koko type (Java)

```java
class Solution {
    private boolean possible(int[] nums, int len, int target) {
        int sum = 0;
        for (int i = 0; i < nums.length; i++) {
            sum += nums[i];
            if (i >= len) sum -= nums[i - len];
            if (i >= len - 1 && sum >= target) return true;
        }
        return false;
    }

    public int minSubArrayLen(int target, int[] nums) {
        int lo = 1, hi = nums.length, res = 0;
        while (lo <= hi) {
            int mid = (lo + hi) / 2;
            if (possible(nums, mid, target)) {
                res = mid;
                hi = mid - 1;
            } else {
                lo = mid + 1;
            }
        }
        return res;
    }
}
```

### Follow up: O(n log n)

![2i followup](svgs/2i_followup.svg)

### Dry run: prefix sum + binary search, target = 7

![2j bs](svgs/2j_bs.svg)

### Dry run: binary search on the length (Koko type), target = 7

![2k koko](svgs/2k_koko.svg)

## Edge Cases

### 1. One element is enough

![2x one](svgs/2x_one.svg)

### 2. The total is too small

![2x none](svgs/2x_none.svg)

### 3. The whole array is needed

![2x all](svgs/2x_all.svg)

### 4. Single element, equal to target

![2x equal](svgs/2x_equal.svg)

### 5. The answer is at the end

![2x last](svgs/2x_last.svg)

## Time Complexity: `O(n)`

![2y time](svgs/2y_time.svg)

## Space Complexity: `O(1)`

![2z space](svgs/2z_space.svg)

---

# Q3. Island Perimeter (LeetCode 463)

Link--> https://leetcode.com/problems/island-perimeter/

## Question

You are given `row x col` `grid` representing a map where `grid[i][j] = 1` represents land and `grid[i][j] = 0` represents water.

Grid cells are connected **horizontally/vertically** (not diagonally). The `grid` is completely surrounded by water, and there is exactly one island (i.e., one or more connected land cells).

The island doesn't have "lakes", meaning the water inside isn't connected to the water around the island. One cell is a square with side length 1. The grid is rectangular, width and height don't exceed 100. Determine the perimeter of the island.

```text
Input:  grid = [[0,1,0,0],[1,1,1,0],[0,1,0,0],[1,1,0,0]]
Output: 16

Input:  grid = [[1]]
Output: 4

Input:  grid = [[1,0]]
Output: 4
```

**Constraints**

- `row == grid.length`
- `col == grid[i].length`
- `1 <= row, col <= 100`
- `grid[i][j]` is `0` or `1`.
- There is exactly one island in `grid`.

## Explanation

### What does the question ask?

![3a question](svgs/3a_question.svg)

### Why minus 2 for every neighbour?

![3b minus2](svgs/3b_minus2.svg)

### Adding the cells one by one

![3c one by one](svgs/3c_one_by_one.svg)

### Which directions should we look at?

![3d directions](svgs/3d_directions.svg)

### Count after every row: page and code

![3e rows](svgs/3e_rows.svg)

## Code (Java)

```java
class Solution {
    public int islandPerimeter(int[][] grid) {
        int islands = 0, neighbours = 0;

        for (int i = 0; i < grid.length; i++) {
            for (int j = 0; j < grid[i].length; j++) {
                if (grid[i][j] == 1) {
                    islands++; // count islands
                    if (i < grid.length - 1 && grid[i + 1][j] == 1) neighbours++;
                    if (j < grid[i].length - 1 && grid[i][j + 1] == 1) neighbours++;
                }
            }
        }

        return islands * 4 - neighbours * 2;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: example 1, answer 16

![3f dry1](svgs/3f_dry1.svg)

### Dry Run 2: [[1]], answer 4

![3g dry2](svgs/3g_dry2.svg)

### Dry Run 3: [[1,0]], answer 4

![3h dry3](svgs/3h_dry3.svg)

## Edge Cases

### 1. One row

![3x row](svgs/3x_row.svg)

### 2. One column

![3x col](svgs/3x_col.svg)

### 3. The whole grid is land

![3x full](svgs/3x_full.svg)

### 4. U shape: water inside is open

![3x u](svgs/3x_u.svg)

### 5. The island is in the corner

![3x corner](svgs/3x_corner.svg)

## Time Complexity: `O(row * col)`

![3y time](svgs/3y_time.svg)

## Space Complexity: `O(1)`

![3z space](svgs/3z_space.svg)

---

# Q4. A Simple Fraction (GFG)

## Question

Given a fraction. Convert it into a decimal. If the fractional part is repeating, enclose the repeating part in parentheses.

**Note:** In case the numerator is divisible by the denominator, just print the integer value.

```text
Input:  numerator = 1, denominator = 3
Output: "0.(3)"
Explanation: 1/3 = 0.3333... So here 3 is recurring.

Input:  numerator = 5, denominator = 2
Output: "2.5"
Explanation: 5/2 = 2.5
```

**Constraints**

- `1 <= numerator, denominator <= 2000`
- Expected time `O(k)` where k is constant, expected space `O(k)`

## Explanation

### Division by hand

![4a hand](svgs/4a_hand.svg)

### When does it repeat?

![4b repeat](svgs/4b_repeat.svg)

### Why store the place (frac.length()) ?

![4c place](svgs/4c_place.svg)

## Code (Java)

```java
class Solution
{
    public String fractionToDecimal(int num, int den)
    {
        // code here
        int quo = num / den;
        int rem = num % den;

        if(rem == 0){
            return quo + "";
        }

        String ans = quo + ".";
        String frac = "";

        HashMap<Integer, Integer> map = new HashMap<>();
        while(rem != 0 && map.containsKey(rem) == false){
            map.put(rem, frac.length());

            num = rem * 10;
            quo = num / den;
            rem = num % den;

            frac += quo;
        }

        if(rem == 0){
            ans += frac;
        } else {
            int idx = map.get(rem);
            ans += frac.substring(0, idx) + "(" + frac.substring(idx) + ")";
        }

        return ans;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: 1 / 3

![4d dry1](svgs/4d_dry1.svg)

### Dry Run 2: 5 / 2

![4d dry2](svgs/4d_dry2.svg)

### Dry Run 3: 1 / 6

![4d dry3](svgs/4d_dry3.svg)

### Dry Run 4: 22 / 7

![4d dry4](svgs/4d_dry4.svg)

## Edge Cases

### 1. Divisible: only the integer

![4x div](svgs/4x_div.svg)

### 2. Numerator = denominator

![4x same](svgs/4x_same.svg)

### 3. A zero inside the fraction

![4x zero](svgs/4x_zero.svg)

### 4. Some digits do not repeat

![4x mixed](svgs/4x_mixed.svg)

### 5. The repeating part starts with 0

![4x lead](svgs/4x_lead.svg)

## Time Complexity: `O(k) digits, O(k^2) with String +=`

![4y time](svgs/4y_time.svg)

## Space Complexity: `O(k)`

![4z space](svgs/4z_space.svg)

---

# Old handwritten pages

Everything below is already covered above. Delete this section together with the jpg files.

![alt text](<005island peri easy_240508_194259.jpg>) ![alt text](<005island peri easy_240508_194259(1).jpg>) ![alt text](<005island peri easy_240508_194259(2).jpg>) ![alt text](<005island peri easy_240508_194259(3).jpg>) ![alt text](<005island peri easy_240508_194259(4).jpg>) ![alt text](<005island peri easy_240508_194259(5).jpg>) ![alt text](<005island peri easy_240508_194259(6).jpg>) ![alt text](<005island peri easy_240508_194259(7).jpg>) ![alt text](<005island peri easy_240508_194259(8).jpg>) ![alt text](<005island peri easy_240508_194259(9).jpg>) ![alt text](<005island peri easy_240508_194259(10).jpg>) ![alt text](<005island peri easy_240508_194259(11).jpg>) ![alt text](<005island peri easy_240508_194259(12).jpg>) ![alt text](<005island peri easy_240508_194259(13).jpg>)
