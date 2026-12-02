# Bitwise operators instead of normal operators


## Normal operators → bitwise operators

![a1 ops](svgs/a1_ops.svg)

## The whole conversion table

![a2 table](svgs/a2_table.svg)

## The XOR toggle: one line to place and to undo

![a3 xor](svgs/a3_xor.svg)

## 1 << (num - 1)  or  1 << num?

![a4 shift](svgs/a4_shift.svg)

---

# Sudoku Solver: from loops to booleans to bits

## Three ways to ask "is num allowed at (r, c)?"

![b1 three](svgs/b1_three.svg)

## Building row[0] from the board

![b2 build](svgs/b2_build.svg)

## Initial sudoku solver

```java
    private boolean isPossibleToPlaceNumber(char[][] board, int r, int c, int num) {

        // row
        for (int i = 0; i < 9; i++) {
            if (board[i][c] - '0' == num)
                return false;
        }

        // col
        for (int i = 0; i < 9; i++) {
            if (board[r][i] - '0' == num)
                return false;
        }

        // 3 X 3
        r = (r / 3) * 3;
        c = (c / 3) * 3;
        for (int i = 0; i < 3; i++)
            for (int j = 0; j < 3; j++)
                if (board[r + i][c + j] - '0' == num)
                    return false;

        return true;

    }

    public boolean sudokuSolver(char[][] board, ArrayList<Integer> list, int idx) {
        if (idx == list.size())
            return true;

        int r = list.get(idx) / 9;
        int c = list.get(idx) % 9;

        for (int num = 1; num <= 9; num++) {
            if (isPossibleToPlaceNumber(board, r, c, num)) {
                board[r][c] = (char) ('0' + num);

                if (sudokuSolver(board, list, idx + 1))
                    return true;

                board[r][c] = '.';
            }
        }

        return false;
    }

    public void solveSudoku(char[][] board) {
        ArrayList<Integer> list = new ArrayList<>(); // blank places
        int n = 9;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (board[i][j] == '.') {
                    list.add(i * n + j);
                }
            }
        }
    }



```

## 2nd code sudoku solver (boolean arrays)

```java
    boolean[][] rows = new boolean[10][10];
    boolean[][] cols = new boolean[10][10];
    boolean[][][] mats = new boolean[3][3][10];

    public boolean sudokuSolver_02(char[][] board, ArrayList<Integer> list, int idx) {
        if (idx == list.size())
            return true;

        int r = list.get(idx) / 9;
        int c = list.get(idx) % 9;

        for (int num = 1; num <= 9; num++) {
            if (!rows[r][num] && !cols[c][num] && !mats[r / 3][c / 3][num]) {
                board[r][c] = (char) ('0' + num);
                rows[r][num] = cols[c][num] = mats[r / 3][c / 3][num] = true;

                if (sudokuSolver_02(board, list, idx + 1))
                    return true;

                board[r][c] = '.';
                rows[r][num] = cols[c][num] = mats[r / 3][c / 3][num] = false;
            }
        }

        return false;
    }

    public void solveSudoku_02(char[][] board) {
        ArrayList<Integer> list = new ArrayList<>(); // blank places
        int n = 9;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (board[i][j] == '.') {
                    list.add(i * n + j);
                } else {
                    int num = board[i][j] - '0';
                    rows[i][num] = cols[j][num] = mats[i / 3][j / 3][num] = true;
                }
            }
        }

        sudokuSolver_02(board, list, 0);
    }

```

## Code final (bitmasks with |= and &= ~)

