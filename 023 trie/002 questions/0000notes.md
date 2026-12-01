# Q1. Most Frequent Word in an Array of Strings (GFG)

## Question

Given an array `arr` of `N` words of lowercase characters, find the **most frequent** word in the array. If **multiple** words have the same frequency, print the **word whose first occurrence occurs last** in the array, compared to the other words with the same frequency.

Complete the function `mostFrequentWord`, which takes the array and its length, and returns the most frequent word.

```text
Input: N = 3, arr[] = {geeks, for, geeks}
Output: geeks
Explanation: "geeks" comes 2 times.

Input: N = 2, arr[] = {hello, world}
Output: world
Explanation: "hello" and "world" both have frequency 1. We print world, as its first occurrence comes last in the array.
```

**Expected Time Complexity:** `O(N * WORD_LEN)`
**Expected Auxiliary Space:** `O(N * WORD_LEN)`

**Constraints:**

- `1 <= N <= 50000`
- `1 <= |each string| <= 50`
- Sum of the lengths of all strings does not exceed `5 * 10^5`

## Explanation

### The idea: count and firstOccurence at the last node

![1a idea](svgs/1a_idea.svg)

### Tie: "first occurrence occurs last"

![1b tie](svgs/1b_tie.svg)

## Code (Java)

```java
class Solution
{
    class Node{
        int count;
        Node[] next;
        int firstOccurence;
        Node(){
            count=0;
            next=new Node[26];
            firstOccurence=0;
        }
    }
    class Trie{
        Node root;
        Trie(){
            root=new Node();
        }
        Node insert(String word,int idx){
            Node node=root;
            for(char ch:word.toCharArray()){
                if(node.next[ch-'a']==null){
                    node.next[ch-'a']=new Node();
                }
                node=node.next[ch-'a'];
            }
            node.count++;
            if(node.count==1){
                node.firstOccurence=idx;
            }
            return node;
        }
    }
    public String mostFrequentWord(String arr[],int n)
    {
        Trie t=new Trie();
        int cmp=Integer.MIN_VALUE;
        String res="";
        int idx=0;
        for(int i=0;i<n;i++){
            Node node=t.insert(arr[i],i);
            if(cmp<node.count){
                cmp=node.count;
                res=arr[i];
                idx=node.firstOccurence;
            }
            else if(cmp==node.count){
                if(node.firstOccurence>idx){
                    res=arr[i];
                    idx=node.firstOccurence;
                }
            }
        }
        return res;
    }

}
```

## Detailed Dry Runs

### Dry Run 1: example 1, {geeks, for, geeks}

![1c dry1](svgs/1c_dry1.svg)

### Dry Run 2: example 2, {hello, world}

![1d dry2](svgs/1d_dry2.svg)

### Dry Run 3: {ab, ac, ac, ab, a}, shared prefix and a tie

![1e dry3](svgs/1e_dry3.svg)

## Edge Cases

### 1. Only one word

![1x one](svgs/1x_one.svg)

### 2. All the words are the same

![1x same](svgs/1x_same.svg)

### 3. All the words are different: the last one wins

![1x distinct](svgs/1x_distinct.svg)

### 4. A word is the prefix of another word

![1x prefix](svgs/1x_prefix.svg)

### 5. A later word overtakes

![1x overtake](svgs/1x_overtake.svg)

### 6. Tie, but the old answer stays

![1x tie no](svgs/1x_tie_no.svg)

## Time Complexity: `O(N * WORD_LEN)`

### Time complexity

![1f time](svgs/1f_time.svg)

## Space Complexity: `O(N * WORD_LEN)`

### Space complexity

![1g space](svgs/1g_space.svg)

---

# Q2. Implement Trie II (Coding Ninjas)

## Question

Implement a data structure `TRIE` from scratch. Complete these functions:

1. `Trie()`: initialize the object.
2. `insert(WORD)`: insert the string `WORD` into the trie.
3. `countWordsEqualTo(WORD)`: return how many times this `WORD` is present in the trie.
4. `countWordsStartingWith(PREFIX)`: return how many words in the trie have `PREFIX` as a prefix.
5. `erase(WORD)`: delete **one occurrence** of `WORD` from the trie.

**Note:**

1. If `erase(WORD)` is called, it is guaranteed that `WORD` is present in the trie.
2. If you use dynamic memory allocation, release that memory at the end of your solution.

**Input Format:** the first line has `T`, the number of test cases. The first line of each test case has `N`, the number of function calls. Each of the next `N` lines has two space-separated strings: the function name and a `WORD`.

