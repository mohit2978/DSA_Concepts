# Q1. Max Consecutive Ones (LeetCode 485)

Link--> https://leetcode.com/problems/max-consecutive-ones/

## Question

Given a binary array `nums`, return the maximum number of consecutive `1`'s in the array.

### Examples

```text
Input:  nums = [1,1,0,1,1,1]
Output: 3
Explanation: The first two digits or the last three digits are consecutive 1s.
             The maximum number of consecutive 1s is 3.

Input:  nums = [1,0,1,1,0,1]
Output: 2
```

### Constraints

- `1 <= nums.length <= 10^5`
- `nums[i]` is either `0` or `1`.

## Explanation

### What does the question ask?

![1a question](svgs/1a_question.svg)

### Is lastOne needed?

![1b lastone](svgs/1b_lastone.svg)

## Code (Java, with lastOne)

```java
class Solution {
    public int findMaxConsecutiveOnes(int[] nums) {
        int lastOne=-1;
        int len=0;
        int res=0;
        for(int i=0;i<nums.length;i++){
            if(nums[i]==1){
                lastOne=i;
                len++;
                res=Math.max(len,res);
            }else{
                lastOne=-1;
                len=0;
            }
        }
        return res;
    }
}
```

## Code without lastOne (Java, this also works)

```java
class Solution {
    public int findMaxConsecutiveOnes(int[] nums) {
        int len=0;
        int res=0;
        for(int i=0;i<nums.length;i++){
            if(nums[i]==1){
                len++;
                res=Math.max(len,res);
            }else{
                len=0;
            }
        }
        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [1,1,0,1,1,1], answer 3

![1c dry1](svgs/1c_dry1.svg)

### Dry Run 2: [1,0,1,1,0,1], answer 2

![1d dry2](svgs/1d_dry2.svg)

## Edge Cases

![1edge cases](svgs/1edge_cases.svg)

## Time Complexity: `O(n)`

- One loop over the array, O(1) work per element.

## Space Complexity: `O(1)`

- Only `len` and `res`.

---

# Q2. String Modification (GFG)

## Question

Given a string with repeated characters, the task is to complete the function `rearrangeString` which rearranges characters in a string so that no two adjacent characters are the same.

**Note:** It may be assumed that the string has only lowercase English alphabets and such transformation is always always possible.

### Examples

```text
Input:  S = aaabc
Output: 1
Explanation: We can transform the string to abaca.

Input:  S = aaabb
Output: 1
Explanation: We can transform the string to ababa.
```

### Constraints

- `1 <= N <= 10^5`
- Expected time `O(N * log N)`, expected auxiliary space `O(constant)`

## Explanation

### The idea

![2a idea](svgs/2a_idea.svg)

### Pair class: Java and C++

![2b pair](svgs/2b_pair.svg)

## Code (Java)

```java
class Solution {
    static class pair {
        int character, freq;
        pair(int character, int freq) {
            this.character = character;
            this.freq = freq;
        }
    }

