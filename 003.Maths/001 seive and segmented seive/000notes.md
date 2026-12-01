# Sieve and Segmented Sieve

| # | Question | Time | Space |
|---|---|---|---|
| Q1 | Print all primes till N | `O(N log log N)` | `O(N)` |
| Q2 | TDPRIMES, printing some primes (SPOJ) | `O(N log log N)` | `O(N)` |
| Q3 | Count primes in range L to R | `O(MAX log log MAX + Q)` | `O(MAX)` |
| Q4 | Bitset sieve and bitset operations | `O(N log log N)` | `N` bits |
| Q5 | Segmented sieve (primes from L to R, big R) | `O(sqrt(R) log log R + (R - L + 1) log log R)` | `O(sqrt(R) + (R - L + 1))` |
| Q6 | Prime factorisation of many numbers (spf) | `O(MAX log log MAX + Q log N)` | `O(MAX)` |
| Q7 | Total number of divisors | `O(log N)` per number | `O(1)` extra |

---

# Q1. Print all Primes till N

## Question

Given a number `n`, print (return) all the prime numbers from `2` to `n`. A prime number has exactly two divisors: `1` and itself.

```text
Input:  n = 30     Output: 2 3 5 7 11 13 17 19 23 29
Input:  n = 10     Output: 2 3 5 7
Input:  n = 1      Output: (nothing)
```

## Approach 1: Brute force

Check every number separately.

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
private:
    bool isPrime(int n) {
        int count = 0;
      
        for(int i = 1; i <= sqrt(n); ++i) {
            if(n % i == 0) {

                count = count + 1;
                if(n / i != i) {
                    count = count + 1;
                }
            }
        }

        if(count == 2) return true;

        return false;
    }
    
public:
    vector<int> primeTillN(int n){
        vector<int> primes;
        for (int i = 2; i <= n; i++) {
            if (isPrime(i)){
                primes.push_back(i);
            }
        }
        return primes;
    }
};


```

### Dry Runs

**1. isPrime(36)**

![isprime 36](svgs/01a_isprime_36.svg)

**2. isPrime(37)**

![isprime 37](svgs/01a_isprime_37.svg)

**3. isPrime(24)**

![isprime 24](svgs/01a_isprime_24.svg)

**4. All numbers till 30**

![brute all](svgs/01b_brute_all.svg)

**Time: `O(N * sqrt(N))`. Space: `O(1)`**, apart from the answer.

## Approach 2: Sieve of Eratosthenes

### Explanation

![sieve idea](svgs/01c_sieve_idea.svg)

### Why is `sqrt(n)` enough?

![why sqrt](svgs/01d_why_sqrt.svg)

### Why start from `p * p`?

![why p square](svgs/01e_why_p_square.svg)

> "We start the inner loop at $i^2$ because any multiple $k \times i$ (where $k < i$) would have already been marked by the prime factors of $k$. This avoids redundant work and allows us to handle large constraints like $10^6$ in near-linear time."

### Code

```cpp

class Solution{
    public:
vector<int> primeTillN(int n) {
    vector<bool> isPrime(n + 1, true); 
    isPrime[0] = isPrime[1] = false;

    // Phase 1: Marking
    for(long long i = 2; i * i <= n; i++) {
        if(isPrime[i]) {
            for(long long val = i * i; val <= n; val += i) {
                isPrime[val] = false;
            }
        }
    } 

    // Phase 2: Collecting ALL primes up to n
    vector<int> ans;
    for(int i = 2; i <= n; i++) {
        if(isPrime[i]) ans.push_back(i);
    }
    return ans;
}
};

```

The same thing as a complete program:

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> sieve(int n) {
    vector<bool> isPrime(n + 1, true);  // assume all prime initially
    isPrime[0] = isPrime[1] = false;    // 0 and 1 are not prime by definition

    for (int p = 2; p * p <= n; p++) {  // only go up to √n
        if (isPrime[p]) {               // if p is still marked prime
            // start from p*p — everything below already crossed by smaller primes
            for (int m = p * p; m <= n; m += p) {
                isPrime[m] = false;     // mark multiples as composite
            }
        }
    }

    vector<int> primes;
    for (int i = 2; i <= n; i++)
        if (isPrime[i]) primes.push_back(i);

    return primes;
}

int main() {
    auto primes = sieve(30);
    for (int p : primes) cout << p << " ";
    // Output: 2 3 5 7 11 13 17 19 23 29
}
```

### Dry Runs

**1. n = 30**

![sieve 30](svgs/01f_sieve_30.svg)

**2. n = 50**

![sieve 50](svgs/01f_sieve_50.svg)

**3. n = 100**

![sieve 100](svgs/01f_sieve_100.svg)

**4. n = 120**

![sieve 120](svgs/01f_sieve_120.svg)

## Approach 3: Collect while marking (optimal)

When we reach a number that nobody has crossed, it is prime, so push it at once. A second pass is not needed.

### Code

```cpp
class Solution {
public:
    vector<int> primeTillN(int n) {
        vector<bool> isPrime(n+1, true); 
        vector<int> ans;
        for(long long i=2; i <= n; i++) {
            if(isPrime[i]) {
                ans.push_back(i);
                for(long long val = i*i; val <= n; val += i) {
                    isPrime[val] = false;
                }
            }
        }  
        return ans;
    }
};

```

