# Q1. Sudoku Solver (LeetCode 37)

Link--> https://leetcode.com/problems/sudoku-solver/

## Question

Write a program to solve a Sudoku puzzle by filling the empty cells.

A sudoku solution must satisfy **all of the following rules**:

1. Each of the digits `1-9` must occur exactly once in each row.
2. Each of the digits `1-9` must occur exactly once in each column.
3. Each of the digits `1-9` must occur exactly once in each of the 9 `3x3` sub-boxes of the grid.

The `'.'` character indicates empty cells.

### Examples

```text
Input: board =
[["5","3",".",".","7",".",".",".","."],
 ["6",".",".","1","9","5",".",".","."],
 [".","9","8",".",".",".",".","6","."],
 ["8",".",".",".","6",".",".",".","3"],
 ["4",".",".","8",".","3",".",".","1"],
 ["7",".",".",".","2",".",".",".","6"],
 [".","6",".",".",".",".","2","8","."],
 [".",".",".","4","1","9",".",".","5"],
 [".",".",".",".","8",".",".","7","9"]]

Output:
[["5","3","4","6","7","8","9","1","2"],
 ["6","7","2","1","9","5","3","4","8"],
 ["1","9","8","3","4","2","5","6","7"],
 ["8","5","9","7","6","1","4","2","3"],
 ["4","2","6","8","5","3","7","9","1"],
 ["7","1","3","9","2","4","8","5","6"],
 ["9","6","1","5","3","7","2","8","4"],
 ["2","8","7","4","1","9","6","3","5"],
 ["3","4","5","2","8","6","1","7","9"]]
Explanation: the input board is shown above and the only valid solution is shown below.
```

### Constraints

- `board.length == 9`
- `board[i].length == 9`
- `board[i][j]` is a digit or `'.'`.
- It is **guaranteed** that the input board has only one solution.

## Explanation

### The 3 rules: row, column, 3 x 3 box

![1a rules](svgs/1a_rules.svg)

### Store only the empty cells: idx = r x 9 + c

![1b index](svgs/1b_index.svg)

### Find the 3 x 3 box: (r / 3) x 3 and (c / 3) x 3

![1c box](svgs/1c_box.svg)

### Isitsafe step by step: (0,2) with 9, then with 4

![1d safe](svgs/1d_safe.svg)

### Any box size: (r / h) x h,  (c / w) x w

![1g general](svgs/1g_general.svg)

## Code: store the empty cells, then backtrack (Java, 8 ms)

```java
class Solution {
    private boolean isitsafe(char[][] board, int r, int c, int num) {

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
     private boolean solve(char[][] board,ArrayList<Integer>index,int idx){
       if(idx==index.size()) return true;
             int r=index.get(idx)/9;
             int c=index.get(idx)%9;
             for(int val=1;val<=9;val++){
                 if(isitsafe(board,r,c,val)){
                     board[r][c]=(char)(val+'0');
                     if(solve(board,index,idx+1)) return true;
                     board[r][c]='.';
                 }
             }
         return false;
         
     }
    private void storage(char[][] board,ArrayList<Integer>index){
        for(int i=0;i<9;i++){
            for(int j=0;j<9;j++){
                if(board[i][j]=='.'){
                    index.add(i*9+j);
                }
            }
        }
    }
    public void solveSudoku(char[][] board) {
        ArrayList<Integer>index=new ArrayList<>();
        storage(board,index);
        solve(board,index,0);
    }
}
```

## Detailed Dry Runs

### Dry run with backtracking (5 empty cells)

![1e dry](svgs/1e_dry.svg)

### The recursion tree of the same dry run

![1f tree](svgs/1f_tree.svg)

## Edge Cases

![1edge cases](svgs/1edge_cases.svg)

## Time Complexity

![1t tc](svgs/1t_tc.svg)

## Space Complexity

![1s space](svgs/1s_space.svg)

---

# Q2. Word Break (LeetCode 139)

Link--> https://leetcode.com/problems/word-break/

## Question

Given a string `s` and a dictionary of strings `wordDict`, return `true` if `s` can be segmented into a space-separated sequence of one or more dictionary words.

**Note** that the same word in the dictionary may be reused multiple times in the segmentation.

### Examples

```text
Input:  s = "leetcode", wordDict = ["leet","code"]
Output: true
Explanation: "leetcode" can be segmented as "leet code".

Input:  s = "applepenapple", wordDict = ["apple","pen"]
Output: true
Explanation: "apple pen apple". A dictionary word can be reused.

Input:  s = "catsandog", wordDict = ["cats","dog","sand","and","cat"]
Output: false
```

