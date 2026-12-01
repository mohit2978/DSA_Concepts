# Q1. Implement Trie, Prefix Tree (LeetCode 208)

Link--> https://leetcode.com/problems/implement-trie-prefix-tree/

## Question

A **trie** (pronounced "try") or **prefix tree** is a tree used to store and find strings efficiently. It is used in autocomplete and spell checkers. Implement the `Trie` class:

- `Trie()` creates the object.
- `void insert(String word)` inserts `word`.
- `boolean search(String word)` returns `true` if `word` was inserted before.
- `boolean startsWith(String prefix)` returns `true` if any inserted word has this prefix.

```text
Input:
["Trie", "insert", "search", "search", "startsWith", "insert", "search"]
[[], ["apple"], ["apple"], ["app"], ["app"], ["app"], ["app"]]
Output:
[null, null, true, false, true, null, true]
```

**Constraints:**

- `1 <= word.length, prefix.length <= 2000`
- `word` and `prefix` have only lowercase English letters.
- At most `3 * 10^4` calls in total to `insert`, `search` and `startsWith`.

## Explanation

### What is a trie?

![1a what is trie](svgs/1a_what_is_trie.svg)

### Inside a node: insert art

![1b node structure](svgs/1b_node_structure.svg)

### Inside a node: insert act (prefix a is shared)

![1c node structure act](svgs/1c_node_structure_act.svg)

### Where is the node pointer? (cities and signposts)

![1d signpost](svgs/1d_signpost.svg)

### Insert, search and startsWith: only small differences

![1e three functions](svgs/1e_three_functions.svg)

### Use 1: autocomplete

![1f autocomplete](svgs/1f_autocomplete.svg)

### Use 2: spell checker

![1g spell checker](svgs/1g_spell_checker.svg)

## Way 1: array of 26 children

### Java

```java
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
    
    public boolean search(String word) {
        Node node=root;
        for(char ch:word.toCharArray()){
            if(node.child[ch-'a']==null){
                return false;
            }
            node=node.child[ch-'a'];
        }
        return node.eow;
    }
    
    public boolean startsWith(String prefix) {
       Node node=root;
        for(char ch:prefix.toCharArray()){
            if(node.child[ch-'a']==null){
                return false;
            }
            node=node.child[ch-'a'];
        }
        return true;
    }
}

/**
 * Your Trie object will be instantiated and called as such:
 * Trie obj = new Trie();
 * obj.insert(word);
 * boolean param_2 = obj.search(word);
 * boolean param_3 = obj.startsWith(prefix);
 */
```

### Cpp

```cpp
#include <string>
#include <vector>

using namespace std;

class Trie {
private:
    struct Node {
        bool eow; // end of word
        Node* child[26];

        Node() {
            eow = false;
            for (int i = 0; i < 26; i++) {
                child[i] = nullptr;
            }
        }
    };

    Node* root;

public:
    Trie() {
        root = new Node();
    }

    // Optional: Destructor to free memory
    ~Trie() {
        clear(root);
    }

    void clear(Node* node) {
        for (int i = 0; i < 26; i++) {
            if (node->child[i]) clear(node->child[i]);
        }
        delete node;
    }

    void insert(string word) {
        Node* node = root;
        for (char ch : word) {
            int idx = ch - 'a';
            if (node->child[idx] == nullptr) {
                node->child[idx] = new Node();
            }
            node = node->child[idx];
        }
        node->eow = true;
    }

    bool search(string word) {
        Node* node = root;
        for (char ch : word) {
            int idx = ch - 'a';
            if (node->child[idx] == nullptr) {
                return false;
            }
            node = node->child[idx];
        }
        return node->eow;
    }

    bool startsWith(string prefix) {
        Node* node = root;
        for (char ch : prefix) {
            int idx = ch - 'a';
            if (node->child[idx] == nullptr) {
                return false;
            }
            node = node->child[idx];
        }
        return true;
    }
};

```

### Simple Cpp

```cpp
class Trie{
    struct Node{
        bool eow;
        vector<Node *>child;
        Node(){
            eow=false;
            child.resize(26,nullptr);
        }
    };
    Node * root;
    public:

    Trie(){
        root=new Node();
    }
    void insert(string word) {
        Node* node = root;
        for (char ch : word) {
            int idx = ch - 'a';
            if (node->child[idx] == nullptr) {
                node->child[idx] = new Node();
            }
            node = node->child[idx];
        }
        node->eow = true;  
    }

    bool search(string word) {
        Node * node=root;
        for(char ch:word){
            if(node->child[ch-'a']==nullptr) return false;
            node=node->child[ch-'a'];
        }
        return node->eow;
    }

    bool startsWith(string prefix) {
        Node* node = root;
        for (char ch : prefix) {
            int idx = ch - 'a';
            if (node->child[idx] == nullptr) {
                return false;
            }
            node = node->child[idx];
        }
        return true;
    }
};

/**
 * Your Trie object will be instantiated and called as such:
 * Trie* obj = new Trie();
 * obj->insert(word);
 * bool param_2 = obj->search(word);
 * bool param_3 = obj->startsWith(prefix);
 */

```

## C++ destructor (no memory leak)

![1l destructor](svgs/1l_destructor.svg)

Destructor for the simple Cpp version:

```cpp
~Trie() {
    clear(root);
}

void clear(Node* node) {
    for (Node* next : node->child) {
        if (next) clear(next); // If a road exists, go there and demolish it first
    }
    delete node; // Once all roads ahead are gone, delete this city
}
```

## Way 2: HashMap instead of the array (Java)

### Array of 26 or HashMap inside the node?

![1j array or hashmap](svgs/1j_array_or_hashmap.svg)

### Is HashMap search of a String really O(1)?

![1k hashmap string](svgs/1k_hashmap_string.svg)

### Java

