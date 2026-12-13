# DP Shorts and Reservoir Sampling

**DP questions**
1. LC 416 Partition Equal Subset Sum
2. Partition an Array into Two Subsets with Minimum Sum Difference
3. LC 334 Increasing Triplet Subsequence
4. LC 2111 Minimum Operations to Make the Array K-Increasing

**Reservoir sampling**

5. Random Element from a Stream, and LC 382 Linked List Random Node
6. LC 398 Random Pick Index
7. Reservoir Sampling with K Slots

---

# Q1. LC 416 — Partition Equal Subset Sum (Medium)

### Problem description

Given an integer array `nums`, return `true` if you can partition the array into two subsets such that the sum of the elements in both subsets is equal, or `false` otherwise.

### Constraints

- `1 <= nums.length <= 200`
- `1 <= nums[i] <= 100`

### Examples

- **Example 1:** `nums = [1,5,11,5]` → `true`. The array can be partitioned as `[1, 5, 5]` and `[11]`.
- **Example 2:** `nums = [1,2,3,5]` → `false`. The array cannot be partitioned into equal sum subsets.

![Partition equal subset sum: what it asks](svgs/ps_ask.svg)

### Java code

```java
class Solution {
    public boolean canPartition(int[] nums) {
        int sum = 0;
        for (int x : nums) sum += x;
        if (sum % 2 != 0) return false;
        int target = sum / 2;
        int n = nums.length;
        boolean[][] dp = new boolean[n + 1][target + 1];
        for (int i = 0; i <= n; i++) dp[i][0] = true;
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= target; j++) {
                dp[i][j] = dp[i - 1][j];
                if (nums[i - 1] <= j) {
                    dp[i][j] = dp[i][j] || dp[i - 1][j - nums[i - 1]];
                }
            }
        }
        return dp[n][target];
    }
}
```

### The logic

- Every element goes into set `S1` or set `S2`, and we want `sum(S1) == sum(S2)`.
- `sum(S1) + sum(S2) = total`, so `2 * sum(S1) = total`, which means `sum(S1) = total / 2`.
- So the problem is exactly **Subset Sum** with `target = total / 2`.
- **Odd total:** two equal whole numbers cannot add up to an odd number, so return `false` at once.
- `dp[i][j]` = can the first `i` numbers make the sum `j`? Either leave the number (`dp[i-1][j]`) or take it (`dp[i-1][j - nums[i-1]]`).

![The logic: subset sum with target = total / 2](svgs/ps_logic.svg)

### Dry run

![Partition equal subset sum dry run](svgs/ps_dry.svg)

### Time and space complexity

- **Time:** `O(n · target)`, where `target = total / 2`.
- **Space:** `O(n · target)` for the table.

![Partition equal subset sum edge cases](svgs/psedge_cases.svg)

### Pointer: more than two subsets

Dividing into **3 or more** equal subsets needs a different technique, such as backtracking or bitmask DP. The `total / 2` trick works only for two.

---

# Q2. Partition into Two Subsets with Minimum Sum Difference

### Problem description

Given an array `arr` of size `n`, partition it into two subsets `S1` and `S2` such that the absolute difference between their sums is minimum, and return that minimum difference.

### Constraints

- All elements are non-negative integers.
- The total sum must be small enough for a table of `n * total` cells.

### Examples

- **Example 1:** `arr = [1, 6, 11, 5]` → `1`. The subsets are `{1, 5, 6}` (sum 12) and `{11}` (sum 11).
- **Example 2:** `arr = [1, 4]` → `3`

![Minimum subset sum difference: what it asks](svgs/md_ask.svg)

### Java code

```java
class Solution {
    public int minDifference(int[] arr) {
        int n = arr.length;
        int sum = 0;
        for (int x : arr) sum += x;
        boolean[][] dp = new boolean[n + 1][sum + 1];
        for (int i = 0; i <= n; i++) dp[i][0] = true;
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= sum; j++) {
                dp[i][j] = dp[i - 1][j];
                if (arr[i - 1] <= j) {
                    dp[i][j] = dp[i][j] || dp[i - 1][j - arr[i - 1]];
                }
            }
        }
        int res = Integer.MAX_VALUE;
        for (int j = sum / 2; j >= 0; j--) {
            if (dp[n][j]) {
                res = sum - 2 * j;
                break;
            }
        }
        return res;
    }
}
```