### Dry Runs

**1. n = 30**

![merged 30](svgs/01g_merged_30.svg)

**2. n = 50**

![merged 50](svgs/01g_merged_50.svg)

## Corner Cases and Edge Cases

**1. n = 1: no prime**

![edge n1](svgs/01h_edge_n1.svg)

**2. n = 2: the smallest prime, and the only even prime**

![edge n2](svgs/01h_edge_n2.svg)

**3. n = 3: the marking loop does not run at all**

![edge n3](svgs/01h_edge_n3.svg)

**4. n is a perfect square: use <= and not <**

![edge perfect square](svgs/01h_edge_perfect_square.svg)

**5. isPrime(1): it has only one divisor**

![isprime 1](svgs/01a_isprime_1.svg)

**6. n = 0:** the array has size `1`, so `isPrime[1]` is outside the array. Return early when `n < 2`.

**7. Overflow of `i * i`:** in approach 3, `i` goes till `n`, so `i * i` needs `long long`. Approach 2 uses `long long` too.

## Complexity

![why nloglogn](svgs/01i_why_nloglogn.svg)

> "The Sieve of Eratosthenes is $O(N \log \log N)$ because the inner loop runs $N/p$ times only for prime values of $p$. The sum of the reciprocals of primes converges to $\log \log N$, making this algorithm highly efficient for large constraints like $10^6$."

| Approach | Time | Space |
|---|---|---|
| Brute force | `O(N * sqrt(N))` | `O(1)` |
| Sieve, two phases | `O(N log log N)` | `O(N)` |
| Sieve, collect while marking | `O(N log log N)`, one pass less | `O(N)` |

---

# Q2. TDPRIMES, Printing Some Primes (SPOJ)

Link--> https://www.spoj.com/problems/TDPRIMES/

## Question

Write all primes less than `10^8`. To make the output smaller, write only the 1st, 101st, 201st, ... (1st mod 100) prime. There is no input.

```text
Output:
2
547
1229
...
99995257
99996931
99998953
```

## Explanation

Run a sieve till `10^8`, count the primes, and print when `cnt % 100 == 1`. The animations use a smaller step, so that it can be seen.

## Code

```cpp
//https://www.spoj.com/problems/TDPRIMES/
#include<bits/stdc++.h>
using namespace std;
int size=(int)1e8;
bool seive[(int)1e8];
void fio()
{
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    #ifndef ONLINE_JUDGE
        freopen("input.txt", "r", stdin);
        freopen("output.txt", "w", stdout);
    #endif
}
void seiveSol(){
   memset(seive,true,size);
    seive[0]=seive[1]=false;
    for(int i=2;i*i<=size;i++){
        if(seive[i]==true){
            for(int j=i*i;j<size;j+=i){
                seive[j]=false;
            }
        }
    }
    vector<int>prime;
    int cnt=1;
    for(int i=2;i<size;i++){
        if(seive[i]==true) {
            if(cnt%100==1){
                cout<<i<<endl;
            }
            cnt++;
        }
    }
}

int main(int argc, char const *argv[]) {
    fio();
    seiveSol();
    return 0;
}


```

## Dry Runs

**1. Every 10th prime till 100**

![print every 10](svgs/02a_print_every_10.svg)

**2. Every 5th prime till 60**

![print every 5](svgs/02b_print_every_5.svg)

**3. Every 3rd prime till 40**

![print every 3](svgs/02c_print_every_3.svg)

## Corner Cases and Edge Cases

**1. Fewer primes than the step: only the first is printed**

![edge first only](svgs/02d_edge_first_only.svg)

**2. The limit is not included:** "less than `10^8`", so the loops use `< size`.

**3. Memory:** `bool` of size `10^8` takes about `100 MB`. It must be global, not inside a function. A bitset (Q4) needs only `12.5 MB`.

## Complexity

- **Time: `O(N log log N)`**, where `N = 10^8`. Printing is one extra `O(N)` pass.
- **Space: `O(N)`**, about `100 MB`.

---

# Q3. Count Primes in Range L to R

## Question

You are given a 2D array `queries`. Each `queries[i] = [L, R]` is a range (both ends included). Return an array with the **count of primes** in each range.

```text
Input:  queries = [[2,5],[4,7]]     Output: [3,2]
Input:  queries = [[1,7],[3,7]]     Output: [4,3]
```

**Constraints:** `1 <= n <= 10^5`, `1 <= L <= R <= 10^6`.

## Explanation

Run the sieve once, then make **prefix sums**: `prefix[i]` = number of primes from `0` to `i`.

```text
answer = prefix[R] - prefix[L - 1]
```

![prefix build](svgs/03a_prefix_build.svg)

## Code

