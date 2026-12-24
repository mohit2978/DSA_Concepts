## Question 1. Single Number I

Given an array of nums of n integers. Every integer in the array appears twice except one integer. Find the number that appeared once in the array.

Examples:
Input : nums = [1, 2, 2, 4, 3, 1, 4]

Output : 3

Explanation : The integer 3 has appeared only once.

Input : nums = [5]

Output : 5

Explanation : The integer 5 has appeared only once.

Input : nums = [1, 3, 10, 3, 5, 1, 5]

Output: 10

Constraints:
- 1 <= n <= 3 * 10^4
- -3 * 10^4 <= nums[i] <= 3 * 10^4
- Every value appears exactly twice except one value, which appears once.

![Single Number I: what it asks](svgs/s1_question.svg)

### Approach: XOR all values

XOR all values: equal pairs cancel because x ^ x = 0 and x ^ 0 = x. XOR is associative and commutative, so input order does not matter. Sorting followed by checking adjacent pairs is an O(n log n) baseline; XOR needs no sorting. Another example, [1,5,6,4,5,8,1,4], is not a valid input: it has two single values, 6 and 8, so its XOR is 14, not 6 (see the edge case below).

![Why XOR finds the single value](svgs/s1_logic.svg)

### Java

```java
static int singleNumber1(int[] nums) {
    int ans = 0;
    for (int v : nums) ans ^= v;
    return ans;
}
```

![Dry run: [1, 3, 10, 3, 5, 1, 5]](svgs/s1_dry.svg)

**Complexity:** O(n) time for one pass and O(1) auxiliary space for one accumulator. On a sorted valid input, a separate binary-search approach can achieve O(log n) time; the XOR implementation does not use that additional assumption.

### Java

```java
public class Solution {
    public int singleNumber1(int[] nums) {
        int ans=0;
        for(int i=0;i<nums.length;i++){
            ans^=nums[i];
        }
        return ans;
    }
    public static void main(String[] args) {
        int[] nums = {1, 2, 2, 4, 3, 1, 4};

       Solution sol = new Solution(); 
        int ans = sol.singleNumber1(nums);
        
        System.out.println("The single number in given array is: " + ans);
        //The single number in given array is: 3
    }
}

```

If the array is sorted, binary search can find the single value in O(log n).

![Edge case: two single values](svgs/s1_two_singles.svg)

![Single Number I: edge cases](svgs/s1edge_cases.svg)

## Question 2. Single Number II

### Problem Statement
Given an integer array `nums` where every element appears **three times** except for one, which appears **exactly once**. Find the single element and return it.

You must implement a solution with a **linear runtime complexity** $O(n)$ and use only **constant extra space** $O(1)$.

---

### Example 1
**Input:** `nums = [2, 2, 3, 2]`  
**Output:** `3`

### Example 2
**Input:** `nums = [0, 1, 0, 1, 0, 1, 99]`  
**Output:** `99`

---

### Constraints
* $1 \le \text{nums.length} \le 3 \times 10^4$
* $-2^{31} \le \text{nums}[i] \le 2^{31} - 1$
* Each element in `nums` appears exactly three times except for one element which appears once.

![Single Number II: what it asks](svgs/s2_question.svg)

**Why XOR alone fails:** with pairs, every bit column holds an even count (2n) from the pairs, plus 1 if the single value has that bit (2n+1). XOR keeps exactly that odd part. With triples, 1 ^ 1 ^ 1 = 1, so a triple does not cancel. The column count is now 3n or 3n+1, so we need the count modulo 3.

### Frequency-map approach

Store the frequency of every integer in a map and return the key whose count is 1. This is a useful baseline, but needs O(n) extra space and therefore does not meet the constant-space requirement.

### Java

```java
static int singleByFrequency(int[] arr) {
    java.util.Map<Integer,Integer> count = new java.util.HashMap<>();
    for (int v : arr) count.put(v, count.getOrDefault(v, 0) + 1);
    for (java.util.Map.Entry<Integer,Integer> e : count.entrySet())
        if (e.getValue() == 1) return e.getKey();
    return 0;
}
```

**Complexity:** Expected O(n) time for map insertion and lookup, and O(n) auxiliary space for distinct keys. Hash-table collisions can worsen the time bound.