```java

import java.util.ArrayList;

class Solution {
    // 1. Initialize our bitmasks (Integers instead of boolean arrays)
    int[] rows = new int[9];
    int[] cols = new int[9];
    int[][] boxes = new int[3][3];

    public void solveSudoku(char[][] board) {
        ArrayList<Integer> emptyCells = new ArrayList<>();
        
        // 2. Pre-process: Fill masks with initial board state & find empty cells
        for (int i = 0; i < 9; i++) {
            for (int j = 0; j < 9; j++) {
                if (board[i][j] == '.') {
                    emptyCells.add(i * 9 + j);
                } else {
                    int val = board[i][j] - '0';
                    int mask = 1 << (val - 1);
                    
                    // Set bits for existing numbers
                    rows[i] |= mask;
                    cols[j] |= mask;
                    boxes[i / 3][j / 3] |= mask;
                }
            }
        }
        
        solve(board, emptyCells, 0);
    }

    private boolean solve(char[][] board, ArrayList<Integer> emptyCells, int idx) {
        if (idx == emptyCells.size()) return true;

        int r = emptyCells.get(idx) / 9;
        int c = emptyCells.get(idx) % 9;
        
        for (int val = 1; val <= 9; val++) {
            int mask = 1 << (val - 1); // Create mask for number val

            // 3. O(1) Safety Check using Bitwise AND
            // "If bit is NOT set in row AND col AND box"
            if ((rows[r] & mask) == 0 && 
                (cols[c] & mask) == 0 && 
                (boxes[r / 3][c / 3] & mask) == 0) {
                
                // Place
                board[r][c] = (char)(val + '0');
                
                // 4. Update Masks (Set Bit)
                rows[r] |= mask;
                cols[c] |= mask;
                boxes[r / 3][c / 3] |= mask;

                if (solve(board, emptyCells, idx + 1)) return true;

                // 5. Backtrack (Clear Bit using AND NOT)
                rows[r] &= ~mask;
                cols[c] &= ~mask;
                boxes[r / 3][c / 3] &= ~mask;
                
                board[r][c] = '.';
            }
        }
        return false;
    }
}
```

## Bits code with the XOR toggle (^=)

```java


    int[] row = new int[10];
    int[] col = new int[10];
    int[][] mat = new int[3][3];

    public boolean sudokuSolver_03_bits(char[][] board, ArrayList<Integer> list, int idx) {
        if (idx == list.size())
            return true;

        int r = list.get(idx) / 9;
        int c = list.get(idx) % 9;

        for (int num = 1; num <= 9; num++) {
            int mask = 1 << num;
            if ((row[r] & mask) == 0 && (col[c] & mask) == 0 && (mat[r / 3][c / 3] & mask) == 0) {
                board[r][c] = (char) ('0' + num);
                row[r] ^= mask;
                col[c] ^= mask;
                mat[r / 3][c / 3] ^= mask;

                if (sudokuSolver_03_bits(board, list, idx + 1))
                    return true;

                board[r][c] = '.';

                row[r] ^= mask;
                col[c] ^= mask;
                mat[r / 3][c / 3] ^= mask;

            }
        }

        return false;
    }

    public void solveSudoku_03_bits(char[][] board) {
        ArrayList<Integer> list = new ArrayList<>(); // blank places
        int n = 9;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (board[i][j] == '.') {
                    list.add(i * n + j);
                } else {
                    int num = board[i][j] - '0';
                    int mask = 1 << num;
                    row[i] ^= mask;
                    col[j] ^= mask;
                    mat[i / 3][j / 3] ^= mask;
                }
            }
        }

        sudokuSolver_03_bits(board, list, 0);
    }
```

## Dry run

### Preprocessing: building row[], col[], mat[][] bits from the board

![b5 build](svgs/b5_build.svg)

### Full dry run of sudokuSolver_03_bits (5 empty cells, 2 backtracks)

![b6 full dry](svgs/b6_full_dry.svg)

### Dry run: is num allowed at (0,2)?  3 ANDs

![b3 check](svgs/b3_check.svg)

## Time and space

![b4 tc](svgs/b4_tc.svg)

## Edge cases and bugs

![sedge cases](svgs/sedge_cases.svg)

---

# N-Queens with bits (and palindrome partitions)

## Numbering the diagonals

![c1 diag](svgs/c1_diag.svg)

## Code

