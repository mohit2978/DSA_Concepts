# Q1  Find the Smallest Divisor Given a Threshold

## Problem Description

Given an array of positive integers `nums` and an integer `threshold` (also referred to as `limit`), your task is to find the smallest positive integer divisor such that when you divide all the elements in the array by this divisor and sum up the results, the total sum is less than or equal to the `threshold` value.

**Important Note:** When dividing each element, the result **must be rounded up to the nearest integer** (i.e., you must use the ceiling function: $\left\lceil \frac{\text{num}}{\text{divisor}} \right\rceil$).

## Examples

**Example 1:**
- **Input:** `nums = [1, 2, 5, 9]`, `threshold = 6`
- **Output:** `5`
- **Explanation:**
    * If divisor is 4, sum = $\lceil 1/4 \rceil + \lceil 2/4 \rceil + \lceil 5/4 \rceil + \lceil 9/4 \rceil = 1 + 1 + 2 + 3 = 7$. (7 > 6, so 4 is too small)
    * If divisor is 5, sum = $\lceil 1/5 \rceil + \lceil 2/5 \rceil + \lceil 5/5 \rceil + \lceil 9/5 \rceil = 1 + 1 + 1 + 2 = 5$. (5 $\le$ 6, so 5 is the smallest valid divisor)

**Example 2:**
- **Input:** `nums = [2, 3, 5, 7, 11]`, `threshold = 11`
- **Output:** `3`

## Constraints

* `1 <= nums.length <= 5 * 10^4`
* `1 <= nums[i] <= 10^6`
* `nums.length <= threshold <= 10^6`


## Solution Explaination

$\sum (x[i]/div) \leq \text{limit}$ we need to find $\underline{\text{div}}$

---

**Base case:** if $\sum x[i] \leq \text{limit} \Rightarrow \text{div} = 1$


 if $\text{div} > \max(x[i])$
then $\sum x[i] \text{ /div} = 0$
But we need $\leq \text{limit}$ not to zero
& $\text{limit} \leq 10^6$

So at max  $\text{div} = \max(x[i])$

So for $2$ to $max(x[i])$ we need to check by **Binary Search** !!

```cpp

class Solution {
  bool min_div(int div,vector<int> &nums, int limit){
    int sum=0;
    for(int el:nums){
      sum+=((el+div-1)/div);
    }
    return sum<=limit;
  }
public:
  int smallestDivisor(vector<int> &nums, int limit) {
       
      long long sum=accumulate(nums.begin(),nums.end(),0);
      if(sum<=limit ) return 1;

      auto max_it=max_element(nums.begin(),nums.end());
      int max_el=*max_it;

      int si=2;
      int ei=max_el;
      int ans=INT_MAX;
      while(si<=ei){
        int mid=(si+ei)/2;

        if(min_div(mid,nums,limit)==true){
           ans=min(ans,mid);
           ei=mid-1;
        }else{
          si=mid+1;
        }

      }
      return ans;

    }
};
```


### Complexity Analysis
- Time Complexity
    O(n log m), where n is the size of nums and m is the maximum element in nums.
- Space Complexity
    O(1), excluding the input array.


## Methods for Integer Ceiling Division $\left\lceil \frac{N}{D} \right\rceil$

Here are two primary methods for calculating the ceiling of a division between two positive integers ($N$ and $D$) in C++.

---

## Method 1: Mathematical Formula (Recommended for Integers)

This is the most efficient and widely used method as it relies only on **integer arithmetic**, avoiding the overhead and potential precision issues of floating-point numbers.

The formula is:
$$\text{Ceiling}(N, D) = \frac{N + D - 1}{D}$$
*(Note: The division operation used here is standard C++ integer division, which inherently performs the floor operation $\lfloor \cdot \rfloor$.)*

### How it Works:

* **Case 1: $N$ is Perfectly Divisible by $D$**
    * Example: $N=10, D=5$. $\frac{10}{5} = 2$.
    * Formula: $\frac{10 + 5 - 1}{5} = \frac{14}{5}$. Integer division gives $\lfloor 2.8 \rfloor = 2$. (Correct)

* **Case 2: $N$ is NOT Perfectly Divisible by $D$**
    * Example: $N=11, D=5$. $\lceil \frac{11}{5} \rceil = \lceil 2.2 \rceil = 3$.
    * Formula: $\frac{11 + 5 - 1}{5} = \frac{15}{5}$. Integer division gives $3$. (Correct)

### C++ Code Example (Method 1)

