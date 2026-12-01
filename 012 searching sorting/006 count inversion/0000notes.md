# Q1. Capacity To Ship Packages Within D Days (LeetCode 1011)

Link--> https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/

## Question

A conveyor belt has packages that must be shipped from one port to another within `days` days.

The `i`th package on the conveyor belt has a weight of `weights[i]`. Each day, we load the ship with packages on the conveyor belt (in the order given by `weights`). We may not load more weight than the maximum weight capacity of the ship.

Return the least weight capacity of the ship that will result in all the packages on the conveyor belt being shipped within `days` days.

**Example 1:**
```
Input: weights = [1,2,3,4,5,6,7,8,9,10], days = 5
Output: 15
Explanation: A ship capacity of 15 is the minimum to ship all the packages in 5 days like this:
1st day: 1, 2, 3, 4, 5
2nd day: 6, 7
3rd day: 8
4th day: 9
5th day: 10
Note that the cargo must be shipped in the order given, so using a ship of capacity 14 and splitting the packages into parts like (2, 3, 4, 5), (1, 6, 7), (8), (9), (10) is not allowed.
```

**Example 2:**
```
Input: weights = [3,2,2,4,1,4], days = 3
Output: 6
Explanation: A ship capacity of 6 is the minimum to ship all the packages in 3 days like this:
1st day: 3, 2
2nd day: 2, 4
3rd day: 1, 4
```

**Example 3:**
```
Input: weights = [1,2,3,1,1], days = 4
Output: 3
Explanation:
1st day: 1
2nd day: 2
3rd day: 3
4th day: 1, 1
```

**Constraints:**
- `1 <= days <= weights.length <= 5 * 10^4`
- `1 <= weights[i] <= 500`

## Explanation: Binary Search on the answer

### What does the question ask?

![01a question](svgs/01a_question.svg)

### Search range: why max to sum?

![01b search range](svgs/01b_search_range.svg)

### Why does binary search work?

![01c why binary search](svgs/01c_why_binary_search.svg)

### Checking one capacity: it works

![01d check possible](svgs/01d_check_possible.svg)

### Checking one capacity: it fails

![01e check not possible](svgs/01e_check_not_possible.svg)

### Common mistake: exactly k days

![01f within not exactly](svgs/01f_within_not_exactly.svg)

## Code

**Java:**
```java
public int shipWithinDays(int[] weights, int days) {
    int sum = 0;
    int mxwt = -1;
    for (int val : weights) {
        sum += val;
        mxwt = Math.max(val, mxwt);
    }
    int si = mxwt;
    int ei = sum;
    return binarySearch(weights, days, si, ei);
}

private int binarySearch(int[] wt, int k, int lo, int hi) {
    int si = lo;
    int ei = hi;
    int ans = -1;
    while (si <= ei) {
        int mid = (si + ei) / 2;
        int val = isItPossibleForKdays(wt, k, mid);
        if (val == 1) si = mid + 1;
        else {
            ans = mid;
            ei = mid - 1;
        }
    }
    return ans;
}

private int isItPossibleForKdays(int[] wtArr, int k, int wt) {
    int i = 0;
    int j = 0;
    while (j < wtArr.length) {
        int sum = 0;
        i++;
        while (j < wtArr.length && sum + wtArr[j] <= wt) {
            sum += wtArr[j];
            j++;
        }
    }
    return i > k ? 1 : 0;
}
```

**C++:**
```cpp
int isItPossibleForKdays(vector<int>& wtArr, int k, int wt) {
    int i = 0;
    int j = 0;
    while (j < (int)wtArr.size()) {
        int sum = 0;
        i++;
        while (j < (int)wtArr.size() && sum + wtArr[j] <= wt) {
            sum += wtArr[j];
            j++;
        }
    }
    return i > k ? 1 : 0;
}

int binarySearch(vector<int>& wt, int k, int lo, int hi) {
    int si = lo, ei = hi, ans = -1;
    while (si <= ei) {
        int mid = (si + ei) / 2;
        int val = isItPossibleForKdays(wt, k, mid);
        if (val == 1) si = mid + 1;
        else {
            ans = mid;
            ei = mid - 1;
        }
    }
    return ans;
}

int shipWithinDays(vector<int>& weights, int days) {
    int sum = 0, mxwt = -1;
    for (int val : weights) {
        sum += val;
        mxwt = max(val, mxwt);
    }
    return binarySearch(weights, days, mxwt, sum);
}
```

