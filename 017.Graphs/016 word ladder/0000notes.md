# Q1 Word ladder I

## Problem Statement

Given are the two distinct words `startWord` and `targetWord`, and a list of size `N`, denoting `wordList` of unique words of equal size `M`. Find the length of the shortest transformation sequence from `startWord` to `targetWord`.

Keep the following conditions in mind:
* A word can only consist of lowercase characters.
* Only one letter can be changed in each transformation.
* Each transformed word must exist in the `wordList` including the `targetWord`.
* `startWord` may or may not be part of the `wordList`.

**Note:** If there’s no possible way to transform the sequence from `startWord` to `targetWord` return `0`.

---

## Examples

**Example 1**
> **Input:** `wordList = ["des","der","dfr","dgt","dfs"]`, `startWord = "der"`, `targetWord = "dfs"`
> **Output:** `3`
> **Explanation:** > The length of the smallest transformation sequence from "der" to "dfs" is 3
> i.e. "der" -> (replace ‘e’ by ‘f’) -> "dfr" -> (replace ‘r’ by ‘s’) -> "dfs".
> So, it takes 3 different strings for us to reach the `targetWord`. Each of these strings are present in the `wordList`.

**Example 2**
> **Input:** `wordList = ["geek", "gefk"]`, `startWord = "gedk"`, `targetWord = "geek"`
> **Output:** `2`
> **Explanation:** > The length of the smallest transformation sequence from "gedk" to "geek" is 2
> i.e. "gedk" -> (replace ‘d’ by ‘e’) -> "geek" .
> So, it takes 2 different strings for us to reach the `targetWord`. Each of these strings are present in the `wordList`.

---

## Quiz

**Input:** `wordList = ["hot", "dot", "dog", "lot", "log"]`, `startWord = "hit"`, `targetWord = "cog"`

**Answer: 0.** Condition 3 says every transformed word, including `targetWord`, must be in `wordList`. `"cog"` is not, so no BFS is needed. Always check base cases first.

## Constraints

* `1 ≤ wordList.length ≤ 100`
* `1 ≤ wordList[i].length ≤ 10`
* `startWord.length == targetWord.length == wordList[i].length`
* `startWord`, `targetWord`, and `wordList[i]` consist of lowercase English letters.
* `startWord != targetWord`

![Word Ladder I: what it asks](svgs/w1_ask.svg)

## Approach

* **Graph view:** each word is a node, and two words are joined when they differ in exactly one letter. We want the shortest path from `startWord` to `targetWord`.
* **Why BFS:** the graph is unweighted, so BFS reaches the target first along a shortest path. DFS finds *a* path, not necessarily the shortest.
* **Before the BFS:** if `targetWord` is not in `wordList`, return 0.
* **Neighbours:** for each position, try all 26 letters and look the new word up in the set. That is `O(M × 26)` per word instead of comparing with all `N` words.
* **Visited:** erase a word from `wordSet` the moment it is pushed. That does the job of a separate `visited` set.
* **Answer:** the count includes `startWord`, so return `level + 1` when the target is generated.

![Neighbour generation: change one letter at a time](svgs/w1_gen.svg)