```cpp
#include <iostream>

long long ceil_division_integer(long long numerator, long long denominator) {
    // This formula works for positive numerator and positive denominator.
    if (denominator == 0) {
        // Handle division by zero error
        std::cerr << "Error: Division by zero.\n";
        return -1; 
    }
    
    // N + D - 1 / D
    return (numerator + denominator - 1) / denominator;
}

int main() {
    long long N1 = 11;
    long long D1 = 5; // Expected: ceil(2.2) = 3
    
    long long N2 = 10;
    long long D2 = 5; // Expected: ceil(2.0) = 2
    
    long long result1 = ceil_division_integer(N1, D1);
    long long result2 = ceil_division_integer(N2, D2);

    std::cout << N1 << " / " << D1 << " ceiling is: " << result1 << "\n";
    std::cout << N2 << " / " << D2 << " ceiling is: " << result2 << "\n";

    return 0;
}
```

## Method 2: Using Floating Point Conversion (`std::ceil`)

This method is more readable and uses the standard mathematical function, but it involves floating-point arithmetic, which is generally slightly slower and can sometimes introduce tiny precision errors (though highly unlikely in this simple context).

### Steps:

1.  Cast one of the integers to a `double` or `float`.
2.  Perform the division.
3.  Use `std::ceil()` from the `<cmath>` header.
4.  Cast the result back to an integer type.

### C++ Code Example (Method 2)

```cpp
#include <iostream>
#include <cmath> // Required for std::ceil

int ceil_division_float(int numerator, int denominator) {
    if (denominator == 0) {
        std::cerr << "Error: Division by zero.\n";
        return -1;
    }

    // Cast numerator to double to force floating-point division
    double result = static_cast<double>(numerator) / denominator;

    // Calculate the ceiling and cast back to int
    return static_cast<int>(std::ceil(result));
}

int main() {
    int N1 = 11;
    int D1 = 5;
    
    int N2 = 10;
    int D2 = 5;

    int result1 = ceil_division_float(N1, D1);
    int result2 = ceil_division_float(N2, D2);

    std::cout << N1 << " / " << D1 << " ceiling is: " << result1 << "\n";
    std::cout << N2 << " / " << D2 << " ceiling is: " << result2 << "\n";

    return 0;
}
```
# Q2  Minimum days to make M bouquets

## Problem Statement
You are given 'N' roses and you are also given an array 'arr' where 'arr[i]' denotes that the 'ith' rose will bloom on the 'arr[i]th' day. You can only pick already bloomed roses that are adjacent to make a bouquet. Exactly 'k' adjacent bloomed roses are required to make a single bouquet. 

Find the minimum number of days required to make at least 'm' bouquets, each containing 'k' roses. Return -1 if it is not possible.

---

### Examples

**Example 1:**
- **Input:** `n = 8, arr = [7, 7, 7, 7, 13, 11, 12, 7], m = 2, k = 3`
- **Output:** `12`
- **Explanation:** - On the 12th day, the first 4 flowers and the last 3 flowers will have bloomed. 
    - Array status: `[7, 7, 7, 7, _, 11, 12, 7]` (where numbers ≤ 12 are bloomed).
    - We can make one bouquet with the first 3 flowers and another with the last 3 flowers.

**Example 2:**
- **Input:** `n = 5, arr = [1, 10, 3, 10, 2], m = 3, k = 2`
- **Output:** `-1`
- **Explanation:** - To make 3 bouquets of 2 flowers each, we need at least 6 flowers (3 * 2 = 6). 
    - Since we only have 5 flowers, it is impossible.

**Example 3:**
- **Input:** `n = 5, arr = [1, 10, 3, 10, 2], m = 3, k = 1`
- **Output:** `3`
- **Explanation:**
    - On day 3, flowers at indices 0, 2, and 4 have bloomed. 
    - Each can form a bouquet since `k=1`. Total = 3 bouquets.

---

### Constraints
- `1 <= n <= 10^5`
- `1 <= arr[i] <= 10^9`
- `1 <= m <= 10^6`
- `1 <= k <= n`

---
 ### Code

 ```cpp
class Solution {
  bool isItPossible(vector<int>& nums,int k, int m,int day){
    int cnt=0;
    for(int n:nums){
      if(n<=day){ 
        cnt++;
        
      }else{
        if(cnt>=k){
          m-=(cnt/k);
        }
        cnt=0;
      }
    } 

    if(cnt>=k){
        m-=(cnt/k);
    }
    return (m<=0);
  }
public:
int roseGarden(int n,vector<int> nums, int k, int m) {
  long long prod=k*m;
  if(n<prod) return -1;
  auto max_it=max_element(nums.begin(),nums.end());
  int max_el=*max_it;
  auto min_it=min_element(nums.begin(),nums.end());
  int min_el=*min_it;
  int si=min_el;
  int ei=max_el;
  while(si<=ei){
  int mid=(si+ei)/2;
  if(isItPossible(nums,k,m,mid)){
    ei=mid-1;
    }else{
      si=mid+1;
    }
  }

    return (ei+1);   
  }
};
 ```
# Q3 Equilibrium Point

## Problem Description
Given an array `A` of `n` positive numbers. The task is to find the first Equilibrium Point in an array. 