## Detailed Dry Runs

### Dry Run 1: weights = [1,2,3,4,5,6,7,8,9,10], days = 5

![01g dry1](svgs/01g_dry1.svg)

### Dry Run 2: weights = [3,2,2,4,1,4], days = 3

![01g dry2](svgs/01g_dry2.svg)

### Dry Run 3: weights = [1,2,3,1,1], days = 4

![01g dry3](svgs/01g_dry3.svg)

## Edge Cases

### 1. Only one day: the answer is the sum

`[4, 2, 7, 3]`, `days = 1`

![01h edge one day](svgs/01h_edge_one_day.svg)

### 2. Days = number of packages: the answer is the max

`[4, 2, 7, 3]`, `days = 4`

![01h edge n days](svgs/01h_edge_n_days.svg)

### 3. Only one package

`[8]`, `days = 1`

![01h edge single](svgs/01h_edge_single.svg)

### 4. All weights are equal

`[5, 5, 5, 5, 5, 5]`, `days = 3`

![01h edge equal](svgs/01h_edge_equal.svg)

### 5. One very heavy package

`[1, 1, 1, 50, 1, 1]`, `days = 3`

![01h edge heavy](svgs/01h_edge_heavy.svg)

### 6. No capacity uses exactly k days

`[1, 1, 1, 1]`, `days = 3`

![01h edge skip](svgs/01h_edge_skip.svg)

## Time Complexity: `O(n * log(sum - max))`

![01i time](svgs/01i_time.svg)

## Space Complexity: `O(1)`

![01j space](svgs/01j_space.svg)

---

# Q2. Count Inversions (GFG)

## Question

Given an array of integers. Find the Inversion Count in the array.

**Inversion Count:** For an array, inversion count indicates how far (or close) the array is from being sorted. If array is already sorted then the inversion count is 0. If an array is sorted in the reverse order then the inversion count is the maximum.

Formally, two elements `a[i]` and `a[j]` form an inversion if `a[i] > a[j]` and `i < j`.

**Example 1:**
```
Input: N = 5, arr[] = {2, 4, 1, 3, 5}
Output: 3
Explanation: The sequence 2, 4, 1, 3, 5 has three inversions (2, 1), (4, 1), (4, 3).
```

**Example 2:**
```
Input: N = 5
arr[] = {2, 3, 4, 5, 6}
Output: 0
Explanation: As the sequence is already sorted so there is no inversion count.
```

**Expected Time Complexity:** `O(N LogN)`.
**Expected Auxiliary Space:** `O(N)`.

**Constraints:**
- `1 ≤ N ≤ 5*10^5`
- `1 ≤ arr[i] ≤ 10^18`

## Explanation

### What is an inversion?

![02a what is inversion](svgs/02a_what_is_inversion.svg)

### Minimum and maximum count

![02b min and max](svgs/02b_min_and_max.svg)

### Brute force: O(n^2)

![02c brute force](svgs/02c_brute_force.svg)

### The idea: three types of pairs

![02d idea](svgs/02d_idea.svg)

### The main trick: count many in one shot

![02e count in bulk](svgs/02e_count_in_bulk.svg)

### Why does sorting not spoil the count?

![02f sorting is safe](svgs/02f_sorting_is_safe.svg)

### The work is done in postorder

![02i postorder](svgs/02i_postorder.svg)

### Equal elements: why only i++?

![02g equal elements](svgs/02g_equal_elements.svg)

### Why are leftovers not counted?

![02h leftovers](svgs/02h_leftovers.svg)

### Why long?

![02j why long](svgs/02j_why_long.svg)

## Approach 1: a new temp array in every merge call