### The Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int wordLadderLength(string startWord, string targetWord,
                     vector<string>& wordList) {

    // Base case: targetWord must be in wordList
    unordered_set<string> wordSet(wordList.begin(), wordList.end());
    if (!wordSet.count(targetWord)) return 0;

    // BFS
    queue<pair<string, int>> q;   // {word, level}
    q.push({startWord, 1});
    wordSet.erase(startWord);     // mark visited by removing from set

    while (!q.empty()) {
        auto [word, level] = q.front();
        q.pop();

        // try changing each position
        for (int i = 0; i < word.size(); i++) {
            char original = word[i];

            for (char c = 'a'; c <= 'z'; c++) {
                if (c == original) continue;
                word[i] = c;

                if (word == targetWord) return level + 1;

                if (wordSet.count(word)) {
                    wordSet.erase(word);      // mark visited
                    q.push({word, level + 1});
                }
            }
            word[i] = original;   // restore
        }
    }
    return 0;   // no path found
}
```

### Dry Run — Example 1

![Q1 code dry run: der to dfs](svgs/w1_dry.svg)

* `der` pushes `dfr` (at `i = 1`) and `des` (at `i = 2`).
* Popping `dfr` generates `dfs`, which is the target, so the code returns `2 + 1 = 3`.
* `des` is never expanded. BFS goes level by level, so the first time it reaches the target is always the shortest way.

### Dry Run — Example 2

![Q1 code dry run: gedk to geek](svgs/w1_dry2.svg)

### Complexity

* **Time — `O(N × M × 26)`.** Each word is pushed at most once, and each pop tries `M × 26` new words. (Building and hashing each string adds another factor of `M`.)
* **Space — `O(N)`** for `wordSet` plus the queue.

### C++ notes used in the code

* `set.count(x)` returns only 0 or 1, because a set has no duplicates, so `if (wordSet.count(word))` is a yes/no lookup. Only `multiset` / `multimap` can return more than 1.
* `auto [word, level] = q.front();` is a C++17 **structured binding**: it unpacks `pair.first` into `word` and `pair.second` into `level`. It is a **copy** (no `&`), which matters because the code then changes `word[i]` in place.

![Q1 edge cases](svgs/w1edge_cases.svg)

---

# Q2 Word ladder II

## Problem Statement

Given two distinct words `startWord` and `targetWord`, and a list denoting `wordList` of unique words of equal lengths. Find all shortest transformation sequence(s) from `startWord` to `targetWord`. You can return them in any order possible.

In this problem statement, we need to keep the following conditions in mind:
* A word can only consist of lowercase characters.
* Only one letter can be changed in each transformation.
* Each transformed word must exist in the `wordList` including the `targetWord`.
* `startWord` may or may not be part of the `wordList`.
* Return an empty list if there is no such transformation sequence.

---

## Examples

**Example 1**
> **Input:** `startWord = "der"`, `targetWord = "dfs"`, `wordList = ["des", "der", "dfr", "dgt", "dfs"]`
> **Output:** `[ ["der", "dfr", "dfs"], ["der", "des", "dfs"] ]`
> **Explanation:** The length of the smallest transformation sequence here is 3.
> Following are the only two shortest ways to get to the `targetWord` from the `startWord`:
> * `"der"` -> (replace ‘r’ by ‘s’) -> `"des"` -> (replace ‘e’ by ‘f’) -> `"dfs"`.
> * `"der"` -> (replace ‘e’ by ‘f’) -> `"dfr"` -> (replace ‘r’ by ‘s’) -> `"dfs"`.

**Example 2**
> **Input:** `startWord = "gedk"`, `targetWord= "geek"`, `wordList = ["geek", "gefk"]`
> **Output:** `[ ["gedk", "geek"] ]`
> **Explanation:** The length of the smallest transformation sequence here is 2.
> Following is the only shortest way to get to the `targetWord` from the `startWord`:
> * `"gedk"` -> (replace ‘d’ by ‘e’) -> `"geek"`.

---

## Quiz

**Input:** `startWord = "abc"`, `targetWord = "xyz"`, `wordList = ["abc", "ayc", "ayz", "xyz"]`

**Answer: `[["abc", "ayc", "ayz", "xyz"]]`.**
* `abc → ayz` is two changes at once.
* `abc → ayc → abc` revisits a word.
* `[]` is wrong because a path exists.

## Constraints

* `N` = Number of Words
* `M` = Length of Word
* `1 <= N <= 100`
* `1 <= M <= 10`

![Word Ladder II: what it asks](svgs/w2_ask.svg)

## Approach

| | Word Ladder I | Word Ladder II |
|---|---|---|
| Returns | the length | **all** shortest sequences |
| Queue holds | `pair<word, level>` | the **full path** `vector<string>` |
| Erase from `wordSet` | as soon as a word is pushed | only **after the whole level** |
| On reaching the target | return at once | `found = true`, finish this level, then stop |

* BFS goes level by level (`levelSize = q.size()`).
* Every path in the queue stores the full sequence so far, and the current word is `path.back()`.
* A word pushed on this level goes into `usedInLevel`. It is erased from `wordSet` only after the level, so another path on the same level can still use it.
* `usedThisLevel` (the previous level's words) stops a path from stepping sideways or back.

![When to erase from wordSet: after the level](svgs/w2_erase.svg)

### The Code

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<vector<string>> findLadders(string startWord, string targetWord,
                                    vector<string>& wordList) {
    unordered_set<string> wordSet(wordList.begin(), wordList.end());

    // base case
    if (!wordSet.count(targetWord)) return {};

    // queue stores FULL PATH so far (not just current word)
    queue<vector<string>> q;
    q.push({startWord});

    // words used in CURRENT level — erase from wordSet after full level
    unordered_set<string> usedThisLevel;
    usedThisLevel.insert(startWord);

    vector<vector<string>> result;
    bool found = false;

    while (!q.empty() && !found) {
        int levelSize = q.size();     // process one full level at a time

        // collect words used in this level
        // erase them AFTER level, not during (other paths in same level need them)
        unordered_set<string> usedInLevel;

        for (int i = 0; i < levelSize; i++) {
            vector<string> path = q.front();
            q.pop();
            string word = path.back();   // current word = last in path

            // try all positions and all 26 letters
            for (int j = 0; j < word.size(); j++) {
                char orig = word[j];
                for (char c = 'a'; c <= 'z'; c++) {
                    if (c == orig) continue;
                    word[j] = c;

                    if (word == targetWord) {
                        path.push_back(word);
                        result.push_back(path);
                        path.pop_back();
                        found = true;     // don't stop — finish this level
                    }
                    else if (wordSet.count(word) && !usedThisLevel.count(word)) {
                        usedInLevel.insert(word);
                        path.push_back(word);
                        q.push(path);
                        path.pop_back();
                    }
                }
                word[j] = orig;
            }
        }

        // erase all words used in this level from wordSet
        // prevents future levels from revisiting them
        for (auto& w : usedInLevel)
            wordSet.erase(w);

        usedThisLevel = usedInLevel;
    }

    return result;
}
```