```java
class TrieNode{
    Map<Character, TrieNode> charToNode;
    boolean isEnd = false;
    public TrieNode(){
        charToNode = new HashMap();
    }
}
class Trie {
    TrieNode head;
    /** Initialize your data structure here. */
    public Trie() {
        head = new TrieNode();
    }

    /** Inserts a word into the trie. */
    public void insert(String word) {
        if(word == null)
            return;
        TrieNode node = head;
        for(char ch : word.toCharArray()) {
            if(!node.charToNode.containsKey(ch)){
                node.charToNode.put(ch, new TrieNode());
            }
            node = node.charToNode.get(ch);
        }
        node.isEnd = true;
    }

    /** Returns if the word is in the trie. */
    public boolean search(String word) {
        if(word == null)
            return false;
        TrieNode node = head;
        for(char ch : word.toCharArray()) {
            if(!node.charToNode.containsKey(ch)){
                return false;
            }
            node = node.charToNode.get(ch);
        }
        return node.isEnd;
    }

    /** Returns if there is any word in the trie that starts with the given prefix. */
    public boolean startsWith(String prefix) {
        if(prefix == null)
            return false;
        TrieNode node = head;
        for(char ch : prefix.toCharArray()) {
            if(!node.charToNode.containsKey(ch)){
                return false;
            }
            node = node.charToNode.get(ch);
        }
        return true;
    }
}
```

## Detailed Dry Runs

### Dry Run 1: the LeetCode example

![1h dry1](svgs/1h_dry1.svg)

### Dry Run 2: art, act, sea, seen

![1i dry2](svgs/1i_dry2.svg)

## Edge Cases

### 1. The trie is empty

![1x empty](svgs/1x_empty.svg)

### 2. The same word is inserted twice

![1x twice](svgs/1x_twice.svg)

### 3. A word of one letter

![1x single](svgs/1x_single.svg)

### 4. The search word is longer than the stored word

![1x longer](svgs/1x_longer.svg)

### 5. One word is the prefix of another word

![1x prefix word](svgs/1x_prefix_word.svg)

### 6. The first letter itself does not match

![1x first letter](svgs/1x_first_letter.svg)

## Time Complexity: `O(L)`

![1m time](svgs/1m_time.svg)

## Space Complexity: `O(26 * total characters)`

![1n space](svgs/1n_space.svg)


---

# Q2. Design Add and Search Words Data Structure (LeetCode 211)

Link--> https://leetcode.com/problems/design-add-and-search-words-data-structure/

## Question

Design a data structure to add words, and to find if a string matches any added word. Implement the `WordDictionary` class:

- `WordDictionary()` creates the object.
- `void addWord(word)` adds `word`.
- `bool search(word)` returns `true` if any stored word matches `word`. `word` may contain dots `.`, and a dot matches any single letter.

```text
Input:
["WordDictionary","addWord","addWord","addWord","search","search","search","search"]
[[],["bad"],["dad"],["mad"],["pad"],["bad"],[".ad"],["b.."]]
Output:
[null,null,null,null,false,true,true,true]
```

**Constraints:**

- `1 <= word.length <= 25`
- `word` in `addWord` has lowercase English letters.
- `word` in `search` has `.` or lowercase English letters.
- At most 3 dots in `word` for `search`.
- At most `10^4` calls to `addWord` and `search`.

## Explanation

### Why recursion? What does a dot do?

![2a idea](svgs/2a_idea.svg)

### Mistake: base case i == word.length() - 1

![2b base case mistake](svgs/2b_base_case_mistake.svg)

## Wrong code (base case)

```java
    private boolean searchHelp(String word,int i,Node node){
        if(i==word.length()-1){
            return node.eow;
        }
        boolean res=false;
        char ch=word.charAt(i);
        if(ch!='.'){
            if(node.child[ch-'a']==null) return false;
            else return searchHelp(word,i+1,node.child[ch-'a']);
        }
        else{
            for(int it=0;it<26;it++){
                if(node.child[it]!=null){
                    res=(res|searchHelp(word,i+1,node.child[it]));
                }
            }
        }
        return res;
    }
```

## Correct code (Java)

```java
class WordDictionary {

    Node root;
    class Node{
        boolean eow;
        Node[] child;
        public Node(){
            this.eow=false;
            this.child=new Node[26];
        }
    }

    public WordDictionary() {
        root=new Node();
    }

    public void addWord(String word) {
        Node node=root;
        for(char ch:word.toCharArray()){
            if(node.child[ch-'a']==null){
                node.child[ch-'a']=new Node();
            }
            node=node.child[ch-'a'];
        }
        node.eow=true;
    }

    private boolean searchHelp(String word,int i,Node node){
        if(i==word.length()){
            return node.eow;
        }
        boolean res=false;
        char ch=word.charAt(i);
        if(ch!='.'){
            if(node.child[ch-'a']==null) return false;
            else return searchHelp(word,i+1,node.child[ch-'a']);
        }
        else{
            for(int it=0;it<26;it++){
                if(node.child[it]!=null){
                    res=(res|searchHelp(word,i+1,node.child[it]));
                }
            }
        }
        return res;
    }

    public boolean search(String word) {
        return searchHelp(word,0,root);
    }
}
```

## Detailed Dry Runs

### Dry Run 1: the LeetCode example

![2c dry1](svgs/2c_dry1.svg)

### Dry Run 2: search "a.t"

![2d dry2](svgs/2d_dry2.svg)

## Edge Cases

### 1. All characters are dots

![2x all dots](svgs/2x_all_dots.svg)

### 2. Dots, but no word of this length

![2x dots short](svgs/2x_dots_short.svg)

### 3. The pattern is longer than every word

![2x dots long](svgs/2x_dots_long.svg)

### 4. A single dot

![2x single dot](svgs/2x_single_dot.svg)

### 5. Dot at the end

![2x dot last](svgs/2x_dot_last.svg)

### 6. Nothing was added

![2x empty](svgs/2x_empty.svg)

## Time Complexity: `O(26^dots * L)`

![2e time](svgs/2e_time.svg)

## Space Complexity: `O(26 * total characters)`

![2f space](svgs/2f_space.svg)


---

# Q3. Map Sum Pairs (LeetCode 677)

Link--> https://leetcode.com/problems/map-sum-pairs/

## Question

Design a map that maps a string key to a value, and returns the sum of the values whose key starts with a given prefix. Implement the `MapSum` class:

