# Bits

> LeetCode 370 (Range Addition) is the same as the difference-array problem from the stack & queue lecture.

## Q1. Bitwise AND of Numbers Range (LeetCode 201)

Given two integers `left` and `right` that represent the range `[left, right]`, return the bitwise AND of all numbers in this range, inclusive.

#### Constraints
- `0 <= left <= right <= 2^31 - 1`

#### Examples
```text
Input: left = 5, right = 7          Output: 4
Input: left = 0, right = 0          Output: 0
Input: left = 1, right = 2147483647 Output: 0
```

![Bitwise AND question](svgs/and_question.svg)

### Idea

If even one number in the range has a 0 in some bit position, the AND has 0 there.

Look at the **most significant bit where `left` and `right` differ**. Somewhere between them the numbers roll over from `…0111…1` to `…1000…0`, so when that bit changes, **all bits on its right are flipped** at least once:

* `001` and `101` → the range contains `010`.
* `0010` and `1010` → the range contains `0101`, so the AND of the range from `0010` to `1010` is `0`.

So the catch: while the two numbers are not the same, everything to the right of the first differing bit becomes 0 in the AND. Only the **common prefix** of `left` and `right` survives. Shift both right until they are equal (that is the prefix), then shift the prefix back.

![Why only the common prefix survives](svgs/and_why.svg)

### Code

```java
class Solution {
    public int rangeBitwiseAnd(int left, int right) {

        if(left==right) return left;
        int steps=0;
        while(left!=right){
            left=left>>1;
            right=right>>1;
            steps++;
        }
        return right*(1<<steps);
    }
}
```

### Dry run (animated)

`left = 52 (110100)`, `right = 63 (111111)`: after 4 shifts both are `3 (11)`, so the answer is `3 · 2⁴ = 48 (110000)`.

![Bitwise AND dry run](svgs/and_dry.svg)

### Time and space complexity

| Solution | Time | Space |
| :--- | :--- | :--- |
| Shift until equal | $O(\log(\text{right}))$: at most 31 shifts | $O(1)$ |

![Bitwise AND edge cases](svgs/andedge_cases.svg)

> Tested: matches AND-ing every number of the range on 1500 random ranges (including ranges near `2^31 - 1`), and gives 4, 0, 0 on the examples.

---

## Q2. Counting Bits (LeetCode 338)

Given an integer `n`, return an array `ans` of length `n + 1` such that for each `i` (`0 <= i <= n`), `ans[i]` is the number of `1`s in the binary representation of `i`.

#### Constraints
- `0 <= n <= 10^5`

#### Examples
```text
Input: n = 2    Output: [0,1,1]        (0 → 0, 1 → 1, 2 → 10)
Input: n = 5    Output: [0,1,1,2,1,2]  (3 → 11, 4 → 100, 5 → 101)
```

![Counting bits question](svgs/cbt_question.svg)

### First solution: count each number separately

`n & -n` keeps only the **lowest set bit** of `n`; subtracting it removes that bit, so the loop runs once per set bit.

```java
class Solution {
public int countSetBits(int n){
        int count=0;
        while(n>0){
           n=n-(n&-n);
          count++;
        }
        return count;
    }
public int[] countBits(int n) {
        int [] v=new int [n+1];
            for(int i=1;i<=n;i++){
          v[i]=countSetBits(i);
        }
        return v;
    }
}
```

![Removing the lowest set bit](svgs/cbt_low.svg)

### DP solution (using previous values)

`0` has 0 set bits and `1` has 1 set bit. For any `i`, `i >> 1` (that is, `i / 2`) drops the last bit:
* if `i` is even (`i % 2 == 0`, or `i & 1 == 0`), its last bit is 0, so it has the **same** set bits as `i / 2`. Example: `4` is even → same as `2` → 1 set bit.
* if `i` is odd, its last bit is 1, so it has the set bits of `i / 2` **plus 1**. Example: `7` is odd → set bits of `3` + 1 = 3.

This is DP using previous values.

```java
class Solution{
public int[] countBits(int n) {
        int [] v=new int [n+1];
        for(int i=1;i<=n;i++){
            if(i%2==0) v[i]=v[i>>1];
            else v[i]=v[i>>1]+1;
        }
        return v;
    }
}
```

> Don't write `v[1] = 1;` before the loop: if `n = 0` the array has only index 0 and that gives an array-out-of-bounds error.

![Counting bits DP dry run](svgs/cbt_dp.svg)

