

Four questions: **Job Sequencing using DSU**, **Little Alawn's Puzzle**, **Journey to the Moon** and **Euler Circuit and Path**.

---

# Q1. Job Sequencing Problem (GfG, Medium)

### Problem description

Given a set of `N` jobs where each job `i` has a deadline and a profit associated with it.

Each job takes **1** unit of time to complete and only one job can be scheduled at a time. We earn the profit of a job if and only if the job is completed by its deadline.

Find the **number of jobs done** and the **maximum profit**.

Jobs are given in the form `(Job id, Deadline, Profit)`.

### Constraints

- `1 <= N <= 10^5`
- `1 <= Deadline <= N`
- `1 <= Profit <= 500`
- Expected time `O(N log N)`, expected auxiliary space `O(N)`.

### Examples

- **Example 1:** `N = 4, Jobs = {(1,4,20),(2,1,10),(3,1,40),(4,1,30)}` → `2 60`. Job1 and Job3 can be done, with maximum profit 60 (20 + 40).
- **Example 2:** `N = 5, Jobs = {(1,2,100),(2,1,19),(3,2,27),(4,1,25),(5,1,15)}` → `2 127`. 2 jobs can be done, with maximum profit 127 (100 + 27).

![Job sequencing: what it asks](svgs/be1_ask.svg)

### Java code (greedy + DSU for the latest free slot)

```java
class Solution
{
        class DSU{
        private int[] par;
        private int[] rank;
        private int[] size;
        DSU(int v){
            par=new int[v];
            rank=new int[v];
            size=new int[v];
            Arrays.fill(par,-1);
        }
        public void makeSet(int v){
            par[v]=v;
            rank[v]=0;
            size[v]=1;
        }
        public int getsize(int v){
            int p=this.find(v);
            return size[p];
        }
        public int find(int v){
            if(par[v]==-1) return -1;
            if(v==par[v]) return v;
            int parent=find(par[v]);
            par[v]=parent;
            return parent;
        }
        private void unionHelper(int p1,int p2){
        if(p1<p2) par[p2]=p1;
        else  par[p1]=p2;
        }
        public void union(int v1,int v2){
            int p1=this.find(v1);
            int p2=this.find(v2);
            if(p1!=p2) this.unionHelper(p1,p2);
        }
    }
    int[] JobScheduling(Job arr[], int n)
    {
        int [] res=new int[2];
        Arrays.sort(arr,(a,b)->b.profit-a.profit);
        int maxDl=0;
        for(var job:arr){

            if(job.deadline>maxDl)
                maxDl=job.deadline;
        }
        DSU d=new DSU(maxDl+1);
        for(var job:arr){
            int dl=job.deadline;
            int pf=job.profit;
            if(d.find(dl)==0) continue;
            if(d.find(dl)==-1){
                d.makeSet(dl);
                res[0]++;
                res[1]+=pf;
                if(d.find(dl-1)==-1) d.makeSet(dl-1);
                d.union(dl,dl-1);
            }
            else{
                int par=d.find(dl);
                res[0]++;
                res[1]+=pf;
                if(d.find(par-1)==-1) d.makeSet(par-1);
                d.union(dl,par-1);
            }
        }
        return res;

    }
}
```

### The logic

- **Greedy:** sort the jobs by profit (high → low). Put each job in the **latest free slot ≤ its deadline**, so earlier slots stay free for jobs with small deadlines.
- Walking left to find a free slot can cost `O(deadline)` per job. DSU finds it in about `O(1)`.
- **The DSU idea:**
  - `find(d)` returns the latest **free** slot ≤ `d`.
  - When slot `t` is filled, `union(t, t − 1)` links it to the slots on its left.
  - `unionHelper` always makes the **smaller index** the root (`if(p1<p2) par[p2]=p1`), so a root is always a free slot. That is why plain union by rank is not used here.
- **Three cases in the loop:**
  - `find(dl) == 0`: slots `1..dl` are all filled (`0` means "no slot left") → `continue`.
  - `find(dl) == -1`: slot `dl` was never touched → it is free. Fill it, then `makeSet(dl-1)` if needed and `union(dl, dl-1)`.
  - Otherwise `par = find(dl)` is the latest free slot on the left. Fill it, then `union(dl, par-1)`, because `par` is now filled too.
- `DSU d = new DSU(maxDl+1)` only needs as many slots as the largest deadline.

