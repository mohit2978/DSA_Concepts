# BFS on States — Sliding Puzzle and K-Similar Strings

Two questions where every **state** (a board or a string) is a node, every move is an edge, and **BFS** finds the fewest moves: **LC 773 Sliding Puzzle** and **LC 854 K-Similar Strings**.

---

# Q1. LC 773 — Sliding Puzzle (Hard)

### Problem description

On a `2 x 3` board, there are five tiles labeled from `1` to `5`, and an empty square represented by `0`. A **move** consists of choosing `0` and a 4-directionally adjacent number and swapping it.

The state of the board is solved if and only if the board is `[[1,2,3],[4,5,0]]`.

Given the puzzle board `board`, return the least number of moves required so that the state of the board is solved. If it is impossible for the state of the board to be solved, return `-1`.

### Constraints

- `board.length == 2`
- `board[i].length == 3`
- `0 <= board[i][j] <= 5`
- Each value `board[i][j]` is **unique**.

### Examples

- **Example 1:** `board = [[1,2,3],[4,0,5]]` → `1`. Swap the 0 and the 5 in one move.
- **Example 2:** `board = [[1,2,3],[5,4,0]]` → `-1`. No number of moves will make the board solved.
- **Example 3:** `board = [[4,1,2],[5,0,3]]` → `5`. One path:
  `[[4,1,2],[5,0,3]]` → `[[4,1,2],[0,5,3]]` → `[[0,1,2],[4,5,3]]` → `[[1,0,2],[4,5,3]]` → `[[1,2,0],[4,5,3]]` → `[[1,2,3],[4,5,0]]`.

![Sliding puzzle: what it asks](svgs/sp_ask.svg)

### Java code (BFS on board strings)

```java
class Solution {
    class Pair{
        String s;
        int moves;
        Pair(String s,int moves){
            this.s=s;
            this.moves=moves;
        }
    }
    private String swapChar(String s,int i,int j){
        StringBuilder res=new StringBuilder(s);
        char ch1=s.charAt(i);
        char ch2=s.charAt(j);
        res.setCharAt(i,ch2);
        res.setCharAt(j,ch1);
        return res.toString();
    }
    private String convertToString(int[][] board){
        StringBuilder sb=new StringBuilder();
        for(int i=0;i<board.length;i++){
            for(int j=0;j<board[0].length;j++){
                sb.append(board[i][j]);
            }
        }
        return sb.toString();
    }
    public int slidingPuzzle(int[][] board) {
        String s=convertToString(board);
        Set<String>vis=new HashSet<>();
        LinkedList<Pair>q=new LinkedList<>();
        q.addLast(new Pair(s,0));
        int[][] dir={{1,3},{0,2,4},{1,5},{0,4},{1,3,5},{2,4}};
        while(q.size()>0){
            Pair p=q.removeFirst();
            if(vis.contains(p)) continue;
            vis.add(p.s);
            if(p.s.equals("123450")) return p.moves;
            int idx=p.s.indexOf('0');
            for(int newIdx:dir[idx]){
                String s1=swapChar(p.s,idx,newIdx);
                if(vis.contains(s1)==false){
                    q.addLast(new Pair(s1,p.moves+1));
                }
            }
        }
        return -1;
    }
}
```

> **Note (tested):** `vis.contains(p)` checks the `Pair` object, not the string, so it is always false and never skips anything. The code is still correct: the `vis.add(p.s)` and `vis.contains(s1)` checks keep the search small, and BFS order still gives the minimum. `vis.contains(p.s)` would skip the duplicate pops.

### The logic

- **Minimum moves means BFS.** Each board is a node and each swap of `0` is an edge.
- Thinking about the minimum steps for each tile separately does not work, because only `0` can move.
- **Board → string:** `[[4,1,2],[5,0,3]]` → `"412503"`. The goal is `"123450"`.
- The board is always `2 × 3`, so the swap positions of `0` are fixed. With string indices
  ```text
  0 1 2
  3 4 5
  ```
  the neighbours are `dir = {{1,3},{0,2,4},{1,5},{0,4},{1,3,5},{2,4}}`. For example, `0` at index 1 can swap with 0, 2 or 4.