### The logic

- `S1 + S2 = total` is fixed. If `S1` moves one step towards `total / 2`, `S2` also moves one step towards it. So the difference changes **twice** as fast, like two runners moving at the same speed in opposite directions.
- So the best `S1` is the reachable sum **closest to `total / 2`**.
- Fill the same table as Q1, with columns up to `total`. Then scan the **last row** from `total / 2` down to `0`. The first `true` is the best `S1`.
- The answer is `total - 2 * S1`.

![The logic: get S1 as close to total / 2 as possible](svgs/md_logic.svg)

### Dry run

![Minimum subset sum difference dry run](svgs/md_dry.svg)

### Time and space complexity

- **Time:** `O(n · total)`.
- **Space:** `O(n · total)` for the table.

![Minimum subset sum difference edge cases](svgs/mdedge_cases.svg)

### Related variant: count the subsets

If the question asks for the **number** of subsets with a given sum or difference, use the same table with `+` (counting) instead of `||` (existence).

---

# Pointers for string DP

### What to practise after 0/1 Knapsack

- **Longest Common Subsequence family:** LC 516, LC 1092 and LC 1035.
- **Longest Common Substring:** best done iteratively.
- **Longest Palindromic Substring:** one way is to find the Longest Common Substring of `S` and its reverse.
  - **Be careful:** this needs an extra index check. For `S = "abacdfgdcaba"`, the reverse is `"abacdgfdcaba"`. The longest common substring is `"abacd"`, which is not a palindrome.
- **Palindromic Partitioning:** builds on the same palindrome table.
- **Minimum Edit Distance:** revise it separately.

### DP on a sliding window: the filling order

Many string DP problems use a table indexed by `(start, end)`, and a cell reads `(start + 1, end - 1)`, which is a **smaller window inside** the current one. So the table must be filled by **increasing window size** (`end - start`), diagonal by diagonal.

![DP on a sliding window: fill diagonal by diagonal](svgs/sw_order.svg)

**Time:** `O(n^2)`, because there are `O(n^2)` pairs and each takes `O(1)`.

---

# Q3. LC 334 — Increasing Triplet Subsequence (Medium)

### Problem description

Given an integer array `nums`, return `true` if there exists a triple of indices `(i, j, k)` such that `i < j < k` and `nums[i] < nums[j] < nums[k]`. If no such indices exist, return `false`.

**Follow up:** could you implement a solution that runs in `O(n)` time complexity and `O(1)` space complexity?

### Constraints

- `1 <= nums.length <= 5 * 10^5`
- `-2^31 <= nums[i] <= 2^31 - 1`

### Examples

- **Example 1:** `nums = [1,2,3,4,5]` → `true`. Any triplet where `i < j < k` is valid.
- **Example 2:** `nums = [5,4,3,2,1]` → `false`. No triplet exists.
- **Example 3:** `nums = [2,1,5,0,4,6]` → `true`. The triplet `(3, 4, 5)` is valid, because `0 < 4 < 6`.

![Increasing triplet: what it asks](svgs/it_ask.svg)

### Java code — approach 1, `O(n log n)`

Build the Longest Increasing Subsequence (LIS) with a `res` list and binary search. The answer is `true` if its length is at least 3.

```java
class Solution {
    private int upperBound(List<Integer> arr, int num) {
        int li = 0;
        int ri = arr.size();
        while (li < ri) {
            int mid = (li + ri) >> 1;
            if (num <= arr.get(mid))
                ri = mid;
            else li = mid + 1;
        }
        return li;
    }

    public boolean increasingTriplet(int[] arr) {
        int n = arr.length;
        List<Integer> res = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            int idx = upperBound(res, arr[i]);
            if (idx == res.size()) res.add(arr[i]);
            else res.set(idx, arr[i]);
        }
        return res.size() >= 3;
    }
}
```

### Java code — approach 2, `O(n)` time and `O(1)` space