### Time and space complexity

| Solution | Time | Space |
| :--- | :--- | :--- |
| `countSetBits` for each `i` | $O(n \log n)$ in the worst case (up to $\log n$ set bits per number) | $O(1)$ extra besides the answer |
| DP `v[i] = v[i >> 1] + (i & 1)` | $O(n)$ | $O(1)$ extra besides the answer |

![Counting bits edge cases](svgs/cbtedge_cases.svg)

> Tested: both versions match `Integer.bitCount` for every `i` on 1500 random `n` up to 3000, including `n = 0`.

---

## Q3. Hamming Distance (LeetCode 461)

The Hamming distance between two integers is the number of positions at which the corresponding bits are different. Given two integers `x` and `y`, return the Hamming distance between them, that is, the number of bits that differ between the two numbers.

#### Constraints
- `0 <= x, y <= 2^31 - 1`

#### Examples
```text
Input: x = 1, y = 4   Output: 2   (0 0 1 vs 1 0 0)
Input: x = 3, y = 1   Output: 1
```

![Hamming distance question](svgs/hd_question.svg)

### Solution 1: compare the last bits and shift

```java
class Solution {
    public int hammingDistance(int x, int y) {
        int count=0;
        while(x!=y){
            if((x&1)!=(y&1)) count++;
            x=x>>1;
            y=y>>1;
        }
        return count;
    }
}
```

### Solution 2: XOR, then count the 1s

`x ^ y` has a 1 exactly where the bits differ; count its 1s by removing the lowest set bit each time.

```java
class Solution {
    public int hammingDistance(int x, int y) {
        int xorVal=x^y;
        int count=0;
        while(xorVal!=0){
            xorVal-=(xorVal&-xorVal);
            count++;
        }
        return count;
    }
}
```

### Dry run (animated)

`x = 93 (1011101)`, `y = 73 (1001001)`: both versions give 2.

![Hamming distance dry run](svgs/hd_dry.svg)

### Time and space complexity

| Solution | Time | Space |
| :--- | :--- | :--- |
| Shift both | $O(\log \max(x, y))$: up to 31 steps | $O(1)$ |
| XOR + remove lowest set bit | $O(\text{number of differing bits})$ | $O(1)$ |

![Hamming distance edge cases](svgs/hdedge_cases.svg)

> Tested: both versions match `Integer.bitCount(x ^ y)` on 1500 random pairs (small and up to `2^31 - 1`), and give 2 and 1 on the examples.

---

## Q4. Decode XORed Permutation (LeetCode 1734)

There is an integer array `perm` that is a permutation of the first `n` positive integers, where `n` is always **odd**. It was encoded into another integer array `encoded` of length `n - 1`, such that `encoded[i] = perm[i] XOR perm[i + 1]`. For example, if `perm = [1,3,2]`, then `encoded = [2,1]`.

Given the `encoded` array, return the original array `perm`. It is guaranteed that the answer exists and is unique.

#### Constraints
- `3 <= n < 10^5`
- `n` is odd
- `encoded.length == n - 1`

#### Examples
```text
Input: encoded = [3,1]       Output: [1,2,3]     (1 XOR 2 = 3, 2 XOR 3 = 1)
Input: encoded = [6,5,4,6]   Output: [2,4,1,5,3]
```

![Decode XORed permutation question](svgs/dec_question.svg)

### Idea

This question is based on a XOR property: the XOR of `1, 2, …, n` depends only on `n % 4`:

| `n % 4` | 0 | 1 | 2 | 3 |
| :--- | :--- | :--- | :--- | :--- |
| `1 ^ 2 ^ … ^ n` | `n` | `1` | `n + 1` | `0` |

* `total` = XOR of the whole permutation = XOR of `1 … n` (from the table).
* `encoded[1] ^ encoded[3] ^ …` = `perm[1] ^ perm[2] ^ … ^ perm[n-1]` (n is odd, so these pairs cover everything except `perm[0]`).
* So `perm[0] = total ^ (that XOR)`, and then `perm[i + 1] = perm[i] ^ encoded[i]`.

### Code (added)

> These notes had only the idea for this question, so this solution was added (and tested).