![The logic: greedy by profit plus latest free slot with DSU](svgs/be1_logic.svg)

### Dry run

Jobs `a(3,50) b(3,70) c(2,20) d(1,10) e(4,80) f(3,60) g(4,90) h(2,100)`, written as `(deadline, profit)`.

![Q1 code dry run on 8 jobs](svgs/be1_dry.svg)

### Time and space complexity

- **Time:** `O(N log N)` for the sort plus `O(N · α(N))` for the DSU calls → `O(N log N)`.
- **Space:** `O(maxDeadline) ≤ O(N)` for `par[]`, `rank[]` and `size[]`.

![Q1 edge cases](svgs/be1edge_cases.svg)

---

# Q2. Little Alawn's Puzzle (Codeforces 1534C)

### Problem description

The puzzle is a `2 × n` grid where each row is a permutation of the numbers `1, 2, 3, …, n`.

The puzzle is **solved** when no numbers in the same column or the same row are equal. The only allowed move is to **swap the two numbers in a column**.

Starting from an initial **solved** configuration, find the number of possible solved configurations that can be reached only by swapping numbers in columns. As the answer can be very large, print it modulo `10^9 + 7`.

### Constraints

- Time limit 2.5 s, memory limit 256 MB.
- `1 <= t <= 10^4` test cases.
- `2 <= n <= 4 · 10^5`.
- Each row is a permutation of `1..n`, and the numbers in each column are distinct.
- The sum of `n` over all test cases does not exceed `4 · 10^5`.

### Example

```text
input
2
4
1 4 2 3
3 2 1 4
8
2 6 5 1 4 3 7 8
3 8 7 5 1 2 4 6

output
2
8
```

The two configurations for the first test are:
- `[1,4,2,3]` in the first row and `[3,2,1,4]` in the second;
- `[3,2,1,4]` in the first row and `[1,4,2,3]` in the second.