### Dry Run — Example 1

![Q2 code dry run on Example 1](svgs/w2_dry.svg)

### Complexity

* **Time — about `O(N × M × 26 × N)`.** It is the BFS of Q1, plus copying a path of up to `N` words for every push.
* **Space — `O(N × N × M)`.** The queue can hold many paths, each up to `N` words of length `M`.

That is why the constraints are small (`N ≤ 100`).

![Q2 edge cases](svgs/w2edge_cases.svg)

---

# Q3 Minimum Multiplications to Reach End

## Problem Statement

Given `start`, `end` and an array `arr` of `n` numbers. At each step, `start` is multiplied with any number in `arr` and then modulo `100000` is taken to get the new `start`. 

Find the minimum steps in which `end` can be achieved starting from `start`. If it is not possible to reach `end`, then return `-1`.

---

## Examples

**Example 1**
> **Input:** `arr = [2, 5, 7]`, `start = 3`, `end = 30`
> **Output:** `2`
> **Explanation:** > Step 1: `3 * 2 = 6 % 100000 = 6`
> Step 2: `6 * 5 = 30 % 100000 = 30`
> Minimum steps taken to reach 30 from 3 is 2.

**Example 2**
> **Input:** `arr = [3, 4, 65]`, `start = 7`, `end = 66175`
> **Output:** `4`
> **Explanation:** > Step 1: `7 * 3 = 21 % 100000 = 21` 
> Step 2: `21 * 65 = 1365 % 100000 = 1365` 
> Step 3: `1365 * 65 = 88725 % 100000 = 88725` 
> Step 4: `88725 * 3 = 266175 % 100000 = 66175`
> Minimum steps taken to reach 66175 from 7 is 4.

---

## Constraints

* `1 <= arr.length <= 10^4`
* `1 <= arr[i] <= 10^4`
* `0 <= start, end < 100000`

---

![Minimum multiplications: what it asks](svgs/w3_ask.svg)

## Approach

* **Nodes** are the numbers `0 … 99999`. An **edge** is "multiply by any `arr[i]`, then `% 100000`", and every edge costs one step.
* All steps cost the same, so this is **BFS**. The first time `end` is seen is the minimum number of multiplications.
* **Why it always ends:** `% 100000` caps the graph at 100000 nodes, and the visited array processes each node at most once. If `end` is never reached, the queue empties and the answer is `-1`.

## My code

```cpp
class Solution{
public:
    int minimumMultiplications(vector<int> &arr,
                               int start, int end) {
        queue<pair<int,int>> q;
        q.push({start,0});
        vector<int> dist(100000, -1);
        dist[start]=1;

        while(q.size()>0){
            pair<int,int> p=q.front();
            q.pop();
            int val=p.first;
            int lvl=p.second;
            if(val==end) return lvl;
            for(int v:arr){

                int mul=(v*val)%100000;
                if(dist[mul]==1) continue;
                dist[mul]=1;
                q.push({mul,lvl+1});
            }
        }   

        return -1;         
   
    }
};

```

