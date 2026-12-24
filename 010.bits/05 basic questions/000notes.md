## Question 1. Bitwise AND of Numbers Range (201)

Given two integers left and right that represent the range [left, right], return the bitwise AND of all numbers in this range, inclusive.

Example 1: left = 5, right = 7 -> 4
Example 2: left = 0, right = 0 -> 0
Example 3: left = 1, right = 2147483647 -> 0

Constraints: 0 <= left <= right <= 2^31 - 1

![Bitwise AND of Numbers Range: what it asks](svgs/ra_question.svg)

**Idea.** 5 = 101, 6 = 110, 7 = 111, and their AND is 100. If n is even, n+1 is odd, so the last bit changes; in general the low bits of consecutive numbers run through every pattern 00, 01, 10, 11, and the AND of those columns is 0.

- 17 = 10001, 18 = 10010, 19 = 10011: they share the prefix 100, and the AND from 17 to 19 is 10000.
- With R = 20 (10100) the output is still 10000, but now the common prefix of every number is only 10. The bits after the common prefix vary, so they all become 0.
- 20 to 23: the common prefix is 101; everything after it varies, so the AND is 10100.
- 20 to 25: only the leading 1 is common; the varying part ANDs to 0, giving 10000.

So find the part common to L and R; it is common to every number between them. Put zeros everywhere else.

![Why only the common prefix survives](svgs/ra_logic.svg)

**Method.** Shift left and right right until they are equal; that value is the common prefix. Then shift it back by the same number of steps, which fills the low bits with zeros (the same as multiplying by 2^steps).

### Java

```java
static int rangeBitwiseAnd(int left, int right) {
    int steps = 0;
    while (left != right) { left >>= 1; right >>= 1; ++steps; }
    return right << steps;
}
```

The same solution as written in the notes, with an early return and a multiplication instead of the shift:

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

![Dry run: left = 20, right = 25](svgs/ra_dry.svg)

**Complexity:** O(w) time for at most w shifts, O(1) auxiliary space. With 32-bit integers the time is bounded by a constant.

![Question 1: edge cases](svgs/raedge_cases.svg)

---
## Question 2. Number of 1 Bits (191)

Write a function that takes an unsigned integer and returns the number of '1' bits it has (also known as the Hamming weight).

Note: some languages, such as Java, have no unsigned integer type. There the input is given as a signed int; the internal binary representation is the same, so it should not affect the implementation. In Java the compiler uses two's complement, so an input like 11111111111111111111111111111101 represents -3.

Example: n = 00000000000000000000000000001011 -> 3 (three '1' bits).

Constraints: the input is a binary string of length 32.

**Why `n != 0` and not `n > 0`:** C++ takes `uint32_t`, so every input is non-negative. Java takes `int`, so an input with the top bit set is negative. With `while (n > 0)` the Java loop never runs for such an input: for 11111111111111111111111111111101 it returned 0 instead of the expected 31. Writing `while (n != 0)` fixes it.

### Java

```java
static int hammingWeight(int n) {
    int count = 0;
    while (n != 0) { n -= n & -n; ++count; }
    return count;
}
```

![Dry run: n = 11](svgs/hw_dry.svg)

![Edge case: negative n in Java](svgs/hw_negative.svg)

**Complexity:** O(s) time for s set bits (at most 32) and O(1) auxiliary space. Each subtraction removes one set bit.

![Question 2: edge cases](svgs/hwedge_cases.svg)

## Question 3. Missing Number (268)

Given an array nums containing n distinct numbers in the range [0, n], return the only number in the range that is missing from the array.

Example 1: nums = [3,0,1] -> 2. n = 3, so all numbers are in the range [0,3]; 2 does not appear.
Example 2: nums = [0,1] -> 2. n = 2, so the range is [0,2]; 2 does not appear.

Constraints:
- n == nums.length
- 1 <= n <= 10^4
- 0 <= nums[i] <= n
- All the numbers of nums are unique.

Follow-up: use only O(1) extra space and O(n) time.

![Missing Number: what it asks](svgs/mn_question.svg)

**Idea.** XOR every index 0 .. n-1, every value, and n itself. Every number that is present appears twice (once as a value, once as an index or as n) and cancels. Only the missing number is left.

### Java

```java
class Solution {
    public int missingNumber(int[] nums) {
        int xor_v=0;
        for(int i=0;i<nums.length;i++){
            int temp=nums[i]^i;
            xor_v=xor_v^temp;
        }
        xor_v=xor_v^(nums.length);
        return xor_v;
    }
}
```

![Dry run: [9, 6, 4, 2, 3, 5, 7, 0, 1]](svgs/mn_dry.svg)

**Complexity:** O(n) time for one pass, O(1) auxiliary space for one accumulator.

![Question 3: edge cases](svgs/mnedge_cases.svg)

---

## Bit manipulation reference