Equilibrium Point in an array is a position such that the sum of elements before it is equal to the sum of elements after it.

**Note:** Return the index of Equilibrium point. (1-based index)

## Examples

**Example 1:**
- **Input:** `n = 5`, `A[] = {1, 3, 5, 2, 2}`
- **Output:** `3`
- **Explanation:** The equilibrium point is at position 3 as elements before it $(1 + 3) =$ elements after it $(2 + 2)$.

**Example 2:**
- **Input:** `n = 1`, `A[] = {1}`
- **Output:** `1`
- **Explanation:** Since it is the only element, hence it is the only equilibrium point.

## Your Task
The task is to complete the function `equilibriumPoint()` which takes the array `A` and `n` as input parameters and returns the point of equilibrium. Return `-1` if no such point exists.

## Complexity
- **Expected Time Complexity:** $O(n)$
- **Expected Auxiliary Space:** $O(1)$

## Constraints
- $1 \le n \le 10^6$
- $1 \le A[i] \le 10^8$


 ![alt text](<005bs min max problems_231231_215058(1).jpg>) 

 # Q4 find k closest elements
 ![alt text](<005bs min max problems_231231_215058(2).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(3).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(4).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(5).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(6).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(7).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(8).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(9).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(10).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(11).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(12).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(13).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(14).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(15).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(16).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(17).jpg>) 


# Q5 Koko eating bananas

 ![alt text](<005bs min max problems_231231_215058(18).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(19).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(20).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(21).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(22).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(23).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(24).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(25).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(26).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(27).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(28).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(29).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(30).jpg>)
 
 ```cpp
 
 class Solution {
    bool isItPossible(vector<int> nums, int h,int d){
        long long sum=0;
        for(int n:nums){
            sum+=((n+d-1)/d);
        }
        return sum<=h;
    }
public:
int minimumRateToEatBananas(vector<int> nums, int h) {
        auto max_it=max_element(nums.begin(),nums.end());
        int max_el=*max_it;
        int si=1;
        int ei=max_el;
        while(si<=ei){
            int mid=(si+ei)/2;
            if(isItPossible(nums,h,mid)){
                ei=mid-1;
            }else{
                si=mid+1;
            }
        }

        return (ei+1);
    }
};

 ```

using (n+d-1)/d to find ceil(n/d)...

then simple for d we have range till from 1 till max(all arr[i]); as after that all will give 1 on ceil (x[i]/d) so no need to search their

then if possible d to do in h time then we need to find more less so ei=mid-1 

else si=mid+1

 # Q6 sqrt(x)
![alt text](<005bs min max problems_231231_215058(31).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(32).jpg>)
 ![alt text](<005bs min max problems_231231_215058(33).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(34).jpg>) 
 
  ## Square root
 same code but now we see si<=ei ,now we need to increment or decement si and  ei ,we cannot keep si=mid or ei=mid now as now on si=ei when we dont chnage and keep si=mid then it will never be change and be in TLE.

so we keep si=mid+1 and at last return (si-1)

```cpp
class Solution {
public:
    int mySqrt(int x) {
        if(x==0 ||x==1) return x;
        int si=1;
        int ei=x-1;
        while(si<=ei){
            int mid=(si+ei)/2;
            if(mid>(x/mid)) ei=mid-1;
            else si=mid+1;
        }
        return (si-1);
    }
};
```

### Nth root

#### Problem Statement
Given two positive integers `n` and `m`, you need to find the `nth` root of `m`. 
The `nth` root of a number `m` is a number `x` such that $x^n = m$.

If the `nth` root is an integer, return that integer value. If the `nth` root is not an integer (i.e., `m` is not a perfect `nth` power), return `-1`.

---

#### Example 1
**Input:** `n = 3`, `m = 27`  
**Output:** `3`  
**Explanation:** $3^3 = 27$, so the 3rd root of 27 is 3.

##### Example 2
**Input:** `n = 4`, `m = 69`  
**Output:** `-1`  
**Explanation:** There is no integer `x` such that $x^4 = 69$.

---

#### Constraints
* $1 \le n \le 30$
* $1 \le m \le 10^9$

```cpp
class Solution {
    int power(int mid, int n, int m) {
        long long ans = 1, base = mid;
        
        while (n > 0) {
            if (n % 2) {
                ans = ans * base;
                if (ans > m) return 2;  // Early exit
                n--;
            } 
            else {
                n /= 2;
                base = base * base;
                if(base > m) return 2;
            }
        }
        if (ans == m) return 1;
        return 0;
    }
public:
  int NthRoot(int N, int M) {
       if(M==1) return 1;
       if(N==1) return M;
      int si=2;
      int ei=M-1;
      while(si<=ei){
        int mid=(si+ei)/2;
        int pow=power(mid,N,M);
        if(pow==1) return mid;
        else if(pow==0) si=mid+1;
        else ei=mid-1;
      }
      return -1;
    }
};

```