```java
public class l006_Nqueen {
    static boolean[] rows, cols, diags, adiags;

    public static int nqueen_01(int n, int tnq, int bno, String psf) {
        if (tnq == 0) {
            System.out.println(psf);
            return 1;
        }
        int count = 0;
        for (int bidx = bno; bidx < n * n; bidx++) {
            int r = bidx / n, c = bidx % n;
            if (!rows[r] && !cols[c] && !diags[r - c + n - 1] && !adiags[r + c]) {
                rows[r] = cols[c] = diags[r - c + n - 1] = adiags[r + c] = true;
                count += nqueen_01(n, tnq - 1, bidx + 1, psf + "(" + r + "," + c + ") ");
                rows[r] = cols[c] = diags[r - c + n - 1] = adiags[r + c] = false;
            }
        }
        return count;
    }

    static int row = 0, col = 0, diag = 0, adiag = 0;

    public static int nqueen_02(int n, int tnq, int bno, String psf) {
        if (tnq == 0) {
            System.out.println(psf);
            return 1;
        }
        int count = 0;
        for (int bidx = bno; bidx < n * n; bidx++) {
            int r = bidx / n, c = bidx % n;
            if ((row & (1 << r)) == 0 && (col & (1 << c)) == 0 && (diag & (1 << (r - c + n - 1))) == 0
                    && (adiag & (1 << (r + c))) == 0) {
                row ^= (1 << r);
                col ^= (1 << c);
                diag ^= (1 << (r - c + n - 1));
                adiag ^= (1 << (r + c));

                count += nqueen_02(n, tnq - 1, bidx + 1, psf + "(" + r + "," + c + ") ");

                row ^= (1 << r);
                col ^= (1 << c);
                diag ^= (1 << (r - c + n - 1));
                adiag ^= (1 << (r + c));
            }
        }
        return count;
    }

    public static int nqueen_03(int n, int floor, String psf) {
        if (floor == n) {
            System.out.println(psf);
            return 1;
        }
        int count = 0, r = floor;
        for (int room = 0; room < n; room++) {
            int c = room;
            if ((row & (1 << r)) == 0 && (col & (1 << c)) == 0 && (diag & (1 << (r - c + n - 1))) == 0
                    && (adiag & (1 << (r + c))) == 0) {
                row ^= (1 << r);
                col ^= (1 << c);
                diag ^= (1 << (r - c + n - 1));
                adiag ^= (1 << (r + c));

                count += nqueen_03(n, floor + 1, psf + "(" + r + "," + c + ") ");

                row ^= (1 << r);
                col ^= (1 << c);
                diag ^= (1 << (r - c + n - 1));
                adiag ^= (1 << (r + c));
            }
        }
        return count;
    }

    public static boolean isPalindrome(String str, int i, int j) {
        while (i <= j) {
            if (str.charAt(i) != str.charAt(j))
                return false;
            i++;
            j--;
        }
        return true;
    }

    public static void solution(String str, int i, String asf) {
        if (i >= str.length()) {
            System.out.println(asf);
            return;
        }
        for (int j = i; j < str.length(); j++) {
            if (isPalindrome(str, i, j)) {
                solution(str, j + 1, asf + "(" + str.substring(i, j + 1) + ") ");
            }
        }
    }

    public static void main(String... args) {
        int n = 4, tnq = 4;
        // rows = new boolean[n];
        // cols = new boolean[n];
        // diags = new boolean[n + n - 1];
        // adiags = new boolean[n + n - 1];
        // System.out.println(nqueen_02(n, tnq, 0, ""));
        System.out.println(nqueen_03(n, 0, ""));
    }
}

```

## The XOR place / undo pattern

```java

// 1. PLACE QUEEN
// XOR (^) toggles the bit from 0 to 1 (Mark as unsafe)
col ^= (1 << c); 

// Recurse to next row
nqueen_03(n, floor + 1, ...);

// 2. REMOVE QUEEN (Backtrack)
// XOR (^) toggles the bit from 1 back to 0 (Mark as safe again)
col ^= (1 << c);
```

## Dry run

### Dry run: nqueen_03 (one queen per floor), n = 4

![c2 dry](svgs/c2_dry.svg)

## Time and space

![c3 tc](svgs/c3_tc.svg)

## All palindromic partitions (the last two methods of the class)

### Dry run: all palindromic partitions of "pep"

![c4 pal](svgs/c4_pal.svg)

---

# Q M Coloring Problem

### Problem Statement
Given an integer `M` and an undirected graph with `N` vertices (zero-indexed) and `E` edges, determine whether the graph can be colored with a maximum of `M` colors such that no two adjacent vertices have the same color applied to them.

In this context, coloring a graph refers to assigning a color to each vertex. If such a coloring is possible, return `true`; otherwise, return `false`.