```cpp

class Solution{
     vector<int>isPrime;
    void primeTillN() {
        isPrime[0]=isPrime[1]=0;
        for(long long i=2; i*i < 100001; i++) {
            if(isPrime[i]==1) {
                for(int val = i*i; val < 100001; val += i) {
                    isPrime[val] = 0;
                }
            }
        }  

    }
    void prefixSum(){
        for(int i=1;i<100001;i++){
            isPrime[i]+=isPrime[i-1];
        }
    }
    public:
        vector<int> primesInRange(vector<vector<int>>& queries){
            isPrime.resize(100001, 1); 
            primeTillN();
            prefixSum();
            vector<int> ans;
            for( auto q:queries){
                int l=q[0];
                int r=q[1];
                if (l == 0) ans.push_back(isPrime[r]);
                else ans.push_back(isPrime[r] - isPrime[l - 1]);
            }
            return ans;
        }
};
```

> **Careful:** the code makes the table till `100000`, but the question allows `R` up to `10^6`. For a bigger `R` it reads outside the array. The limit `100001` should be `1000001`.

## Dry Runs

**1. [[2,5], [4,7]]**

![queries1](svgs/03b_queries1.svg)

**2. [[1,7], [3,7]]**

![queries2](svgs/03c_queries2.svg)

**3. [[10,20], [5,19], [14,16]]**

![queries3](svgs/03d_queries3.svg)

**4. [[1,25], [11,23], [17,19]]**

![queries4](svgs/03e_queries4.svg)

## Corner Cases and Edge Cases

**1. [1,1], one prime only, no prime in the range**

![edges](svgs/03f_edges.svg)

**2. `L = 0`:** `prefix[-1]` does not exist, so it is handled separately. With `L = 1`, `prefix[0] = 0` works normally.

## Complexity

- **Time: `O(MAX log log MAX + Q)`.** The sieve and prefix sums are made once, and each query is `O(1)`.
- **Space: `O(MAX)`.** `MAX` should be `10^6`.

---

# Q4. Bitset Sieve and Bitset Operations

## Question

Find all primes till `10^6` using as little memory as possible. Also learn the operations of `std::bitset`.

## Explanation

![bitset memory](svgs/04a_bitset_memory.svg)

## Code: sieve using bitset

```cpp
#include <iostream>
#include <bitset>
#include <vector>

using namespace std;

// Bitset must have a size known at compile time
const int MAX_N = 1000000; 
bitset<MAX_N + 1> isPrime; 

void sieveByBitset() {
    // 1. Initialize: bitset starts with all 0s. 
    // We'll treat 1 as Prime and 0 as Not Prime.
    isPrime.set(); // Sets all bits to 1
    
    isPrime[0] = isPrime[1] = 0; // 0 and 1 are not prime

    for (long long i = 2; i * i <= MAX_N; i++) {
        if (isPrime.test(i)) { // Equivalent to isPrime[i] == 1
            for (long long val = i * i; val <= MAX_N; val += i) {
                isPrime.reset(val); // Sets bit to 0 (Not Prime)
            }
        }
    }
}

int main() {
    sieveByBitset();
    cout << "Is 7 prime? " << isPrime[7] << endl;
    cout << "Is 10 prime? " << isPrime[10] << endl;
}
```

## Dry Runs

**1. n = 19**

![bitset sieve 19](svgs/04b_bitset_sieve_19.svg)

**2. n = 29**

![bitset sieve 29](svgs/04b_bitset_sieve_29.svg)

**3. n = 47**

![bitset sieve 47](svgs/04b_bitset_sieve_47.svg)

## Code: bitset operations

```cpp
#include <iostream>
#include <bitset>
#include <string>

using namespace std;

int main() {
    // 1. Initialization
    // Size must be a compile-time constant
    bitset<8> b1;               // [0,0,0,0,0,0,0,0] - initialized to 0s
    bitset<8> b2(42);           // [0,0,1,0,1,0,1,0] - from integer
    bitset<8> b3("1100");       // [0,0,0,0,1,1,0,0] - from string (starts from right)

    cout << "Initial b2 (42): " << b2 << endl;

    // 2. Individual Bit Manipulation
    b1[0] = 1;                  // Set bit at index 0 using array notation
    b1.set(1);                  // Set bit at index 1 to 1
    b1.set(2, 0);               // Set bit at index 2 to 0
    b1.reset(1);                // Reset bit at index 1 to 0
    b1.flip(7);                 // Toggle bit at index 7

    cout << "Modified b1: " << b1 << endl;

    // 3. Status Checks
    cout << "Is any bit set in b2? " << b2.any() << endl;
    cout << "Are all bits set in b2? " << b2.all() << endl;
    cout << "Are no bits set in b2? " << b2.none() << endl;
    cout << "How many bits are set? " << b2.count() << endl;
    cout << "Value of bit at index 3: " << b2.test(3) << endl; // Safe access with range check

    // 4. Bulk Operations
    b1.set();                   // Sets ALL bits to 1
    b1.reset();                 // Sets ALL bits to 0
    b1.flip();                  // Flips ALL bits

    // 5. Bitwise Operations (Works like integers)
    bitset<8> mask1("11110000");
    bitset<8> mask2("10101010");

    cout << "AND: " << (mask1 & mask2) << endl;
    cout << "OR:  " << (mask1 | mask2) << endl;
    cout << "XOR: " << (mask1 ^ mask2) << endl;
    cout << "NOT: " << (~mask1) << endl;
    cout << "Shift Left: " << (mask1 << 2) << endl;

    // 6. Conversion
    unsigned long ulongVal = b2.to_ulong();
    string strVal = b2.to_string();
    
    cout << "As Ulong: " << ulongVal << endl;
    cout << "As String: " << strVal << endl;

    // 7. Large Bitset Example (Global/Static Segment)
    static bitset<1000000> largeSieve; // 1 million bits
    largeSieve.set();
    cout << "Large Bitset size in bytes: " << sizeof(largeSieve) << " bytes" << endl;

    return 0;
}
```