### Count each bit modulo three

At each of 32 positions, count all the set bits. Repeated values contribute a multiple of three. A remainder of 1 means that bit belongs to the single value. Rebuild the answer with OR. In the illustrated list 110101, 010101, 010101, 110101, 110101, 011010, 010101, the column counts from high to low are 3,7,1,6,1,6; modulo 3 they become 0,1,1,0,1,0. The answer is 011010 (26). The mask check must use != 0: testing bit 1 of 0010 gives 2, not 1.

The animation uses the array [51,37,37,51,57,43,51,57,37,57] (answer 43), which is also used for the three-state method below.

![Count each bit modulo 3](svgs/s2_bitcount.svg)

**Example where a bit count % 3 = 2:** [6, 6, 6, 5, 5]. Here 5 appears twice, so the input breaks the rule. Bit 0 has 2 ones (from the two 5s): 2 % 3 = 2. Bit 1 has 3 ones (from the three 6s): 3 % 3 = 0. Bit 2 has 5 ones (three 6s and two 5s): 5 % 3 = 2. The test `count % 3 == 1` never fires, so the code returns 0. Testing `count % 3 == 2` instead rebuilds 101 = 5, the value seen twice. With valid input the remainder is only ever 0 or 1.

![Edge case: a bit count with % 3 = 2](svgs/s2_bitcount_mod2.svg)

### Java

```java
static int singleByBitCount(int[] arr) {
    int res = 0;
    for (int i = 0; i < 32; ++i) {
        int count = 0;
        for (int v : arr) if ((v & (1 << i)) != 0) ++count;
        if (count % 3 == 1) res |= 1 << i;
    }
    return res;
}
```

**Complexity:** O(32n) time, which is O(n) for 32-bit integers, because all n values are checked at each bit. O(1) auxiliary space; only counters and the result are stored.

### Track counts in three states

For pairs, XOR retains odd bit counts and cancels even bit counts. For triples, track the remainder modulo 3 for all bits simultaneously:

- tn: positions seen 0 modulo 3 times; initially all ones (-1).
- tnp1: positions seen 1 modulo 3 times; initially zero.
- tnp2: positions seen 2 modulo 3 times; initially zero.

Each incoming set bit moves from tn to tnp1, from tnp1 to tnp2, or from tnp2 back to tn. An incoming zero leaves its state unchanged. Compute all three intersections with the old states before updating any state. Clear an intersection from its current state using AND with its complement; insert it into its destination using OR. The intersections are disjoint, which is why clearing one set of positions does not erase unrelated positions just inserted from another state.

Goal: know, for every bit column, whether its count is of the form 3n, 3n+1 or 3n+2, without a 32-step counting loop per bit.

![Three states: 3n, 3n+1, 3n+2](svgs/s2_states_logic.svg)

For the example [51,37,37,51,57,43,51,57,37,57], only 43 appears once. After the first 51 (110011), tn=001100, tnp1=110011, tnp2=000000 in the six displayed positions. On the next 37 (100101), the old-state intersections are 000100, 100001, and 000000. Move 000100 into tnp1 and 100001 into tnp2. Near the end, before the final 37, the states are 001000, 000010, 110101. That 37 intersects only tnp2 (100101), so those bits return to tn. The final 57 leaves tnp1=101011=43 and tnp2=0.

Triples contribute no final remainder. The single value contributes exactly its set bits to tnp1. If the exceptional value appeared twice instead, it would remain in tnp2. All-ones two's-complement storage is -1, which explains the initialization of tn (for two bits, 11 = -2 + 1 = -1).

Bit manipulation has two classic tricks: "all values three times, one value once" (this question) and "all values twice, two values once" (Question 3).

### Java

```java
class Solution {
    public int singleNumber(int[] arr) {
        int tn = -1, tnp1 = 0, tnp2 = 0;
        for (int val : arr) {
            int cbtn = val & tn;
            int cbtnp1 = val & tnp1;
            int cbtnp2 = val & tnp2;
            tn = tn & ~cbtn;
            tnp1 = tnp1 & ~cbtnp1;
            tnp2 = tnp2 & ~cbtnp2;
            tn = tn | cbtnp2;
            tnp1 = tnp1 | cbtn;
            tnp2 = tnp2 | cbtnp1;
        }
        return tnp1;
    }
}
```