    public static String rearrangeString(String str)
    {
        int [] freq=new int[26];
        for(int i=0;i<str.length();i++){
            char ch=str.charAt(i);
            freq[ch-'a']++;
        }
        PriorityQueue<pair>pq=new PriorityQueue<>((a,b)->(b.freq-a.freq));
        for(int i=0;i<26;i++){
            if(freq[i]>0){
                pq.add(new pair(i,freq[i]));
            }
        }
        StringBuilder sb=new StringBuilder();
        pair prev=null;
        while(pq.size()>0){
            pair rem=pq.remove();
            rem.freq--;
            char ch=(char)('a'+rem.character);
            sb.append(ch);
            if(prev!=null && prev.freq>0) pq.add(prev);
            prev=rem;
        }
        return sb.toString();
    }
}
```

## Detailed Dry Runs

### Dry Run 1: "aaabc"

![2c dry1](svgs/2c_dry1.svg)

### Dry Run 2: "aaabb"

![2d dry2](svgs/2d_dry2.svg)

### Dry Run 3: "aabbcc"

![2e dry3](svgs/2e_dry3.svg)

## Edge Cases

![2edge cases](svgs/2edge_cases.svg)

## Time Complexity: `O(N log 26) = O(N)`

- Every character is taken out of the heap once.
- The heap has at most 26 pairs, so every add and remove is O(log 26), a constant.

## Space Complexity: `O(1)`

- `freq` has 26 places and the heap has at most 26 pairs (not counting the output string).

---

# Q3. Grid Illumination (LeetCode 1001)

Link--> https://leetcode.com/problems/grid-illumination/

## Question

There is a 2D `grid` of size `n x n` where each cell of this grid has a lamp that is initially **turned off**.

You are given a 2D array of lamp positions `lamps`, where `lamps[i] = [row_i, col_i]` indicates that the lamp at `grid[row_i][col_i]` is **turned on**. Even if the same lamp is listed more than once, it is turned on.

When a lamp is turned on, it **illuminates its cell** and **all other cells** in the same **row, column, or diagonal**.

You are also given another 2D array `queries`, where `queries[j] = [row_j, col_j]`. For the `j`-th query, determine whether `grid[row_j][col_j]` is illuminated or not. After answering the `j`-th query, **turn off** the lamp at `grid[row_j][col_j]` and its **8 adjacent lamps** if they exist. A lamp is adjacent if its cell shares either a side or corner with `grid[row_j][col_j]`.

Return an array of integers `ans`, where `ans[j]` should be `1` if the cell in the `j`-th query was illuminated, or `0` if the lamp was not.

### Examples

```text
Input:  n = 5, lamps = [[0,0],[4,4]], queries = [[1,1],[1,0]]
Output: [1,0]

Input:  n = 5, lamps = [[0,0],[4,4]], queries = [[1,1],[1,1]]
Output: [1,1]