#### Complexity Analysis
- Time Complexity
The time complexity is O(log(M) * log(N)) due to the binary search from 2 to M-1 and the power function.
- Space Complexity
The space complexity is O(1) as it uses a constant amount of extra space.
 
# Q7 maximum area serving cake 

 ![alt text](<005bs min max problems_231231_215058(35).jpg>) 
 


 ![alt text](<005bs min max problems_231231_215058(36).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(37).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(38).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(39).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(40).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(41).jpg>)

 # Q8 minimise maximum distance to station

 ![alt text](<005bs min max problems_231231_215058(42).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(43).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(44).jpg>) 

 ![alt text](<005bs min max problems_231231_215058(48).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(49).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(50).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(51).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(52).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(53).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(54).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(55).jpg>) 
 ![alt text](<005bs min max problems_231231_215058(56).jpg>) 

```java


//User function Template for Java

class Solution {
 private static boolean isItPossible(int arr[],int K,double mid){
     int station=0;
     for(int i=1;i<arr.length;i++){
         station+=(arr[i]-arr[i-1])/mid;
         if(station>K) return true;
     }
     return false;
     
 }
  public static double findSmallestMaxDist(int arr[],int K) {
    int n=arr.length;
    double si=0;
    double ei=1e9;
    while((ei-si)>1e-6){
        double mid=(si+ei)/2.0;
        if(isItPossible(arr,K,mid)) si=mid+1e-6;
        else ei=mid;
    }
    return ei;
  }
}
     
```

 ![alt text](<005bs min max problems_231231_215058(57).jpg>)

 # Q9 Agggresive cows

## AGGRCOW - Aggressive cows

**Problem Code:** AGGRCOW
**Topics:** Binary Search

Link--> https://www.spoj.com/problems/AGGRCOW/

---

### Problem Description

Farmer John has built a new long barn, with $N$ ($2 \le N \le 100,000$) stalls. The stalls are located along a straight line at positions $x_1, \dots, x_N$ ($0 \le x_i \le 1,000,000,000$).

His $C$ ($2 \le C \le N$) cows don't like this barn layout and become aggressive towards each other once put into a stall. To prevent the cows from hurting each other, FJ wants to assign the cows to the stalls, such that the minimum distance between any two of them is as large as possible. What is the largest minimum distance?

### Input

- **t**: the number of test cases, then $t$ test cases follow.
- **Line 1**: Two space-separated integers: $N$ and $C$.
- **Lines 2..N+1**: Line $i+1$ contains an integer stall location, $x_i$.

### Output

For each test case, output one integer: the largest minimum distance.

---

### Example

**Input:**
```text
1
5 3
1
2
8
4
9
```
**Output:**

```text 
3
```

 ```cpp

 int agressiveCows(){
    int n,c;
    cin>>n>>c;
    int arr[n];
    for(int i=0;i<n;i++){
        cin>>arr[i];
    }
    sort(arr,arr+n);
    int lo=0,hi=arr[n-1]-arr[0];
    while(lo<=hi){
        int mid=(lo+hi)/2;
        int lastCowPlacedPos=arr[0];
        int cowPlaced=1;
        for(int i=1;i<n;i++){
            if(arr[i]-lastCowPlacedPos>=mid){
                cowPlaced++;
                lastCowPlacedPos=arr[i];
            }
            if(cowPlaced==c) break;
        }
        if(c==cowPlaced) lo=mid+1;
        else hi=mid-1;
    }
    return hi;
}
void solve(){
    int tc;
    cin>>tc;
    for(int i=0;i<tc;i++){
        cout<<agressiveCows()<<endl;
    }
}
```

Full code 

```cpp
#include<bits/stdc++.h>
using namespace std;

int agressiveCows(){
    int n,c;
    cin>>n>>c;
    int arr[n];
    for(int i=0;i<n;i++){
        cin>>arr[i];
    }
    sort(arr,arr+n);
    int lo=0,hi=arr[n-1]-arr[0];
    while(lo<=hi){
        int mid=(lo+hi)/2;
        int lastCowPlacedPos=arr[0];
        int cowPlaced=1;
        for(int i=1;i<n;i++){
            if(arr[i]-lastCowPlacedPos>=mid){
                cowPlaced++;
                lastCowPlacedPos=arr[i];
            }
            if(cowPlaced==c) break;
        }
        if(c==cowPlaced) lo=mid+1;
        else hi=mid-1;
    }
    return hi;
}
void solve(){
    int tc;
    cin>>tc;
    for(int i=0;i<tc;i++){
        cout<<agressiveCows()<<endl;
    }
}
int main(int argc, char const *argv[]) {
    fio();
    solve();
    return 0;
}

```

### Code partial 