Bitwise operators work independently at each bit and produce an integer. Logical operators such as && and || test truth values. Parenthesize bitwise expressions inside comparisons: `(n & (1 << k)) != 0`.

| Operation | Expression / explanation |
|---|---|
| Only one bit set at one-based position k | 1 shifted left by k-1 |
| Check zero-based bit i | (n & (1 << i)) != 0 |
| Set bit i | n OR (1 << i) |
| Clear bit i | n AND ~(1 << i) |
| Toggle bit i | n XOR (1 << i) |
| Check a power of two | n > 0 and (n & (n-1)) == 0 |
| Multiply a nonnegative value by 2^k | Left shift k, provided the result fits |
| Divide a nonnegative value by 2^k | Right shift k, discarding the remainder |
| Integer average | (x+y) >> 1 for nonnegative x,y when the sum fits |
| Swap two distinct locations | x ^= y; y ^= x; x ^= y |
| Odd/even | (n & 1) != 0 means odd; otherwise even |
| Sum relation | a+b = (a XOR b) + 2*(a AND b) |
| OR relation | a OR b = (a+b) - (a AND b) |

![Bit identities with a = 6, b = 3](svgs/rf_identities.svg)

These identities concern integer bit patterns; use wide enough arithmetic for additions. A fixed number of operations on a machine word uses O(1) time and space. This does not guarantee that hand-written shifts beat a compiler's optimized multiplication or division.

For 32-bit storage, a signed integer ranges from -2^31 to 2^31-1; an unsigned integer ranges from 0 to 2^32-1. The maximum values shown are 2147483647 and 4294967295. Java has no unsigned int type, but a long can hold every unsigned 32-bit numeric value. In C++, unsigned long long provides at least 64 bits; use fixed-width types when exact width is required.

### Java

```java
static void printLimits() {
    System.out.println(Integer.MAX_VALUE);
    System.out.println((1L << 32) - 1);
}
static void printBinary(int n) {
    for (int i = 31; i >= 0; --i) System.out.print((n >>> i) & 1);
    System.out.println();
}
```

The shorter display loop from bit 10 down to 0 prints 11 low bits. For a full 32-bit display start at 31, not 32. GCC provides `__builtin_popcount` for unsigned int and `__builtin_popcountll` for unsigned long long; Java provides `Integer.bitCount` and `Long.bitCount`. For example, the count for `1LL << 35` is 1 and requires the 64-bit version. Binary printing is O(w) time for w printed bits and O(1) working space when streamed.

## Question 4. Represent and manipulate a bitset

A C++ bitset stores a fixed number of bits, each 0 or 1. The size is fixed at compile time. It can be constructed from an integer or a binary string. Positions start at the least significant bit (the rightmost printed bit), index 0. Java's BitSet grows dynamically, so keep a separate logical width when reproducing fixed-width operations.

Construction examples with width 8: default -> 00000000; integer 7 -> 00000111; string "101010" -> 00101010. With width 4, setting index 1 in 0000 gives 0010, one set bit and three zero bits. Setting indices 0 and 2 gives 0101: test(1) is false and test(0) is true.

| C++ member | Meaning | Java counterpart |
|---|---|---|
| operator[] / test(i) | Access a bit | get(i) |
| count() | Number of 1 bits | cardinality() |
| size() | Fixed width | Keep an explicit width |
| any() | At least one 1 | !isEmpty() |
| none() | All zero | isEmpty() |
| all() | Every position is 1 | nextClearBit(0) >= width |
| set() | Set all positions | set(0,width) |
| reset() | Clear all positions | clear() |
| flip() | Toggle all positions | flip(0,width) |

For 0000, any() is false and none() true. For 0111, any() is true. For 1111, all() is true; for 0000 it is false. Flipping 1010 gives 0101.

![Dry run: the bitset demo](svgs/bs_dry.svg)

### C++

```cpp
#include <bitset>
#include <iostream>
void bitsetDemo() {
    std::bitset<8> a, b(7), c(std::string("101010"));
    std::cout << a << ' ' << b << ' ' << c << '\n';
    std::bitset<4> bits;
    bits[1] = 1;
    std::cout << bits << ' ' << bits.count() << ' ' << bits.size()-bits.count() << '\n';
    bits.reset(); bits[0]=1; bits[2]=1;
    std::cout << bits << ' ' << bits.test(1) << ' ' << bits.test(0) << '\n';
    std::cout << bits.any() << ' ' << bits.none() << ' ' << bits.all() << '\n';
    std::cout << bits.set() << ' ' << bits.reset() << '\n';
    std::bitset<4> alternating(10);
    std::cout << alternating.flip() << '\n';
}
```

The C++ version also shows the width-8 constructors, which the Java version does not reproduce, so both are kept.

### Java