- `MapSum()` creates the object.
- `void insert(String key, int val)` inserts the pair. If `key` already exists, the old value is overridden.
- `int sum(String prefix)` returns the sum of all values whose key starts with `prefix`.

```text
Input:
["MapSum", "insert", "sum", "insert", "sum"]
[[], ["apple", 3], ["ap"], ["app", 2], ["ap"]]
Output:
[null, null, 3, null, 5]
```

**Constraints:**

- `1 <= key.length, prefix.length <= 50`
- `key` and `prefix` have only lowercase English letters.
- `1 <= val <= 1000`
- At most `50` calls to `insert` and `sum`.

## Explanation

### My first idea: add the value on every node (wrong)

![3a wrong idea](svgs/3a_wrong_idea.svg)

### Correct idea: travel below the prefix and add

![3b idea](svgs/3b_idea.svg)

### Override works without extra code

![3c override](svgs/3c_override.svg)

### Dry run of the wrong travel

![3d wrong travel](svgs/3d_wrong_travel.svg)

### Doubt: why not add while walking the prefix?

![3e doubt](svgs/3e_doubt.svg)

## Wrong code (value on every node)

Input `["apple",3], ["ap"], ["app",2], ["apple",2], ["ap"]` gives `7`, expected `4`.

```java
class MapSum {
    Node root;
    class Node{
        boolean eow;
        Node[] child;
        int value;
        public Node(int val){
            this.eow=false;
            this.child=new Node[26];
            this.value=val;
        }
    }

    public MapSum() {
        root=new Node(0);
    }

    public void insert(String key, int val) {
        Node node=root;
        for(char ch:key.toCharArray()){
            if(node.child[ch-'a']==null){
                node.child[ch-'a']=new Node(val);
            }
            else node.child[ch-'a'].value+=val;
            node=node.child[ch-'a'];
        }
        node.eow=true;
    }

    public int sum(String prefix) {
        Node node=root;
        for(char ch:prefix.toCharArray()){
            if(node.child[ch-'a']==null){
                return 0;
            }
            node=node.child[ch-'a'];
        }
        return node.value;
    }
}
```

## Wrong travel (node's own value is missed)

Input `["apple",3], ["apple"], ["app",2], ["ap"]` gives `0` for `sum("apple")`, expected `3`.

```java
private void travel(Node node){
    for(int i=0;i<26;i++){
        if(node.child[i]!=null){
            sum+=node.child[i].value;
            travel(node.child[i]);
        }
    }
}
```

## Correct code (Java)

```java
class MapSum {
     Node root;
  
     class Node{
       
        Node[] child;
        int value;
        public Node(){
            this.child=new Node[26];
            this.value=0;
        }
    }

    public MapSum() {
        root=new Node();
    }
    
    public void insert(String key, int val) {
        Node node=root;
        for(char ch:key.toCharArray()){
            if(node.child[ch-'a']==null){
                
                node.child[ch-'a']=new Node();
            }
           
            node=node.child[ch-'a'];
            
        }
        node.value=val;
     
    }
     int sum;
    private void travel(Node node){
        sum+=node.value;
        for(int i=0;i<26;i++){
            if(node.child[i]!=null){
                  //sum+=node.child[i].value;
                 travel(node.child[i]);
            }
           }
         }
    
    public int sum(String prefix) {
       Node node=root;
        for(char ch:prefix.toCharArray()){
            if(node.child[ch-'a']==null){
                return 0;
            }
            node=node.child[ch-'a'];
        }
        sum=0;
         travel(node);
        return sum;
    }
}

/**
 * Your MapSum object will be instantiated and called as such:
 * MapSum obj = new MapSum();
 * obj.insert(key,val);
 * int param_2 = obj.sum(prefix);
 */

```

## Detailed Dry Runs

### Dry Run 1: the LeetCode example

![3f dry1](svgs/3f_dry1.svg)

### Dry Run 2: the test where the wrong code gave 7

![3g dry2](svgs/3g_dry2.svg)

## Edge Cases

### 1. The prefix does not exist

![3x missing](svgs/3x_missing.svg)

### 2. The prefix is a complete key

![3x whole](svgs/3x_whole.svg)

### 3. The prefix is longer than the key

![3x longer](svgs/3x_longer.svg)

### 4. The key itself is overridden

![3x override](svgs/3x_override.svg)

### 5. Sum before any insert

![3x empty](svgs/3x_empty.svg)

## Time Complexity: `insert O(L), sum O(P + nodes below)`

![3h time](svgs/3h_time.svg)

## Space Complexity: `O(26 * total characters)`

![3i space](svgs/3i_space.svg)


---

# Q4. Longest Word in Dictionary (LeetCode 720)

Link--> https://leetcode.com/problems/longest-word-in-dictionary/

## Question

Given an array of strings `words`, return the longest word that can be built one character at a time by other words in `words`. If there is more than one answer, return the one with the smallest lexicographical order. If there is no answer, return the empty string. The word is built from left to right, each new character is added at the end of a previous word.

```text
Input: words = ["w","wo","wor","worl","world"]
Output: "world"

Input: words = ["a","banana","app","appl","ap","apply","apple"]
Output: "apple"
```

**Constraints:**

- `1 <= words.length <= 1000`
- `1 <= words[i].length <= 30`
- `words[i]` has only lowercase English letters.

## Explanation

### What does the question ask?

![4a question](svgs/4a_question.svg)

### My first idea: only the first child (wrong)

![4b first child wrong](svgs/4b_first_child_wrong.svg)

### Tie: why is the smallest word kept?

![4c tie](svgs/4c_tie.svg)

### StringBuilder: why new StringBuilder(wsf) and not res = wsf?

![4d stringbuilder copy](svgs/4d_stringbuilder_copy.svg)

### Do not forget new StringBuilder()

![4e stringbuilder null](svgs/4e_stringbuilder_null.svg)