### Constraints

- `1 <= s.length <= 300`
- `1 <= wordDict.length <= 1000`
- `1 <= wordDict[i].length <= 20`
- `s` and `wordDict[i]` consist of only lowercase English letters.
- All the strings of `wordDict` are **unique**.

## Explanation

### The idea: cut the string into dictionary words

![2a idea](svgs/2a_idea.svg)

### Recursion: choose the first word, solve the rest

![2b rec](svgs/2b_rec.svg)

### Why a Trie, and why memo?

![2f trie](svgs/2f_trie.svg)

## Recursion + HashSet (Sir's code, prints the sentence, TLE)

```java
class Solution {
    // 139 : word break
    public boolean wordBreak(String str, String asf, HashSet<String> set) {
        if (str.length() == 0) {
            System.out.println(asf);
            return true;
        }
        for (int len = 1; len <= str.length(); len++) {
            String smallStr = str.substring(0, len);
            if (set.contains(smallStr)) {
                if (wordBreak(str.substring(len), asf + smallStr + " ", set))
                    return true;
            }
        }
        return false;
    }

    public boolean wordBreak(String str, List<String> wordDict) {
        HashSet<String> set = new HashSet<>();
        for (String s : wordDict)
            set.add(s);

        return wordBreak(str, "", set);
    }
}
```

## Recursion + memo (Java)

```java
class Solution {
    HashSet<String> setstr = new HashSet<>();
    int[] memo;

    boolean wb(int idx, String s) {
        // Base Case
        if (idx == s.length()) return true;

        // Check the memo
        if (memo[idx] != -1) return memo[idx] == 1;

        for (int len = 1; idx + len <= s.length(); len++) {
            String substring = s.substring(idx, idx + len);

            if (setstr.contains(substring)) {
                // Recurse for the rest
                if (wb(idx + len, s)) {
                    memo[idx] = 1; // Store True
                    return true;
                }
            }
        }

        memo[idx] = 0; // Store False
        return false;
    }

    public boolean wordBreak(String s, List<String> wordDict) {
        setstr.clear();
        for (String str : wordDict) {
            setstr.add(str);
        }
        memo = new int[s.length()];
        Arrays.fill(memo, -1);
        return wb(0, s);
    }
}
```

## My Trie code (correct, but TLE)

```java
class Solution {
class Trie {
    Node root;
     class Node{
        boolean eow;
        Node[] child;
        public Node(){
            this.eow=false;
            this.child=new Node[26];
        }
    }
     
    public Trie() {
         root=new Node();
       
    }
        
    public void insert(String word) {
        Node node=root;
        for(char ch:word.toCharArray()){
            if(node.child[ch-'a']==null){
                
                node.child[ch-'a']=new Node();
            }
            node=node.child[ch-'a'];
        }
        node.eow=true;
    }
    
    public boolean isConcatWord(String word,int i,int noOfWord,Node node) {
        if(i==word.length()){
            return noOfWord>=1?true:false;
        }

         for(int idx=i;idx<word.length();idx++){
            char ch=word.charAt(idx);
            if(node.child[ch-'a']==null){
                return false;
            }
            node=node.child[ch-'a'];
            if(node.eow==true){
            boolean r1=isConcatWord(word,idx+1,noOfWord+1,root);
            if(r1==true) return true;
           }
        }

       return false;    
    }
    
}
    public boolean wordBreak(String s, List<String> wordDict) {
        Trie t=new Trie();
        for(String str:wordDict){
            t.insert(str);
        }
        return t.isConcatWord(s,0,0,t.root);
    }
}
```

## My Trie + memo