```java
static String binary(java.util.BitSet bits, int width) {
    StringBuilder s = new StringBuilder();
    for (int i=width-1; i>=0; --i) s.append(bits.get(i) ? '1' : '0');
    return s.toString();
}
static void bitsetDemo() {
    java.util.BitSet bits = new java.util.BitSet(4);
    bits.set(1);
    System.out.println(binary(bits,4)+" "+bits.cardinality()+" "+(4-bits.cardinality()));
    bits.clear(); bits.set(0); bits.set(2);
    System.out.println(binary(bits,4)+" "+bits.get(1)+" "+bits.get(0));
    System.out.println(!bits.isEmpty()+" "+bits.isEmpty()+" "+(bits.nextClearBit(0)>=4));
    bits.set(0,4); System.out.println(binary(bits,4));
    bits.clear(); System.out.println(binary(bits,4));
    bits.set(1); bits.set(3); bits.flip(0,4);
    System.out.println(binary(bits,4));
}
```

**Complexity:** A single indexed operation is O(1). For a variable width B stored in w-bit words, whole-bitset operations/counting can require O(ceil(B/w)) time and storage. Formatting requires O(B) time and output space. The shown widths 4 and 8 are constant.

## Question 5. Hamming Distance (461)

The Hamming distance between two integers is the number of positions at which the corresponding bits are different. Given two integers x and y, return the Hamming distance between them.

Example: x = 1 (0001), y = 4 (0100) -> 2. Bits 0 and 2 differ.

Constraints: 0 <= x, y <= 2^31 - 1

![Hamming Distance: what it asks](svgs/hd_question.svg)

Compare the last bits, count a difference, and shift both right. Stop as soon as x == y: the remaining higher bits are equal.

### Java

```java
static int hammingDistance(int x, int y) {
    int count=0;
    while (x != y) {
        if ((x & 1) != (y & 1)) ++count;
        x >>>= 1; y >>>= 1;
    }
    return count;
}
```

![Dry run: x = 93, y = 73](svgs/hd_dry.svg)

The notes' version shifts with `>>`; the code above uses `>>>`. For the allowed non-negative inputs both give the same result. For negative inputs `>>` keeps copying the sign bit.

**Complexity:** O(w) time for at most w bit positions and O(1) auxiliary space.

![Question 5: edge cases](svgs/hdedge_cases.svg)

---

## Question 6. Number of Steps to Reduce a Number to Zero (1342)

Given an integer num, return the number of steps to reduce it to zero. If the current number is even, divide it by 2; otherwise subtract 1.

Example 1: 14 -> 7 -> 6 -> 3 -> 2 -> 1 -> 0, giving 6 steps. The operations are divide, subtract, divide, subtract, divide, subtract.

Example 2: 8 -> 4 -> 2 -> 1 -> 0, giving 4 steps.

Constraint: 0 <= num <= 10^6.

Each zero bit below the leading 1 needs one division. Each 1 bit normally needs a subtraction and a division, except the leading 1, which only needs subtraction. Thus for num>0, steps = zeroBits + 2*oneBits - 1 = bitLength + oneBits - 1. Return 0 separately for num=0. Count ones using rightmost-bit removal and find bitLength using floor(log2(num))+1. Integer shifts can determine bitLength without floating-point rounding.

In other words: number of operations = number of 0s + 2 * number of 1s, minus 1 for the leading 1. A 1 needs two operations (subtract 1, then divide by 2); counting the 1s was already done in Question 2. Total bits = floor(log2 N) + 1, and number of zeros = total bits - number of ones. Java has no built-in log2, so write log2(N) = log(N) / log(2).

![Count steps from the bits](svgs/st_logic.svg)

### Java

```java
static int numberOfSteps(int num) {
    if (num == 0) return 0;
    int ones=0, bits=0;
    for (int n=num; n!=0; n &= n-1) ++ones;
    for (int n=num; n!=0; n >>>= 1) ++bits;
    int zeros=bits-ones;
    return zeros + (ones << 1) - 1;
}
```

![Dry run: 14](svgs/st_dry.svg)

**Complexity:** O(log num) time for bit-length and set-bit counting, O(1) auxiliary space. For num=0 both are O(1).

For completeness, the logarithm-based form uses `log2(num)` in C++ and `Math.log(num)/Math.log(2)` in Java. The zero guard must come first. The original counting formula remains the same:

### Java

```java
static int numberOfStepsLog(int num) {
    if(num==0) return 0;
    int ones=0;
    for(int n=num;n!=0;n-=n&-n) ++ones;
    int totalBits=(int)(Math.log(num)/Math.log(2))+1;
    return totalBits-ones+(ones<<1)-1;
}
```

**Complexity:** O(s) time for counting s set bits plus a logarithm operation under the usual library-call model, and O(1) auxiliary space. For an exact integer bit length, prefer the shift-based version above. The identity n+1=(n OR 1)+(n AND 1) follows from the sum identity, but offers no advantage over incrementing n directly.

![Question 6: edge cases](svgs/stedge_cases.svg)