## Dry Run of every operation

![bitset operations](svgs/04c_bitset_operations.svg)

## Bitset compared with others

###  Comparison Table

| Feature | `vector<int>` | `vector<bool>` | `std::bitset` |
| :--- | :--- | :--- | :--- |
| **Memory per element** | 32 bits (4 bytes) | ~1 bit (implementation dependent) | **Exactly 1 bit** |
| **Memory for $10^6$** | ~4,000 KB | ~125 KB | **~125 KB** |
| **Speed** | Standard | Slower (due to bit-packing) | **Fastest** |
| **Size flexibility** | Dynamic (Runtime) | Dynamic (Runtime) | **Static (Compile-time)** |

---

### Why use Bitset for "Primes in Range L to R"?

The problem has a limit of $10^6$.
* Using `int isPrime[1000001]` takes **4 MB**.
* Using `bitset<1000001>` takes **125 KB**.

In an interview, if you are asked to handle $10^7$ or $10^8$ range queries, a standard `int` array might hit **Memory Limit Exceeded (MLE)**, while a `bitset` will pass easily.

---

### Summary for an Interviewer

> "I used `std::bitset` to optimize the space complexity. Since we only need a true/false flag, a bitset allows us to store each flag in exactly 1 bit. This makes the sieve significantly more cache-friendly and reduces the memory footprint by 32x compared to a standard integer array."

### Memory Limits and Data Structure Selection

| Data Structure | Size (N) for 256MB Limit | Memory per Element |
| :--- | :--- | :--- |
| `vector<int>` | ~64 Million | 4 Bytes |
| `vector<long long>` | ~32 Million | 8 Bytes |
| `vector<bool>` | ~2 Billion | ~1 Bit |
| `std::bitset<N>` | ~2 Billion | **Exactly 1 Bit** |

---

### When to use `std::bitset`
1. **Size is Fixed:** Known at compile time (e.g., `const int MAX = 1e6`).
2. **Global Declaration:** Always declare large bitsets globally to avoid **Stack Overflow**.
3. **Speed:** Bitset is significantly faster for operations like counting set bits (`.count()`) or checking if any bits are set (`.any()`).
4. **Cache Efficiency:** Its compact nature makes it highly cache-friendly for algorithms like the Sieve.


### Key Constraints for `bitset` vs `vector`

* **Static vs. Dynamic Allocation:**
    * `bitset<1000000> b;` declared inside a function is stored on the **Stack**. Since the stack is usually limited (often 1MB to 8MB depending on the system), declaring a massive bitset locally will likely cause a **Stack Overflow**.
    * **The Fix:** Always declare large bitsets as **global variables** or use the `static` keyword. This moves the data to the **Data Segment**, which has a much larger capacity than the stack.

* **Runtime Input:**
    * A `std::bitset` requires its size to be a `constexpr` (known at compile time). If the size $N$ is provided by the user at runtime (e.g., `cin >> n;`), you **cannot** use `std::bitset`.
    * **The Fix:** In cases where the size is dynamic, you must use `vector<bool>` or `boost::dynamic_bitset`.

---

### Summary for an Interviewer

> "While `std::bitset` is highly efficient, it has two main constraints: it requires a compile-time constant for its size, and it is stack-allocated by default. To safely use a large bitset for a Sieve, I declare it globally to avoid stack overflow and ensure the size is predefined based on the problem's maximum constraints."

## Corner Cases and Edge Cases

1. **Size must be known at compile time.** `bitset<n>` with `n` from `cin` does not compile. Use `vector<bool>`.
2. **Declare big bitsets globally** (or `static`), otherwise the stack overflows.
3. **Index 0 is the rightmost bit** when it is printed.
4. **`test(i)` checks the index**, and throws `out_of_range`. `b[i]` does not check.

## Complexity

- **Time: `O(N log log N)`**, the same as the normal sieve.
- **Space: `N` bits** = `N / 8` bytes. For `10^6` it is about `125 KB`.

---

# Q5. Segmented Sieve (PRIME1, SPOJ)

Link--> https://www.spoj.com/problems/PRIME1/

## Question

You are given `t` test cases. In each, two numbers `m` and `n` are given. Print all prime numbers from `m` to `n` (both included). Print an empty line between the test cases.

```text
Input:          Output:
2               2
1 10            3
3 5             5
                7

                3
                5
```

**Constraints:** `t <= 10`, `1 <= m <= n <= 10^9`, `n - m <= 10^5`.

## Why not the normal sieve?