- **BFS:** remove a state, mark it, check if it is the goal, then add all unvisited neighbours with `moves + 1`. Each board string is put in the `HashSet` once.
- **Remember:** add every state to the visited set, or the BFS goes round in circles.

![The logic: board to string, BFS on strings](svgs/sp_logic.svg)

### Dry runs

![Sliding puzzle BFS levels from 412503](svgs/sp_dry.svg)

![One shortest path in 5 moves](svgs/sp_path.svg)

### Time and space complexity

- **States:** there are at most `6! = 720` arrangements, and only 360 can be reached from the solved board.
- **Time:** `O(6! · 6)`. Each state is expanded once, with at most 3 swaps and a string of length 6. That is constant for this fixed board size. Accepted at 7 ms.
- **Space:** `O(6!)` for the queue and the visited set.

![Sliding puzzle edge cases](svgs/spedge_cases.svg)

---

# Q2. LC 854 — K-Similar Strings (Hard)

### Problem description

Strings `s1` and `s2` are `k`-similar (for some non-negative integer `k`) if we can swap the positions of two letters in `s1` exactly `k` times so that the resulting string equals `s2`.

Given two anagrams `s1` and `s2`, return the smallest `k` for which `s1` and `s2` are `k`-similar.

### Constraints

- `1 <= s1.length <= 20`
- `s2.length == s1.length`
- `s1` and `s2` contain only lowercase letters from the set `{'a', 'b', 'c', 'd', 'e', 'f'}`.
- `s2` is an anagram of `s1`.

### Examples

- **Example 1:** `s1 = "ab"`, `s2 = "ba"` → `1`. One swap changes `"ab"` to `"ba"`.
- **Example 2:** `s1 = "abc"`, `s2 = "bca"` → `2`. Two swaps: `"abc"` → `"bac"` → `"bca"`.

![K-similar strings: what it asks](svgs/ks_ask.svg)

### First attempt — every pair of positions (Time Limit Exceeded)

The same BFS as the sliding puzzle, but every pair `(i, j)` is a neighbour:

```java
class Solution {
    class Pair{
        String s;
        int moves;
        Pair(String s,int moves){
            this.s=s;
            this.moves=moves;
        }
    }
    private String swapChar(String s,int i,int j){
        StringBuilder res=new StringBuilder(s);
        char ch1=s.charAt(i);
        char ch2=s.charAt(j);
        res.setCharAt(i,ch2);
        res.setCharAt(j,ch1);
        return res.toString();
    }
    public int kSimilarity(String s1, String s2) {
        Set<String>vis=new HashSet<>();
        LinkedList<Pair>q=new LinkedList<>();
        q.addLast(new Pair(s1,0));
       // int[][] dir={{1,3},{0,2,4},{1,5},{0,4},{1,3,5},{2,4}};
        while(q.size()>0){
            Pair p=q.removeFirst();
            if(vis.contains(p)) continue;
            vis.add(p.s);
            if(p.s.equals(s2)) return p.moves;

            for(int i=0;i<p.s.length();i++){
                for(int j=i+1;j<p.s.length();j++){
                    String s=swapChar(p.s,i,j);
                    if(vis.contains(s)==false){
                      q.addLast(new Pair(s,p.moves+1));
                      }
                }
            }
        }
        return -1;
    }
}
```

- It is correct, but each state has `n(n−1)/2` neighbours.
- The test case `"abccaacceecdeea"` → `"bcaacceeccdeaae"` gets TLE. In testing it was still running after 20 s.
- `vis.contains(p)` again checks the `Pair` object, so it never skips anything.

### Second attempt — swap at index `moves` (wrong answer)

```java
class Solution {
    class Pair{
        String s;
        int moves;
        Pair(String s,int moves){
            this.s=s;
            this.moves=moves;
        }
    }
    private String swapChar(String s,int i,int j){
        StringBuilder res=new StringBuilder(s);
        char ch1=s.charAt(i);
        char ch2=s.charAt(j);
        res.setCharAt(i,ch2);
        res.setCharAt(j,ch1);
        return res.toString();
    }
    public int kSimilarity(String s1, String s2) {
        Set<String>vis=new HashSet<>();
        LinkedList<Pair>q=new LinkedList<>();
        q.addLast(new Pair(s1,0));
       // int[][] dir={{1,3},{0,2,4},{1,5},{0,4},{1,3,5},{2,4}};
        while(q.size()>0){
            Pair p=q.removeFirst();
            if(vis.contains(p.s)) continue;
            vis.add(p.s);
            if(p.s.equals(s2)) return p.moves;
            int idx=p.moves;
            int newidx=p.s.indexOf(s2.charAt(p.moves));
            String s=swapChar(p.s,idx,newidx);
            if(vis.contains(s)==false){
                q.addLast(new Pair(s,p.moves+1));
                }
        }

        return -1;
    }
}
```