## Way 1 (String, 18 ms)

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

        private String res="";
        private void traverse(String wsf,Node node) {
            if(wsf.length()>res.length()){
                res=wsf;
            }
            StringBuilder sb=new StringBuilder(wsf);
            Node tmp=node;
            for(int i=0;i<26;i++){
                if(node.child[i]!=null && node.child[i].eow==true){
                    char ch=(char)(i+'a');
                    traverse(sb.append(ch).toString(),node.child[i]);
                    sb.deleteCharAt(sb.length()-1);
                }
            }
        }
        public String traverse(){
            String wsf="";
            traverse(wsf,root);
            return res;
        }
    }

    public String longestWord(String[] words) {
        Trie t=new Trie();
        for(int i=0;i<words.length;i++){
            t.insert(words[i]);
        }
        return t.traverse();
    }
}
```

## Way 1 (StringBuilder, 7 ms)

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
    private StringBuilder res=new StringBuilder();
    private void traverse(StringBuilder wsf,Node node) {
        if(wsf.length()>res.length()){
            res=new StringBuilder(wsf);
        }
        //StringBuilder sb=new StringBuilder(wsf);
        Node tmp=node;
        for(int i=0;i<26;i++){
            if(node.child[i]!=null && node.child[i].eow==true){
                char ch=(char)(i+'a');
                traverse(wsf.append(ch),node.child[i]);
                wsf.deleteCharAt(wsf.length()-1);
            }
        }
       
    }
    public String traverse(){
        StringBuilder wsf=new StringBuilder();
        traverse(wsf,root);
        return res.toString();
    }
    

}
    public String longestWord(String[] words) {
        Trie t=new Trie();
        for(int i=0;i<words.length;i++){
            t.insert(words[i]);
        }
        return t.traverse();
    }
}

```

## Way 2: trie with vectors

![4i array trie](svgs/4i_array_trie.svg)

```cpp
class Trie {
private:
    // Dynamic 2D vector: trie[nodeID][char 0-25] = nextNodeID
    vector<vector<int>> trie;
    
    // Counts how many words PASS through this node (Prefix Count)
    vector<int> passCnt;
    
    // Counts how many words END exactly at this node
    vector<int> endCnt;
    string res;
public:
    Trie() {
        res="";
        createNode();
    }

    // Helper to add a new empty node and return its ID
    void createNode() {
        trie.push_back(vector<int>(26, -1)); // -1 means null
        passCnt.push_back(0);
        endCnt.push_back(0);
    }
    void insert(string word) {
        int node = 0;
        for (char c : word) {
            int idx = c - 'a';
            
            // If path doesn't exist, create it
            if (trie[node][idx] == -1) {
                trie[node][idx] = trie.size(); // Next ID is current size
                createNode();
            }
            
            node = trie[node][idx]; // Move to child
            passCnt[node]++;        // Increment prefix count
        }
        endCnt[node]++; // Mark word end
    }
    void traverse(string wsf,int row){
            if(wsf.size()>res.size()){
                res=wsf;
            }
            for(int i=0;i<26;i++){
                if(trie[row][i]!=-1 && endCnt[trie[row][i]]>0){
                    wsf.push_back(i+'a');
                    traverse(wsf,trie[row][i]);
                    wsf.pop_back();
                }
            }
    }
    

    string tr(){
        traverse("",0);
        return res;
    }

 
};

class Solution {
public:
    string completeString(vector<string>& nums) {
        Trie t;
        for(string s:nums){
            t.insert(s);
        }
        return t.tr();
    }
};
```

### AI way

It returns `"None"` when there is no answer (some problems ask for that).

```cpp
class Solution {
    class Trie {
    private:
        vector<vector<int>> trie;
        vector<int> endCnt; // Tracks valid words
        string res;

    public:
        Trie() {
            res = "";
            createNode();
        }

        void createNode() {
            trie.push_back(vector<int>(26, -1));
            endCnt.push_back(0);
        }

        void insert(string word) {
            int node = 0;
            for (char c : word) {
                int idx = c - 'a';
                if (trie[node][idx] == -1) {
                    trie[node][idx] = trie.size();
                    createNode();
                }
                node = trie[node][idx];
            }
            endCnt[node]++;
        }

        void traverse(string &wsf, int row) {
            // Check for longest length
            if (wsf.size() > res.size()) {
                res = wsf;
            }

            for (int i = 0; i < 26; i++) {
                int nextNode = trie[row][i];
                // CRITICAL: Next node must exist AND be a word itself
                if (nextNode != -1 && endCnt[nextNode] > 0) {
                    wsf.push_back(i + 'a');
                    traverse(wsf, nextNode);
                    wsf.pop_back();
                }
            }
        }

        string getLongestPrefixString() {
            string temp = "";
            traverse(temp, 0);
            return res;
        }
    };

public:
    string completeString(vector<string>& nums) {
        Trie t;
        for (string s : nums) {
            t.insert(s);
        }
        
        string ans = t.getLongestPrefixString();
        
        // Some problems ask to return "None" if empty. 
        // Logic checks usually require returning "" if nothing found.
        if (ans == "") return "None"; 
        return ans;
    }
};
```

## Detailed Dry Runs

### Dry Run 1: a big trie

![4f dry1](svgs/4f_dry1.svg)

### Dry Run 2: LeetCode example 1

![4g dry2](svgs/4g_dry2.svg)

### Dry Run 3: LeetCode example 2

![4h dry3](svgs/4h_dry3.svg)

## Edge Cases

### 1. No word can be built (the AI way returns "None")

![4x none](svgs/4x_none.svg)

### 2. Only one word of one letter

![4x single](svgs/4x_single.svg)

### 3. One prefix is missing in the middle

![4x broken](svgs/4x_broken.svg)

### 4. Two words of the same length

![4x tie](svgs/4x_tie.svg)

### 5. The same word two times

![4x dup](svgs/4x_dup.svg)

## Time Complexity: `O(26 * total characters)`

![4j time](svgs/4j_time.svg)

## Space Complexity: `O(26 * total characters)`

![4k space](svgs/4k_space.svg)


---

# Q5. Replace Words (LeetCode 648)

Link--> https://leetcode.com/problems/replace-words/

## Question

A **root** can be followed by some other letters to form a longer word, called a **successor**. For example, root `"an"` followed by `"other"` forms `"another"`. Given a `dictionary` of roots and a `sentence` of words separated by spaces, replace every successor in the sentence by its root. If more than one root is possible, use the **shortest** root. Return the sentence.