An equivalent order also works: after computing all three intersections, do `tn &= ~cbtn; tnp1 |= cbtn;` then `tnp1 &= ~cbtnp1; tnp2 |= cbtnp1;` then `tnp2 &= ~cbtnp2; tn |= cbtnp2;`. Because the three intersections share no bit, an OR into a mask never touches a bit that a later AND clears.

![Dry run: three states](svgs/s2_states_dry.svg)

**Complexity:** O(n) time because each element performs a fixed number of bit operations; O(1) auxiliary space because three state masks and three intersections suffice.

![Single Number II: edge cases](svgs/s2edge_cases.svg)

## Question 3. Single Number III

### Problem Statement
Given an integer array `nums` of length `n`, every integer in the array appears **twice** except for **two integers** which appear only once. Identify and return the two integers that appear only once in the array.

You can return the two numbers in **any order**.

---

### Example 1
**Input:** `nums = [1, 2, 1, 3, 5, 2]`  
**Output:** `[3, 5]`  
**Explanation:** The integers 3 and 5 have appeared only once.

### Example 2
**Input:** `nums = [-1, 0]`  
**Output:** `[-1, 0]`  
**Explanation:** Both -1 and 0 appear only once.

### Example 3
**Input:** `nums = [0, 1]`  
**Output:** `[0, 1]`

---

### Constraints
* $2 \le \text{nums.length} \le 10^5$
* $-2^{31} \le \text{nums}[i] \le 2^{31} - 1$
* Every integer in the array appears twice except for two integers that appear only once.

![Single Number III: what it asks](svgs/s3_question.svg)

### XOR partition and complete question details

Find two distinct values that occur once while all other values occur exactly twice. Return them in any order, using O(n) time and O(1) extra space. LeetCode 260 uses 2 <= nums.length <= 3 * 10^4 and -2^31 <= nums[i] <= 2^31 - 1; the broader length bound already written above is preserved. Its first example is [1,2,1,3,2,5] -> [3,5]; [5,3] is equally valid. The other examples are [-1,0] -> [-1,0] and [0,1] -> [1,0].

XOR all elements to get a ^ b. It is nonzero because a and b differ. Any set bit separates them; use its rightmost set bit as the mask. Put values with this bit set in one group and the others in a second group. Equal values always enter the same group, so pairs cancel. No group arrays are needed: keep only two XOR accumulators. The existing code returns the pair in ascending order, although the problem permits either order.

One example is [28,57,61,34,61,21,57,34], with singles 28 and 21. Their XOR is 001001 (9), giving mask 000001. A later example replaces 21 with 52: the XOR is 101000 (40), giving mask 001000. Both examples are shown below. In C++, xor_val must be unsigned: -xor_val on a signed INT_MIN overflows. Java's int negation keeps the needed two's-complement bit pattern.

Steps:
1. Find the rightmost set bit mask.
2. Split into two sets: values with that bit set, and values with it unset.
3. The two single values differ in that bit (that is why the XOR has a 1 there), so one goes to each set.
4. Each set is now a Single Number I problem: XOR each set and return both results.

![XOR partition by the rightmost set bit](svgs/s3_logic.svg)

### Java

```java
class Solution {
    public int[] singleNumber(int[] nums) {
        int xorValue = 0;
        for (int v : nums) xorValue ^= v;
        int mask = xorValue & -xorValue;
        int set0 = 0, set1 = 0;
        for (int v : nums) {
            if ((v & mask) == 0) set0 ^= v;
            else set1 ^= v;
        }
        return new int[]{Math.min(set0, set1), Math.max(set0, set1)};
    }
}
```

The result is returned in ascending order (smaller value first).

![Dry run: 28 and 21](svgs/s3_dry21.svg)

![Dry run: 28 and 52](svgs/s3_dry52.svg)

**Complexity:** O(n) time for the full XOR and partition passes; O(1) auxiliary space for the mask and two accumulators.

![Edge case: xor = INT_MIN](svgs/s3_intmin.svg)

![Single Number III: edge cases](svgs/s3edge_cases.svg)