```cpp
class Solution {
public:
    int aggressiveCows(vector<int> &arr, int k) {
        int n=arr.size();
        sort(arr.begin(),arr.end());
    int lo=0,hi=arr[n-1]-arr[0];
    while(lo<=hi){
        int mid=(lo+hi)/2;
        int lastCowPlacedPos=arr[0];
        int cowPlaced=1;
        for(int i=1;i<n;i++){
            if(arr[i]-lastCowPlacedPos>=mid){
                cowPlaced++;
                lastCowPlacedPos=arr[i];
            }
            if(cowPlaced==k) break;
        }
        if(k==cowPlaced) lo=mid+1;
        else hi=mid-1;
    }
    return hi;
    }
};
```

### Why do we always place the first cow at `arr[0]`? Why not `arr[1]` or `arr[2]`?

Because if **any** placement works for distance `d`, then a placement starting at `arr[0]` also works. So checking `arr[0]` alone is enough.

**Proof (exchange argument), on the sorted array:**

1. Suppose a valid placement starts at `arr[i]` with `i > 0`, so the cows are at `p1 = arr[i] < p2 < ... < pc` and every gap is `>= d`.
2. Move **only** the first cow from `arr[i]` to `arr[0]`. That stall is free, because `arr[i]` was the leftmost cow.
3. The first gap changes from `p2 - arr[i]` to `p2 - arr[0]`. Since `arr[0] <= arr[i]`, this gap **grows or stays the same**.
4. All other gaps are untouched, and there is no cow on the left that could get too close.
5. So the new placement is also valid, and it starts at `arr[0]`.

Read in reverse: **if `arr[0]` fails, every other start fails too.** Starting at `arr[1]` or `arr[2]` may work for some `d`, but it can never succeed where `arr[0]` fails, and it can fail where `arr[0]` succeeds.

Example: `stalls = [1, 2, 4, 8, 9]`, `cows = 3`, `d = 3`

| First cow at | Cows placed greedily | Count | Can we place 3? |
|---|---|---|---|
| `arr[0] = 1` | `1, 4, 8` | 3 | Yes |
| `arr[1] = 2` | `2, 8` | 2 | No |
| `arr[2] = 4` | `4, 8` | 2 | No |

![Why the first cow is placed at arr[0]](./svg_09a_aggressive_cows_why_arr0.svg)

## Follow-up: What if the stalls are in a circle?

The barn is now a circle of circumference `L`. Stalls are at distinct positions `0 <= arr[i] < L`, and the distance between two stalls is the **shorter** way around:

$$dist(a, b) = \min(|a-b|,\ L-|a-b|)$$

Place `c` cows (`2 <= c <= n`) so that the minimum distance between any two cows is as large as possible.

**Example:** `arr = [0, 1, 5, 9]`, `L = 12`, `c = 3` → **Output:** `4` (cows at `1, 5, 9`, gaps `4, 4, 4`)

> We need `L`. The stall positions alone do not tell us how far the last stall is from the first one.

### What breaks?

There is one extra gap, the **wrap gap** from the last cow back to the first:

$$wrap = first + L - last$$

In the linear proof, sliding the first cow left was free. In a circle, it **shrinks the wrap gap**, so the proof breaks and `arr[0]` is no longer always safe.

For `d = 4` in the example:

- Start at `0`: cows `0, 5, 9`, wrap gap `0 + 12 - 9 = 3 < 4` → fails
- Start at `1`: cows `1, 5, 9`, wrap gap `1 + 12 - 9 = 4 >= 4` → works

![Circular stalls and the wrap gap](./svg_09b_aggressive_cows_circular_wrap.svg)

### Approach

1. Sort the stalls and **binary search on `d`**. If `d` is possible, every smaller `d` is too.
2. The `c` gaps around the circle add up to `L`, so the smallest is at most `L / c`. Search from `lo = 1` to `hi = L / c`.
3. For each `d`, **try every stall as the first cow**.
4. From a fixed start `s`, be greedy: always take the nearest next stall at distance `>= d`. The last cow then lands as early as possible, which leaves the **largest wrap gap** for that start.
5. The start works if all `c` cows are placed and `wrap >= d`.

Checking only neighbouring cows (including the wrap pair) is enough: both ways around between any two cows contain at least one full gap of `>= d`.

### Solution 1: Try every start (Java)

Treat `s` as the cow with the **smallest position**. Every placement has one, so scanning only to the right of `s` misses nothing.

```java
import java.util.*;

public class Main {

    static int circularCows(int[] arr, int L, int c) {
        Arrays.sort(arr);
        int lo = 1, hi = L / c;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (canPlace(arr, L, c, mid)) lo = mid + 1;
            else hi = mid - 1;
        }
        return hi;
    }

    static boolean canPlace(int[] arr, int L, int c, int d) {
        int n = arr.length;
        for (int s = 0; s < n; s++) {                // s = cow with the smallest position
            int first = arr[s], last = arr[s], placed = 1;
            for (int i = s + 1; i < n && placed < c; i++) {
                if (arr[i] - last >= d) {
                    placed++;
                    last = arr[i];
                }
            }
            if (placed < c) return false;            // later starts have even fewer stalls
            if ((long) first + L - last >= d) return true;   // wrap gap is fine
        }
        return false;
    }

    public static void main(String[] args) {
        System.out.println(circularCows(new int[]{0, 1, 5, 9}, 12, 3));      // 4
        System.out.println(circularCows(new int[]{1, 2, 4, 8, 9}, 10, 3));   // 3
    }
}
```