```text
Input: dictionary = ["cat","bat","rat"], sentence = "the cattle was rattled by the battery"
Output: "the cat was rat by the bat"

Input: dictionary = ["a","b","c"], sentence = "aadsfasf absbs bbab cadsfafs"
Output: "a a b c"
```

**Constraints:**

- `1 <= dictionary.length <= 1000`
- `1 <= dictionary[i].length <= 100`
- `dictionary[i]` has only lowercase letters.
- `1 <= sentence.length <= 10^6`
- `sentence` has only lowercase letters and spaces.
- The number of words in `sentence` is in `[1, 1000]`.
- The length of each word in `sentence` is in `[1, 1000]`.
- Two words are separated by exactly one space.
- `sentence` has no leading or trailing spaces.

## Explanation

### What does the question ask?

![5a question](svgs/5a_question.svg)

### Mistake: replacing by the longest root

![5b longest wrong](svgs/5b_longest_wrong.svg)

### The fix: return at the first eow

![5c shortest fix](svgs/5c_shortest_fix.svg)

### Separating the words: manual loop or split?

![5d split](svgs/5d_split.svg)

## Wrong code (longest root)

Input `["a","aa","aaa","aaaa"]`, `"a aa a aaaa aaa aaa aaa aaaaaa bbb baba ababa"` gives `"a aa a aaaa aaa aaa aaa aaaa bbb baba a"`, expected `"a a a a a a a a bbb baba a"`.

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

        public String search(String word) {
            Node node=root;
            StringBuilder res=new StringBuilder();
            for(char ch:word.toCharArray()){
                if(node.child[ch-'a']==null){
                    return node.eow==true?res.toString():null;
                }
                node=node.child[ch-'a'];
                res.append(ch);
            }

            return node.eow==true?res.toString():null;
        }
    }

    public String replaceWords(List<String> dictionary, String sentence) {
        Trie t=new Trie();
        for(String word:dictionary){
            t.insert(word);
        }
        StringBuilder res=new StringBuilder();
        for(int i=0;i<sentence.length();i++){
            StringBuilder tmp=new StringBuilder();
            while(i<sentence.length()&&sentence.charAt(i)!=' '){
                tmp.append(sentence.charAt(i));
                i++;
            }
            String pre=t.search(tmp.toString());
            if(pre==null)  res.append(tmp);
            else res.append(pre);
            if(i!=sentence.length()) res.append(" ");
        }

        return res.toString();
    }
}
```

## Correct code (83 ms)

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

        public String search(String word) {
            Node node=root;
            StringBuilder res=new StringBuilder();
            for(char ch:word.toCharArray()){
                if(node.child[ch-'a']==null){
                    return node.eow==true?res.toString():null;
                }
                if(node.eow==true){
                    return res.toString();
                }
                node=node.child[ch-'a'];
                res.append(ch);
            }

            return node.eow==true?res.toString():null;
        }
    }

    public String replaceWords(List<String> dictionary, String sentence) {
        Trie t=new Trie();
        for(String word:dictionary){
            t.insert(word);
        }
        StringBuilder res=new StringBuilder();
        for(int i=0;i<sentence.length();i++){
            StringBuilder tmp=new StringBuilder();
            while(i<sentence.length()&&sentence.charAt(i)!=' '){
                tmp.append(sentence.charAt(i));
                i++;
            }
            String pre=t.search(tmp.toString());
            if(pre==null)  res.append(tmp);
            else res.append(pre);
            if(i!=sentence.length()) res.append(" ");
        }

        return res.toString();
    }
}
```

## The same with split() (31 ms)

Only `replaceWords` changes, the Trie class is the same as above.

```java
    public String replaceWords(List<String> dictionary, String sentence) {
        Trie t=new Trie();
        for(String word:dictionary){
            t.insert(word);
        }
        StringBuilder res=new StringBuilder();
        String[] words=sentence.split(" ");
        for(String word:words){
            String pre=t.search(word);
            if(pre==null)  res.append(word);
            else res.append(pre);
            res.append(" ");
        }
        res.deleteCharAt(res.length()-1);
        return res.toString();
    }
```

## Sumeet Sir code

```java
class Solution {
    class Node {
        boolean eow;
        Node[] arr = new Node[26];
    }

    public String replaceWords(List<String> dictionary, String sentence) {
        Node root = new Node();

        for(String word: dictionary){
            Node temp = root;
            for(char ch: word.toCharArray()){
                if(temp.arr[ch - 'a'] == null){
                    temp.arr[ch - 'a'] = new Node();
                }
                temp = temp.arr[ch - 'a'];
            }
            temp.eow = true;
        }

        String[] words = sentence.split(" ");
        for(int i = 0; i < words.length; i++){
            String word = words[i];

            Node temp = root;
            for(int j = 0; j < word.length(); j++){
                char ch = word.charAt(j);
                if(temp.arr[ch - 'a'] != null){
                    temp = temp.arr[ch - 'a'];
                    if(temp.eow == true){
                        words[i] = word.substring(0, j + 1);
                        break;
                    }
                } else {
                    break;
                }
            }
        }

        return String.join(" ", words);
    }
}
```

## Detailed Dry Runs

### Dry Run 1: LeetCode example 1

![5e dry1](svgs/5e_dry1.svg)

### Dry Run 2: LeetCode example 2

![5f dry2](svgs/5f_dry2.svg)

## Edge Cases

### 1. No word has a root

![5x none](svgs/5x_none.svg)

### 2. The word is exactly the root

![5x equal](svgs/5x_equal.svg)

### 3. The word is shorter than the root

![5x short](svgs/5x_short.svg)

### 4. A word has several roots

![5x many](svgs/5x_many.svg)

### 5. The root is inside the word, not at the start

![5x middle](svgs/5x_middle.svg)

## Time Complexity: `O(D + S)`

![5g time](svgs/5g_time.svg)

## Space Complexity: `O(26 * D + S)`

![5h space](svgs/5h_space.svg)


---

# Q6. Concatenated Words (LeetCode 472)

Link--> https://leetcode.com/problems/concatenated-words/

## Question

Given an array of strings `words` (without duplicates), return all the **concatenated words** in the list. A concatenated word is made entirely of **at least two** shorter words of the array.