If you want to find primes up to $10^6$ (1 million), the standard Sieve is perfect. But what if you want primes up to $10^9$ or $10^{12}$?

1. The "Memory Wall" Problem

    - The standard Sieve requires a boolean array of size $N$.To find primes up to $10^9$, you need an array of size $10^9$.That’s roughly 1 GB of RAM just for one array.
    
    - If you go up to $10^{12}$, you’d need 1,000 GB (1 Terabyte) of RAM.Most computers (and competitive programming judges) will crash because they only give you about 256MB or 512MB of memory.
    
2. The "Cache Miss" Problem (Speed)

    - Even if you had enough RAM, the standard Sieve is slow on large numbers because it jumps all over the memory.To mark multiples of 2, you jump to index 2, 4, 6, 8...To mark multiples of 17, you jump to 17, 34, 51...
    
    - When the array is huge, the CPU has to keep fetching data from the slow RAM instead of its fast "Cache." This makes the program crawl.

3. The "Segmented" Solution: 

    The "Window" IntuitionInstead of making one massive $10^9$ array, the Segmented Sieve says: "Let's only look at a small window (segment) at a time."

## Explanation

![segmented idea](svgs/05a_segmented_idea.svg)

1. **Base primes:** normal sieve till `sqrt(R)`.
2. **Window:** an array of size `R - L + 1`, all `true`. The number `X` is at index `X - L`.
3. **Cross:** for each base prime `p`, start from `max(p * p, first multiple of p in the window)`.
4. **Special case:** if `L` is `1`, mark `1` as not prime.
5. **Collect:** if index `i` is still `true`, then `i + L` is prime.

### How to find the first multiple: the frog and the wall

```text
first = (L / p) * p;
if (first < L) first += p;
```

**L = 32, p = 5**

![first multiple 32 5](svgs/05b_first_multiple_32_5.svg)

**L = 35, p = 5 (L is already a multiple)**

![first multiple 35 5](svgs/05b_first_multiple_35_5.svg)

**L = 100, p = 7**

![first multiple 100 7](svgs/05b_first_multiple_100_7.svg)

### Why `max(p * p, firstMultiple)`?

**Small L: it saves the prime itself**

![prime itself trap](svgs/05c_prime_itself_trap.svg)

**Big L: the first multiple wins**

![deep window](svgs/05c_deep_window.svg)

## My version

```cpp

#include<bits/stdc++.h>
using namespace std;
int size=(int)1e5;
bool seive[(int)1e5];
void fio()
{
    ios_base::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    #ifndef ONLINE_JUDGE
        freopen("input.txt", "r", stdin);
        freopen("output.txt", "w", stdout);
    #endif
}
vector<int>prime;
void seiveSol(){
   memset(seive,true,size);
    seive[0]=seive[1]=false;
    for(int i=2;i*i<=size;i++){
        if(seive[i]==true){
            for(int j=i*i;j<size;j+=i){
                seive[j]=false;
            }
        }
    }

    for(int i=2;i<size;i++){
        if(seive[i]==true) {
           prime.push_back(i);
        }
    }
}
void segmentedSeive(int m,int n){
    bool dummy[n-m+1];
    memset(dummy,true,n-m+1);
    if(m==1) dummy[0]=false;
    for(auto pr:prime){
        int firstMultiple=(m/pr)*pr;
        if(firstMultiple<m) firstMultiple+=pr;
        firstMultiple=max(firstMultiple,pr*pr);
        if(firstMultiple>n) break;
        for(int i=firstMultiple;i<=n;i+=pr){
            if(dummy[i-m]==true) dummy[i-m]=false;
        }
    }
    for(int i=m;i<=n;i++){
        if(dummy[i-m]==true){
            cout<<i<<endl;
        }
    }
}
void solve(){
    int tc;
    cin>>tc;
    seiveSol();
    for(int t=0;t<tc;t++){
        int l,r;
        cin>>l>>r;
        segmentedSeive(l,r);
        cout<<endl;
    }
}

int main(int argc, char const *argv[]) {
    fio();
    solve();
    return 0;
}

```

### Careful: one more bug in this version

`if(firstMultiple>n) break;` stops **too early**. If one prime has no multiple in the window, bigger primes may still have one. For the window `25 25` it prints `25` as a prime (also `9 9` and `49 50`). It should stop only when `pr * pr > n`.

![my version bug](svgs/05f_my_version_bug.svg)

### Bugs 

### 1. The `firstMultiple` Logic Fix
Your current logic:
```cpp
firstMultiple = max(firstMultiple, pr * pr);
```
While pr * pr is a great optimization for the Simple Sieve, in the Segmented Sieve, it can cause an integer overflow if pr is around $10^6$ (because $10^6 \times 10^6 = 10^{12}$, which exceeds the capacity of a 32-bit int).

Better way:Only start at pr * pr if $pr \times pr \le n$. Otherwise, you might overflow or skip the range entirely. Also, ensure you use long long for all calculations involving numbers up to $10^{12}$ to avoid wrapping around.


2. Variable Length Arrays (VLA)
```C++
bool dummy[n - m + 1]; // Potential Stack Overflow
```

