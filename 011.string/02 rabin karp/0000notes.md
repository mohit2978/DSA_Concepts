# Rabin-Karp: find a pattern in a text

**Question.** Given a text `txt` and a pattern `pat` (lowercase letters), return every index in `txt` where `pat` starts. Overlapping matches count. The code below returns 0-based indexes.

**Example 1:** `txt = "abcdefgh"`, `pat = "cde"` → `[2]`

**Example 2:** `txt = "aabaacaadaabaaba"`, `pat = "aaba"` → `[0, 9, 12]`

**Example 3:** `txt = "aaaa"`, `pat = "aa"` → `[0, 1, 2]` (matches can overlap)

**Constraints (usual for this problem):**

- `1 <= pat.length <= txt.length <= 10^5`
- Both strings contain only lowercase English letters.

**Brute force** compares `pat` at every index, which takes O(n · m). Rabin-Karp gives each window a number (its hash) and compares numbers instead of strings. Moving the window one step updates that number in O(1).


### Rolling Hash Overview

A **Rolling Hash** is a hashing technique that allows you to calculate the hash of a "sliding window" (like a substring) in **$O(1)$ constant time** by using the hash of the previous window.

Without a rolling hash, if you wanted to hash every substring of length $L$ in a string of length $N$, it would take $O(N \times L)$. With a rolling hash, it takes only **$O(N)$**.

---

### 1. The "Physics" of the Math
Imagine a string as a number in a specific **base** (usually a prime number larger than the alphabet size, like 31 or 53).

To move the window from `abcd` to `bcde`:
1.  **Remove** the first character (`a`).
2.  **Shift** the remaining value (`bcd`) to the left (multiply by the base).
3.  **Add** the new character (`e`).

### 2. The Formula
To compute the hash $H$ of a string $S$ of length $n$:
$$H = (S[0] \cdot P^{n-1} + S[1] \cdot P^{n-2} + \dots + S[n-1] \cdot P^0) \pmod M$$

formula is your wish  

* $P$: A prime base (e.g., 31 for lowercase English).
* $M$: A large prime modulo (e.g., $10^9 + 7$) to prevent overflow and reduce collisions.

---

### 3. Why is it useful? (The Rabin-Karp Algorithm)
Rolling hashes are most famously used in the **Rabin-Karp** string matching algorithm. If you are looking for a pattern $P$ in a long text $T$:

1.  Calculate the hash of $P$.
2.  Slide a window across $T$, calculating the rolling hash of the current window.
3.  If the hashes match, you've likely found the pattern (you then do a quick character check to be 100% sure).

# Rabin Karp

```cpp
vector<int> search(string pat, string txt) {
    int n = pat.length(), m = txt.length();
    if (n > m) return {};

    long long p = 31, mod = 1e9 + 7;
    long long hashPat = 0, hashText = 0, h = 1;

    // Precompute h = p^(n-1) % mod
    for (int i = 0; i < n - 1; i++) h = (h * p) % mod;

    // Initial hashes
    for (int i = 0; i < n; i++) {
        hashPat = (p * hashPat + (pat[i] - 'a' + 1)) % mod;
        hashText = (p * hashText + (txt[i] - 'a' + 1)) % mod;
    }

    vector<int> ans;
    for (int i = 0; i <= m - n; i++) {
        if (hashPat == hashText) {
            if (txt.substr(i, n) == pat) ans.push_back(i);
        }

        if (i < m - n) {//i+n<m
            // Standard Rolling: Remove leading, shift, add trailing
            hashText = (p * (hashText - (txt[i] - 'a' + 1) * h) + (txt[i + n] - 'a' + 1)) % mod;
            if (hashText < 0) hashText += mod;
        }
    }
    return ans;
}

```


See this 

```cpp
    for (int i = 0; i < n; i++) {
        hashPat = (p * hashPat + (pat[i] - 'a' + 1)) % mod;
        hashText = (p * hashText + (txt[i] - 'a' + 1)) % mod;
    }
```

abc is string pattern 

hashpat=0 initial

so i=0 hahspat=0*p+a

i=1 hashpat= p*hashpat + b = p*a +b

i=2 hahspat= p* (p*a+b)+c= p*p*a +p*b +c

suppose text is defg so  hashText=p*p*d+p*e+f

now we want to remove d hashtext- p*p*d  so that p*p* d is in h 


The animation below runs the initial-hash loop on `"cde"` and shows where `h = p^(n-1)` comes from.