```text
Input: words = ["cat","cats","catsdogcats","dog","dogcatsdog","hippopotamuses","rat","ratcatdogcat"]
Output: ["catsdogcats","dogcatsdog","ratcatdogcat"]

Input: words = ["cat","dog","catdog"]
Output: ["catdog"]
```

**Constraints:**

- `1 <= words.length <= 10^4`
- `1 <= words[i].length <= 30`
- `words[i]` has only lowercase English letters.
- All the strings of `words` are **unique**.
- `1 <= sum(words[i].length) <= 10^5`

## Explanation

### What does the question ask?

![6a question](svgs/6a_question.svg)

### My first thought: sort, and then insert

![6b sorting](svgs/6b_sorting.svg)

### The idea: at eow go back to the root

![6c idea](svgs/6c_idea.svg)

### Why do we pass noOfWord?

![6d why count](svgs/6d_why_count.svg)

### My wrong code 1: only one choice at eow

![6e wrong1](svgs/6e_wrong1.svg)

### My wrong code 2: two choices, but the last word is not counted

![6f wrong2](svgs/6f_wrong2.svg)

### One more problem in both wrong codes

![6g wrong end](svgs/6g_wrong_end.svg)

### Correct idea: loop + recursion

![6h loop recursion](svgs/6h_loop_recursion.svg)

### Compare with Sir code

![6n improve](svgs/6n_improve.svg)

## Wrong code 1

`catsdogcats` and `dogcatsdog` are missing.

```java
public boolean isConcatWord(String word,int i,int noOfWord,Node node) {
    if(i==word.length()){
        return noOfWord>1?true:false;
    }
    if(node.eow==true){
        return isConcatWord(word,i,noOfWord+1,root);
    }

    char ch=word.charAt(i);
    if(node.child[ch-'a']==null){
        return false;
    }
    return isConcatWord(word,i+1,noOfWord,node.child[ch-'a']);
}
```

## Wrong code 2

`["cat","dog","catdog"]` gives `[]`, expected `["catdog"]`.

```java
public boolean isConcatWord(String word,int i,int noOfWord,Node node) {
    if(i==word.length()){
        return noOfWord>1?true:false;
    }
    if(node.eow==true){
        boolean r1=isConcatWord(word,i,noOfWord+1,root);
        boolean r2=false;
        char ch=word.charAt(i);
        if(node.child[ch-'a']!=null){
            r2 = isConcatWord(word,i+1,noOfWord,node.child[ch-'a']);
        }
        return r1|r2;
    }

    char ch=word.charAt(i);
    if(node.child[ch-'a']==null){
        return false;
    }
    return isConcatWord(word,i+1,noOfWord,node.child[ch-'a']);
}
```

## Correct code (Java, 79 ms)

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
                return noOfWord>1?true:false;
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

    public List<String> findAllConcatenatedWordsInADict(String[] words) {
        Trie t=new Trie();
        for(String s:words){
            t.insert(s);
        }
        List<String>res=new ArrayList<>();
        for(String s:words){
            if(t.isConcatWord(s,0,0,t.root)==true){
                res.add(s);
            }
        }
        return res;
    }
}
```

## Sumeet Sir extra code (substring)

```java
class Solution {
    class Node {
        boolean eow;
        Node[] arr = new Node[26];
    }
    Node root = new Node();

    public List<String> findAllConcatenatedWordsInADict(String[] words) {
        for(String word: words){
            Node temp = root;
            for(char ch: word.toCharArray()){
                if(temp.arr[ch - 'a'] == null){
                    temp.arr[ch - 'a'] = new Node();
                }
                temp = temp.arr[ch - 'a'];
            }
            temp.eow = true;
        }

        List<String> res = new ArrayList<>();
        for(String word: words){
            flag = false;
            wordBreak(word, 0);
            if(flag == true){
                res.add(word);
            }
        }
        return res;
    }

    boolean flag = false;
    void wordBreak(String word, int wsf){
        if(word.length() == 0){
            if(wsf >= 2){
                flag = true;
            }
            return;
        }

        Node temp = root;
        for(int i = 0; i < word.length(); i++){
            char ch = word.charAt(i);
            if(temp.arr[ch - 'a'] != null){
                temp = temp.arr[ch - 'a'];
                if(temp.eow == true){
                    wordBreak(word.substring(i + 1), wsf + 1);
                }
            } else {
                return;
            }
        }
    }
}
```

## Detailed Dry Runs

### Dry Run 1: "catdog" (LeetCode example 2)

![6i dry1](svgs/6i_dry1.svg)

### Dry Run 2: "catsdogcats"

![6j dry2](svgs/6j_dry2.svg)

### Dry Run 2 as a recursion tree: (i, noOfWord)

![6k dry2 tree](svgs/6k_dry2_tree.svg)

### Dry Run 3: "ratcatdogcat"

![6l dry3](svgs/6l_dry3.svg)

### Dry Run 3 as a recursion tree: (i, noOfWord)

![6m dry3 tree](svgs/6m_dry3_tree.svg)

## Edge Cases

### 1. A simple word is not an answer

![6x single](svgs/6x_single.svg)

### 2. The rest is not a word

![6x rest](svgs/6x_rest.svg)

### 3. The same word used several times

![6x repeat](svgs/6x_repeat.svg)

### 4. The first cut fails, a longer cut works

![6x backtrack](svgs/6x_backtrack.svg)

### 5. Only one word in the list

![6x one](svgs/6x_one.svg)

## Time Complexity: `O(total) to insert, O(2^L) worst case per word`

![6o time](svgs/6o_time.svg)

## Space Complexity: `O(26 * total characters + L)`

![6p space](svgs/6p_space.svg)


---

# Q7. Word Break (LeetCode 139)

Link--> https://leetcode.com/problems/word-break/

## Question

Given a string `s` and a dictionary of strings `wordDict`, return `true` if `s` can be cut into a space-separated sequence of one or more dictionary words. The same word may be used many times.

```text
Input: s = "leetcode", wordDict = ["leet","code"]
Output: true

Input: s = "applepenapple", wordDict = ["apple","pen"]
Output: true