In C++, declaring a large array inside a function puts it on the Stack. The stack is a very limited memory region (usually 1MB to 8MB). If $n - m + 1$ is $10^6$, this takes significant space; if you have multiple recursive calls or even tighter limits, your program will crash.The Fix: Use vector<bool> dummy(n - m + 1, true);. This stores the data on the Heap, which is much larger and safer for arrays of this size.

### Why `vector<bool>` is safer than `bool dummy[N]`

1.  **Memory Location (Heap vs. Stack)**: 
    * Standard arrays are allocated on the **Stack**, which is very small (usually 1MB–8MB). Large sieves will cause a **Stack Overflow**.
    * `vector` data is stored on the **Heap**, which can handle hundreds of megabytes safely.

2.  **Bit-Packing Optimization**: 
    * C++ optimizes `vector<bool>` to use only **1 bit per element**. 
    * A standard `bool` array uses **8 bits (1 byte) per element**. 
    * This makes `vector<bool>` **8 times more memory-efficient**, allowing you to handle much larger ranges within the same memory limit.

3.  **Dynamic Sizing**: 
    * Standard C++ does not officially support Variable Length Arrays (VLAs) like `bool arr[n]`. Using them is "undefined behavior" in many compilers. 
    * `vector` is the official, safe way to handle arrays where the size is only known at runtime.

3. The memset Size Bug

```C++
memset(seive, true, size); 
```
memset works on bytes, not elements. It fills each byte of memory with the specified value. Since a bool in C++ is typically 1 byte, this happens to work in your specific case. However, if you ever changed seive to an int array (where an int is 4 bytes), memset would fill each individual byte of the integer, resulting in a corrupted value like 16843009 instead of 1.

Better way: Use fill(seive, seive + size, true); or seive.assign(size, true);. these are type-safe and work correctly regardless of the data type.

### Why `resize()` is not a substitute for `fill()` or `assign()`

* **The Problem:** `vector::resize(n, value)` only applies the `value` to **newly** added elements. If the vector is already size `n` or larger, the existing elements remain unchanged.
* **The Risk:** In a Sieve implementation used across multiple test cases, `resize()` will fail to reset previous "false" (not prime) entries back to "true".

**Correct Alternatives:**
1.  **`v.assign(size, true)`**: Resizes the vector AND sets every single element to `true`. This is the most robust method for vectors.
2.  **`fill(v.begin(), v.end(), true)`**: Leaves the size as is but overwrites every current element with `true`.
3.  **`v = vector<bool>(size, true)`**: Creates a brand new vector and replaces the old one (clean but slightly more overhead).

## Ai version

```cpp
#include <bits/stdc++.h>
using namespace std;

// Use long long for ranges up to 10^12
typedef long long ll;

const int MAX_SQRT = 100001; 
bool sieve[MAX_SQRT];
vector<int> primes;

void sieveSol() {
    fill(sieve, sieve + MAX_SQRT, true);
    sieve[0] = sieve[1] = false;
    for (ll i = 2; i * i < MAX_SQRT; i++) {
        if (sieve[i]) {
            for (ll j = i * i; j < MAX_SQRT; j += i)
                sieve[j] = false;
        }
    }
    for (int i = 2; i < MAX_SQRT; i++) {
        if (sieve[i]) primes.push_back(i);
    }
}

void segmentedSieve(ll m, ll n) {
    // Use vector to allocate on HEAP, not stack
    vector<bool> dummy(n - m + 1, true);
    
    if (m == 1) dummy[0] = false;

    for (int pr : primes) {
        // Optimization: if pr*pr > n, no more multiples to mark
        if ((ll)pr * pr > n) break;

        // Find first multiple of pr >= m
        ll firstMultiple = (m / pr) * pr;
        if (firstMultiple < m) firstMultiple += pr;

        // Ensure we don't mark the prime itself
        // (e.g., if m=2, pr=2, don't mark 2 as false)
        for (ll j = max((ll)pr * pr, firstMultiple); j <= n; j += pr) {
            dummy[j - m] = false;
        }
    }

    for (ll i = m; i <= n; i++) {
        if (dummy[i - m]) cout << i << "\n";
    }
}

void solve() {
    sieveSol(); // Precompute primes once
    int tc;
    if (!(cin >> tc)) return;
    while (tc--) {
        ll l, r;
        cin >> l >> r;
        segmentedSieve(l, r);
        if (tc > 0) cout << "\n";
    }
}

int main() {
    ios_base::sync_with_stdio(0); cin.tie(0);
    solve();
    return 0;
}
```

> **Limit of this version:** it has base primes only till `100000`, so it is correct only while `sqrt(R) <= 100000`, that is `R <= 10^10`. The comment says `10^12`, but for example `100003 * 100003 = 10000600009` is printed as a prime. For `10^12`, `MAX_SQRT` must be `1000001`.

## Dry Runs

**1. 32 to 50**

![segment 32 50](svgs/05d_segment_32_50.svg)

**2. 10 to 39**

![segment 10 39](svgs/05d_segment_10_39.svg)

**3. 100 to 149**

![segment 100 149](svgs/05d_segment_100_149.svg)

**4. 1000 to 1059**