Input:  n = 5, lamps = [[0,0],[0,4]], queries = [[0,4],[0,1],[1,4]]
Output: [1,1,0]
```

### Constraints

- `1 <= n <= 10^9`
- `0 <= lamps.length <= 20000`
- `0 <= queries.length <= 20000`
- `lamps[i].length == 2`
- `0 <= row_i, col_i < n`
- `queries[j].length == 2`
- `0 <= row_j, col_j < n`

## Explanation

### What does the question ask?

![3a question](svgs/3a_question.svg)

### Why x + y and x - y for the diagonals?

![3b diag](svgs/3b_diag.svg)

### The lamp key: (x, y) → x * n + y

![3c key](svgs/3c_key.svg)

## Code (Java)

```java
class Solution {
    private void illuminate(int x,int y,Map<Integer,Integer>rm,
    Map<Integer,Integer>cm,Map<Integer,Integer>xPym,
    Map<Integer,Integer>xMym,Map<Integer,Boolean>lampsm,int n){
        if(lampsm.containsKey(x*n+y)==false){
            rm.put(x,rm.getOrDefault(x,0)+1);
            cm.put(y,cm.getOrDefault(y,0)+1);
            xPym.put(x+y,xPym.getOrDefault(x+y,0)+1);
            xMym.put(x-y,xMym.getOrDefault(x-y,0)+1);
            lampsm.put(x*n+y,true);
        }
    }
    private boolean check(int x,int y,Map<Integer,Integer>rm,
    Map<Integer,Integer>cm,Map<Integer,Integer>xPym,
    Map<Integer,Integer>xMym,Map<Integer,Boolean>lampsm,int n){
        return rm.getOrDefault(x,0)>0||
        cm.getOrDefault(y,0)>0||
        xPym.getOrDefault(x+y,0)>0||
        xMym.getOrDefault(x-y,0)>0;
    }
    private void offBulb(int x,int y,Map<Integer,Integer>rm,
    Map<Integer,Integer>cm,Map<Integer,Integer>xPym,
    Map<Integer,Integer>xMym,Map<Integer,Boolean>lampsm,int n,int[][] dir){
        for(int [] d:dir){
            int newx=x+d[0];
            int newy=y+d[1];
            if(newx<0 || newx>=n ||newy<0 || newy>=n ) continue;
            if(lampsm.containsKey(newx*n+newy)==true){
                lampsm.remove(newx*n+newy);
                rm.put(newx,rm.getOrDefault(newx,0)-1);
                cm.put(newy,cm.getOrDefault(newy,0)-1);
                xPym.put(newx+newy,xPym.getOrDefault(newx+newy,0)-1);
                xMym.put(newx-newy,xMym.getOrDefault(newx-newy,0)-1);
            }
        }
    }
    public int[] gridIllumination(int n, int[][] lamps, int[][] queries) {
        Map<Integer,Integer>rm=new HashMap<>();
        Map<Integer,Integer>cm=new HashMap<>();
        Map<Integer,Integer>xPym=new HashMap<>();
        Map<Integer,Integer>xMym=new HashMap<>();
        Map<Integer,Boolean>lampsm=new HashMap<>();
        int [] ans=new int[queries.length];
        for(var lamp:lamps){
            illuminate(lamp[0],lamp[1],rm,cm,xPym,xMym,lampsm,n);
        }
        int[][] dir={{1,0},{-1,0},{0,1},{0,-1},{1,1},{1,-1},{-1,1},{-1,-1},{0,0}};
        for(int i=0;i<queries.length;i++){
            if(check(queries[i][0],queries[i][1],rm,cm,xPym,xMym,lampsm,n)==true)
                ans[i]=1;
            offBulb(queries[i][0],queries[i][1],rm,cm,xPym,xMym,lampsm,n,dir);
        }
        return ans;
    }
}
```

### Without the bounds check

![3d bug](svgs/3d_bug.svg)

## Detailed Dry Runs

### Dry Run 1: example 1, answer [1, 0]

![3e dry1](svgs/3e_dry1.svg)

### Dry Run 2: example 2, answer [1, 1]

![3e dry2](svgs/3e_dry2.svg)

### Dry Run 3: example 3, answer [1, 1, 0]

![3e dry3](svgs/3e_dry3.svg)

## Edge Cases

![3edge cases](svgs/3edge_cases.svg)

## Time Complexity: `O(L + Q)`

- Every lamp is added once: O(1) map updates.
- Every query does 1 check and looks at 9 cells: O(1).
- L = lamps, Q = queries.

## Space Complexity: `O(L)`

- The 4 count maps and `lampsm` have at most one entry per lamp.

---

# Q4. Pairs of Non Coinciding Points (GFG)

## Question

In a given cartesian plane, there are `N` points. We need to find the number of pairs of points `(A, B)` such that

- Point A and Point B do not coincide.
- Manhattan Distance and the Euclidean Distance between the points should be equal.

**Note:** Pair of 2 points (A,B) is considered different from pair of 2 points (B,A).

Manhattan Distance = `|x2 - x1| + |y2 - y1|`

Euclidean Distance = `((x2 - x1)^2 + (y2 - y1)^2)^0.5`, where points are `(x1, y1)` and `(x2, y2)`.

### Examples

```text
Input:  N = 2, X = {1, 7}, Y = {1, 5}
Output: 0
Explanation: None of the pairs of points have equal Manhattan and Euclidean distance.