```java
class Solution {
    // XOR of 1, 2, …, n:  n % 4 == 0, 1, 2, 3  →  n, 1, n + 1, 0
    private int xorUpTo(int n) {
        if (n % 4 == 0) return n;
        if (n % 4 == 1) return 1;
        if (n % 4 == 2) return n + 1;
        return 0;
    }

    public int[] decode(int[] encoded) {
        int n = encoded.length + 1;
        int total = xorUpTo(n);              // perm[0] ^ perm[1] ^ … ^ perm[n-1]

        // encoded[1] = perm[1]^perm[2], encoded[3] = perm[3]^perm[4], …
        // XOR of these = perm[1] ^ perm[2] ^ … ^ perm[n-1]  (n is odd)
        int restXor = 0;
        for (int i = 1; i < encoded.length; i += 2) restXor ^= encoded[i];

        int[] perm = new int[n];
        perm[0] = total ^ restXor;
        for (int i = 0; i < encoded.length; i++) {
            perm[i + 1] = perm[i] ^ encoded[i];
        }
        return perm;
    }
}
```

![Decode XORed permutation dry run](svgs/dec_dry.svg)

### Time and space complexity

| Solution | Time | Space |
| :--- | :--- | :--- |
| XOR of 1 … n + odd encoded positions | $O(n)$: two passes | $O(1)$ extra besides the answer |

![Decode XORed permutation edge cases](svgs/decedge_cases.svg)

> Tested: decodes 1500 random odd-length permutations correctly, and gives `[1,2,3]` and `[2,4,1,5,3]` on the examples.

---

> To do: Merge without extra space.

## Q5. Merge Intervals (LeetCode 56)

Given an array of `intervals` where `intervals[i] = [start_i, end_i]`, merge all overlapping intervals, and return an array of the non-overlapping intervals that cover all the intervals in the input.

#### Constraints
- `1 <= intervals.length <= 10^4`
- `intervals[i].length == 2`
- `0 <= start_i <= end_i <= 10^4`

#### Examples
```text
Input:  intervals = [[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]   ([1,3] and [2,6] overlap, merge them into [1,6])

Input:  intervals = [[1,4],[4,5]]
Output: [[1,5]]                  ([1,4] and [4,5] are considered overlapping)
```

![Merge intervals question](svgs/mi_question.svg)

### How to tell whether to sort by starting time or ending time?

Brute force is $O(n^2)$: check every interval with every other interval. The optimised approach checks **step by step**: compare each interval only with the one being built, and if they overlap, merge them. For that to be correct, an interval that can merge with the current one must come right after it.

Take intervals `0`, `1`, `2` where `2` is long and covers both `0` and `1`:
* **Sorted by starting time** the order is `0, 2, 1`: `0` and `2` merge, and then `1` merges with them too. Correct.
* **Sorted by ending time** the order is `0, 1, 2`: `0` and `1` cannot be merged, so `0` is closed; then `1` merges with `2`. But `0` overlaps `2` as well, so the output is wrong.

So sort by **starting** index; sorting by end gives wrong answers.

![Why sort by start and why Math.max](svgs/mi_why.svg)

### Code

```java
class Solution {

    public int[][] merge(int[][] intervals) {
        Arrays.sort(intervals,(a,b)->a[0]-b[0]);
        List<int[]>l=new ArrayList<>();
        int start=intervals[0][0];
        int end=intervals[0][1];
        for(int i=1;i<intervals.length;i++){
            if(end>=intervals[i][0]){
                end=Math.max(end,intervals[i][1]);
            }
            else{
                l.add(new int[]{start,end});
                start=intervals[i][0];
                end=intervals[i][1];
            }
        }
        l.add(new int[]{start,end});
        return l.toArray(new int[l.size()][2]);

    }
}
```

> If you don't use `Math.max` and write `end = intervals[i][1];` instead, `[[1,4],[2,3]]` gives `[1,3]` as output, but `[1,4]` should be the output.

### Dry run (animated)

`[[6,8],[1,3],[2,4],[10,12],[5,7],[9,11],[15,18],[17,20],[13,13]]` → `[[1,4],[5,8],[9,12],[13,13],[15,20]]`.

![Merge intervals dry run](svgs/mi_dry.svg)

### Time and space complexity

| Solution | Time | Space |
| :--- | :--- | :--- |
| Sort by start + one pass | $O(n \log n)$ | $O(n)$ for the output list (plus the sort's own space) |

![Merge intervals edge cases](svgs/miedge_cases.svg)

> Tested: matches a brute force (mark every covered point, then read off the runs) on 1500 random inputs, and gives the expected output on both examples and on `[[1,4],[2,3]]`.