```java
class Solution {
    public boolean increasingTriplet(int[] nums) {
        int first = Integer.MAX_VALUE, second = Integer.MAX_VALUE;
        for (int n : nums) {
            if (first >= n)
                first = n;
            else if (second >= n)
                second = n;
            else
                return true;
        }
        return false;
    }
}
```

### The logic

**Why not `O(n^2)`:** with `n = 5 * 10^5` it needs about `2.5 * 10^11` steps, which is too slow. `O(n log n)` is about `10^7` steps.

**Approach 1:** for each number, find the first value in `res` that is `>=` the number and replace it. If there is none, add the number at the end. The **size** of `res` is the length of the LIS.

**Approach 2:** keep two values.
- `first` = the smallest number so far.
- `second` = the smallest number that has some smaller number before it.
- If the number is `<= first`, update `first`. Else if it is `<= second`, update `second`. Otherwise it is bigger than both, so a triplet exists.
- `first` may change after `second` was set. This is still correct, because `second` already had a smaller number before it.

![The logic: keep the two smallest candidates](svgs/it_logic.svg)

### Dry run — approach 1

![Increasing triplet dry run, approach 1](svgs/it_tails_dry.svg)

### Dry run — approach 2

![Increasing triplet dry run, approach 2](svgs/it_two_dry.svg)

### Time and space complexity

| | Approach 1 | Approach 2 |
|---|---|---|
| Time | `O(n log n)` | `O(n)`, one pass |
| Space | `O(n)` for `res` | `O(1)` |

![Increasing triplet edge cases](svgs/itedge_cases.svg)

---

# Q4. LC 2111 — Minimum Operations to Make the Array K-Increasing (Hard)

### Problem description

You are given a **0-indexed** array `arr` consisting of `n` positive integers, and a positive integer `k`.

The array `arr` is called **K-increasing** if `arr[i-k] <= arr[i]` holds for every index `i`, where `k <= i <= n-1`. For example, `arr = [4, 1, 5, 2, 6, 2]` is K-increasing for `k = 2`, because `4 <= 5`, `1 <= 2`, `5 <= 6` and `2 <= 2`. The same `arr` is not K-increasing for `k = 1` (because `arr[0] > arr[1]`) or `k = 3` (because `arr[0] > arr[3]`).

In one **operation**, you can choose an index `i` and change `arr[i]` into **any** positive integer.

Return the **minimum number of operations** required to make the array K-increasing for the given `k`.

### Constraints

- `1 <= arr.length <= 10^5`
- `1 <= arr[i], k <= arr.length`

### Examples

- **Example 1:** `arr = [5,4,3,2,1]`, `k = 1` → `4`. The result has to be non-decreasing, for example `[5,6,7,8,9]` or `[1,1,1,1,1]`.
- **Example 2:** `arr = [4,1,5,2,6,2]`, `k = 2` → `0`. It is already K-increasing.
- **Example 3:** `arr = [4,1,5,2,6,2]`, `k = 3` → `2`. Change `arr[3]` to 4 and `arr[5]` to 5 to get `[4,1,5,4,6,5]`.

![K-increasing array: what it asks](svgs/ki_ask.svg)

### Java code

```java
class Solution {
    private int upperBound(List<Integer> arr, int num) {
        int li = 0;
        int ri = arr.size();
        while (li < ri) {
            int mid = (li + ri) >> 1;
            if (num < arr.get(mid))
                ri = mid;
            else li = mid + 1;
        }
        return li;
    }

    public int kIncreasing(int[] arr, int k) {
        int n = arr.length;
        int lsize = 0;
        for (int idx = 0; idx < k; idx++) {
            List<Integer> res = new ArrayList<>();
            for (int i = idx; i < n; i += k) {
                int idx1 = upperBound(res, arr[i]);
                if (idx1 == res.size()) res.add(arr[i]);
                else res.set(idx1, arr[i]);
            }
            lsize += res.size();
        }
        return n - lsize;
    }
}
```

### The logic