Input: s = "catsandog", wordDict = ["cats","dog","sand","and","cat"]
Output: false
```

**Constraints:**

- `1 <= s.length <= 300`
- `1 <= wordDict.length <= 1000`
- `1 <= wordDict[i].length <= 20`
- `s` and `wordDict[i]` have only lowercase English letters.
- All the strings of `wordDict` are **unique**.

## Explanation

### The idea: same as Concatenated Words

![7a idea](svgs/7a_idea.svg)

### Why TLE? "aaaab" with a, aa, aaa, aaaa

![7f tle tree](svgs/7f_tle_tree.svg)

### Is it O(N!) or O(2^N)?

![7g complexity](svgs/7g_complexity.svg)

### The fix: remember the indexes that failed

![7h memo](svgs/7h_memo.svg)

### With memory: the same tree becomes small

![7i memo tree](svgs/7i_memo_tree.svg)

## Code (correct answer, but Time Limit Exceeded)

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

## Fixed code (new: with failed[ ], it was not in the handwritten pages)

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

        boolean[] failed;   // failed[i] = true: the part from i cannot be broken
        public boolean isConcatWord(String word,int i,int noOfWord,Node node) {
            if(i==word.length()){
                return noOfWord>=1?true:false;
            }

            if(failed[i]) return false;
            for(int idx=i;idx<word.length();idx++){
                char ch=word.charAt(idx);
                if(node.child[ch-'a']==null){
                    failed[i]=true;
                    return false;
                }
                node=node.child[ch-'a'];
                if(node.eow==true){
                    boolean r1=isConcatWord(word,idx+1,noOfWord+1,root);
                    if(r1==true) return true;
                }
            }

            failed[i]=true;
            return false;
        }
    }

    public boolean wordBreak(String s, List<String> wordDict) {
        Trie t=new Trie();
        for(String str:wordDict){
            t.insert(str);
        }
        t.failed=new boolean[s.length()];
        return t.isConcatWord(s,0,0,t.root);
    }
}
```

## Detailed Dry Runs

### Dry Run 1: "leetcode"

![7b dry1](svgs/7b_dry1.svg)

### Dry Run 2: "applepenapple"

![7c dry2](svgs/7c_dry2.svg)

### Dry Run 3: "catsandog"

![7d dry3](svgs/7d_dry3.svg)

### Dry Run 3 as a recursion tree: (i, noOfWord)

![7e dry3 tree](svgs/7e_dry3_tree.svg)

## Edge Cases

### 1. S itself is one word

![7x one](svgs/7x_one.svg)

### 2. No word matches

![7x nothing](svgs/7x_nothing.svg)

### 3. The same word is used again and again

![7x reuse](svgs/7x_reuse.svg)

### 4. The first cut is wrong, a longer one is right

![7x longer](svgs/7x_longer.svg)

### 5. Only the last letter is left

![7x last](svgs/7x_last.svg)

## Time Complexity: `O(2^N), with failed[ ] O(N * longest word)`

![7j time](svgs/7j_time.svg)

## Space Complexity: `O(26 * total characters + N)`

![7k space](svgs/7k_space.svg)


---

# Q8. Word Search II (LeetCode 212)

Link--> https://leetcode.com/problems/word-search-ii/

## Question

Given an `m x n` `board` of characters and a list of strings `words`, return all the words that are on the board. Each word must be made of letters of sequentially adjacent cells (horizontal or vertical neighbours). The same cell may not be used more than once in a word.

```text
Input: board = [["o","a","a","n"],["e","t","a","e"],["i","h","k","r"],["i","f","l","v"]]
       words = ["oath","pea","eat","rain"]
Output: ["eat","oath"]

Input: board = [["a","b"],["c","d"]], words = ["abcb"]
Output: []
```

**Constraints:**

- `m == board.length`
- `n == board[i].length`
- `1 <= m, n <= 12`
- `board[i][j]` is a lowercase English letter.
- `1 <= words.length <= 3 * 10^4`
- `1 <= words[i].length <= 10`
- `words[i]` has only lowercase English letters.
- All the strings of `words` are **unique**.

## Explanation

### The idea: flood fill + trie

![8a idea](svgs/8a_idea.svg)

### My non working code: duplicates

![8b wrong](svgs/8b_wrong.svg)

### Why node.word = null?

![8c why null](svgs/8c_why_null.svg)

### Why * and why put it back?

![8d why star](svgs/8d_why_star.svg)

## My non working code

Output `[oath, oath, oath, eat, eat, eat]`, expected `[oath, eat]`.

```java
// in Trie (node has eow, like question 1)
public void dfs(char[][] board,int i,int j,int[][] dir,List<String>res, boolean[][] vis,String s,int itr,Node node){
    if(itr==s.length()&&node.eow==true){
        res.add(s);
        return;
    }
    vis[i][j]=true;
    char ch=s.charAt(itr);
    if(node.child[ch-'a']!=null && board[i][j]==ch ){

        for(int d=0;d<4;d++){
            int newi=i+dir[d][0];
            int newj=j+dir[d][1];
            if(newi>=0 && newi<board.length && newj>=0 && newj<board[0].length&&vis[newi][newj]==false){
                dfs(board,newi,newj,dir,res,vis,s,itr+1,node.child[ch-'a']);
            }
        }

    }
    vis[i][j]=false;
}

// in Solution
public List<String> findWords(char[][] board, String[] words) {
    Trie t=new Trie();
    for(String str:words){
        t.insert(str);
    }
    boolean[][] vis=new boolean[board.length][board[0].length];
    List<String>res=new ArrayList<>();
    int[][] dir={{-1,0},{1,0},{0,1},{0,-1}};
    for(String str:words){
        for(int i=0;i<board.length;i++){
            for(int j=0;j<board[0].length;j++){
                if(board[i][j]==str.charAt(0)){
                    t.dfs(board,i,j,dir,res,vis,str,0,t.root);
                }
            }
        }
    }
    return res;
}
```

## Correct code (Java)