**Complexity:**

- **Time:** $O(n \log n + n^2 \log(L/c))$. Each `d` tries up to `n` starts, and each start scans up to `n` stalls.
- **Space:** $O(1)$ extra, apart from sorting.

### Line by line: `if ((long) first + L - last >= d) return true;`

When this line runs, all `c` cows are placed (otherwise `placed < c` would already have returned). The `for` loop guarantees these `c - 1` gaps are `>= d`:

```text
first -> second -> third -> ... -> last
```

Only **one gap is still unchecked**: from the last cow around the circle to the first cow. This line checks it.

**Where does `first + L - last` come from?** Walk clockwise from `last` to `first`. Position `L` is the same point as position `0`, so the walk has two parts:

| Part | Formula | Value (`first = 1`, `last = 9`, `L = 12`) |
|---|---|---|
| From `last` to the end of the circle | `L - last` | `12 - 9 = 3` |
| From `0` to `first` | `first - 0` | `1` |
| **Total wrap gap** | `(L - last) + first` = `first + L - last` | `3 + 1 = 4` |

Another way to see it: after one full round, the first cow appears again at `first + L`. The wrap gap is then a normal subtraction, `(first + L) - last = 13 - 9 = 4`.

![Meaning of first + L - last](./svg_09d_aggressive_cows_wrap_formula.svg)

**Why `>= d`?** The cows need a distance of **at least** `d`, so exactly `d` is allowed too. In the example, `4 >= 4` passes.

**Why `return true` immediately?** `canPlace` only asks whether **some** placement works. One valid start is enough.

**Why not `return false` when it fails?** A later `s` moves `first` right, which can make the wrap gap bigger. Here `s = 0` gives `3` (fails), but `s = 1` gives `4` (works).

![How the wrap gap check decides](./svg_09e_aggressive_cows_wrap_check.svg)

**Why `(long)`?** `first + L` is calculated first and can go past the `int` limit (`2,147,483,647`). Casting `first` makes the whole expression use `long`:

```text
first = 1,500,000,000   L = 2,100,000,000   last = 2,000,000,000

first + L as int   = -694,967,296      (overflow)
first + L as long  = 3,600,000,000     (correct)
minus last         = 1,600,000,000     (the real wrap gap)
```

Strictly, Java would still reach the right final answer with `int` here: the overflow cancels out when `last` is subtracted, because the real wrap gap fits in an `int`. The cast keeps the intermediate value correct, so we do not depend on that. `L - last + first >= d` also works without a cast, since it never goes above `L`.

### Solution 2: Optimal, with unrolling and binary lifting (Java)

For large `n`, rescanning from every start is too slow. Jump instead of scanning:

1. **Unroll the circle:** `ext = arr` followed by `arr + L`. Walking around the circle becomes walking right in `ext`.
2. Use two pointers to build `next[i]` (called `jump` in the code), the first index `j` with `ext[j] - ext[i] >= d`. If there is none, use the sentinel `2n`.
3. From each start `s` we need exactly `c - 1` jumps. **Binary lifting** does them in $O(\log c)$ by doubling the jump table.
4. Start `s` works if the last cow satisfies `ext[last] - ext[s] <= L - d`. This is the same as `wrap >= d`.

```java
import java.util.*;

public class Main {

    static int circularCows(int[] arr, int L, int c) {
        Arrays.sort(arr);
        int n = arr.length;
        long[] ext = new long[2 * n];
        for (int i = 0; i < n; i++) {
            ext[i] = arr[i];
            ext[i + n] = (long) arr[i] + L;
        }
        int lo = 1, hi = L / c;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (canPlace(ext, n, L, c, mid)) lo = mid + 1;
            else hi = mid - 1;
        }
        return hi;
    }

    static boolean canPlace(long[] ext, int n, int L, int c, int d) {
        int m = 2 * n;                               // index m = "no stall" sentinel
        int[] jump = new int[m + 1];
        int j = 0;
        for (int i = 0; i < m; i++) {
            while (j < m && ext[j] - ext[i] < d) j++;
            jump[i] = j;
        }
        jump[m] = m;

        int[] pos = new int[n];                      // pos[s] = current cow for start s
        for (int s = 0; s < n; s++) pos[s] = s;

        int k = c - 1;                               // jumps still needed
        while (k > 0) {
            if ((k & 1) == 1) {
                for (int s = 0; s < n; s++) pos[s] = jump[pos[s]];
            }
            k >>= 1;
            if (k > 0) {                             // double the jump length
                int[] twice = new int[m + 1];
                for (int i = 0; i <= m; i++) twice[i] = jump[jump[i]];
                jump = twice;
            }
        }

        for (int s = 0; s < n; s++) {
            if (pos[s] < m && ext[pos[s]] - ext[s] <= L - d) return true;
        }
        return false;
    }

    public static void main(String[] args) {
        System.out.println(circularCows(new int[]{0, 1, 5, 9}, 12, 3));      // 4
        System.out.println(circularCows(new int[]{1, 2, 4, 8, 9}, 10, 3));   // 3
    }
}
```