- `arr[i-k] <= arr[i]` only compares indices with the same `i % k`. So the array splits into `k` **separate chains**: `0, k, 2k, …`, then `1, k+1, 2k+1, …`, and so on.
- In each chain, keep the **Longest Non-Decreasing Subsequence** and change everything else.
- `operations = n - (sum of the kept lengths)`.
- **The one difference from Q3:** the binary search uses `num < arr.get(mid)`, not `num <= arr.get(mid)`. So an equal value extends the chain instead of replacing one. This gives non-decreasing (`<=`) instead of strictly increasing (`<`).

![The logic: split by index mod k](svgs/ki_logic.svg)

### Dry run 1 — the search inside one chain

![K-increasing dry run of one chain](svgs/ki_chain_dry.svg)

### Dry run 2 — Example 3

![K-increasing dry run on Example 3](svgs/ki_dry.svg)

### Time and space complexity

- **Time:** `O(n log(n / k))`, at most `O(n log n)`. Every element is in exactly one chain and does one binary search in a list of at most `n / k` values.
- **Space:** `O(n / k)` for one `res` list at a time, at most `O(n)`.

![K-increasing edge cases](svgs/kiedge_cases.svg)

---

# Q5. Reservoir Sampling — one random element when `n` is unknown

### Problem description

**When `n` is known:** given an array of `n` integers, return a random number from it, where each number has the same probability `1 / n`. Pick a random index from `0` to `n - 1`.

**When `n` is unknown:** do the same for data whose size you do not know, such as:
1. a **stream** of numbers;
2. a **linked list**, in a single traversal, when only the head is given;
3. a very big **file** (maybe 100 GB).

**LC 382 — Linked List Random Node (Medium):** given a singly linked list, return a random node's value. Each node must have the **same probability** of being chosen. Implement the `Solution` class:
- `Solution(ListNode head)` initializes the object with the head of the list.
- `int getRandom()` chooses a node randomly from the list and returns its value.

**Follow up:** what if the linked list is extremely large and its length is unknown to you? Could you solve this efficiently without using extra space?

### Constraints (LC 382)

- The number of nodes is in the range `[1, 10^4]`.
- `-10^4 <= Node.val <= 10^4`
- At most `10^4` calls will be made to `getRandom`.

### Examples

- **Example 1:** the list is `1 → 2 → 3`. Each call to `getRandom()` returns 1, 2 or 3, each with probability `1/3`. For example, five calls may return `1, 3, 2, 2, 3`.

![Reservoir sampling: what it asks](svgs/rs_ask.svg)

### Java code — `n` is known

```java
public static int randomElement(int[] arr) {
    int n = arr.length;
    int index = (int) (Math.random() * n);   // 0 to n-1
    return arr[index];
}
```

### Java code — a stream (`n` is unknown)

```java
public static int randomFromStream(Iterator<Integer> stream) {
    int randomNum = -1;
    int i = 0;
    while (stream.hasNext()) {
        int num = stream.next();
        ++i;
        int randomIndex = (int) (Math.random() * i);   // 0 to i-1
        if (randomIndex == i - 1) {
            randomNum = num;
        }
    }
    return randomNum;
}
```

### Java code — LC 382

```java
class Solution {
    ListNode head = null;
    public Solution(ListNode head) {
        this.head = head;
    }

    public int getRandom() {
        int res = 0;
        int i = 0;
        ListNode h1 = this.head;
        while (h1 != null) {
            ++i;
            int rInd = (int) (Math.random() * i);
            if (rInd == i - 1) {
                res = h1.val;
            }
            h1 = h1.next;
        }
        return res;
    }
}
```

### Random numbers in Java

`Math.random()` returns a `double` in `[0, 1)`. To get a random integer from `min` to `max`, **multiply**; do not use `%`:

```java
int range = max - min + 1;
int rand = (int)(Math.random() * range) + min;
```

In the code above the range is `0` to `i - 1`. So `range = (i - 1) - 0 + 1 = i`, and nothing is added because `min = 0`.

### The logic

- When the `i`-th element arrives, keep it with probability `1 / i`. Otherwise keep the old choice.
- `randomIndex` has `i` equally likely values (`0` to `i - 1`), so `randomIndex == i - 1` is true with probability **`1 / i`** (not `1 / (i - 1)`).
- For LC 382, another way is two passes: count the nodes, then walk to a random index. That reads the list twice, and it cannot work on a stream.