`dist` here is only a visited marker (`-1` = not seen, `1` = seen); the level travels inside the queue pair. So this is correct. A name like `visited` would just make the intent clearer.

![Q3 my code dry run](svgs/w3_dry.svg)

### Check after pop vs check before push

![Check after pop vs check before push](svgs/w3_two.svg)

* **Check after pop (my code):** simpler, and handles `start == end` for free. The `end` value sits in the queue for a while before it is caught.
* **Check before push (clean version):** returns the moment `end` is computed, but needs an explicit `if (start == end) return 0;`.
* **Overflow:** `v * val` is at most `10^4 × 99999 ≈ 10^9`, which fits in `int` (max about `2.1 × 10^9`), but only barely. Casting to `long long` is safer.

### Clean Version

```cpp
class Solution {
public:
    int minimumMultiplications(vector<int>& arr, int start, int end) {
        if (start == end) return 0;

        vector<bool> visited(100000, false);
        visited[start] = true;

        queue<pair<int,int>> q;
        q.push({start, 0});

        while (!q.empty()) {
            auto [val, lvl] = q.front();
            q.pop();

            for (int v : arr) {
                int mul = ((long long)v * val) % 100000;

                if (mul == end) return lvl + 1;   // check before pushing

                if (!visited[mul]) {
                    visited[mul] = true;
                    q.push({mul, lvl + 1});
                }
            }
        }

        return -1;
    }
};
```

![Q3 edge cases](svgs/w3edge_cases.svg)

---

# Q4 Path With Minimum Effort

## Problem Statement

You are a hiker preparing for an upcoming hike. You are given a 2D array `heights`, where `heights[row][col]` represents the height of cell `(row, col)`. You are situated in the top-left cell, `(0, 0)`, and you hope to travel to the bottom-right cell, `(rows-1, columns-1)` (i.e., **0-indexed**). You can move up, down, left, or right, and you wish to find a route that requires the minimum **effort**.

A route's **effort** is the **maximum absolute difference** in heights between two consecutive cells of the route.

Return the minimum **effort** required to travel from the top-left cell to the bottom-right cell.

---

## Examples

**Example 1**
> **Input:** `heights = [[1,2,2],[3,8,2],[5,3,5]]`
> **Output:** `2`
> **Explanation:** > The route of [1,3,5,3,5] has a maximum absolute difference of 2 in consecutive cells.
> This is better than the route of [1,2,2,2,5], where the maximum absolute difference is 3.

**Example 2**
> **Input:** `heights = [[1,2,3],[3,8,4],[5,3,5]]`
> **Output:** `1`
> **Explanation:** > The route of [1,2,3,4,5] has a maximum absolute difference of 1 in consecutive cells, which is better than route [1,3,5,3,5].

**Example 3**
> **Input:** `heights = [[1,2,1,1,1],[1,2,1,2,1],[1,2,1,2,1],[1,2,1,2,1],[1,1,1,2,1]]`
> **Output:** `0`
> **Explanation:** This route does not require any effort.

---

## Constraints

* `rows == heights.length`
* `columns == heights[i].length`
* `1 <= rows, columns <= 100`
* `1 <= heights[i][j] <= 10^6`

---

![Path with minimum effort: what it asks](svgs/w4_ask.svg)

## My sol

```cpp
class Solution {
    int gans=INT_MAX;
    vector<vector<int>> dir = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    bool isVisisted(int i, int j, int n, int m, vector<vector<int>> &mat) {
        if (i < 0 || i >= n || j < 0 || j >= m || mat[i][j] < 0) return true;
        return false;
    }
    void minEffort(int i, int j, int n, int m, vector<vector<int>> &mat,int temp) {
        if(i==n-1 && j==m-1)  gans=min(temp,gans);
        mat[i][j]=-mat[i][j];
        
        for(int k=0;k<4;k++){
            int newi=i+dir[k][0];
            int newj=j+dir[k][1];
            if(isVisisted(newi,newj,n,m,mat)==false){
                int tres= abs(-mat[i][j]-mat[newi][newj]);
                int tvar=max(tres,temp);
                minEffort(newi,newj,n,m,mat,tvar);
            }
        }

        mat[i][j]=-mat[i][j];
    }

   public:
    int MinimumEffort(vector<vector<int>> &mat) {
        int n = mat.size();
        int m = mat[0].size();
        minEffort(0, 0, n, m, mat,0);
        return gans;
    }
};

```

