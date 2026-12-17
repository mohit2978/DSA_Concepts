# Line sweep algorithm

## The idea

Many interval problems ask **"what is happening at each point of the line?"**: how many meetings are running, how many people are in the car, which building is the tallest. Checking every pair of intervals is $O(n^2)$.

**Line sweep** replaces each interval by two **events**:
* at its **start**: something is added (`+1`, `+people`, a building's height appears);
* at its **end**: it is removed (`−1`, `−people`, the height disappears).

Sort the events by position and move a vertical "sweep line" from left to right, updating a running state at each event. The answer is read from that state while sweeping (its maximum, the first time it is too big, the moment it changes, …).

![Line sweep events](svgs/ls_intro.svg)

**Two ways to sweep:**
1. **Sort the events**: $O(n \log n)$, works for any coordinates (even up to $10^9$).
2. **Difference array** when the positions are small integers: `diff[start] += v`, `diff[end] -= v`, then a prefix sum over the positions gives the state at every point: $O(n + \text{range})$, no sorting.

![The same sweep with a difference array](svgs/ls_diff.svg)

**Things to decide in every problem:**
* Is the end **inclusive** or **exclusive**? (Exclusive: the `−` event goes at `end`; inclusive: at `end + 1`.)
* At the **same position**, which event goes first: the end or the start?

---

## Q1. Car Pooling (LeetCode 1094)

There is a car with `capacity` empty seats. The vehicle only drives east (it cannot turn around and drive west). You are given the integer `capacity` and an array `trips` where `trips[i] = [numPassengers_i, from_i, to_i]` indicates that the i-th trip has `numPassengers_i` passengers, picked up at `from_i` and dropped off at `to_i` (kilometres east of the start). Return `true` if it is possible to pick up and drop off all passengers for all the given trips, or `false` otherwise.

#### Constraints
- `1 <= trips.length <= 1000`
- `trips[i].length == 3`
- `1 <= numPassengers_i <= 100`
- `0 <= from_i < to_i <= 1000`
- `1 <= capacity <= 10^5`

#### Examples
```text
Input: trips = [[2,1,5],[3,3,7]], capacity = 4    Output: false
Input: trips = [[2,1,5],[3,3,7]], capacity = 5    Output: true
```

![Car pooling question](svgs/cp_question.svg)

### Explanation

Passengers are in the car from `from` up to (not including) `to`. So `diff[from] += people` and `diff[to] -= people`; the running sum while sweeping the kilometres 0 … 1000 is the number of people in the car. If it ever goes above `capacity`, the answer is `false`. People who get out at `x` free their seats before the next people get in at `x`, because both changes are in the same `diff[x]`.

### Code

```java
class Solution {
    public boolean carPooling(int[][] trips, int capacity) {
        int[] diff = new int[1001];              // one slot per kilometre 0 … 1000
        for (int[] t : trips) {
            diff[t[1]] += t[0];                  // passengers get in at 'from'
            diff[t[2]] -= t[0];                  // and get out at 'to'
        }
        int cur = 0;                             // people in the car right now
        for (int x = 0; x <= 1000; x++) {        // sweep from left to right
            cur += diff[x];
            if (cur > capacity) return false;
        }
        return true;
    }
}
```

### Dry run (animated)

6 trips `[[2,1,5],[3,3,7],[4,6,9],[1,8,12],[3,10,13],[2,11,14]]`, capacity 6: at km 6 there are 3 + 4 = 7 people, so the answer is `false`.

![Car pooling dry run](svgs/cp_dry.svg)

### Time and space complexity

| Solution | Time | Space |
| :--- | :--- | :--- |
| Difference array + sweep | $O(n + 1000)$ | $O(1000)$ |

![Car pooling edge cases](svgs/cpedge_cases.svg)

---

## Q2. Maximum Population Year (LeetCode 1854)

You are given a 2D integer array `logs` where each `logs[i] = [birth_i, death_i]` indicates the birth and death years of the i-th person. The population of some year `x` is the number of people alive during that year. The i-th person is counted in year `x`'s population if `x` is in the inclusive range `[birth_i, death_i - 1]`. Note that the person is **not** counted in the year that they die. Return the **earliest** year with the maximum population.

#### Constraints
- `1 <= logs.length <= 100`
- `1950 <= birth_i < death_i <= 2050`

#### Examples
```text
Input: logs = [[1993,1999],[2000,2010]]               Output: 1993
Input: logs = [[1950,1961],[1960,1971],[1970,1981]]   Output: 1960
```

![Maximum population year question](svgs/mp_question.svg)

### Explanation

Same sweep as Car Pooling with `+1` / `−1`: `diff[birth]++` and `diff[death]--` (the death year is not counted). Sweep the years 1950 … 2050 and remember the first year where the running count is **strictly** bigger than the best so far, so ties keep the earliest year.

### Code

```java
class Solution {
    public int maximumPopulation(int[][] logs) {
        int[] diff = new int[2051];
        for (int[] l : logs) {
            diff[l[0]]++;        // alive from the birth year …
            diff[l[1]]--;        // … but not in the death year
        }
        int best = 1950, cur = 0, max = 0;
        for (int y = 1950; y <= 2050; y++) {
            cur += diff[y];
            if (cur > max) {     // strictly greater keeps the EARLIEST year
                max = cur;
                best = y;
            }
        }
        return best;
    }
}
```

### Dry run (animated)

8 people `[[1952,1970],[1955,1966],[1960,1990],[1962,1964],[1965,1980],[1968,1975],[1972,1995],[1974,1979]]` → the answer is **1974** (5 people alive).

![Maximum population year dry run](svgs/mp_dry.svg)

### Time and space complexity

| Solution | Time | Space |
| :--- | :--- | :--- |
| Difference array over the years | $O(n + 101)$ | $O(1)$ (a fixed array of 2051) |

![Maximum population year edge cases](svgs/mpedge_cases.svg)

---

## Q3. Divide Intervals Into Minimum Number of Groups (LeetCode 2406)

You are given a 2D integer array `intervals` where `intervals[i] = [left_i, right_i]` represents the **inclusive** interval `[left_i, right_i]`. You have to divide the intervals into one or more groups such that each interval is in exactly one group, and no two intervals in the same group intersect each other. Return the **minimum** number of groups you need to make. Two intervals intersect if there is at least one number in both of them; for example `[1, 5]` and `[5, 8]` intersect.

#### Constraints
- `1 <= intervals.length <= 10^5`
- `intervals[i].length == 2`
- `1 <= left_i <= right_i <= 10^6`

#### Examples
```text
Input: intervals = [[5,10],[6,8],[1,5],[2,3],[1,10]]   Output: 3
       groups: [1,5],[6,8]   |   [2,3],[5,10]   |   [1,10]
Input: intervals = [[1,3],[5,6],[8,10],[11,13]]        Output: 1
```

(The same problem as Meeting Rooms II and the minimum number of platforms.)

![Minimum groups question](svgs/mg_question.svg)

### Explanation

If `k` intervals contain the same point, they all need different groups, so the answer is at least the largest number of intervals overlapping at one point. That many groups is also enough: sweeping left to right, a new interval can always reuse a group whose interval has already ended. So **answer = maximum overlap**, which is exactly what the sweep counts.

Because the intervals are inclusive, `[1,5]` still covers 5; its end event goes at `5 + 1 = 6`. At the same position the `−1` is processed before the `+1`, so `[1,5]` and `[6,8]` can share a group.

![Why the answer is the maximum overlap](svgs/mg_logic.svg)

### Code

```java
class Solution {
    public int minGroups(int[][] intervals) {
        List<int[]> events = new ArrayList<>();
        for (int[] in : intervals) {
            events.add(new int[]{in[0], +1});        // interval starts
            events.add(new int[]{in[1] + 1, -1});    // ends AFTER 'right' (right is inclusive)
        }
        // by position;  at the same position the end (-1) comes before the start (+1)
        events.sort((a, b) -> a[0] != b[0] ? Integer.compare(a[0], b[0]) : Integer.compare(a[1], b[1]));

        int cur = 0, best = 0;
        for (int[] e : events) {
            cur += e[1];
            best = Math.max(best, cur);
        }
        return best;                                 // most intervals overlapping at one point
    }
}
```

### Dry run (animated)

Example 1 as 10 sorted events.

![Minimum groups dry run](svgs/mg_dry.svg)

### Time and space complexity

| Solution | Time | Space |
| :--- | :--- | :--- |
| Sort 2n events + one sweep | $O(n \log n)$ | $O(n)$ for the events |

![Minimum groups edge cases](svgs/mgedge_cases.svg)

---

## Q4. The Skyline Problem (LeetCode 218)

A city's skyline is the outer contour of the silhouette formed by all the buildings in that city when viewed from a distance. Given the locations and heights of all the buildings, return the skyline formed by these buildings collectively. Each building is `buildings[i] = [left_i, right_i, height_i]`. The skyline is a list of "key points" sorted by their x-coordinate, `[[x1,y1],[x2,y2],…]`. Each key point is the left endpoint of some horizontal segment in the skyline, except the last point, which always has a y-coordinate 0 and marks where the rightmost building ends. There must be no consecutive horizontal lines of equal height in the output.

#### Constraints
- `1 <= buildings.length <= 10^4`
- `0 <= left_i < right_i <= 2^31 - 1`
- `1 <= height_i <= 2^31 - 1`
- `buildings` is sorted by `left_i` in non-decreasing order.

#### Examples
```text
Input:  buildings = [[2,9,10],[3,7,15],[5,12,12],[15,20,10],[19,24,8]]
Output: [[2,10],[3,15],[7,12],[12,0],[15,10],[20,8],[24,0]]

Input:  buildings = [[0,2,3],[2,5,3]]
Output: [[0,3],[5,0]]
```

![Skyline question](svgs/sk_question.svg)

### Explanation

Sweep the x-coordinates where some building starts or ends. At every moment, the outline's height is the **tallest building over the sweep line**. A `TreeMap<height, count>` keeps the heights of the buildings currently over the line (with the ground, height 0, always there). After each event, if the tallest height changed, that `x` is a key point.

The tie-breaking matters. Encoding starts as `(x, −height)` and ends as `(x, +height)` and sorting by `(x, that number)` gives:
* at the same `x`, **starts before ends** (so touching buildings of the same height make one segment);
* two starts: the **taller first**;
* two ends: the **shorter first**.

![Ties at the same x](svgs/sk_ties.svg)

### Code

```java
class Solution {
    public List<List<Integer>> getSkyline(int[][] buildings) {
        List<int[]> events = new ArrayList<>();
        for (int[] b : buildings) {
            events.add(new int[]{b[0], -b[2]});   // start: negative height
            events.add(new int[]{b[1],  b[2]});   // end:   positive height
        }
        // by x;  at the same x:  starts before ends,  taller starts first,  shorter ends first
        events.sort((a, b) -> a[0] != b[0] ? Integer.compare(a[0], b[0]) : Integer.compare(a[1], b[1]));

        TreeMap<Integer, Integer> heights = new TreeMap<>();   // height -> how many buildings
        heights.put(0, 1);                                     // the ground
        int prev = 0;
        List<List<Integer>> res = new ArrayList<>();
        for (int[] e : events) {
            if (e[1] < 0) {
                heights.merge(-e[1], 1, Integer::sum);         // a building starts
            } else {
                int c = heights.get(e[1]);                     // a building ends
                if (c == 1) heights.remove(e[1]);
                else heights.put(e[1], c - 1);
            }
            int cur = heights.lastKey();                       // tallest building over x
            if (cur != prev) {                                 // the outline changes here
                res.add(Arrays.asList(e[0], cur));
                prev = cur;
            }
        }
        return res;
    }
}
```

### Dry run (animated)

Example 1: 10 events, the TreeMap of active heights, and the key points as they are found.

![Skyline dry run](svgs/sk_dry.svg)

### Time and space complexity

| Solution | Time | Space |
| :--- | :--- | :--- |
| Sorted events + TreeMap of heights | $O(n \log n)$: sorting + $O(\log n)$ per add / remove | $O(n)$ |

(A `PriorityQueue` with `remove(height)` also works, but each removal is $O(n)$, giving $O(n^2)$ in the worst case.)

![Skyline edge cases](svgs/skedge_cases.svg)

---

> Tested: all four solutions match a brute force (checking every point of the line) on 1500 random inputs each, and give the expected outputs on every example above (`false`/`true`, `1993`/`1960`, `3`/`1`, and both skylines).