![The logic: keep the i-th element with probability 1 / i](svgs/rs_logic.svg)

### Why every element ends with probability `1 / n`

`P(a_i) = P(chosen at step i) × P(not replaced at steps i+1 … n)`

![Why each element ends with probability 1 / n](svgs/rs_proof.svg)

Each **new** element has a smaller chance when it arrives (`1/2`, `1/3`, `1/4`, …), but this does not favour the old ones. Each old element can still be replaced later, and at the end all of them have exactly `1 / n`.

### Dry run

![Dry run of getRandom on a linked list](svgs/rs_dry.svg)

### Time and space complexity

| | Time | Space |
|---|---|---|
| `n` known (array) | `O(1)` | `O(1)` |
| Stream | `O(n)`, one pass | `O(1)` |
| LC 382 | `O(n)` per `getRandom()` | `O(1)` |

![Reservoir sampling edge cases](svgs/rsedge_cases.svg)

---

# Q6. LC 398 — Random Pick Index (Medium)

### Problem description

Given an integer array `nums` with possible **duplicates**, randomly output the index of a given `target` number. You can assume that the given target number must exist in the array.

Implement the `Solution` class:
- `Solution(int[] nums)` initializes the object with the array `nums`.
- `int pick(int target)` picks a random index `i` from `nums` where `nums[i] == target`. If there are multiple valid `i`'s, then each index should have an equal probability of returning.

### Constraints

- `1 <= nums.length <= 2 * 10^4`
- `-2^31 <= nums[i] <= 2^31 - 1`
- `target` is an integer from `nums`.
- At most `10^4` calls will be made to `pick`.

### Examples

- **Example 1:** `nums = [1, 2, 3, 3, 3]`
  - `pick(3)` returns 2, 3 or 4, each with probability `1/3`.
  - `pick(1)` returns 0, because only `nums[0]` is equal to 1.

![Random pick index: what it asks](svgs/rp_ask.svg)

### Java code — reservoir sampling

```java
class Solution {
    int[] arr;
    Random rand;
    public Solution(int[] nums) {
        arr = nums;
        rand = new Random();
    }

    public int pick(int target) {
        int res = 0;
        int count = 0;
        int n = arr.length;
        for (int i = 0; i < n; i++) {
            if (arr[i] == target) {
                ++count;
                if (rand.nextInt(count) == 0) {
                    res = i;
                }
            }
        }
        return res;
    }
}
```

### Java code — HashMap (added)

```java
class Solution {
    Map<Integer, List<Integer>> map = new HashMap<>();
    Random rand = new Random();

    public Solution(int[] nums) {
        for (int i = 0; i < nums.length; i++) {
            map.computeIfAbsent(nums[i], x -> new ArrayList<>()).add(i);
        }
    }

    public int pick(int target) {
        List<Integer> list = map.get(target);
        return list.get(rand.nextInt(list.size()));
    }
}
```

### The logic

- Run reservoir sampling only on the indices where `nums[i] == target`. `count` is the number of matches so far.
- `rand.nextInt(count)` gives an integer from `0` to `count - 1`. Checking for `0` or for `count - 1` gives the same probability, `1 / count`.

![The logic: reservoir sampling on the matches](svgs/rp_logic.svg)

### Dry run

![Random pick index dry run](svgs/rp_dry.svg)

### Why the reservoir version got TLE

The answer is correct, but every `pick()` scans the whole array: `10^4` calls × `2 * 10^4` elements = `2 * 10^8` steps. The HashMap version stores the indices of each value once, so each `pick()` is `O(1)`.

![Why the scan gets TLE, and the HashMap version](svgs/rp_map.svg)

> **Note (tested):** both versions give each index a probability of `1/3` in `600000` runs. For `10^4` calls on `2 * 10^4` equal values, the reservoir version took about 2200 ms and the HashMap version about 2 ms.

### Time and space complexity

| | Constructor | One `pick()` | Extra space |
|---|---|---|---|
| Reservoir sampling | `O(1)` | `O(n)` | `O(1)` |
| HashMap | `O(n)` | `O(1)` | `O(n)` |