Input:  N = 3, X = {1, 2, 1}, Y = {2, 3, 3}
Output: 2
Explanation: The pairs {(1,2), (1,3)} and {(1,3), (2,3)} have equal Manhattan and Euclidean distance.
```

### Constraints

- `1 <= N <= 10^5`
- `-10^9 <= X[i], Y[i] <= 10^9`
- Expected time `O(N)`, expected auxiliary space `O(N)`

## Explanation

### What does the question ask?

![4a question](svgs/4a_question.svg)

### The math

![4b math](svgs/4b_math.svg)

### How to count pairs, and why subtract

![4c count](svgs/4c_count.svg)

## Code (Java)

```java
class Solution {
    static int numOfPairs(int[] X, int[] Y, int N) {
        int res=0;
        Map<Integer,Integer>xMap=new HashMap<>();
        for(int x:X){
            xMap.put(x,xMap.getOrDefault(x,0)+1);
        }
        for(int x :xMap.keySet()){
            int val=xMap.get(x);
            res+=((val*(val-1))/2);
        }
        Map<Integer,Integer>yMap=new HashMap<>();
        for(int y:Y){
            yMap.put(y,yMap.getOrDefault(y,0)+1);
        }
        for(int y :yMap.keySet()){
            int val=yMap.get(y);
            res+=((val*(val-1))/2);
        }
        Map<String,Integer>xyMap=new HashMap<>();
        for(int i=0;i<N;i++){
            int x=X[i];
            int y=Y[i];
            xyMap.put(x+"#"+y,xyMap.getOrDefault(x+"#"+y,0)+1);
        }
        int xyres=0;
        for(var key :xyMap.keySet()){
            int val=xyMap.get(key);
            xyres+=(val*(val-1))/2;
        }
        res-=(2*xyres);

        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: the points of the page (2,4), (2,1), (4,3), (6,3)

![4d dry1](svgs/4d_dry1.svg)

### Dry Run 2: (1,1) three times, (1,4), (5,1)

![4e dry2](svgs/4e_dry2.svg)

## Edge Cases

![4edge cases](svgs/4edge_cases.svg)

## Time Complexity: `O(N)`

- Three loops over the points to build the maps, and loops over the keys (at most N each).
- Brute force checks every pair: O(N^2).

## Space Complexity: `O(N)`

- Three maps with at most N keys each.

---

# Q5. Length of the Largest Subarray with Contiguous Elements (GFG, Set 2)

## Question

Given an array of integers, find the length of the longest subarray which contains numbers that can be arranged in a continuous sequence.

### Examples

```text
Input:  arr[] = {10, 12, 11}
Output: 3

Input:  arr[] = {10, 12, 12, 10, 10, 11, 10}
Output: 2
```

### Constraints

- Duplicates are allowed (Set 2)

## Explanation

### The idea (no duplicates)

![5b idea](svgs/5b_idea.svg)

## Code (Java, written from the logic of the pages)

```java
class Solution {
    static int findLength(int[] arr, int n) {
        int maxLen = 1;
        for (int i = 0; i < n; i++) {
            Set<Integer> set = new HashSet<>();          // duplicates break the sequence
            int min = arr[i], max = arr[i];
            for (int j = i; j < n; j++) {
                if (set.contains(arr[j])) break;
                set.add(arr[j]);
                min = Math.min(min, arr[j]);
                max = Math.max(max, arr[j]);
                if (max - min == j - i)                 // j - i + 1 values fill min ... max
                    maxLen = Math.max(maxLen, j - i + 1);
            }
        }
        return maxLen;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: the page array, answer 5

![5c dry1](svgs/5c_dry1.svg)

### Dry Run 2: [10,12,11], answer 3

![5d dry2](svgs/5d_dry2.svg)

### Dry Run 3: [10,12,12,10,10,11,10], answer 2

![5e dry3](svgs/5e_dry3.svg)

## Edge Cases

![5edge cases](svgs/5edge_cases.svg)

## Time Complexity: `O(n^2)`

- Every start `i`, and every end `j` after it.
- min, max and the set update in O(1) for each new element.

## Space Complexity: `O(n)`

- The set of the current window.

---

# Q6. Random Pick with Blacklist (LeetCode 710)

Link--> https://leetcode.com/problems/random-pick-with-blacklist/

## Question

You are given an integer `n` and an array of **unique** integers `blacklist`. Design an algorithm to pick a random integer in the range `[0, n - 1]` that is **not** in `blacklist`. Any integer that is in the mentioned range and not in `blacklist` should be **equally likely** to be returned.

Optimize your algorithm such that it minimizes the number of calls to the **built-in** random function of your language.

Implement the `Solution` class:

- `Solution(int n, int[] blacklist)` Initializes the object with the integer `n` and the blacklisted integers `blacklist`.
- `int pick()` Returns a random integer in the range `[0, n - 1]` and not in `blacklist`.

### Examples

```text
Input:  ["Solution", "pick", "pick", "pick", "pick", "pick", "pick", "pick"]
        [[7, [2, 3, 5]], [], [], [], [], [], [], []]
Output: [null, 0, 4, 1, 6, 1, 0, 4]
Explanation: 0, 1, 4 and 6 must be equally likely (probability 1/4).
```

### Constraints

- `1 <= n <= 10^9`
- `0 <= blacklist.length <= min(10^5, n - 1)`
- `0 <= blacklist[i] < n`
- All the values of `blacklist` are **unique**.
- At most `2 * 10^4` calls will be made to `pick`.

## Explanation

### The idea

![6a idea](svgs/6a_idea.svg)

## Code (Java, 56 ms)

```java
class Solution {
    int range;
    Set<Integer>setOfInvalid;
    Map<Integer,Integer>mp;
    Random r;
    public Solution(int n, int[] blacklist) {
        range=n-blacklist.length;
        r=new Random();
        setOfInvalid=new HashSet<>();
        mp=new HashMap<>();
        for(var el:blacklist){
            setOfInvalid.add(el);
        }
        int curr=range;
        for(var el:blacklist){
            if(el<range){
                while(setOfInvalid.contains(curr)){
                    curr++;
                }
                mp.put(el,curr++);
            }
        }

    }

    public int pick() {
        int res=r.nextInt(range);
        if(mp.containsKey(res)){
            res=mp.get(res);
        }
        return res;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: n = 7, blacklist [2,3,5]

![6b dry1](svgs/6b_dry1.svg)

### Dry Run 2: n = 15, blacklist [3,6,9,12,14] (the page)

![6c dry2](svgs/6c_dry2.svg)

## Edge Cases

![6edge cases](svgs/6edge_cases.svg)

## Time Complexity: `O(B) constructor, O(1) pick`

- The set and the map are built in one pass over the blacklist.
- `curr` only moves forward, at most B extra steps.
- pick: one random call and one map lookup.

## Space Complexity: `O(B)`

- The set and the map hold at most B = blacklist.length numbers.

---

# Q7. Insert Delete GetRandom O(1) (LeetCode 380)

Link--> https://leetcode.com/problems/insert-delete-getrandom-o1/

## Question

Implement the `RandomizedSet` class:

- `RandomizedSet()` Initializes the `RandomizedSet` object.
- `bool insert(int val)` Inserts an item `val` into the set if not present. Returns `true` if the item was not present, `false` otherwise.
- `bool remove(int val)` Removes an item `val` from the set if present. Returns `true` if the item was present, `false` otherwise.
- `int getRandom()` Returns a random element from the current set of elements (it's guaranteed that at least one element exists when this method is called). Each element must have the **same probability** of being returned.

You must implement the functions of the class such that each function works in **average** `O(1)` time complexity.

### Examples

```text
Input:  ["RandomizedSet", "insert", "remove", "insert", "getRandom", "remove", "insert", "getRandom"]
        [[], [1], [2], [2], [], [1], [2], []]
Output: [null, true, false, true, 2, true, false, 2]
```

### Constraints

- `-2^31 <= val <= 2^31 - 1`
- At most `2 * 10^5` calls will be made to `insert`, `remove`, and `getRandom`.
- There will be **at least one** element in the data structure when `getRandom` is called.

## Explanation

### The idea: ArrayList + HashMap

![7a idea](svgs/7a_idea.svg)

## Code (Java)

```java
class RandomizedSet {
    List<Integer>list;
    Map<Integer,Integer>mp;
    Random r;
    public RandomizedSet() {
        list=new ArrayList<>();
        mp=new HashMap<>();
        r=new Random();
    }

    public boolean insert(int val) {
        if(mp.containsKey(val)) return false;
        list.add(val);
        mp.put(val,list.size()-1);
        return true;
    }
    private void swap(int i,int j){
        list.set(i,list.get(i)^list.get(j));
        list.set(j,list.get(i)^list.get(j));
        list.set(i,list.get(i)^list.get(j));
    }

    public boolean remove(int val) {
        if(mp.containsKey(val)==false) return false;
        if(mp.get(val)!=list.size()-1){
            int oIdx=mp.get(val);
            int lVal=list.get(list.size()-1);
            swap(mp.get(val),list.size()-1);
            mp.put(val,list.size()-1);
            mp.put(lVal,oIdx);
        }
        list.remove(list.size()-1);
        mp.remove(val);
        return true;
    }

    public int getRandom() {
        int res=r.nextInt(list.size());
        return list.get(res);
    }
}
```

## Detailed Dry Runs

### Dry Run 1: the LeetCode example

![7b dry1](svgs/7b_dry1.svg)

### Dry Run 2: remove from the middle

![7c dry2](svgs/7c_dry2.svg)

## Edge Cases

![7edge cases](svgs/7edge_cases.svg)

## Time Complexity: `O(1) average for every function`

- HashMap get, put and remove are O(1) on average.
- ArrayList add and remove of the LAST element are O(1).

## Space Complexity: `O(n)`

- The list and the map hold every value once.

---

# Q8. Insert Delete GetRandom O(1) - Duplicates allowed (LeetCode 381)

Link--> https://leetcode.com/problems/insert-delete-getrandom-o1-duplicates-allowed/

## Question

`RandomizedCollection` is a data structure that contains a collection of numbers, possibly duplicates (i.e., a multiset). It should support inserting and removing specific elements and also reporting a random element.

Implement the `RandomizedCollection` class:

- `RandomizedCollection()` Initializes the empty `RandomizedCollection` object.
- `bool insert(int val)` Inserts an item `val` into the multiset, even if the item is already present. Returns `true` if the item is not present, `false` otherwise.
- `bool remove(int val)` Removes an item `val` from the multiset if present. Returns `true` if the item is present, `false` otherwise. Note that if `val` has multiple occurrences in the multiset, we only remove one of them.
- `int getRandom()` Returns a random element from the current multiset of elements. The probability of each element being returned is **linearly related** to the number of the same values the multiset contains.

You must implement the functions of the class such that each function works on **average** `O(1)` time complexity.

### Examples

```text
Input:  ["RandomizedCollection", "insert", "insert", "insert", "getRandom", "remove", "getRandom"]
        [[], [1], [1], [2], [], [1], []]
Output: [null, true, false, true, 2, true, 1]
Explanation: getRandom should return 1 with probability 2/3, or 2 with probability 1/3.
```

### Constraints

- `-2^31 <= val <= 2^31 - 1`
- At most `2 * 10^5` calls in total will be made to `insert`, `remove`, and `getRandom`.
- There will be **at least one** element in the data structure when `getRandom` is called.

## Explanation

### Duplicates: HashMap value → SET of indexes

![8a idea](svgs/8a_idea.svg)

## My first code (wrong)

```java
class RandomizedCollection {
    List<Integer>list;
    Map<Integer,Set<Integer>>mp;
    Random r;

    public RandomizedCollection() {
        list=new ArrayList<>();
        mp=new HashMap<>();
        r=new Random();
    }

    public boolean insert(int val) {
        list.add(val);
        if(mp.containsKey(val)==false){
            mp.put(val,new HashSet<>());
            mp.get(val).add(list.size()-1);
            return true;
        }
        mp.get(val).add(list.size()-1);
        return false;
    }
    private void swap(int i,int j){
        list.set(i,list.get(i)^list.get(j));
        list.set(j,list.get(i)^list.get(j));
        list.set(i,list.get(i)^list.get(j));
    }
    public boolean remove(int val) {
        if(mp.containsKey(val)==false) return false;
        if(list.get(list.size()-1)!=val){
            int oIdx=mp.get(val).iterator().next();
            int lVal=list.get(list.size()-1);
            swap(oIdx,list.size()-1);
            mp.get(val).remove(oIdx);
            mp.get(val).add(list.size()-1);
            mp.get(lVal).remove(list.size()-1);
            mp.get(lVal).add(oIdx);
        }
        list.remove(list.size()-1);
        mp.get(val).remove(list.size()-1);      // the size already changed
        if(mp.get(val).size()==0) mp.remove(val);
        return true;
    }

    public int getRandom() {
        int res=r.nextInt(list.size());
        return list.get(res);
    }
}
```

### Wrong code: insert 1, remove 1, insert 1

![8c wrong](svgs/8c_wrong.svg)

### Fix: save the index before removing

![8d fix](svgs/8d_fix.svg)

## Accepted code (Java)

```java
class RandomizedCollection {
    List<Integer>list;
    Map<Integer,Set<Integer>>mp;
    Random r;

    public RandomizedCollection() {
        list=new ArrayList<>();
        mp=new HashMap<>();
        r=new Random();
    }

    public boolean insert(int val) {
        list.add(val);
        boolean res=false;
        if(mp.containsKey(val)==false){
            mp.put(val,new HashSet<>());
            res=true;
        }
        mp.get(val).add(list.size()-1);
        return res;
    }
    private void swap(int i,int j){
        int oVal=list.get(i);
        int nVal=list.get(j);
        list.set(j,oVal);
        list.set(i,nVal);
        mp.get(oVal).remove(i);
        mp.get(oVal).add(j);
        mp.get(nVal).remove(j);
        mp.get(nVal).add(i);
    }
    public boolean remove(int val) {
        if(mp.containsKey(val)==false) return false;
        if(list.get(list.size()-1)!=val){
            int oIdx=mp.get(val).iterator().next();
            int lVal=list.get(list.size()-1);
            swap(oIdx,list.size()-1);
        }
        int lidx=list.size()-1;
        list.remove(lidx);
        mp.get(val).remove(lidx);
        if(mp.get(val).size()==0) mp.remove(val);
        return true;
    }

    public int getRandom() {
        int res=r.nextInt(list.size());
        return list.get(res);
    }
}
```

## Detailed Dry Runs

### Dry Run 1: the LeetCode example

![8b dry1](svgs/8b_dry1.svg)

### Dry Run 2: many copies

![8e dry2](svgs/8e_dry2.svg)

## Edge Cases

![8edge cases](svgs/8edge_cases.svg)

## Time Complexity: `O(1) average for every function`

- HashMap and HashSet operations are O(1) on average.
- iterator().next() on a HashSet is O(1) on average.
- Only the last element of the list is removed.

## Space Complexity: `O(n)`

- The list has every copy, and the sets together hold one index per copy.

---

# Q9. Anagram Palindrome (GFG)

## Question

Given a string `S`, check if characters of the given string can be rearranged to form a palindrome.

**Note:** You have to return `1` if it is possible to convert the given string into palindrome else return `0`.

### Examples

```text
Input:  S = "geeksogeeks"
Output: Yes
Explanation: The string can be converted into a palindrome: geeksoskeeg

Input:  S = "geeksforgeeks"
Output: No
Explanation: The given string can't be converted into a palindrome.
```

### Constraints

- `1 <= |S| <= 10^6`
- Expected time `O(|S|)`, expected auxiliary space `O(distinct characters)`

## Explanation

### When can a palindrome be made?

![9a idea](svgs/9a_idea.svg)

## Code (Java)

```java
class Sol
{
    int isPossible (String S)
    {
        int[] freq=new int[26];
        for(int i=0;i<S.length();i++){
            char ch=S.charAt(i);
            freq[ch-'a']++;
        }
        int cnt=0;
        for(int i=0;i<26;i++){
            if(freq[i]%2!=0) cnt++;
            if(cnt>1) return 0;
        }
        return 1;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: "geeksogeeks", answer 1

![9b dry1](svgs/9b_dry1.svg)

### Dry Run 2: "geeksforgeeks", answer 0

![9c dry2](svgs/9c_dry2.svg)

## Edge Cases

![9edge cases](svgs/9edge_cases.svg)

## Time Complexity: `O(|S|)`

- One loop to count, one loop over 26 letters.

## Space Complexity: `O(1)`

- 26 counters.

---

# Q10. Group Anagrams (LeetCode 49)

Link--> https://leetcode.com/problems/group-anagrams/

## Question

Given an array of strings `strs`, group **the anagrams** together. You can return the answer in **any order**.

An **Anagram** is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.

### Examples

```text
Input:  strs = ["eat","tea","tan","ate","nat","bat"]
Output: [["bat"],["nat","tan"],["ate","eat","tea"]]

Input:  strs = [""]
Output: [[""]]

Input:  strs = ["a"]
Output: [["a"]]
```

### Constraints

- `1 <= strs.length <= 10^4`
- `0 <= strs[i].length <= 100`
- `strs[i]` consists of lowercase English letters.

## Explanation

### The idea: anagrams have the same key

![10a idea](svgs/10a_idea.svg)

### Why the "-" in the frequency key?

![10b dash](svgs/10b_dash.svg)

## Code: frequency key (Java)

```java
class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String,List<String>>mp=new HashMap<>();
        for(String str:strs){
            int[] map=new int[26];
            for(char ch:str.toCharArray()){
                map[ch-'a']++;
            }
            StringBuilder key=new StringBuilder();
            for(int val:map){
                key.append(val);
                key.append("-");
            }
            String keystr=key.toString();
            if(mp.containsKey(keystr)==false){
                mp.put(keystr,new ArrayList<>());
            }
            mp.get(keystr).add(str);
        }
        List<List<String>>res=new ArrayList<>();
        for(var list:mp.values()){
            res.add(list);
        }
        return res;
    }
}
```

## Code: sorted key (Java, said to be the fastest)

```java
class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        if (strs.length == 0) {
            return new ArrayList<>();
        }

        Map<String, List<String>> map = new HashMap<>();

        for (String i : strs) {
            char[] chars = i.toCharArray();
            Arrays.sort(chars);
            String sortedStr = String.valueOf(chars);

            if (!map.containsKey(sortedStr)) {
                map.put(sortedStr, new ArrayList<>());
            }

            map.get(sortedStr).add(i);
        }
        return new ArrayList<>(map.values());
    }
}
```

## Detailed Dry Runs

### Dry Run 1 (sorted key): the LeetCode example

![10c dry1](svgs/10c_dry1.svg)

## Edge Cases

![10edge cases](svgs/10edge_cases.svg)

## Time Complexity: `Frequency key: O(n x (k + 26)),   sorted key: O(n x k log k)`

- n words, k = length of a word.
- Counting is O(k), building the key is O(26).
- Sorting one word is O(k log k).

## Space Complexity: `O(n x k)`

- The map stores every word once, plus one key per group.

---

# Old handwritten pages

Everything above covers these pages. Delete this section together with the jpg files after checking.

![alt text](<003grid illumination random pick anagrams_240508_231454.jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(1).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(2).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(3).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(4).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(5).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(6).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(7).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(8).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(9).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(10).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(11).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(12).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(13).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(14).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(15).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(16).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(17).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(18).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(19).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(20).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(21).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(22).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(23).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(24).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(25).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(26).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(27).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(28).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(29).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(30).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(31).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(32).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(33).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(34).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(35).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(36).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(37).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(38).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(39).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(40).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(41).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(42).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(43).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(44).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(45).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(46).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(47).jpg>) ![alt text](<003grid illumination random pick anagrams_240508_231454(48).jpg>)