![segment 1000 1059](svgs/05d_segment_1000_1059.svg)

## Corner Cases and Edge Cases

**1. The window starts at 1**

![edge from 1](svgs/05e_edge_from_1.svg)

**2. Only the number 1**

![edge 1 1](svgs/05e_edge_1_1.svg)

**3. Only the number 2**

![edge 2 2](svgs/05e_edge_2_2.svg)

**4. Only the square of a prime**

![edge square](svgs/05e_edge_square.svg)

**5. No prime in the window**

![edge no prime](svgs/05e_edge_no_prime.svg)

**6. Overflow:** `p * p` can pass the `int` limit, so use `long long`.

**7. Many test cases:** make the base primes only **once**, and a new window for each test case.

## Complexity

Let `D = R - L + 1` be the size of the window.

| | Normal sieve | Segmented sieve |
|---|---|---|
| Time for one range | `O(R log log R)` | `O(sqrt(R) log log R + D log log R)` |
| Time for all numbers till `R` | `O(R log log R)` | `O(R log log R)`, window by window |
| Space | `O(R)` | `O(sqrt(R) + D)` |
| Cache | jumps over a huge array | the window fits in the CPU cache |

For one range, every base prime till `sqrt(R)` is also tried once, which is already included above.

---

# Q6. Prime Factorisation of Numbers (Smallest Prime Factor)

## Question

Given an array `queries`, return the prime factors of each number in **non-descending** order. A prime appears as many times as it divides the number.

```text
Input:  queries = [12, 31, 48]     Output: [[2,2,3], [31], [2,2,2,2,3]]
Input:  queries = [100, 35]        Output: [[2,2,5,5], [5,7]]
```

**Constraints:** `1 <= queries.length <= 10^5`, `2 <= queries[i] <= 10^5`.

## Explanation

Trying all divisors till `sqrt(n)` for each query is about `316 * 10^5 = 3 * 10^7` steps. Instead, store the **smallest prime factor** (spf) of every number once, and then hop: `n = n / spf[n]`.

**Build the table, every step (n = 30)**

![build spf 30](svgs/06a_build_spf_30.svg)

**Build the table, prime by prime (n = 60)**

![build spf 60](svgs/06a_build_spf_60.svg)

## Code 1

```cpp
class Solution{
    vector<int> firstPrime;
    void seive() { 
        for(int i = 0; i <= 100000; i++) firstPrime[i] = i;
        for(long long i=2; i < 100001; i++) {
            if(firstPrime[i]==i) {
                for(long long val = i*i; val < 100001; val += i) {
                    if(firstPrime[val]==val){//as need to update only first prime
                        firstPrime[val]=i;
                    }
                }
            }
        }  
       
    }

    public:
        vector<vector<int>> primeFactors(vector<int>& queries){
            vector<vector<int>>res;
            firstPrime.assign(100001, 1);
            seive();
            for(int q:queries){
                vector<int>tres;
                int val=q;
                while(firstPrime[val]!=1){
                    tres.push_back(firstPrime[val]);
                    val=val/firstPrime[val];
                }
                res.push_back(tres);
            }
            return res;
        }
};
```

doing this `vector<int> firstPrime(100001, 1);` at global is wrong do not do this (inside a class, a member cannot be initialised with round brackets).

## Code 2 (interview version)

```cpp
#include <vector>
#include <algorithm>

using namespace std;

// Using a constant for the maximum limit as per constraints
const int MAXN = 100001;

class Solution {
    // Declaring SPF array and a flag to ensure sieve runs only once
    // We use a static vector or a global array to persist across test cases
    static int spf[MAXN];
    static bool isComputed;

    void sieve() {
        if (isComputed) return;

        // Step 1: Initialize every number as its own smallest prime factor
        for (int i = 1; i < MAXN; i++) {
            spf[i] = i;
        }

        // Step 2: Standard Sieve logic to fill SPF
        // We only need to go up to sqrt(MAXN) for the outer loop
        for (long long i = 2; i * i < MAXN; i++) {
            if (spf[i] == i) { // i is prime
                for (long long j = i * i; j < MAXN; j += i) {
                    // Update only if it's still pointing to itself
                    // This ensures we store the SMALLEST prime factor
                    if (spf[j] == j) {
                        spf[j] = (int)i;
                    }
                }
            }
        }
        isComputed = true;
    }

public:
    vector<vector<int>> primeFactors(vector<int>& queries) {
        // Precompute the DNA map once
        sieve();

        vector<vector<int>> result;
        result.reserve(queries.size()); // Optimization: Pre-allocate memory

        for (int n : queries) {
            vector<int> factors;
            
            // Step 3: Fast Factorization using SPF hops
            // Complexity: O(log N) per query
            while (n > 1) {
                factors.push_back(spf[n]);
                n /= spf[n];
            }
            
            result.push_back(factors);
        }

        return result;
    }
};

// Initialize static members
int Solution::spf[MAXN];
bool Solution::isComputed = false;
```

## Why This Code is "Optimal"

The Smallest Prime Factor (SPF) approach is considered the gold standard for handling multiple prime factorization queries. Here is the technical breakdown of why this specific implementation is optimal:

---