**Java:**
```java
static long mergeSort(long lb, long ub, long[] arr) {
    if (lb == ub) return 0;
    long mid = (lb + ub) / 2;
    long a1 = mergeSort(lb, mid, arr);
    long a2 = mergeSort(mid + 1, ub, arr);
    long a3 = merge(lb, mid, ub, arr);
    return a1 + a2 + a3;
}

static long inversionCount(long arr[], long N) {
    long lb = 0;
    long ub = N - 1;
    return mergeSort(lb, ub, arr);
}

static long merge(long lb, long mid, long ub, long[] arr) {
    long[] temp = new long[(int) (ub - lb + 1)];
    int k = 0;
    long inv = 0;
    int i = (int) lb;
    int j = (int) (mid + 1);
    while (i <= mid && j <= ub) {
        if (arr[i] <= arr[j]) temp[k++] = arr[i++];
        else {
            inv += (mid - i + 1);
            temp[k++] = arr[j++];
        }
    }
    while (i <= mid) {
        temp[k++] = arr[i++];
    }
    while (j <= ub) {
        temp[k++] = arr[j++];
    }
    k = 0; i = (int) lb;
    while (k < temp.length) {
        arr[i++] = temp[k++];
    }
    return inv;
}
```

**C++:**
```cpp
long long merge(long long lb, long long mid, long long ub, vector<long long>& arr) {
    vector<long long> temp(ub - lb + 1);
    int k = 0;
    long long inv = 0;
    int i = (int) lb;
    int j = (int) (mid + 1);
    while (i <= mid && j <= ub) {
        if (arr[i] <= arr[j]) temp[k++] = arr[i++];
        else {
            inv += (mid - i + 1);
            temp[k++] = arr[j++];
        }
    }
    while (i <= mid) {
        temp[k++] = arr[i++];
    }
    while (j <= ub) {
        temp[k++] = arr[j++];
    }
    k = 0; i = (int) lb;
    while (k < (int)temp.size()) {
        arr[i++] = temp[k++];
    }
    return inv;
}

long long mergeSort(long long lb, long long ub, vector<long long>& arr) {
    if (lb == ub) return 0;
    long long mid = (lb + ub) / 2;
    long long a1 = mergeSort(lb, mid, arr);
    long long a2 = mergeSort(mid + 1, ub, arr);
    long long a3 = merge(lb, mid, ub, arr);
    return a1 + a2 + a3;
}

long long inversionCount(vector<long long>& arr, long long N) {
    return mergeSort(0, N - 1, arr);
}
```

## Approach 2: one shared array (better)

![02m two approaches](svgs/02m_two_approaches.svg)

**Java:**
```java
public static long inversionCount(long arr[], long N) {
    if (N == 0) return 0;
    long[] sortedArray = new long[(int) N];
    return inversionCount(arr, sortedArray, 0, N - 1);
}

public static long inversionCount(long[] arr, long[] sortedArray, long si, long ei) {
    if (si >= ei) return 0;
    long mid = (si + ei) / 2;
    long count = 0;
    count += inversionCount(arr, sortedArray, si, mid);
    count += inversionCount(arr, sortedArray, mid + 1, ei);
    count += totalInversionCount(arr, sortedArray, si, mid, ei);
    return count;
}

public static long totalInversionCount(long[] arr, long[] sortedArray, long si, long mid, long ei) {
    int i = (int) si, j = (int) mid + 1, k = (int) si;
    long count = 0;

    while (i <= mid && j <= ei) {
        if (arr[i] <= arr[j])
            sortedArray[k++] = arr[i++];
        else {
            sortedArray[k++] = arr[j++];
            count += mid - i + 1;
        }
    }

    while (i <= mid || j <= ei)
        sortedArray[k++] = arr[i <= mid ? i++ : j++];

    while (si <= ei)
        arr[(int) si] = sortedArray[(int) si++];

    return count;
}
```

**C++:**
```cpp
long long totalInversionCount(vector<long long>& arr, vector<long long>& sortedArray, long long si, long long mid, long long ei) {
    int i = (int) si, j = (int) mid + 1, k = (int) si;
    long long count = 0;

    while (i <= mid && j <= ei) {
        if (arr[i] <= arr[j])
            sortedArray[k++] = arr[i++];
        else {
            sortedArray[k++] = arr[j++];
            count += mid - i + 1;
        }
    }

    while (i <= mid || j <= ei)
        sortedArray[k++] = (i <= mid) ? arr[i++] : arr[j++];

    while (si <= ei)
        arr[(int) si] = sortedArray[(int) si++];

    return count;
}

long long inversionCount(vector<long long>& arr, vector<long long>& sortedArray, long long si, long long ei) {
    if (si >= ei) return 0;
    long long mid = (si + ei) / 2;
    long long count = 0;
    count += inversionCount(arr, sortedArray, si, mid);
    count += inversionCount(arr, sortedArray, mid + 1, ei);
    count += totalInversionCount(arr, sortedArray, si, mid, ei);
    return count;
}

long long inversionCount(vector<long long>& arr, long long N) {
    if (N == 0) return 0;
    vector<long long> sortedArray(N);
    return inversionCount(arr, sortedArray, 0, N - 1);
}
```