![Random pick index edge cases](svgs/rpedge_cases.svg)

---

# Q7. Reservoir Sampling with K Slots

### Problem description

Generate a random sample of size `k` from a stream whose length `n` is not known in advance. Every element of the stream must end up in the sample with the same probability, `k / n`. Here `k` is the size of the reservoir.

### Constraints

- `1 <= k <= n`
- The stream can be read only once, with `O(k)` memory.

### Examples

- **Example 1:** `stream = 5, 3, 7, 8, 2, 4, 9, 1`, `k = 3` → any 3 elements, each element with probability `3/8`. One possible sample is `[1, 8, 4]`.

![Reservoir sampling with k slots: what it asks](svgs/rk_ask.svg)

### Java code

```java
public static int[] reservoirSample(int[] stream, int k) {
    int[] reservoir = new int[k];
    int i = 0;
    for (int num : stream) {
        if (i < k) {
            reservoir[i] = num;
        } else {
            int j = (int) (Math.random() * (i + 1)); // random in [0, i]
            if (j < k) {
                reservoir[j] = num;
            }
        }
        i++;
    }
    return reservoir;
}
```

### The logic

1. Put the first `k` elements into the reservoir.
2. For every later element at index `i`, draw a random `j` from `0` to `i` (both included).
   - `j < k`: replace `reservoir[j]` with the new element.
   - `j >= k`: drop the new element.

With `k = 1` this is exactly Q5: the only slot is `0`, so `j < k` becomes `j == 0`.

![The logic: draw j in 0 to i, use it only if j < k](svgs/rk_logic.svg)

### Dry run

![Reservoir sampling dry run with k = 3](svgs/rk_dry.svg)

### Why every element has probability `k / n`

Count the elements from 1 here.
- **Replaced at step `m`:** one fixed slot is hit with probability `(k/m) × (1/k) = 1/m`. So an element survives step `m` with probability `1 - 1/m = (m-1)/m`.
- **Element `i > k`:** chosen with `k/i`, then survives steps `i+1 … n` with `i/n` → `(k/i) × (i/n) = k/n`.
- **Element `i <= k`:** placed for sure, then survives steps `k+1 … n` with `k/n`.

![Why every element has probability k / n](svgs/rk_proof.svg)

> **Note (tested):** over `600000` runs with `n = 8`, `k = 3`, every element was chosen with a probability of about `0.375 = 3/8`.

### Time and space complexity

- **Time:** `O(n)`, one pass with `O(1)` work per element.
- **Space:** `O(k)` for the reservoir.

![Reservoir sampling with k slots edge cases](svgs/rkedge_cases.svg)

---

# Handwritten pages

### Q5 — Reservoir sampling and LC 382
![alt text](DpReservoirSampling_240901_131216_260207_164209_27.png) ![alt text](DpReservoirSampling_240901_131216_260207_164209_28.png) ![alt text](DpReservoirSampling_240901_131216_260207_164209_29.png) ![alt text](DpReservoirSampling_240901_131216_260207_164209_30.png) ![alt text](DpReservoirSampling_240901_131216_260207_164209_31.png) ![alt text](DpReservoirSampling_240901_131216_260207_164209_32.png) ![alt text](DpReservoirSampling_240901_131216_260207_164209_33.png) ![alt text](DpReservoirSampling_240901_131216_260207_164209_34.png) ![alt text](DpReservoirSampling_240901_131216_260207_164209_35.png)

### Q6 — Random Pick Index
![alt text](DpReservoirSampling_240901_131216_260207_164209_36.png) ![alt text](DpReservoirSampling_240901_131216_260207_164209_37.png)

### Q7 — Reservoir sampling with K slots
![alt text](DpReservoirSampling_240901_131216_260207_164209_38.png) ![alt text](DpReservoirSampling_240901_131216_260207_164209_39.png) ![alt text](DpReservoirSampling_240901_131216_260207_164209_40.png) ![alt text](DpReservoirSampling_240901_131216_260207_164209_41.png) ![alt text](DpReservoirSampling_240901_131216_260207_164209_42.png)
