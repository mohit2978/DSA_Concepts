## Question list

| # | Question | Source |
|---|---|---|
| 1 | [X of a Kind in a Deck of Cards](#q1-x-of-a-kind-in-a-deck-of-cards-leetcode-914) | LeetCode 914 |
| 2 | [Can Make Arithmetic Progression From Sequence](#q2-can-make-arithmetic-progression-from-sequence-leetcode-1502) | LeetCode 1502 |
| 3 | [Rabbits in Forest](#q3-rabbits-in-forest-leetcode-781) | LeetCode 781 |
| 4 | [Minimum Number of Refueling Stops](#q4-minimum-number-of-refueling-stops-leetcode-871) | LeetCode 871 |
| 5 | [Tricky Sorting Cost](#q5-tricky-sorting-cost-gfg) | GFG |
| 6 | [Array of Doubled Pairs](#q6-array-of-doubled-pairs-leetcode-954) | LeetCode 954 |
| 7 | [Second Highest Occurring Element](#q7-second-highest-occurring-element) |  |
| 8 | [Group Anagrams](#q8-group-anagrams-leetcode-49) | LeetCode 49 |

---

# Q1. X of a Kind in a Deck of Cards (LeetCode 914)

Link--> https://leetcode.com/problems/x-of-a-kind-in-a-deck-of-cards/

## Question

You are given an integer array `deck` where `deck[i]` represents the number written on the `i`-th card.

Partition the cards into **one or more groups** such that:

- Each group has **exactly** `x` cards where `x > 1`, and
- All the cards in one group have the same integer written on them.

Return `true` if such partition is possible, or `false` otherwise.

```text
Input:  deck = [1,2,3,4,4,3,2,1]
Output: true
Explanation: Possible partition [1,1],[2,2],[3,3],[4,4].

Input:  deck = [1,1,1,2,2,2,3,3]
Output: false
Explanation: No possible partition.
```

**Constraints**

- `1 <= deck.length <= 10^4`
- `0 <= deck[i] < 10^4`

## Explanation

### What does the question ask?

![1a question](svgs/1a_question.svg)

### Why gcd of the frequencies?

![1b gcd](svgs/1b_gcd.svg)

### How does the gcd function work?

![1c euclid](svgs/1c_euclid.svg)

### Why must gcdVal start with 0?

![1d zero](svgs/1d_zero.svg)

## Code: HashMap + gcd (Java)

```java
class Solution {
    private int gcd(int a,int b){
        return b==0?a:gcd(b,a%b);
    }
    public boolean hasGroupsSizeX(int[] deck) {
        Map<Integer,Integer>mp=new HashMap<>();
        for(int card:deck){
            mp.put(card,mp.getOrDefault(card,0)+1);
        }
        int gcdVal=0;
        for(var key:mp.keySet()){
            gcdVal=gcd(gcdVal,mp.get(key));
        }
        return gcdVal>1;
    }
}
```

## Another approach: sort (Java, new, the page has only the idea)

```java
class Solution {
    private int gcd(int a,int b){
        return b==0?a:gcd(b,a%b);
    }
    public boolean hasGroupsSizeX(int[] deck) {
        Arrays.sort(deck);
        int gcdVal = 0, count = 0;
        for (int i = 0; i < deck.length; i++) {
            count++;
            // the group of equal cards ends here
            if (i == deck.length - 1 || deck[i] != deck[i + 1]) {
                gcdVal = gcd(gcdVal, count);
                count = 0;
            }
        }
        return gcdVal > 1;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [1,2,3,4,4,3,2,1], answer true

![1e dry1](svgs/1e_dry1.svg)

### Dry Run 2: [1,1,1,2,2,2,3,3], answer false

![1f dry2](svgs/1f_dry2.svg)

### Dry Run 3 (sorting): [2,1,2,1,1,1], answer true

![1g dry3](svgs/1g_dry3.svg)

## Edge Cases

### 1. Only one card

![1x one](svgs/1x_one.svg)

### 2. All cards are the same

![1x same](svgs/1x_same.svg)

### 3. One card comes only once

![1x single](svgs/1x_single.svg)

### 4. Groups of 3

![1x three](svgs/1x_three.svg)

### 5. All cards are different

![1x diff](svgs/1x_diff.svg)

## Time Complexity: `O(n)`

![1y time](svgs/1y_time.svg)

## Space Complexity: `O(n)`

![1z space](svgs/1z_space.svg)

---

# Q2. Can Make Arithmetic Progression From Sequence (LeetCode 1502)

Link--> https://leetcode.com/problems/can-make-arithmetic-progression-from-sequence/

## Question

A sequence of numbers is called an **arithmetic progression** if the difference between any two consecutive elements is the same.

Given an array of numbers `arr`, return `true` if the array can be rearranged to form an **arithmetic progression**. Otherwise, return `false`.

```text
Input:  arr = [3,5,1]
Output: true
Explanation: We can reorder the elements as [1,3,5] or [5,3,1] with differences 2 and -2
             respectively, between each consecutive elements.

Input:  arr = [1,2,4]
Output: false
Explanation: There is no way to reorder the elements to obtain an arithmetic progression.
```

**Constraints**

- `2 <= arr.length <= 1000`
- `-10^6 <= arr[i] <= 10^6`

## Explanation

### What does the question ask?

![2a question](svgs/2a_question.svg)

### Priority queue: Java and C++

![2b java cpp](svgs/2b_java_cpp.svg)

### Heap or sort?

![2c heap sort](svgs/2c_heap_sort.svg)

## Code: priority queue (Java)

```java
class Solution {
    public boolean canMakeArithmeticProgression(int[] arr) {
        PriorityQueue<Integer>pq=new PriorityQueue<>();
        for(var el:arr){
            pq.add(el);
        }
        int a=pq.remove();
        int an=pq.remove();
        int prevd=an-a;
        a=an;
        while(pq.size()>0){
            an=pq.remove();
            int d=an-a;
            if(d!=prevd) return false;
            a=an;
        }
        return true;
    }
}
```

## Code: simple sort (Java)

```java
class Solution {
    public boolean canMakeArithmeticProgression(int[] arr) {
        Arrays.sort(arr);
        int diff = arr[1] - arr[0];
        for (int i = 1; i < arr.length; i++)
            if ((arr[i] - arr[i - 1]) != diff)
                return false;
        return true;
    }
}
```

## Detailed Dry Runs

### Dry Run 1 (heap): [3,5,1], answer true

![2d dry1](svgs/2d_dry1.svg)

### Dry Run 2 (heap): [1,2,4], answer false

![2e dry2](svgs/2e_dry2.svg)

### Dry Run 3 (sort): [9,1,5,13], answer true

![2f dry3](svgs/2f_dry3.svg)

## Edge Cases

### 1. Only two numbers: always true

![2x two](svgs/2x_two.svg)

### 2. All numbers are the same: difference 0

![2x same](svgs/2x_same.svg)

### 3. Negative numbers

![2x neg](svgs/2x_neg.svg)

### 4. One repeated number

![2x dup](svgs/2x_dup.svg)

### 5. The last difference is wrong

![2x last](svgs/2x_last.svg)

## Time Complexity: `O(n log n)`

![2y time](svgs/2y_time.svg)

## Space Complexity: `O(n) heap, O(1) sort`

![2z space](svgs/2z_space.svg)

---

# Q3. Rabbits in Forest (LeetCode 781)

Link--> https://leetcode.com/problems/rabbits-in-forest/

## Question

There is a forest with an unknown number of rabbits. We asked n rabbits **"How many rabbits have the same color as you?"** and collected the answers in an integer array `answers` where `answers[i]` is the answer of the `i`-th rabbit.

Given the array `answers`, return the minimum number of rabbits that could be in the forest.

```text
Input:  answers = [1,1,2]
Output: 5
Explanation: The two rabbits that answered "1" could both be the same color, say red.
The rabbit that answered "2" can't be red or the answers would be inconsistent.
Say the rabbit that answered "2" was blue.
Then there should be 2 other blue rabbits in the forest that didn't answer into the array.
The smallest possible number of rabbits is therefore 5: 3 that answered plus 2 that didn't.

Input:  answers = [10,10,10]
Output: 11
```

**Constraints**

- `1 <= answers.length <= 1000`
- `0 <= answers[i] < 1000`

## Explanation

### What does the question ask?

![3a question](svgs/3a_question.svg)

### A full colour can not take one more

![3b full](svgs/3b_full.svg)

### My first thought, and its mistake

![3c wrong](svgs/3c_wrong.svg)

### Ceil without the ceil function

![3d ceil](svgs/3d_ceil.svg)

### How to loop over a HashMap

![3e iterate](svgs/3e_iterate.svg)

## My first thought (wrong formula)

```java
int val = mp.get(key);
int group = val % key;
if (group == 0) count += val;
else count += (val * key) + key;      // wrong
```

## Code (Java)

```java
class Solution {
    public int numRabbits(int[] answers) {
        Map<Integer,Integer>mp=new HashMap<>();
        for(var ans:answers){
            mp.put(ans+1,mp.getOrDefault(ans+1,0)+1);
        }
        int cnt=0;
        for(var key:mp.keySet()){
            int val=mp.get(key);
            cnt+=((key+val-1)/key)*key;
        }
        return cnt;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [1,1,2], answer 5

![3f dry1](svgs/3f_dry1.svg)

### Dry Run 2: [10,10,10], answer 11

![3g dry2](svgs/3g_dry2.svg)

### Dry Run 3: the 22 rabbits of the pages, group by group

![3h dry3](svgs/3h_dry3.svg)

### Dry Run 4 (formula): the same 22 rabbits

![3i dry4](svgs/3i_dry4.svg)

### Dry Run 5 (formula): [1,1,2]

![3j dry5](svgs/3j_dry5.svg)

## Edge Cases

### 1. All say 0

![3x zero](svgs/3x_zero.svg)

### 2. Exactly full

![3x full](svgs/3x_full.svg)

### 3. One more than full

![3x over](svgs/3x_over.svg)

### 4. One rabbit

![3x one](svgs/3x_one.svg)

## Time Complexity: `O(n)`

![3y time](svgs/3y_time.svg)

## Space Complexity: `O(n)`

![3z space](svgs/3z_space.svg)

---

# Q4. Minimum Number of Refueling Stops (LeetCode 871)

Link--> https://leetcode.com/problems/minimum-number-of-refueling-stops/

## Question

A car travels from a starting position to a destination which is `target` miles east of the starting position.

There are gas stations along the way. The gas stations are represented as an array `stations` where `stations[i] = [position_i, fuel_i]` indicates that the `i`-th gas station is `position_i` miles east of the starting position and has `fuel_i` liters of gas.

The car starts with an infinite tank of gas, which initially has `startFuel` liters of fuel in it. It uses one liter of gas per one mile that it drives. When the car reaches a gas station, it may stop and refuel, transferring all the gas from the station into the car.

Return the minimum number of refueling stops the car must make in order to reach its destination. If it cannot reach the destination, return `-1`.

Note that if the car reaches a gas station with `0` fuel left, the car can still refuel there. If the car reaches the destination with `0` fuel left, it is still considered to have arrived.

```text
Input:  target = 1, startFuel = 1, stations = []
Output: 0
Explanation: We can reach the target without refueling.

Input:  target = 100, startFuel = 1, stations = [[10,100]]
Output: -1
Explanation: We can not reach the target (or even the first gas station).

Input:  target = 100, startFuel = 10, stations = [[10,60],[20,30],[30,30],[60,40]]
Output: 2
Explanation: We start with 10 liters of fuel.
We drive to position 10, expending 10 liters of fuel. We refuel from 0 liters to 60 liters of gas.
Then, we drive from position 10 to position 60 (expending 50 liters of fuel),
and refuel from 10 liters to 50 liters of gas. We then drive to and reach the target.
We made 2 refueling stops along the way, so we return 2.
```

**Constraints**

- `1 <= target, startFuel <= 10^9`
- `0 <= stations.length <= 500`
- `1 <= position_i < position_(i+1) < target`
- `1 <= fuel_i < 10^9`

## Explanation

### What does the question ask?

![4a question](svgs/4a_question.svg)

### Why a priority queue?

![4b why pq](svgs/4b_why_pq.svg)

### Doubt: can a big fuel that was left behind be used later?

![4c left behind](svgs/4c_left_behind.svg)

## My first code (wrong)

```java
class Solution {
    public int minRefuelStops(int target, int startFuel, int[][] stations) {
        PriorityQueue<Integer>pq=new PriorityQueue<>((a,b)->b-a);
        int range=startFuel;
        int station=0;
        while(range<target){
            int i=0;                             // wrong place
            while(stations[i][0]<range){         // must be <=, and i < length
                pq.add(stations[i][1]);
                i++;
            }
            int fuel=pq.remove();
            range+=fuel;
            station++;
        }
        return station;
    }
}
```

### Mistake 1: int i = 0 inside the loop uses a station again

![4d mistake i](svgs/4d_mistake_i.svg)

### Mistake 2: < instead of <=

![4e mistake lt](svgs/4e_mistake_lt.svg)

## My second code (still wrong)

```java
class Solution {
    public int minRefuelStops(int target, int startFuel, int[][] stations) {
        PriorityQueue<Integer>pq=new PriorityQueue<>((a,b)->b-a);
        int range=startFuel;
        int station=0;
        int i=0;
        while(range<target){
            while(i<stations.length && stations[i][0]<=range){
                pq.add(stations[i][1]);
                i++;
            }
            int fuel=pq.remove();                // crashes if pq is empty
            range+=fuel;
            station++;
        }
        return range>=target?station:-1;
    }
}
```

### Mistake 3: remove() without checking the heap

![4f mistake empty](svgs/4f_mistake_empty.svg)

## Final code (Java, 3 ms)

```java
class Solution {
    public int minRefuelStops(int target, int startFuel, int[][] stations) {
        PriorityQueue<Integer>pq=new PriorityQueue<>((a,b)->b-a);
        int range=startFuel;
        int station=0;
        int i=0;
        while(range<target){
            while(i<stations.length && stations[i][0]<=range){
                pq.add(stations[i][1]);
                i++;
            }
            if(pq.size()<1) return -1;
            int fuel=pq.remove();
            range+=fuel;
            station++;
        }
        return station;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: target = 100, startFuel = 10, example 3

![4g dry1](svgs/4g_dry1.svg)

### Dry Run 2: target = 100, startFuel = 1, [[10,100]], answer -1

![4h dry2](svgs/4h_dry2.svg)

### Dry Run 3: target = 1, startFuel = 1, no station

![4i dry3](svgs/4i_dry3.svg)

### Dry Run 4: the first example of the pages (start 40)

![4j dry4](svgs/4j_dry4.svg)

### Dry Run 5: target = 100, startFuel = 10, [[10,40]]

![4k dry5](svgs/4k_dry5.svg)

## Edge Cases

### 1. The start fuel is enough

![4x enough](svgs/4x_enough.svg)

### 2. Reaching everything with 0 fuel left

![4x exact](svgs/4x_exact.svg)

### 3. Every station is needed

![4x all](svgs/4x_all.svg)

### 4. A gap that is too big

![4x gap](svgs/4x_gap.svg)

### 5. One big station is enough

![4x big](svgs/4x_big.svg)

## Time Complexity: `O(n log n)`

![4y time](svgs/4y_time.svg)

## Space Complexity: `O(n)`

![4z space](svgs/4z_space.svg)

---

# Q5. Tricky Sorting Cost (GFG)

## Question

Given an array `arr[]` of `N` elements containing first `N` positive integers. You have to sort the integers in ascending order by the following operation. Operation is to pick an integer and place it at end or at start. Every such operation increases cost by one. The task is to sort the array in the minimum cost.

```text
Input:  N = 3, arr = {2, 1, 3}
Output: 1
Explanation: Place 1 at start.

Input:  N = 4, arr = {4, 3, 1, 2}
Output: 2
Explanation: First place 3 at end then 4 at end.
```

**Constraints**

- `1 <= N <= 10^5`
- `1 <= arr[i] <= 10^5`
- Expected time `O(N)`, expected auxiliary space `O(N)`

## Explanation

### What does the question ask?

![5a question](svgs/5a_question.svg)

### The idea: keep the longest continuous set

![5b idea](svgs/5b_idea.svg)

### Why continuous, and not only increasing?

![5c continuous](svgs/5c_continuous.svg)

### Useful map functions

![5d functions](svgs/5d_functions.svg)

## Code (Java)

```java
class Solution{
    static int sortingCost(int N, int arr[]){
        int mx=0;
        Map<Integer,Integer>mp=new HashMap<>();
        for(int i=0;i<N;i++){
            int val=arr[i];
            if(mp.containsKey(val-1)==true){
                mp.put(val,mp.get(val-1)+1);
            }
            else mp.put(val,1);
            mx=Math.max(mx,mp.get(val));
        }
        return N-mx;
    }
}
```

## Shorter code (Java)

```java
class Solution{
    static int sortingCost(int N, int arr[]){
        int mx=0;
        Map<Integer,Integer>mp=new HashMap<>();
        for(int i=0;i<N;i++){
            int val=arr[i];
            mp.put(val,mp.getOrDefault(val-1,0)+1);
            mx=Math.max(mx,mp.get(val));
        }
        return N-mx;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: {2,1,3}, answer 1

![5e dry1](svgs/5e_dry1.svg)

### Dry Run 2: {4,3,1,2}, answer 2

![5f dry2](svgs/5f_dry2.svg)

### Dry Run 3: the 8 numbers of the page, answer 4

![5g dry3](svgs/5g_dry3.svg)

## Edge Cases

### 1. Only one number

![5x one](svgs/5x_one.svg)

### 2. Already sorted

![5x sorted](svgs/5x_sorted.svg)

### 3. Reverse order: N - 1 moves

![5x rev](svgs/5x_rev.svg)

### 4. Only the last number is wrong

![5x last](svgs/5x_last.svg)

### 5. The set is in the middle

![5x mid](svgs/5x_mid.svg)

## Time Complexity: `O(N)`

![5y time](svgs/5y_time.svg)

## Space Complexity: `O(N)`

![5z space](svgs/5z_space.svg)

---

# Q6. Array of Doubled Pairs (LeetCode 954)

Link--> https://leetcode.com/problems/array-of-doubled-pairs/

## Question

Given an integer array of even length `arr`, return `true` if it is possible to reorder `arr` such that `arr[2 * i + 1] = 2 * arr[2 * i]` for every `0 <= i < len(arr) / 2`, or `false` otherwise.

```text
Input:  arr = [3,1,3,6]
Output: false

Input:  arr = [2,1,2,6]
Output: false

Input:  arr = [4,-2,2,-4]
Output: true
Explanation: We can take two groups, [-2,-4] and [2,4] to form [-2,-4,2,4] or [2,4,-2,-4].
```

**Constraints**

- `2 <= arr.length <= 3 * 10^4`
- `arr.length` is even.
- `-10^5 <= arr[i] <= 10^5`

## Explanation

### What does the question ask?

![6a question](svgs/6a_question.svg)

### My first approach: only the odd elements

![6b first](svgs/6b_first.svg)

### Why half for negatives, and double for positives?

![6c half double](svgs/6c_half_double.svg)

### Three small points

![6d points](svgs/6d_points.svg)

## First code (Java, with a special case for 0)

```java
class Solution {
    public boolean canReorderDoubled(int[] arr) {
        Arrays.sort(arr);
        Map<Integer,Integer>mp=new HashMap<>();
        for(var val:arr){
            mp.put(val,mp.getOrDefault(val,0)+1);
        }
        for(var v:arr){
            int key=v;
            int key1=-1;
            if(mp.get(key)>0){
                if(v<0){
                    if(key%2!=0) return false;
                    key1=key/2;
                }
                else if(v>0)
                    key1=key*2;
                else if(v==0){
                    if(mp.get(v)%2!=0) return false;
                    key1=0;
                }
                if(mp.containsKey(key1)==false || mp.get(key1)==0){
                    return false;
                }
                mp.put(key,mp.get(key)-1);
                mp.put(key1,mp.get(key1)-1);
            }
        }
        return true;
    }
}
```

## Shorter code (Java)

```java
class Solution {
    public boolean canReorderDoubled(int[] arr) {
        Arrays.sort(arr);
        Map<Integer,Integer>mp=new HashMap<>();
        for(var val:arr){
            mp.put(val,mp.getOrDefault(val,0)+1);
        }
        for(var v:arr){
            int key=v;
            int key1=-1;
            if(mp.get(key)>0){
                if(v<0){
                    if(key%2!=0) return false;
                    key1=key/2;
                }
                else
                    key1=key*2;
                if(mp.containsKey(key1)==false || mp.get(key1)==0){
                    return false;
                }
                mp.put(key,mp.get(key)-1);
                mp.put(key1,mp.get(key1)-1);
            }
        }
        return true;
    }
}
```

## With an ordered map, no sort (Java, new, the page has only the idea)

```java
class Solution {
    public boolean canReorderDoubled(int[] arr) {
        TreeMap<Integer,Integer> mp = new TreeMap<>();   // the keys are always sorted
        for (int val : arr)
            mp.put(val, mp.getOrDefault(val, 0) + 1);

        for (int key : mp.keySet()) {
            int freq = mp.get(key);
            if (freq == 0) continue;
            if (key < 0 && key % 2 != 0) return false;
            int key1 = key < 0 ? key / 2 : key * 2;
            if (key == 0) {
                if (freq % 2 != 0) return false;
                continue;
            }
            if (mp.getOrDefault(key1, 0) < freq) return false;
            mp.put(key1, mp.get(key1) - freq);           // all equal keys together
        }
        return true;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: [4,-4,4,8,2,-2,-4,-8] (the page), answer true

![6e dry1](svgs/6e_dry1.svg)

### Dry Run 2: [3,1,3,6], answer false

![6f dry2](svgs/6f_dry2.svg)

### Dry Run 3: [2,1,2,6], answer false

![6g dry3](svgs/6g_dry3.svg)

### Dry Run 4: [4,-2,2,-4], answer true

![6h dry4](svgs/6h_dry4.svg)

## Edge Cases

### 1. Two zeros

![6x zero](svgs/6x_zero.svg)

### 2. One zero

![6x zero1](svgs/6x_zero1.svg)

### 3. A negative odd number

![6x oddneg](svgs/6x_oddneg.svg)

### 4. A negative odd number is the biggest one

![6x negfalse](svgs/6x_negfalse.svg)

### 5. A chain: 1 2 4 8

![6x chain](svgs/6x_chain.svg)

### 6. The same pair two times

![6x four](svgs/6x_four.svg)

## Time Complexity: `O(n log n)`

![6y time](svgs/6y_time.svg)

## Space Complexity: `O(n)`

![6z space](svgs/6z_space.svg)

---

# Q7. Second Highest Occurring Element

## Question

Given an array of `n` integers, find the second highest occurring element in the array.

If there are multiple elements with the same second-highest frequency, return the **smallest** among them.

If there is no second highest occurring element (e.g., all elements have the same frequency or there is only one distinct element), return **-1**.

```text
Input:  nums = [1, 2, 2, 3, 3, 3]
Output: 2
Explanation: The highest frequency is 3 (element 3). The second highest frequency is 2 (element 2).

Input:  nums = [4, 4, 5, 5, 6, 7]
Output: 6
Explanation: The highest frequency is 2 (4 and 5). The second highest is 1 (6 and 7), the smallest is 6.

Input:  nums = [10, 10, 10]
Output: -1
Explanation: There is only one distinct element, so no second highest frequency exists.
```

**Constraints**

- `1 <= n <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

## Explanation

### What does the question ask?

![7a question](svgs/7a_question.svg)

### Cases for one element (right code)

![7b cases](svgs/7b_cases.svg)

## My first code (wrong)

```java
class Solution {
    public int secondMostFrequentElement(int[] nums) {
        Map<Integer, Integer> mp = new HashMap<>();
        for (int val : nums) {
            mp.put(val, mp.getOrDefault(val, 0) + 1);
        }
        int firstmax = nums[0], secondMax = -1;

        for (var p : mp.entrySet()) {
            int key = p.getKey(), freq = p.getValue();
            if (freq >= mp.get(firstmax)) {
                if (freq > mp.get(firstmax)) secondMax = firstmax;
                firstmax = key;
            } else if (freq >= mp.getOrDefault(secondMax, 0)) {
                secondMax = freq > mp.getOrDefault(secondMax, 0) ? key : Math.min(key, secondMax);
            }
        }
        return secondMax;
    }
}
```

### Dry run of the wrong code: 5 5 5 3 3 3 1 1 1 4 4 4 4

![7c wrong](svgs/7c_wrong.svg)

## Right code (Java)

```java
class Solution {
    public int secondMostFrequentElement(int[] nums) {
        Map<Integer, Integer> mp = new HashMap<>();
        for (int val : nums) {
            mp.put(val, mp.getOrDefault(val, 0) + 1);
        }
        int firstmax = nums[0], secondMax = -1;

        for (var p : mp.entrySet()) {
            int key = p.getKey(), freq = p.getValue();
            if (freq >= mp.get(firstmax)) {
                if (freq > mp.get(firstmax)) secondMax = firstmax;
                firstmax = freq > mp.get(firstmax) ? key : Math.min(key, firstmax);
            } else if (freq >= mp.getOrDefault(secondMax, 0)) {
                secondMax = freq > mp.getOrDefault(secondMax, 0) ? key : Math.min(key, secondMax);
            }
        }
        return secondMax;
    }
}
```

### Dry run of the right code: the same array

![7d right](svgs/7d_right.svg)

### One problem is left: the element -1 is in the array

![7e minus1](svgs/7e_minus1.svg)

### C++ only: mp[secondMax] inserts a key

![7f cpp](svgs/7f_cpp.svg)

## Safe code (Java, new, works also with the element -1)

```java
class Solution {
    public int secondMostFrequentElement(int[] nums) {
        Map<Integer, Integer> mp = new HashMap<>();
        for (int val : nums)
            mp.put(val, mp.getOrDefault(val, 0) + 1);

        int f1 = 0, f2 = 0;                       // biggest and second biggest frequency
        for (int freq : mp.values()) {
            if (freq > f1) {
                f2 = f1;
                f1 = freq;
            } else if (freq < f1 && freq > f2) {
                f2 = freq;
            }
        }
        if (f2 == 0) return -1;

        int ans = Integer.MAX_VALUE;              // smallest element with frequency f2
        for (var p : mp.entrySet())
            if (p.getValue() == f2)
                ans = Math.min(ans, p.getKey());
        return ans;
    }
}
```

### Dry run of the safe code: [-1,-1,-1,4]

![7g safe](svgs/7g_safe.svg)

### Dry run of the safe code: 5 5 5 3 3 3 1 1 1 4 4 4 4

![7h safe2](svgs/7h_safe2.svg)

## Detailed Dry Runs

### Dry Run 1: [1,2,2,3,3,3], answer 2

![7i dry1](svgs/7i_dry1.svg)

### Dry Run 2: [4,4,5,5,6,7], answer 6

![7j dry2](svgs/7j_dry2.svg)

### Dry Run 3: [10,10,10], answer -1

![7k dry3](svgs/7k_dry3.svg)

## Edge Cases

### 1. Only one element

![7x one](svgs/7x_one.svg)

### 2. All have the same frequency

![7x same](svgs/7x_same.svg)

### 3. Many elements with the second frequency

![7x tie](svgs/7x_tie.svg)

### 4. Negative elements

![7x neg](svgs/7x_neg.svg)

### 5. Nums[0] is the answer

![7x first](svgs/7x_first.svg)

## Time Complexity: `O(n)`

![7y time](svgs/7y_time.svg)

## Space Complexity: `O(n)`

![7z space](svgs/7z_space.svg)

---

# Q8. Group Anagrams (LeetCode 49)

Link--> https://leetcode.com/problems/group-anagrams/

## Question

Given an array of strings `strs`, group the anagrams together. You can return the answer in any order.

An anagram is a word formed by rearranging the letters of another word, using all the original letters exactly once.

```text
Input:  strs = ["eat","tea","tan","ate","nat","bat"]
Output: [["bat"],["nat","tan"],["ate","eat","tea"]]
Explanation: "eat", "tea", "ate" use the same letters; so do "tan" and "nat"; "bat" is alone.

Input:  strs = [""]
Output: [[""]]

Input:  strs = ["a"]
Output: [["a"]]
```

**Constraints**

- `1 <= strs.length <= 10^4`
- `0 <= strs[i].length <= 100`
- `strs[i]` consists of lowercase English letters.

## Explanation

### What does the question ask?

![8a question](svgs/8a_question.svg)

### The key: 26 letter counts

Two strings are anagrams exactly when every letter appears the same number of times in both. So the 26 counts are a key that is the same for all anagrams and different for everything else. The `#` before each count keeps the numbers apart: without it, counts (1, 11) and (11, 1) would both become "111".

![8b key](svgs/8b_key.svg)

## Code: counting key (Java)

```java
import java.util.*;

public class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        if (strs == null || strs.length == 0) {
            return new ArrayList<>();
        }

        Map<String, List<String>> map = new HashMap<>();

        for (String s : strs) {
            int[] count = new int[26];
            for (char c : s.toCharArray()) {
                count[c - 'a']++;
            }

            // Build a delimiter-separated key, e.g., "#1#0#0#0#1..."
            StringBuilder sb = new StringBuilder();
            for (int i = 0; i < 26; i++) {
                sb.append('#').append(count[i]);
            }
            String key = sb.toString();

            map.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
        }

        return new ArrayList<>(map.values());
    }
}
```

## Another approach: sorted key (Java, new)

Sort the letters of each string and use the sorted string as the key. It is shorter to write, but sorting costs O(k log k) per string, so the counting key above is the better approach for long strings. No approach beats O(n · k), because every character has to be read at least once.

```java
import java.util.*;

class SolutionSorted {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> map = new HashMap<>();
        for (String s : strs) {
            char[] chars = s.toCharArray();
            Arrays.sort(chars);
            String key = new String(chars);
            map.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
        }
        return new ArrayList<>(map.values());
    }
}
```

## Detailed Dry Runs

### Dry Run 1 (counting key): ["eat","tea","tan","ate","nat","bat"]

![8c dry1](svgs/8c_dry1.svg)

### Dry Run 2 (sorted key): ["listen","silent","enlist","google","gogole","cat","act","tac"]

![8d dry2](svgs/8d_dry2.svg)

## Edge Cases

![8x edge cases](svgs/8xedge_cases.svg)

## Time and Space Complexity

- **Counting key:** time `O(n · (k + 26))` = `O(n · k)`, where n is the number of strings and k the longest length. Each string is counted once (k steps) and its key has 26 numbers.
- **Sorted key:** time `O(n · k log k)`.
- **Space (both):** `O(n · k)` for the map: every string is stored once, plus one key per group.

![8y complexity](svgs/8y_complexity.svg)