### 1. The `static` Sieve (Global Precomputation)
Platforms like **TUF+, LeetCode, or Codeforces** often run multiple test cases against the same class instance or create new instances for each test case.
* **The Logic**: By making `spf` and `isComputed` **static**, the $O(N \log \log N)$ work happens **exactly once** for the entire duration of the program.
* **The Impact**: Every subsequent query across different test cases starts with a fully populated "DNA Map," reducing the cost of all future factorizations to nearly zero.

### 2. Memory Pre-allocation with `reserve()`
When dealing with $10^5$ queries, the `vector<vector<int>>` would normally reallocate memory multiple times as it grows, which is a slow process involving copying existing data to new memory locations.
* **The Logic**: `result.reserve(queries.size())` tells the computer exactly how much space is needed upfront.
* **The Impact**: This prevents unnecessary memory reallocations and copies, significantly speeding up the execution time for large input sizes.

### 3. The `spf[j] == j` Check (Smallest Factor Guarantee)
This is known as the **"First Visit Rule."** * **The Logic**: In the sieve, we only update `spf[j]` if it is still pointing to itself. 
* **Example**: For the number $30$, the prime $2$ will hit it first and set `spf[30] = 2`. Later, when primes $3$ or $5$ visit $30$, the check `if (spf[j] == j)` will fail.
* **The Impact**: This ensures that we **always** store the smallest prime factor, which is required to extract factors in non-descending order efficiently.

### 4. $O(\log N)$ Query Time
Because the SPF array tells you exactly which prime to divide by next, you don't have to "search" for factors.
* **The Logic**: You "hop" from one factor to the next. Since any number $N$ can have at most $\log_2 N$ prime factors, the factorization is incredibly fast.
* **The Impact**: For $N = 10^5$, you find all factors in roughly **16 or 17 steps**, compared to **316 steps** in the $O(\sqrt{N})$ approach.

## Dry Runs

**1. [12, 31, 48]**

![factor 12 31 48](svgs/06b_factor_12_31_48.svg)

**2. [100, 35]**

![factor 100 35](svgs/06b_factor_100_35.svg)

**3. [360, 97, 210]**

![factor 360 97 210](svgs/06b_factor_360_97_210.svg)

**4. [99999, 1024]**

![factor 99999 1024](svgs/06b_factor_99999_1024.svg)

## Corner Cases and Edge Cases

**1. The smallest numbers**

![edge 2 3](svgs/06c_edge_2_3.svg)

**2. The most hops: a power of 2**

![edge power of two](svgs/06c_edge_power_of_two.svg)

**3. The square of a big prime: two hops**

![edge prime square](svgs/06c_edge_prime_square.svg)

**4. A big prime: only one hop**

![edge big prime](svgs/06c_edge_big_prime.svg)

**5. n = 1:** it has no prime factor, so the list is empty. Both loops stop at once.

## Complexity

| Part | Time | Space |
|---|---|---|
| Build the spf table | `O(MAX log log MAX)`, only once | `O(MAX)` |
| Each query | `O(log N)`, at most 16 hops for `N <= 10^5` | `O(log N)` for the answer |
| Total | `O(MAX log log MAX + Q log N)` | `O(MAX)`, apart from the answer |

---

# Q7. Total Number of Divisors

## Question

Using the spf table, find how many divisors a number `n` has.

```text
Input:  n = 12     Output: 6     (1, 2, 3, 4, 6, 12)
Input:  n = 97     Output: 2     (1, 97)
Input:  n = 1      Output: 1     (1)
```

## Explanation

If `n = p1^a * p2^b * p3^c`, then **number of divisors = `(a + 1)(b + 1)(c + 1)`**.

![why power plus one](svgs/07a_why_power_plus_one.svg)

## Code

```cpp
int countTotalDivisors(int n) {
    int totalDivisors = 1;

    while (n > 1) {
        int p = spf[n]; // Get smallest prime factor
        int count = 0;

        // "Exhaust" this prime to find its power
        while (n % p == 0) {
            count++;
            n /= p;
        }

        // Apply the (power + 1) formula
        totalDivisors *= (count + 1);
    }

    return totalDivisors;
}
```

## Dry Runs

**1. n = 12**

![nod 12](svgs/07b_nod_12.svg)

**2. n = 360**

![nod 360](svgs/07b_nod_360.svg)

**3. n = 2310 (all different primes)**

![nod 2310](svgs/07b_nod_2310.svg)

**4. n = 100 and 72**

![nod 100 72](svgs/07b_nod_100_72.svg)

## Corner Cases and Edge Cases

**1. n = 1: the loop does not run, answer 1**

![edge 1](svgs/07c_edge_1.svg)

**2. n is prime: answer 2**

![edge prime](svgs/07c_edge_prime.svg)

**3. n is a power of one prime: answer power + 1**

![edge power](svgs/07c_edge_power.svg)

**4. Perfect squares have an odd number of divisors:** all the powers are even, so every `(power + 1)` is odd.

## Complexity

- **Time: `O(log N)`** for each number. Each division at least halves `n`.
- **Space: `O(1)`** extra. The spf table, `O(MAX)`, is already made.