![Little Alawn's puzzle: what it asks](svgs/be2_ask.svg)

### Java code (DSU with union by rank + binary exponentiation)

```java
import java.util.*;

public class Cf{
    public static class DSU{
        private int[] par;
        private int[] rank;

        DSU(int v){
            par=new int[v];
            rank=new int[v];
            Arrays.fill(par,-1);
        }
        public void makeSet(int v){
            par[v]=v;
            rank[v]=0;
        }
        public int getcomp(){
            int comp=0;
            for(int i=0;i<par.length;i++){
                if(par[i]==i) comp++;
            }
            return comp;
        }
        public int find(int v){
            if(par[v]==-1) return -1;
            if(v==par[v]) return v;
            int parent=find(par[v]);
            par[v]=parent;
            return parent;
        }
        private void unionHelper(int p1,int p2){
            if(rank[p1]==rank[p2]){
                par[p1]=p2;
                rank[p2]++;
            }
            else if(rank[p1]<rank[p2]){
                par[p1]=p2;
            }
            else{
                par[p2]=p1;
            }
        }
        public void union(int v1,int v2){
            int p1=this.find(v1);
            int p2=this.find(v2);
            if(p1!=p2) this.unionHelper(p1,p2);
        }
    }
    static int mod=(int)1e9+7;
    public static int bExp(int exp){
        if(exp==0) return 1;
        long res=1;
        long base=2;
        while(exp>0){
            if(exp%2==1) {
               res=((res)%mod*(base)%mod)%mod;
            }
            base=((base)%mod*(base)%mod)%mod;
            exp=exp/2;
        }
        return (int)res;
    }

    public static void main(String[] args) {
        Scanner sc=new Scanner(System.in);
        int test_case=sc.nextInt();
        for(int t=0;t<test_case;t++){
            int n=sc.nextInt();
            int[]arr1=new int[n];
            int[]arr2=new int[n];
            for(int i=0;i<n;i++){
              arr1[i]=sc.nextInt();

            }
            for(int i=0;i<n;i++){
                arr2[i]=sc.nextInt();

             }
            DSU d=new DSU(n+1);
            for(int i=0;i<n;i++){
                int v1=arr1[i];
                int v2=arr2[i];
                if(d.find(v1)==-1) d.makeSet(v1);
                if(d.find(v2)==-1) d.makeSet(v2);
                d.union(v1, v2);
            }
            int v=bExp(d.getcomp());
            System.out.println(v);
        }
    }
}
```

### The logic

- Swapping one column makes a value appear twice in a row. That forces the column holding the other copy to swap too, and so on, around a closed chain.
  - For example, in the 8-column test, swapping column `(2,3)` forces `(3,2)`. Swapping `(6,8)` forces `(8,6)`.
- Treat every column `(top, bottom)` as an **edge** between two values. Every value appears once in each row, so every value has degree 2 and the graph is a set of **cycles**.
- A cycle has exactly **2** states: all its columns swapped, or none. Different cycles are independent.
- **Answer = 2^(number of components)**, mod `1e9+7`. The 8-column test has 3 components, so 2³ = 8. The 4-column test has 1 component, so 2¹ = 2.
- The DSU counts components (`getcomp()` counts `par[i] == i`; index 0 stays `-1`). `bExp` computes the power in `O(log)`.
- In binary exponentiation, always store `base` and `res` **mod 1e9+7** in a `long`. Otherwise the values overflow.

![The logic: columns are edges, answer is 2 to the power components](svgs/be2_logic.svg)

### Dry runs

![Q2 code dry run on n = 8](svgs/be2_dry.svg)

Binary exponentiation on a bigger exponent:

![Binary exponentiation dry run bExp(40)](svgs/be2_bexp.svg)

### Time and space complexity

- **Time:** `O(n · α(n))` per test for the unions, `O(n)` for `getcomp()`, and `O(log n)` for `bExp`. That is `O(Σn · α)` overall.
- **Space:** `O(n)` for `arr1`, `arr2`, `par[]` and `rank[]`.

![Q2 edge cases](svgs/be2edge_cases.svg)

---

# Q3. Journey to the Moon (HackerRank)

### Problem description

The member states of the UN are planning to send 2 people to the moon. They want them to be from different countries. You are given a list of pairs of astronaut IDs. Each pair is made of astronauts from the **same country**. Determine how many pairs of astronauts from **different countries** they can choose from.

**Function:** `journeyToMoon(int n, int astronaut[p][2])` returns the number of valid pairs.

**Input format:** the first line has two integers `n` and `p`, the number of astronauts and the number of pairs. Each of the next `p` lines has 2 space-separated astronaut IDs who share the same nationality.

### Constraints

- `1 <= n <= 10^5`
- `1 <= p <= 10^4`

### Examples

- `n = 4, astronaut = [1,2], [2,3]` → `3`. The countries are `[0]` and `[1,2,3]`, so the pairs are `[0,1], [0,2], [0,3]`.
- **Sample 0:**
  ```text
  5 3
  0 1
  2 3
  0 4
  ```
  Output `6`. `[0,1,4]` are one country and `[2,3]` another, so the pairs are `[0,2], [0,3], [1,2], [1,3], [4,2], [4,3]`.
- **Sample 1:** `4 1` / `0 2` → `5`. `[0,2]` share a country, while 1 and 3 are alone. The pairs are `[0,1], [0,3], [1,2], [1,3], [2,3]`.

![Journey to the moon: what it asks](svgs/be3_ask.svg)

### Java code (DSU with union by size)

There is no code for this question on the handwritten pages, so this Java version is new. I tested it against a brute force.

```java
class Result {
    static int[] par, size;

    static int find(int x) {
        if (par[x] == x) return x;
        return par[x] = find(par[x]);          // path compression
    }

    static void union(int a, int b) {
        int pa = find(a), pb = find(b);
        if (pa == pb) return;
        if (size[pa] < size[pb]) { int t = pa; pa = pb; pb = t; }
        par[pb] = pa;                           // smaller set under bigger set
        size[pa] += size[pb];
    }

    public static long journeyToMoon(int n, List<List<Integer>> astronaut) {
        par = new int[n];
        size = new int[n];
        for (int i = 0; i < n; i++) { par[i] = i; size[i] = 1; }

        for (List<Integer> p : astronaut) union(p.get(0), p.get(1));

        long ans = 0, seen = 0;                 // seen = astronauts in countries already counted
        for (int i = 0; i < n; i++) {
            if (find(i) == i) {                 // i is the root of one country
                ans += (long) size[i] * seen;   // pair this country with every earlier one
                seen += size[i];
            }
        }
        return ans;
    }
}
```

### The logic

- Astronauts of the same country form a **connected component**. Find the components and their **sizes** with DSU.
- Every astronaut can pair with every astronaut of a **different** component. For sizes 3 and 2, that gives `3 × 2 = 6` pairs.
- With many countries, do not multiply every pair of countries. Keep a running sum instead: `ans += size × seen`, where `seen` is the number of astronauts in the countries already counted.
- Check: `ans = C(n, 2) − Σ C(size, 2)`.
- Use `long`. For `n = 10^5` the answer is about `5 × 10^9`, which is more than `int` can hold.

![The logic: count pairs across countries with a running sum](svgs/be3_logic.svg)

### Dry run

`n = 10`, pairs `(0,1) (2,3) (0,4) (5,6) (6,7) (1,4)` → countries `{0,1,4}, {2,3}, {5,6,7}, {8}, {9}`.

![Q3 code dry run on n = 10](svgs/be3_dry.svg)

### Time and space complexity

- **Time:** `O((n + p) · α(n))`, which is about `O(n + p)`.
- **Space:** `O(n)` for `par[]` and `size[]`.

![Q3 edge cases](svgs/be3edge_cases.svg)

---

# Q4. Euler Circuit and Path (GfG, Medium)

### Hamiltonian vs Euler (theory)

- **Hamiltonian path:** visit the whole graph without visiting any **vertex** twice.
- **Hamiltonian cycle:** a Hamiltonian path that can come back to the starting vertex.
- **Euler path:** you cannot go through any **edge** twice, and you must use **every edge**. Vertices may repeat.
- **Euler circuit (Euler cycle):** an Euler path whose start and end are the same vertex.
- **Degree rule:**
  - For an **Euler path**, every vertex has even degree except the start point and the end point.
  - For an **Euler circuit**, the start and the end are joined, so their degree is even too. Every vertex has even degree, and the walk can start from any vertex.

![Hamiltonian vs Euler](svgs/be4_theory.svg)

### Problem description

An Eulerian Path is a path in a graph that visits every edge exactly once. An Eulerian Circuit is an Eulerian Path which starts and ends on the same vertex.

The task is to find whether an Euler Path or Circuit exists, or neither, in a given undirected graph with `V` vertices and adjacency list `adj`.

Complete the function `isEulerCircuit()`, which takes the number of vertices `V` and the adjacency list `adj`. It returns:
- `2` if the graph contains an Eulerian Circuit;
- `1` if the graph contains an Eulerian Path;
- `0` otherwise.

### Constraints

- `1 <= V, E <= 10^4`
- Expected time `O(V + E)`, where `E` is the number of edges. Expected space `O(V)`.

### Examples

- **Example 1:** triangle `0–1, 1–2, 2–0` → `2`. The graph contains an Eulerian circuit.
- **Example 2:** `0–1, 0–2` → `1`. The graph contains an Eulerian path.

![Euler circuit and path: what it asks](svgs/be4_ask.svg)

### Java code (count even-degree vertices)

```java
class Solution
{
    public int isEularCircuitExist(int V, ArrayList<ArrayList<Integer>> adj)
    {
        int cnt=0;
        for(var v:adj){
            if(v.size()%2==0) cnt++;
        }

        return cnt==V?2:(cnt==V-2?1:0);
    }
}
```

> **Limitation (tested):** the code only counts degrees and never checks that the edges are connected. It is correct on every connected graph I tested. If the edges form two separate pieces, it gives the wrong answer.
> - **Example:** two separate triangles. Every degree is even, so the code returns `2`, but no single walk can use all the edges, so the true answer is `0`.
> - A full check would also need a DFS confirming that all vertices with degree > 0 are in one component.

### The logic

- Walking **through** a vertex uses 2 edges: one to come in, one to go out. So every vertex in the middle of the walk has **even** degree.
- **Circuit:** the start is also the end, so **all** degrees are even → `cnt == V` → `2`.
- **Path:** only the start and the end have one unpaired edge → **exactly 2 odd** vertices → `cnt == V - 2` → `1`.
- Anything else → `0`.
- The degree of `v` is simply `adj.get(v).size()`.

![The logic: count even-degree vertices](svgs/be4_logic.svg)

### Dry run

Three graphs:
- bow-tie (all even) → `2`;
- house with a diagonal (2 odd) → `1`;
- star (4 odd) → `0`.

![Q4 code dry run on 3 graphs](svgs/be4_dry.svg)

### Time and space complexity

- **Time:** `O(V)`. Each `size()` is `O(1)`, and the expected `O(V + E)` bound is met.
- **Space:** `O(1)` extra; the adjacency list is the input.

![Q4 edge cases](svgs/be4edge_cases.svg)