### Examples

**Example 1**
```text
Input : N = 4 , M = 3 , E = 5 , Edges = [ (0, 1) , (1, 2) , (2, 3) , (3, 0) , (0, 2) ]
Output : true
Explanation : Consider the three colors to be red, green, blue.
We can color the vertex 0 with red, vertex 1 with blue, vertex 2 with green, vertex 3 with blue.
In this way we can color graph using 3 colors at most.
```
### Constraints
- $1 \leq N \leq 20$
- $1 \leq E \leq \frac{N \times (N-1)}{2}$
- $1 \leq M \leq N$

## Recursive code

```cpp
class Solution {
public:
    bool isSafe(int col, int node, vector<int>& colors, vector<int> adj[]) {
        // Check adjacent nodes
        for (int i = 0; i < adj[node].size(); i++) {
            if (colors[adj[node][i]] == col) return false;
        }
        return true; // Safe to color
    }

    // Recursive function to solve graph coloring problem
    bool solve(int node, int m, int n, vector<int>& colors, vector<int> adj[]) {
        // If all nodes are colored
        if (n == node) return true;
        // Try all colors from 1 to m
        for (int i = 1; i <= m; i++) {
            // Check if it is safe to color the node with color i
            if (isSafe(i, node, colors, adj)) {
             // Assign color i to node
                colors[node] = i;
                // Recursively try to color the next node
                if (solve(node + 1, m, n, colors, adj)) return true;
                // Reset color if it doesn't lead to a solution
                colors[node] = 0; 
            }
        }
        // No color can be assigned
        return false; 
    }

    // Function to check if the graph can be colored with m colors
    bool graphColoring(vector<vector<int>>& edges, int m, int n) {
     // Adjacency list representation of the graph 
        vector<int> adj[n];

        // Build the graph from edges
        for (int i = 0; i < edges.size(); i++) {
            adj[edges[i][0]].push_back(edges[i][1]);
            adj[edges[i][1]].push_back(edges[i][0]);
        }
        // Initialize all colors to 0 (uncolored)
        vector<int> colors(n, 0);
        // Start solving from the first node
        return solve(0, m, n, colors, adj);
    }
};
```

## Bitwise optimized code

```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    // Recursive function with Bitmasking
    bool solve(int node, int m, int n, vector<long long>& colorMasks, vector<long long>& adj) {
        // Base case: If we went past the last node (0 to n-1), we are done
        if (node == n) return true;

        // Try all colors from 1 to m
        for (int c = 1; c <= m; c++) {
            
            // OPTIMIZATION HERE:
            // Check intersection of Current Node's Neighbors AND Existing Nodes with Color 'c'
            // If the result is 0, it means no neighbor has this color.
            if ((adj[node] & colorMasks[c]) == 0) {
                
                // Assign color 'c' to 'node' (Set the bit)
                colorMasks[c] |= (1LL << node);

                // Recurse
                if (solve(node + 1, m, n, colorMasks, adj)) return true;

                // Backtrack (Unset the bit)
                colorMasks[c] &= ~(1LL << node);
            }
        }
        return false;
    }

    bool graphColoring(vector<vector<int>>& edges, int m, int n) {
        // Use long long to support up to 64 nodes. 
        // adj[i] is a bitmask representing all neighbors of node i
        vector<long long> adj(n, 0);

        // Build the graph using bits
        for (auto& e : edges) {
            int u = e[0];
            int v = e[1];
            adj[u] |= (1LL << v); // Set v-th bit for u
            adj[v] |= (1LL << u); // Set u-th bit for v
        }

        // colorMasks[c] stores a bitmask of all nodes assigned to color c
        // Size is m + 1 because colors are 1-based
        vector<long long> colorMasks(m + 1, 0);

        return solve(0, m, n, colorMasks, adj);
    }
};

int main() {
    Solution sol;
    vector<vector<int>> edges = {
        {0, 1}, {0, 2}, {1, 2}, {1, 3}
    };
    int m = 3; 
    int n = 4; 

    if (sol.graphColoring(edges, m, n)) {
        cout << "The graph can be colored with " << m << " colors." << endl;
    } else {
        cout << "The graph cannot be colored with " << m << " colors." << endl;
    }

    return 0;
}
```