### Dry Run

`arr = [0, 1, 5, 9]`, `L = 12`, `c = 3`, so `lo = 1`, `hi = 12 / 3 = 4`

`lo = 5 > hi = 4`, so the loop stops and the answer is `hi = 4`.

**Solution 2 at `d = 4`:** `c - 1 = 2` jumps are needed from each start.

![Circular aggressive cows dry run](./svg_09c_aggressive_cows_circular_dryrun.svg)

### Complexity Analysis (Solution 2)

- **Time:** $O(n \log n + n \log c \cdot \log(L/c))$
- **Space:** $O(n)$

### Linear vs Circular

| | Linear | Circular |
|---|---|---|
| Upper bound `hi` | `arr[n-1] - arr[0]` | `L / c` |
| Number of gaps | `c - 1` | `c` (one extra wrap gap) |
| Which start? | Only `arr[0]` | Every stall |
| Final check | `placed == c` | `placed == c` **and** `wrap >= d` |

# Q10 2485. Find the Pivot Integer

**Difficulty:** Easy
**Topics:** Math, Prefix Sum

Link-->https://leetcode.com/problems/find-the-pivot-integer/description/

---

### Problem Description

Given a positive integer `n`, find the pivot integer `x` such that:

- The sum of all elements between `1` and `x` inclusively equals the sum of all elements between `x` and `n` inclusively.

Return the pivot integer `x`. If no such integer exists, return `-1`. It is guaranteed that there will be at most one pivot index for the given input.

---

### Examples

**Example 1:**

**Input:** `n = 8`
**Output:** `6`
**Explanation:** `6` is the pivot integer since: `1 + 2 + 3 + 4 + 5 + 6 = 6 + 7 + 8 = 21`.

**Example 2:**

**Input:** `n = 1`
**Output:** `1`
**Explanation:** `1` is the pivot integer since: `1 = 1`.

**Example 3:**

**Input:** `n = 4`
**Output:** `-1`
**Explanation:** It can be proved that no such integer exist.

---

### Constraints

- `1 <= n <= 1000`


```cpp

class Solution {
    public int pivotInteger(int n) {
        int s=(n*(n+1))/2;
        int lo=1;
        int hi=n;
        while(lo<=hi){
            int x=(lo+hi)/2;
            int s1=(x*(x+1))/2;
            int s2=s-s1+x;
            if(s1==s2) return x;
            else if(s1<s2) lo=x+1;
            else hi=x-1;
        }
        return -1;
        
    }
}
```

# Q11 book allocation problem 


Given an array nums of n integers, where nums[i] represents the number of pages in the i-th book, and an integer m representing the number of students, allocate all the books to the students so that each student gets at least one book, each book is allocated to only one student, and the allocation is contiguous.



Allocate the books to m students in such a way that the maximum number of pages assigned to a student is minimized. If the allocation of books is not possible, return -1.


Example 1

Input: nums = [12, 34, 67, 90], m=2

Output: 113

Explanation: The allocation of books will be 12, 34, 67 | 90. One student will get the first 3 books and the other will get the last one.

Example 2

Input: nums = [25, 46, 28, 49, 24], m=4

Output: 71

Explanation: The allocation of books will be 25, 46 | 28 | 49 | 24.


```cpp

class Solution {
    bool booksallocatedTomStudents(vector<int> &arr, int m,long long k){
        int student=1;
        int i=0;
        long long sum=0;
        while(i<arr.size()){
            sum+=arr[i];
            if(sum>k) {
                student++;
                sum=arr[i];
            }
            i++;
        }
        return student<=m;
    } 
public:
    int findPages(vector<int> &arr, int m)  {
        long long si=*max_element(arr.begin(),arr.end());
        //si is max element as if we take min element it will not satisfy to give that min 
        //element to all m students
        long long ei=accumulate(arr.begin(),arr.end(),0);
        if(m==1) return ei;
        if (m > arr.size()) return -1;//edge case
        while(si<=ei){
            long long mid=(si+ei)/2;
            if(booksallocatedTomStudents(arr,m,mid)) {
                ei=mid-1;
            }
            else si=mid+1;
        }
        return si;
    }
};
```