**Output Format:** for each test case complete all the functions. The output of every test case is printed in a separate line. You do not need to print anything, only implement the functions.

**Constraints:**

- `1 <= T <= 50`
- `1 <= N <= 10000`
- `WORD = {a to z}`
- `1 <= |WORD| <= 1000`
- Time limit: 1 sec

## Explanation

### What does the question ask?

![2a question](svgs/2a_question.svg)

### The fix: countEnd and countPrefix

![2e two counters](svgs/2e_two_counters.svg)

## Approach 1: wrong code (a single `cnt`)

```cpp

class Trie {
    struct Node{
        bool eow;
        int cnt;
        vector<Node *>child;
        Node(){
            eow=false;
            cnt=0;
            child.resize(26,nullptr);
        }
    };
    Node * root;
	public:
	    Trie() {
	        root=new Node();
	    }

	    void insert(string word) {
	    Node* node = root;
        for (char ch : word) {
            int idx = ch - 'a';
            (node->cnt)++;
            if (node->child[idx] == nullptr) {
                node->child[idx] = new Node();
            }
            node = node->child[idx];
        }
        node->eow = true;  
        (node->cnt)++;
    	}

	    int countWordsEqualTo(string word) {
	          Node* node = root;
        for (char ch : word) {
            int idx = ch - 'a';
            if (node->child[idx] == nullptr) {
                return 0;
            }
            node = node->child[idx];
        }
        return (node->eow==false)?0:(node->cnt);
    	}

	    int countWordsStartingWith(string word) {
	           Node* node = root;
        for (char ch : word) {
            int idx = ch - 'a';
            if (node->child[idx] == nullptr) {
                return 0;
            }
            node = node->child[idx];
        }
        return node->cnt;
    	}

	    void erase(string word) {
	    Node* node = root;
        for (char ch : word) {
            int idx = ch - 'a';
            (node->cnt)--;
            node = node->child[idx];
        }
        (node->cnt)--;
        if(node->cnt==0) node->eow = false; 
        
	    }
};

/**
 * Your Trie object will be instantiated and called as such:
 * Trie* obj = new Trie();
 * obj->insert(word);
 * int param_2 = obj->countWordsEqualTo(word);
 * int param_3 = obj->countWordsStartingWith(prefix);
 * obj->erase(word);
 */
```

### Why a single cnt fails: bus and business

![2b single cnt](svgs/2b_single_cnt.svg)

### A single cnt also breaks erase

![2c single cnt erase](svgs/2c_single_cnt_erase.svg)

### Why some tests still pass

![2d single cnt lucky](svgs/2d_single_cnt_lucky.svg)

## The fix: `countEnd` and `countPrefix`

```cpp
int countWordsEqualTo(string word) {
    Node* node = root;
    for (char ch : word) {
        int idx = ch - 'a';
        if (node->child[idx] == nullptr) return 0;
        node = node->child[idx];
    }
    // Return the specific counter for word endings
    return node->countEnd; 
}
```

## Approach 2: correct perfect code (C++)

```cpp
class Trie {
    struct Node {
        int countEnd;    // Number of words ending at this node
        int countPrefix; // Number of words passing through this node
        vector<Node*> child;

        Node() {
            countEnd = 0;
            countPrefix = 0;
            child.resize(26, nullptr);
        }
    };

    Node* root;

public:
    Trie() {
        root = new Node();
    }

    void insert(string word) {
        Node* node = root;
        for (char ch : word) {
            int idx = ch - 'a';
            if (node->child[idx] == nullptr) {
                node->child[idx] = new Node();
            }
            node = node->child[idx];
            node->countPrefix++; // One more word uses this path
        }
        node->countEnd++; // One more word ends here
    }

    int countWordsEqualTo(string word) {
        Node* node = root;
        for (char ch : word) {
            int idx = ch - 'a';
            if (node->child[idx] == nullptr) return 0;
            node = node->child[idx];
        }
        return node->countEnd;
    }

    int countWordsStartingWith(string prefix) {
        Node* node = root;
        for (char ch : prefix) {
            int idx = ch - 'a';
            if (node->child[idx] == nullptr) return 0;
            node = node->child[idx];
        }
        return node->countPrefix;
    }

    void erase(string word) {
        // Safety check: only erase if word exists
        if (countWordsEqualTo(word) == 0) return;

        Node* node = root;
        for (char ch : word) {
            int idx = ch - 'a';
            node = node->child[idx];
            node->countPrefix--; 
        }
        node->countEnd--;
    }
};

```

## Approach 3: Java, count at the last node + traverse