```java
class Solution {
class Trie {
    Boolean[] memo;
    Node root;
     class Node{
        boolean eow;
        Node[] child;
        public Node(){
            this.eow=false;
            this.child=new Node[26];
        }
    }
     
    public Trie() {
         root=new Node();
       
    }
        
    public void insert(String word) {
        Node node=root;
        for(char ch:word.toCharArray()){
            if(node.child[ch-'a']==null){
                
                node.child[ch-'a']=new Node();
            }
            node=node.child[ch-'a'];
        }
        node.eow=true;
    }
    
    public boolean isConcatWord(String word,int i,int noOfWord,Node node) {
        if(i==word.length()){
            return noOfWord>=1?true:false;
        }
        if (memo[i] != null) return memo[i];
         for(int idx=i;idx<word.length();idx++){
            char ch=word.charAt(idx);
            if(node.child[ch-'a']==null){
                return memo[i] =false;
            }
            node=node.child[ch-'a'];
            if(node.eow==true){
            boolean r1=isConcatWord(word,idx+1,noOfWord+1,root);
            if(r1==true) return memo[i] =true;
           }
        }

       return memo[i] =false;    
    }
    
}
    public boolean wordBreak(String s, List<String> wordDict) {
        Trie t=new Trie();
        t.memo = new Boolean[s.length() + 1];
        for(String str:wordDict){
            t.insert(str);
        }
        return t.isConcatWord(s,0,0,t.root);
    }
}
```

## Clean Trie + memo (no noOfWord, no node parameter)

```java
class Solution {
    class Trie {
        Node root;
        // MEMOIZATION ARRAY added here
        Boolean[] memo; 

        class Node {
            boolean eow;
            Node[] child;
            public Node() {
                this.eow = false;
                this.child = new Node[26];
            }
        }

        public Trie() {
            root = new Node();
        }

        public void insert(String word) {
            Node node = root;
            for (char ch : word.toCharArray()) {
                if (node.child[ch - 'a'] == null) {
                    node.child[ch - 'a'] = new Node();
                }
                node = node.child[ch - 'a'];
            }
            node.eow = true;
        }

        // Optimized Helper with Memoization
        public boolean isConcatWord(String word, int i) {
            if (i == word.length()) return true;
            
            // 1. CHECK MEMO
            if (memo[i] != null) return memo[i];

            Node node = root;
            for (int idx = i; idx < word.length(); idx++) {
                char ch = word.charAt(idx);
                
                // If Trie path ends, no word matches this prefix. Stop.
                if (node.child[ch - 'a'] == null) {
                    return memo[i] = false; // Store result
                }
                
                node = node.child[ch - 'a'];
                
                // If we found a valid word, recurse for the rest
                if (node.eow) {
                    if (isConcatWord(word, idx + 1)) {
                        return memo[i] = true; // Store result
                    }
                }
            }

            return memo[i] = false; // Store result
        }
    }

    public boolean wordBreak(String s, List<String> wordDict) {
        Trie t = new Trie();
        // Initialize memo with the size of string s
        t.memo = new Boolean[s.length() + 1]; 
        
        for (String str : wordDict) {
            t.insert(str);
        }
        
        // Removed unnecessary params (noOfWord, node)
        return t.isConcatWord(s, 0); 
    }
}
```

## Detailed Dry Runs

### Dry Run 1 (plain recursion): "aaab", dict a, aa, aaa

![2c dry rec](svgs/2c_dry_rec.svg)

### Dry Run 2 (memo): the same input

![2d dry memo](svgs/2d_dry_memo.svg)

### Dry Run 3 (Trie + memo): "applepenapple", dict apple, pen

![2e dry trie](svgs/2e_dry_trie.svg)

## Edge Cases

![2edge cases](svgs/2edge_cases.svg)

## Time Complexity

![2t tc](svgs/2t_tc.svg)

## Space Complexity

![2s space](svgs/2s_space.svg)

Next practice: LeetCode 472 (Concatenated Words).

---

# Handwritten pages

![alt text](<005 sudoku solver word break_231229_131220.jpg>) ![alt text](<005 sudoku solver word break_231229_131220(1).jpg>) ![alt text](<005 sudoku solver word break_231229_131220(2).jpg>) ![alt text](<005 sudoku solver word break_231229_131220(3).jpg>) ![alt text](<005 sudoku solver word break_231229_131220(4).jpg>) ![alt text](<005 sudoku solver word break_231229_131220(5).jpg>) ![alt text](<005 sudoku solver word break_231229_131220(6).jpg>) ![alt text](<005 sudoku solver word break_231229_131220(7).jpg>) ![alt text](<005 sudoku solver word break_231229_131220(8).jpg>) ![alt text](<005 sudoku solver word break_231229_131220(9).jpg>) ![alt text](<005 sudoku solver word break_231229_131220(10).jpg>) ![alt text](<005 sudoku solver word break_231229_131220(11).jpg>) ![alt text](<005 sudoku solver word break_231229_131220(12).jpg>) ![alt text](<005 sudoku solver word break_231229_131220(13).jpg>)