**Review:**
* **Logic is right.** It marks visited by negating the height, tracks the max difference along the path, and backtracks.
* **Exponential time.** It explores every simple path, so it is `O(4^(N×M))` and will TLE on a 100 × 100 grid.
* **No pruning.** It keeps going even when `tvar ≥ gans`. Recursing only `if (tvar < gans)` would cut a lot.
* **`gans` is never reset (bug, tested).** If the same `Solution` object is reused for several grids, the old minimum is kept. In my test with one object reused, it was wrong on 1110 of 1200 grids. Reset `gans = INT_MAX` at the start of `MinimumEffort`.

## The Right Approach — Dijkstra

* **Node** = cell, **edge** = move to a neighbour, **weight** = `|height difference|`.
* **Goal:** minimise the **maximum** weight on the route.
* The only change from standard Dijkstra is one line: `dist[v] = max(dist[u], w)` instead of `dist[u] + w`.

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
    vector<vector<int>> dir = {{1,0},{-1,0},{0,1},{0,-1}};

public:
    int MinimumEffort(vector<vector<int>>& mat) {
        int n = mat.size(), m = mat[0].size();

        // dist[i][j] = min effort to reach (i,j)
        vector<vector<int>> dist(n, vector<int>(m, INT_MAX));
        dist[0][0] = 0;

        // min heap: {effort, row, col}
        priority_queue<tuple<int,int,int>,
                       vector<tuple<int,int,int>>,
                       greater<>> pq;
        pq.push({0, 0, 0});

        while (!pq.empty()) {
            auto [effort, i, j] = pq.top();
            pq.pop();

            // reached destination
            if (i == n-1 && j == m-1) return effort;

            // stale entry
            if (effort > dist[i][j]) continue;

            for (auto& d : dir) {
                int ni = i + d[0];
                int nj = j + d[1];

                if (ni < 0 || ni >= n || nj < 0 || nj >= m) continue;

                // effort = max of current effort and this step's diff
                int newEffort = max(effort,
                                   abs(mat[i][j] - mat[ni][nj]));

                if (newEffort < dist[ni][nj]) {
                    dist[ni][nj] = newEffort;
                    pq.push({newEffort, ni, nj});
                }
            }
        }

        return dist[n-1][m-1];
    }
};
```

![Q4 Dijkstra dry run on Example 1](svgs/w4_dry.svg)

### Complexity

| | My DFS | Dijkstra |
|---|---|---|
| Time | `O(4^(N×M))` | `O(N×M × log(N×M))` |
| Space | `O(N×M)` recursion | `O(N×M)` dist + heap |

### How do you know it is Dijkstra, if it is not a shortest *sum*?

![Why Dijkstra for a max-effort path](svgs/w4_why.svg)

Ask three questions:
1. **Do the edges have different costs?** Yes, so it is not plain BFS, which works only when every step costs the same.
2. **Is it one optimal route from one source to one destination?** Yes, so neither DFS over all paths nor DP over all pairs is needed.
3. **Is "expand the cheapest first" safe?** Yes. Effort is a `max`, so it never decreases as a route gets longer. The first time a cell is popped, its effort is final.

All three are yes, so use Dijkstra. It works for any accumulated cost that never gets better as the route grows: a **sum** of positive weights, or a **max** as here. Similar problems are minimum-cost path (sum), minimum-effort or bottleneck path (max), and minimum multiplications (all steps equal, so BFS).

![Q4 edge cases](svgs/w4edge_cases.svg)

---

# Q5 Number of Ways to Arrive at Destination

This is LeetCode 1976.

### **Problem Statement**

You are in a city that consists of `n` intersections numbered from `0` to `n - 1` with bi-directional roads between some intersections. The inputs are generated such that you can reach any intersection from any other intersection and that there is at most one road between any two intersections.

You are given an integer `n` and a 2D integer array `roads` where `roads[i] = [ui, vi, timei]` means that there is a bi-directional road between intersections `ui` and `vi` that takes `timei` minutes to travel.

You want to know in how many ways you can travel from intersection `0` to intersection `n - 1` in the **shortest amount of time**.

Return the number of ways you can arrive at your destination in the shortest amount of time. Since the answer may be large, return it **modulo** `10^9 + 7`.

---

### **Examples**

**Example 1:**

* **Input:** `n = 7`, `roads = [[0,6,7],[0,1,2],[1,2,3],[1,3,3],[6,3,3],[3,5,1],[6,5,1],[2,5,1],[0,4,5],[4,6,2]]`
* **Output:** `4`
* **Explanation:** The shortest amount of time it takes to go from intersection `0` to intersection `6` is `7` minutes.
The four ways to get there in 7 minutes are:
* 0 ➝ 6
* 0 ➝ 4 ➝ 6
* 0 ➝ 1 ➝ 2 ➝ 5 ➝ 6
* 0 ➝ 1 ➝ 3 ➝ 5 ➝ 6

**Example 2:**

* **Input:** `n = 2`, `roads = [[1,0,10]]`
* **Output:** `1`
* **Explanation:** There is only one way to go from intersection `0` to intersection `1`, and it takes `10` minutes.

---

### **Constraints:**

* `1 <= n <= 200`
* `n - 1 <= roads.length <= n * (n - 1) / 2`
* `roads[i].length == 3`
* `0 <= ui, vi <= n - 1`
* `1 <= timei <= 10^9`
* `ui != vi`
* There is at most one road connecting any two intersections.
* You can reach any intersection from any other intersection.

![Number of ways to arrive: what it asks](svgs/w5_ask.svg)

## Approach

Run Dijkstra from 0, and keep `ways[v]` = the number of shortest routes found so far to `v`:
* **Strictly shorter** (`dist[u] + w < dist[v]`): set `dist[v]`, copy `ways[v] = ways[u]`, and push.
* **Equal** (`dist[u] + w == dist[v]`): `ways[v] += ways[u]` (mod `1e9 + 7`).
* `ways[src] = 1`, because there is exactly one way to get from the source to itself.

```cpp
class Solution {
    int dijkstra(int src, int n, vector<vector<pair<int, int>>>& adj) {
        int mod = 1e9 + 7;
        vector<int> dist(n, INT_MAX);
        vector<int> ways(n, 0);
        dist[src] = 0;
        ways[src] = 1;

        // min heap {distance, node}
        priority_queue<pair<int, int>, vector<pair<int, int>>, greater<>> pq;
        pq.push({0, src});

        while (!pq.empty()) {
            auto [d, u] = pq.top();
            pq.pop();

            // stale entry — already found better path
            if (d > dist[u]) continue;

            for (auto [v, w] : adj[u]) {
                if (dist[u] + w <= dist[v]) {
                    if (dist[u] + w < dist[v]) {
                        dist[v] = dist[u] + w;
                        ways[v] = ways[u];
                        pq.push({dist[v], v});
                    } else
                        ways[v] = (ways[v] + ways[u]) % mod;
                }
            }
        }
        return ways[n - 1];
    }

   public:
    int countPaths(int n, vector<vector<int>>& roads) {
        vector<vector<pair<int, int>>> adj(n);
        for (auto road : roads) {
            int u = road[0];
            int v = road[1];
            int wt = road[2];
            adj[u].push_back({v, wt});
            adj[v].push_back({u, wt});
        }
        return dijkstra(0, n, adj);
    }
};
```

![Q5 Dijkstra with ways dry run](svgs/w5_dry.svg)

> **Bug (tested):** `dist` is `vector<int>` and `timei` can be `10^9`, so `dist[u] + w` overflows once a route passes `2^31 - 1`.
> * **Failing input:** `n = 5` with roads `[0,4,1e9]`, `[0,1,5e8]`, `[1,4,5e8]`, `[0,2,1e9]`, `[2,3,1e9]`, `[3,4,1e9]`.
> * **Result:** the code returns **3** instead of **2**. The route `0 → 2 → 3 → 4` sums to `3e9`, which wraps to a negative number.
> * **Fix:** use `long long` for `dist`, the heap entries and the `dist[u] + w` sum (and `LLONG_MAX` as infinity). It passed all small-weight tests.

![Q5 edge cases](svgs/w5edge_cases.svg)