### Wrong `traverse` (first submission, 8/10 tests, 917 ms)

```java
    private int traverse(Node tmp){

        int count=0;
        if(tmp.word!=null){
            return tmp.count;
        }
        for(int i=0;i<26;i++){
            if(tmp.next[i]!=null){
                count+=traverse(tmp.next[i]);
            }
        }
        return count;
    }
```

### Correct code (second submission, 10/10 tests, 921 ms)

```java
import java.util.* ;
import java.io.*;

public class Trie {
    public class Node{
        int count;
        Node[] next;
        String word;
        Node(){
            this.count=0;
            next=new Node[26];
            String word=null;
        }
    }
    private Node root;
    public Trie() {
        root=new Node();
    }

    public void insert(String word) {
        Node tmp=root;
        for(char ch:word.toCharArray()){
            if(tmp.next[ch-'a']==null){
                tmp.next[ch-'a']=new Node();
            }
            tmp=tmp.next[ch-'a'];
        }
        tmp.count++;
        tmp.word=word;
    }

    public int countWordsEqualTo(String word) {
        Node tmp=root;
        for(char ch:word.toCharArray()){
            if(tmp.next[ch-'a']==null){
                return 0;
            }
            tmp=tmp.next[ch-'a'];
        }
        return tmp.word==null?0:tmp.count;
    }
    private int traverse(Node tmp){

        int count=0;
        if(tmp.word!=null){
            count+= tmp.count;
        }
        for(int i=0;i<26;i++){
            if(tmp.next[i]!=null){
                count+=traverse(tmp.next[i]);
            }
        }
        return count;
    }

    public int countWordsStartingWith(String word) {
        Node tmp=root;
        for(char ch:word.toCharArray()){
            if(tmp.next[ch-'a']==null){
                return 0;
            }
            tmp=tmp.next[ch-'a'];
        }
        return  traverse(tmp);
    }

    public void erase(String word) {
        Node tmp=root;
        for(char ch:word.toCharArray()){
            tmp=tmp.next[ch-'a'];
        }
        tmp.count--;
        if(tmp.count==0){
            tmp.word=null;
        }
    }
}
```

### Java, first submission: return inside traverse (8/10 tests)

![2f java wrong](svgs/2f_java_wrong.svg)

### Java, second submission: count += (10/10 tests)

![2g java right](svgs/2g_java_right.svg)

### Java way or two counters?

![2h compare](svgs/2h_compare.svg)

## Detailed Dry Runs

### Dry Run 1: insert and count

![2i dry1](svgs/2i_dry1.svg)

### Dry Run 2: erase

![2j dry2](svgs/2j_dry2.svg)

### Dry Run 3: bus and business, now correct

![2k dry3](svgs/2k_dry3.svg)

### Dry Run 4: Java traverse on 4 words

![2l dry4 java](svgs/2l_dry4_java.svg)

## Edge Cases

### 1. Search in an empty trie

![2x empty](svgs/2x_empty.svg)

### 2. The same word many times

![2x twice](svgs/2x_twice.svg)

### 3. The word exists only as a prefix

![2x only prefix](svgs/2x_only_prefix.svg)

### 4. Erase removes only ONE occurrence

![2x erase one](svgs/2x_erase_one.svg)

### 5. Erase the last occurrence, then count

![2x erase last](svgs/2x_erase_last.svg)

### 6. Erase a word that is not present

![2x erase absent](svgs/2x_erase_absent.svg)

### 7. Erase the short word, the long one stays

![2x erase prefix](svgs/2x_erase_prefix.svg)

### 8. Insert again after erase

![2x again](svgs/2x_again.svg)

## Time Complexity: `O(L) for every operation`

### Time complexity

![2m time](svgs/2m_time.svg)

### Why is deletion O(L)?

![2n delete](svgs/2n_delete.svg)

## Space Complexity: `O(26 * total characters)`

### Space complexity

![2o space](svgs/2o_space.svg)

### Trie, Hash Table or Balanced BST?

![2p compare ds](svgs/2p_compare_ds.svg)

---

# Next

Revise **Bit Manipulation** (`&`, `|`, `!`) before the next notes, because there trie and bit manipulation are used together.

---

# Old handwritten pages

Everything below is already covered above. Delete this section together with the jpg files.

![alt text](002_231121_163402.jpg) 
![alt text](002_231121_163402(1) ![alt text](002_231121_163402(2) ![alt text](002_231121_163402(3) ![alt text](002_231121_163402(4) ![alt text](002_231121_163402(5) ![alt text](002_231121_163402(6)