## Detailed Dry Runs

Both approaches merge in exactly the same way, so these dry runs are for both. In Approach 2, `temp` is `sortedArray`.

### Dry Run 1: `[2, 4, 1, 3, 5]`, answer 3

![02k dry1](svgs/02k_dry1.svg)

### Dry Run 2: 17 elements with negatives and duplicates, answer 63

`[5, -9, 10, 2, 22, 28, 7, 1100, 5, -29, 120, 7, 36, -50, 11, 9, 6]`

**The complete picture**

![02k dry2 overview](svgs/02k_dry2_overview.svg)

**Part 1: left half, 11 inversions**

![02k dry2 left](svgs/02k_dry2_left.svg)

**Part 2: right half, 16 inversions**

![02k dry2 right](svgs/02k_dry2_right.svg)

**Part 3: last merge, 36 inversions. Total = 11 + 16 + 36 = 63**

![02k dry2 final](svgs/02k_dry2_final.svg)

### Dry Run 3: `[6, 3, 8, 1, 7, 2, 5, 4]`, answer 16

![02k dry3](svgs/02k_dry3.svg)

## Edge Cases

### 1. Already sorted

`[2, 3, 4, 5, 6]`

![02l edge sorted](svgs/02l_edge_sorted.svg)

### 2. Reverse sorted (the maximum)

`[6, 5, 4, 3, 2]`

![02l edge reverse](svgs/02l_edge_reverse.svg)

### 3. All elements are equal

`[7, 7, 7, 7]`

![02l edge equal](svgs/02l_edge_equal.svg)

### 4. Duplicates on both sides

`[5, 8, 5, 5, 3, 8]`

![02l edge dup](svgs/02l_edge_dup.svg)

### 5. Only one element

`[9]`

![02l edge single](svgs/02l_edge_single.svg)

### 6. Two elements in the wrong order

`[8, 3]`

![02l edge two](svgs/02l_edge_two.svg)

### 7. Negative numbers

`[-1, -5, 3, -9, 0]`

![02l edge negative](svgs/02l_edge_negative.svg)

### 8. The smallest element is last

`[2, 3, 4, 5, 1]`

![02l edge last](svgs/02l_edge_last.svg)

### 9. Values bigger than int

`[3000000000, 5, 2999999999]`

![02l edge big](svgs/02l_edge_big.svg)

## Time Complexity: `O(N log N)`

![02n time](svgs/02n_time.svg)

## Space Complexity: `O(N)`

![02o space](svgs/02o_space.svg)

![alt text](<002count inversions and bs_231231_172741(7).jpg>) ![alt text](<002count inversions and bs_231231_172741(8).jpg>) ![alt text](<002count inversions and bs_231231_172741(9).jpg>) ![alt text](<002count inversions and bs_231231_172741(10).jpg>) ![alt text](<002count inversions and bs_231231_172741(11).jpg>) ![alt text](<002count inversions and bs_231231_172741(12).jpg>) ![alt text](<002count inversions and bs_231231_172741(13).jpg>) ![alt text](<002count inversions and bs_231231_172741(14).jpg>) ![alt text](<002count inversions and bs_231231_172741(15).jpg>) ![alt text](<002count inversions and bs_231231_172741(16).jpg>) ![alt text](<002count inversions and bs_231231_172741(17).jpg>) ![alt text](<002count inversions and bs_231231_172741(18).jpg>) ![alt text](<002count inversions and bs_231231_172741(19).jpg>) ![alt text](<002count inversions and bs_231231_172741(20).jpg>) ![alt text](<002count inversions and bs_231231_172741(21).jpg>) ![alt text](<002count inversions and bs_231231_172741(22).jpg>)