- `"abac"` → `"baca"` should be `2`, but it returns `-1`.
  - Move 0 swaps index 0 with `indexOf('b') = 1`, giving `"baac"`.
  - Move 1 needs `s2[1] = 'a'` at index 1. But `indexOf('a')` finds index 1 itself, so the swap does nothing. That string is already visited, the queue becomes empty, and the answer is `-1`.
- **The problems:**
  - `indexOf` returns the **first** match, which may already be in the right place.
  - Only **one** neighbour is tried.
  - The position to fix is not `moves`.
- A string like `"abcd…"` whose start already matches also breaks it, because the first wrong position can be anywhere.

![Why the second attempt was wrong](svgs/ks_wrong.svg)

### Java code — final (level-order BFS, fix the first mismatch)

```java
class Solution {
    private String swapChar(String s,int i,int j){
        StringBuilder res=new StringBuilder(s);
        char ch1=s.charAt(i);
        char ch2=s.charAt(j);
        res.setCharAt(i,ch2);
        res.setCharAt(j,ch1);
        return res.toString();
    }
    private List<String> getNeighbor(String rem,String s2){
        List<String>res=new ArrayList<>();
        int idx=-1;
        for(int i=0;i<rem.length();i++){
            if(rem.charAt(i)!=s2.charAt(i)){
                idx=i;
                break;
            }
        }
        for(int i=idx+1;i<rem.length();i++){
            if(rem.charAt(i)==s2.charAt(idx)){
                String s=swapChar(rem,idx,i);
                res.add(s);
            }
        }
        return res;
    }
    public int kSimilarity(String s1, String s2) {
        Set<String>vis=new HashSet<>();
        LinkedList<String>q=new LinkedList<>();
        q.addLast(s1);
       // int[][] dir={{1,3},{0,2,4},{1,5},{0,4},{1,3,5},{2,4}};
        int level=0;
        while(q.size()>0){
            int sz=q.size();
            for(int i=0;i<sz;i++){
             String s =q.removeFirst();
            if(vis.contains(s)) continue;
            vis.add(s);
            if(s.equals(s2)) return level;
            for(String str:getNeighbor(s,s2)){
                if(vis.contains(str)==false){
                    q.addLast(str);
                }
            }
            }
            level++;

        }

        return -1;
    }
}
```

### The logic

- Each string is a state and one swap is one move, so the fewest swaps come from **level-order BFS**. `level` is the number of swaps.
- **Smart neighbours (`getNeighbor`):**
  - find the **first index `idx` where `rem` and `s2` differ**;
  - the only useful swaps put `s2[idx]` into position `idx`, so try every `j > idx` with `rem[j] == s2[idx]`.
- **Example:** `s1 = "abbccc"`, `s2 = "baccbc"`. At index 0 we need `b`, and `b` is at index 1 and 2. So there are only **2** neighbours instead of 15, and no extra configurations are added.
- Fixing positions left to right never loses the optimum, because every position has to be fixed at some point.
- The rest is the same BFS code. `vis` stops repeats, and `s.equals(s2)` returns the current level.

![The logic: fix the first mismatch only](svgs/ks_logic.svg)

### Dry run

![K-similar strings dry run](svgs/ks_dry.svg)

### Time and space complexity

- **Time:** in the worst case, BFS visits every arrangement reachable by "fix the first mismatch" swaps, and each state costs `O(n)` to build a neighbour. The search space is much smaller than with all pairs (`n ≤ 20`, letters `a..f`). Accepted at 115 ms; the 15–18-letter tests ran in about 0.3 s.
- **Space:** the visited set and the queue hold all states reached, each a string of length `n`.

![K-similar strings edge cases](svgs/ksedge_cases.svg)