```java
class Solution {
    class Trie {
    Node root;
     class Node{
        Node[] child;
         String word;
        public Node(){
            this.child=new Node[26];
            this.word=null;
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
        node.word=word;
    }
        public void dfs(char[][] board,int i,int j,int[][] dir,List<String>res,Node node){
            
            char ch=board[i][j];
            if(ch=='*'|| node.child[ch-'a']==null) return;
            node=node.child[ch-'a'];
            if(node.word!=null){
                res.add(node.word);
                node.word=null;
            }
        
             board[i][j]='*';        
            for(int d=0;d<4;d++){
                 int newi=i+dir[d][0];
                 int newj=j+dir[d][1];
                 if(newi>=0 && newi<board.length && newj>=0 && newj<board[0].length){
                        dfs(board,newi,newj,dir,res,node);
                      }
                }
            board[i][j]=ch;
                  
            }
    

}
    public List<String> findWords(char[][] board, String[] words) {

        Trie t=new Trie();
        for(String str:words){
            t.insert(str);
        }
        
        List<String>res=new ArrayList<>();
        int[][] dir={{-1,0},{1,0},{0,1},{0,-1}};
        for(int i=0;i<board.length;i++){
            for(int j=0;j<board[0].length;j++){
                        t.dfs(board,i,j,dir,res,t.root);
                }
            }
        

        return res;
     }
}
```

## Detailed Dry Runs

### Dry Run 1: start at (0, 0), find "oath"

![8e dry1 oath](svgs/8e_dry1_oath.svg)

### Dry Run 2: start at (1, 3), find "eat"

![8f dry2 eat](svgs/8f_dry2_eat.svg)

### Dry Run 3: all the 16 starting cells

![8g dry3 all](svgs/8g_dry3_all.svg)

### Dry Run 4: LeetCode example 2, "abcb"

![8h dry4](svgs/8h_dry4.svg)

## Edge Cases

### 1. Board of one cell

![8x one](svgs/8x_one.svg)

### 2. The word is not on the board

![8x missing](svgs/8x_missing.svg)

### 3. One word inside another word

![8x prefix](svgs/8x_prefix.svg)

### 4. The word exists at two places

![8x dup](svgs/8x_dup.svg)

### 5. The word needs the same cell twice

![8x reuse](svgs/8x_reuse.svg)

## Time Complexity: `O(m * n * 4 * 3^(L-1))`

![8i time](svgs/8i_time.svg)

## Space Complexity: `O(26 * total characters)`

![8j space](svgs/8j_space.svg)


---

# Old handwritten pages

Everything below is already covered above. Delete this section together with the jpg files.

![alt text](<001_231121_163402 (1)(1).jpg>) ![alt text](<001_231121_163402 (1)(2).jpg>) ![alt text](<001_231121_163402 (1)(3).jpg>) ![alt text](<001_231121_163402 (1)(4).jpg>) ![alt text](<001_231121_163402 (1)(5).jpg>) ![alt text](<001_231121_163402 (1)(6).jpg>) ![alt text](<001_231121_163402 (1)(7).jpg>) ![alt text](<001_231121_163402 (1)(8).jpg>) ![alt text](<001_231121_163402 (1)(9).jpg>) ![alt text](<001_231121_163402 (1)(10).jpg>) ![alt text](<001_231121_163402 (1)(11).jpg>) ![alt text](<001_231121_163402 (1)(12).jpg>) ![alt text](<001_231121_163402 (1)(13).jpg>) ![alt text](<001_231121_163402 (1)(14).jpg>) ![alt text](<001_231121_163402 (1)(15).jpg>) ![alt text](<001_231121_163402 (1)(16).jpg>) ![alt text](<001_231121_163402 (1)(17).jpg>) ![alt text](<001_231121_163402 (1)(18).jpg>) ![alt text](<001_231121_163402 (1)(19).jpg>) ![alt text](<001_231121_163402 (1)(20).jpg>) ![alt text](<001_231121_163402 (1)(21).jpg>) ![alt text](<001_231121_163402 (1)(22).jpg>) ![alt text](<001_231121_163402 (1)(23).jpg>) ![alt text](<001_231121_163402 (1)(24).jpg>) ![alt text](<001_231121_163402 (1)(25).jpg>) ![alt text](<001_231121_163402 (1)(26).jpg>) ![alt text](<001_231121_163402 (1)(27).jpg>) ![alt text](<001_231121_163402 (1)(28).jpg>) ![alt text](<001_231121_163402 (1)(29).jpg>) ![alt text](<001_231121_163402 (1)(30).jpg>) ![alt text](<001_231121_163402 (1)(31).jpg>) ![alt text](<001_231121_163402 (1)(32).jpg>) ![alt text](<001_231121_163402 (1)(33).jpg>) ![alt text](<001_231121_163402 (1)(34).jpg>) ![alt text](<001_231121_163402 (1)(35).jpg>) ![alt text](<001_231121_163402 (1)(36).jpg>) ![alt text](<001_231121_163402 (1)(37).jpg>) ![alt text](<001_231121_163402 (1)(38).jpg>) ![alt text](<001_231121_163402 (1)(39).jpg>) ![alt text](<001_231121_163402 (1)(40).jpg>) ![alt text](<001_231121_163402 (1)(41).jpg>) ![alt text](<001_231121_163402 (1)(42).jpg>) ![alt text](<001_231121_163402 (1)(43).jpg>) ![alt text](<001_231121_163402 (1)(44).jpg>) ![alt text](<001_231121_163402 (1)(45).jpg>) ![alt text](<001_231121_163402 (1)(46).jpg>) ![alt text](<001_231121_163402 (1)(47).jpg>) ![alt text](<001_231121_163402 (1)(48).jpg>) ![alt text](<001_231121_163402 (1)(49).jpg>) ![alt text](<001_231121_163402 (1)(50).jpg>) ![alt text](<001_231121_163402 (1)(51).jpg>) ![alt text](<001_231121_163402 (1)(52).jpg>) ![alt text](<001_231121_163402 (1)(53).jpg>) ![alt text](<001_231121_163402 (1)(54).jpg>) ![alt text](<001_231121_163402 (1)(55).jpg>) ![alt text](<001_231121_163402 (1)(56).jpg>) ![alt text](<001_231121_163402 (1)(57).jpg>)