## How the bitwise check works

### Dry run: M = 3, edges (0,1) (1,2) (2,3) (3,0) (0,2)

![d1 dry](svgs/d1_dry.svg)

### One AND checks all neighbours

![d2 and](svgs/d2_and.svg)

## The loop that was replaced

```cpp
// O(Degree) - Loops 2 times for 2 neighbors
for (int neighbor : adj[node]) {
    if (colors[neighbor] == currentColor) return false;
}
```

we replaced above code with this below code!!

```cpp
// O(1) - One CPU cycle. No loops. No jumps.
if (adj[node] & colorMasks[c]) return false;
```

## Time and space

![d3 tc](svgs/d3_tc.svg)

## Edge cases

![medge cases](svgs/medge_cases.svg)

---

# Q Word Search

### Problem Statement
Given a grid of `n x m` dimension grid of characters `board` and a string `word`. The word can be created by assembling the letters of successively surrounding cells, whether they are next to each other vertically or horizontally. It is forbidden to use the same letter cell more than once.

Return `true` if the word exists in the grid otherwise `false`.

### Examples

**Example 1**
```text
Input : board = [ ["A", "B", "C", "E"] , ["S" ,"F" ,"C" ,"S"] , ["A", "D", "E", "E"] ] , word = "ABCCED"
Output : true
Explanation : The word is coloured in yellow.
```

**Example 2**
```text
Input : board = [["A", "B", "C", "E"] , ["S", "F", "C", "S"] , ["A", "D", "E", "E"]] , word = "SEE"
Output : true
Explanation : The word is coloured in yellow.
```
### Constraints
- $n = \text{board.length}$
- $m = \text{board}[i].\text{length}$
- $1 \leq n, m \leq 6$
- $1 \leq \text{word.length} \leq 15$
- `board` and `word` consist of only lowercase and uppercase English letters.

Now as `n,m<=6` so `n*m<=36` so i no need of vis array i can use `long long` to track vis

## Code

```cpp
class Solution {
    vector<vector<int>> dir = {{-1, 0}, {1, 0}, {0, 1}, {0, -1}};

    bool solve(vector<vector<char>>& board, int idx, string word, int widx,
               long long vis) {
        int n = board.size();
        int m = board[0].size();
        if (widx == word.size() - 1)
            return word[widx] == board[idx / m][idx % m] ? true : false;
        int r = idx / m;
        int c = idx % m;
        bool val = false;
        vis |= (1 << idx);
        if (word[widx] != board[r][c]) return val;

        for (int i = 0; i < 4; i++) {
            int newr = r + dir[i][0];
            int newc = c + dir[i][1];
            int newidx = newr * m + newc;
            if (newr >= 0 && newr < n && newc >= 0 && newc < m &&
                (vis & (1 << newidx)) == 0) {
                val |= solve(board, newidx, word, widx + 1, vis);
                if (val == true) return true;
            }
        }

        // vis &= ~(1 << idx);
        return val;
    }

   public:
    bool exist(vector<vector<char>>& board, string word) {
        int n = board.size();
        int m = board[0].size();
        for (int i = 0; i < n * m; i++) {
            if (board[i / m][i % m] == word[0]) {
                if (solve(board, i, word, 0, 0)) return true;
            }
        }
        return false;
    }
};
```

## How the bitmask visited set works

### Dry run: "ABCCED" with a bitmask visited set

![e1 dry](svgs/e1_dry.svg)

### The 64-bit trap: 1 << idx vs 1LL << idx

![e2 trap](svgs/e2_trap.svg)

## Time and space

![e3 tc](svgs/e3_tc.svg)

## Edge cases and bugs

![wedge cases](svgs/wedge_cases.svg)

---

# Handwritten pages

![alt text](<006bitwise operation and recursion_231229_130956(20).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(21).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(22).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(23).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(24).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(25).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(26).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(27).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(28).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(29).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(30).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(31).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(32).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(33).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(34).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(35).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(36).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(37).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(38).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(39).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(40).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(41).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(42).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(43).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(44).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(45).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(46).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(47).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(48).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(49).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(50).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(51).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(52).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(53).jpg>) ![alt text](<006bitwise operation and recursion_231229_130956(54).jpg>)