If we able to fill for less than m students we need less values

![alt text](Scanned_20251221-1646.jpg)

the template `while(lo <= hi)` is the **Standard Industry Choice** for "Binary Search on Answer" problems (like *Koko Eating Bananas*, *Aggressive Cows*, *Book Allocation*, etc.).

Here is why it works so perfectly for this specific type of problem.

---

### 1. The "False-True" Structure
Binary Search on Answer problems always have a **Monotonic** search space. For "Minimum" problems (like Koko), the possible answers usually look like this:

| Value | Too Slow | Too Slow | Too Slow | **Valid** | Valid | Valid |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Logic** | False | False | False | **True** | True | True |

We want to find the **First True**.

---

### 2. How the Template Automatically Finds the Boundary
When you use `lo = mid + 1` and `hi = mid - 1`, the pointers act like magnets with opposite polarities:
* **`lo` hates False:** Whenever it sees **False** (logic invalid), it runs away to the right (`lo = mid + 1`).
* **`hi` hates True:** Whenever it sees **True** (logic valid), it runs away to the left (`hi = mid - 1`).

---

### 3. The "Cross" (The Magic Moment)
Because of this behavior, when the loop ends (`lo > hi`), the pointers will always land on opposite sides of the boundary line.

```text
Values:  [False, False, False] | [True,  True,  True]
Index:     2      3      4     |   5      6      7
                         ^         ^
                        hi        lo
```                        

* **`hi` (Index 4):** Points to the **Last False** (Largest value that doesn't work).
* **`lo` (Index 5):** Points to the **First True** (Smallest value that works).

---

### 4. Cheat Sheet for Return Values
This template is powerful because the return value changes based on what you are looking for. You don't even need an `ans` variable if you memorize this:

| Problem Type | Goal | Example | Return |
| :--- | :--- | :--- | :--- |
| **Minimization** | Find smallest valid $x$ | Koko Eating Bananas | `return lo;` |
| **Maximization** | Find largest valid $x$ | Maximize Sweetness | `return hi;` |

---

### Summary
* **Can you use it?** Yes.
* **Is it good?** It is the best.
* **Why?** Because `lo` and `hi` naturally separate the "Valid" world from the "Invalid" world. You just pick the pointer that is standing in the "Valid" world.

# Q6  Split Array - Largest Sum
 or Painter's Partition
 or Book Allocation Exactly same code
### Problem Statement
Given an integer array `a` of size `n` and an integer `k`, split the array `a` into `k` non-empty subarrays such that the largest sum of any subarray is **minimized**. Your task is to return the minimized largest sum of the split.

A **subarray** is a contiguous part of the array.

---

### Examples

#### Example 1:
**Input:** `n = 5`, `a = [1, 2, 3, 4, 5]`, `k = 3`  
**Output:** `6`  
**Explanation:** There are many ways to split the array into 3 consecutive subarrays. The best way is to split it into `[1, 2, 3]`, `[4]`, and `[5]`. The sums are 6, 4, and 5. The largest among them is 6. Any other way to split will result in a larger "maximum sum."

#### Example 2:
**Input:** `n = 3`, `a = [3, 5, 1]`, `k = 3`  
**Output:** `5`  
**Explanation:** Since `k` is equal to the number of elements, each element must be its own subarray: `[3]`, `[5]`, and `[1]`. The largest sum among these is 5.

---

### Constraints
* `1 ≤ n ≤ 10^4`
* `1 ≤ k ≤ n`
* `1 ≤ a[i] ≤ 10^4`

---
![alt text](Scanned_20260302-0113-01.jpg) 
![alt text](Scanned_20260302-0113-02.jpg)
```cpp
class Solution {
    bool booksallocatedTomStudents(vector<int> &arr, int m, long long k) {
        int student = 1;
        int i = 0;
        long long sum = 0;
        while (i < arr.size()) {
            sum += arr[i];
            if (sum > k) {
                student++;
                sum = arr[i];
            }
            i++;
        }
        return student <= m;
    }

   public:
    int largestSubarraySumMinimized(vector<int> &arr, int m) {
        long long si = *max_element(arr.begin(), arr.end());
        long long ei = accumulate(arr.begin(), arr.end(), 0);
        if (m == 1) return ei;
        if (m > arr.size()) return -1;  // edge case
        while (si <= ei) {
            long long mid = (si + ei) / 2;
            if (booksallocatedTomStudents(arr, m, mid)) {
                ei = mid - 1;
            } else
                si = mid + 1;
        }
        return si;
    }
};
```

---

### Complexity Analysis
* **Time Complexity:** `O(N * log(Sum(a) - Max(a)))`  
    * Where `N` is the number of elements in the array.
    * The binary search runs `log(range)` times, and for each step, we traverse the array once (`O(N)`).
* **Space Complexity:** `O(1)`  
    * No extra data structures are used.