![How the hash is built](svgs/rk_build.svg)

### Verification: Your Derivation is Correct

You are absolutely correct. You have effectively derived the formula for `h` yourself. Your logic holds up perfectly.

#### 1. The Derivation
* **Observation:** You found that the leading term (the first character `d`) is multiplied by $p$ twice: $p^2 \cdot d$.
* **Action:** To remove `d`, you rightly identified that you need to subtract $d \times p^2$.
* **Conclusion:** This means your precomputed value `h` must be equal to $p^2$.

**General Rule:** For a pattern of length $m$, the leading character is always multiplied by $P^{m-1}$. Therefore:
$$h = P^{m-1}$$

---

#### 2. The Full "Rolling" Math (Example: "def" $\to$ "efg")

Let's trace the math of moving the window from **"def"** to **"efg"**.

**Step 1: Start (Window "def")**
$$H_{old} = d \cdot p^2 + e \cdot p + f$$

**Step 2: Remove Leading 'd'**
We subtract $(d \times h)$ where $h = p^2$.
$$Temp = H_{old} - (d \cdot p^2)$$
$$Temp = (d \cdot p^2 + e \cdot p + f) - (d \cdot p^2) = e \cdot p + f$$

**Step 3: Shift Left (Multiply by p)**
$$Temp \times p = (e \cdot p + f) \times p = e \cdot p^2 + f \cdot p$$
*(Notice how 'e' has now moved to the highest spot, $p^2$)*

**Step 4: Add New 'g'**
$$H_{new} = (e \cdot p^2 + f \cdot p) + g$$

**Result:**
$$H_{new} = e \cdot p^2 + f \cdot p + g$$
This matches the formula for **"efg"** perfectly.

---

#### 3. Summary
* **Pattern Length:** $m = 3$
* **Highest Power:** $p^{m-1} = p^2$
* **Value of `h`:** $p^2$


The same four steps, animated on place-value boxes (`"abc"` → `"bcd"`):

![One roll](svgs/rk_roll.svg)

### Dry run: "abcdefgh" vs "cde"

Each frame shows:

- the window (blue box);
- `i`, where the window starts;
- `i + n`, the letter coming in;
- the exact roll arithmetic from the code.

![Dry run abcdefgh](svgs/rk_dry.svg)

### Dry run on a long string: "aabaacaadaabaaba" vs "aaba"

- There are 13 windows and 3 matches (indexes 0, 9 and 12).
- The letters are compared only when the two hashes are equal, here 3 times.
- Every other window is rejected by one number comparison.

![Dry run long string](svgs/rk_long.svg)

### Why the letter check and `if (hashText < 0) hashText += mod` are needed

- **Collision.** `% mod` squeezes huge numbers into the range `0 .. mod-1`, so two different strings can end up with the same hash.
  - With `mod = 1e9+7` this is very rare, but it can happen.
  - That is why the code checks `txt.substr(i, n) == pat` before saving the index.
- **Negative hash.** `hashText - out · h` can go below 0.
  - In C++, `%` keeps the sign of the left side, so the result can be negative, for example `-7 % 13 = -7`.
  - Adding `mod` once brings it back into the range: `-7 + 13 = 6`.

The animation uses a tiny `mod = 13` so that both things happen in a short string:

- window `"dca"` at index 4 has the same hash (12) as `"abc"`, but the letters differ, so it is rejected;
- several rolls go negative and are fixed with `+ mod`;
- the real match is at index 6.

![Collision and negative hash](svgs/rk_collision.svg)

### Time and space

Here `m` = text length and `n` = pattern length, as in the code.

- **Time:**
  - O(n) to build `h` and the two first hashes.
  - O(m - n + 1) windows, each rolled and compared in O(1).
  - O(n) for the letter check, which runs only when the hashes are equal.
- **Average:** O(m + n).
- **Worst case:** O(m · n), when almost every window is checked letter by letter, e.g. `txt = "aaaa…a"`, `pat = "aaa"`, where every window really matches, or when there are many collisions.
- **Space:** O(1) extra (a few `long long` variables), plus the answer list. `txt.substr(i, n)` makes a temporary string of length n, only when the hashes match.

### Edge cases

![Edge cases](svgs/rkedge_cases.svg)


Rabin Karp and z are good !! Rabin karp use kro !!

Rabin karp and then z algo and avoid KMP!!as it is very complex!!