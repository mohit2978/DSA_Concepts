## Question 1. XOR of all integers in an inclusive range

Given two integers L and R, find the XOR of the elements in the range [L, R].

Examples:
- L = 3, R = 5 -> 2, because 3 ^ 4 ^ 5 = 2.
- L = 1, R = 3 -> 0, because 1 ^ 2 ^ 3 = 0.
- L = 4, R = 10 -> 11.

Constraints (assumed): 0 <= L <= R <= 2^31 - 1. A loop over every number takes O(R - L + 1), which is too slow for a large range, so the goal is O(1).

![XOR of a range: what it asks](svgs/xr_question.svg)

## Step 1. Reduce the range to two prefixes

Let prefix(n) = 0 ^ 1 ^ ... ^ n, and prefix(-1) = 0. Then

XOR(L..R) = prefix(R) ^ prefix(L - 1)

Every value below L appears in both prefixes and cancels (x ^ x = 0). For L = 3, R = 5: 1 ^ 2 is in both prefix(5) and prefix(2), so only 3 ^ 4 ^ 5 is left.

![XOR(L..R) = prefix(R) ^ prefix(L - 1)](svgs/xr_prefix.svg)

## Step 2. Why XOR(1 .. n) follows the cycle n, 1, n + 1, 0

```text
if(n<0) return 0;
if(n%4==0) return n;
if(n%4==1) return 1;
if(n%4==2) return n+1;
return 0;
```

![prefix(n) for n = 0 to 12](svgs/xr_cycle.svg)

![Full blocks of 4 cancel, only the tail is left](svgs/xr_tail.svg)

![Any multiple of 4: H00, H01, H10, H11](svgs/xr_generic.svg)

![Concrete case: n = 8, 9, 10, 11](svgs/xr_why.svg)

## Code

### Java

```java
class Solution {
    private int xorTillN(int n) {
        if(n<0) return 0;
        if(n%4==0) return n;
        if(n%4==1) return 1;
        if(n%4==2) return n+1;
        return 0;
    }
    public int findRangeXOR(int l,int r) { return xorTillN(l-1)^xorTillN(r); }
}
```

remember `(n%4==3) return 0` means 4 ka cycle pe return 0 ,now (n%4==0) ia after 0 so `0^n` return n

then `(n%4==1)` prev xor is n and now `n+1` only 1 bit differnece so 1 

now `(n%4==2)` prev xor is 1 and now n(which is even so last bit is zero so prev xor 1 is added to that last bit ) so xor is `n+1`

The Java helper returns 0 for n < 0, so L = 0 works (xorTillN(-1) = 0). In C++, -1 % 4 is -1, which also falls to the last branch and returns 0.

![Dry run: (4, 10) and (3, 5)](svgs/xr_dry.svg)

**Complexity:** O(1) time and O(1) auxiliary space: two remainder checks and one XOR replace the range scan.

![Edge cases](svgs/xredge_cases.svg)
