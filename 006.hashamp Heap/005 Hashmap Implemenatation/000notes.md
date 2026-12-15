# HashMap Implementation

1. How a HashMap works: hash function, collisions, load factor
2. Chaining and open addressing (linear, quadratic, double hashing)
3. HashMap from scratch: three versions
4. LC 706 Design HashMap
5. What interviewers ask about the internals
6. Refresher: heap and heapSort

| Operation | Average | Worst case |
|---|---|---|
| insert, search, delete | `O(1)` | `O(n)`, when all keys are in one bucket |

---

# Part 1. How a HashMap works

## Direct Access Table (DAT)

**Problem:** count the frequency of the elements in `0, 1, 8, 4, 6, 8, 9, 1, 1, 0, 1`.

If the range of the values is **small and known**, a plain array is enough. The value itself is the index. This is called a Direct Access Table. It is used, for example, in Count Sort.

```java
int[] arr = {0, 1, 8, 4, 6, 8, 9, 1, 1, 0, 1};
int[] freq = new int[10];            // the values are 0 to 9
for (int el : arr) {
    freq[el]++;                      // the value itself is the index
}
```

![Direct Access Table: the value is the index](svgs/hi_dat.svg)

- **Time:** `O(n)`. **Space:** `O(range)`.

## The hash function

A DAT does not work for words or very large numbers. So the key goes through a **hash function**, which returns an array index:

`key → hash function → index → place in the array`

The same key always gives the same index. So `get` can calculate the index and go there directly, without searching.

![How a HashMap works inside](svgs/hi_flow.svg)

## Collisions and chaining

A **collision** happens when two different keys get the same index, for example `h("A") = 3` and `h("G") = 3`. A better hash function spreads the keys more evenly, but collisions can never be avoided completely.

**Technique 1: chaining.** Every place of the array holds a **linked list**. All keys with the same index go into the same list. A search looks only through this one list.

Chaining is the technique that is usually expected in interviews, because it is easy to implement.

![Collision and chaining](svgs/hi_chain.svg)

## The load factor

`λ = n / N` = number of elements / number of buckets

- `λ` is the **average length of a list**. So `put`, `get`, `remove` and `containsKey` take `O(λ)`.
- If `λ` becomes larger than a limit `k`, the number of buckets is **doubled**. This is called **rehashing**. The HashMap of Java uses the limit 0.75.
- So `λ <= k`, a constant, and `O(λ) = O(1)`.

![The load factor](svgs/hi_load.svg)

> **Java 8 and later:** a list with 8 or more nodes is changed into a red-black tree, if the table has at least 64 buckets. Then the search in this bucket is `O(log n)`.

---

# Part 2. Open addressing

**Technique 2: open addressing.** There are no lists. All elements are stored in the array itself. After a collision, another empty place is searched. So there can never be more elements than places.

`i` is the number of the collision (1st collision: `i = 1`, and so on):

| Method | Index |
|---|---|
| Linear probing | `(h(k) + i) % size` |
| Quadratic probing | `(h(k) + c1 * i + c2 * i^2) % size` |
| Double hashing | `(h(k) + i * h2(k)) % size` |

## Linear probing

After a collision, try the next index: +1, +1, +1, … Example with `h(x) = x % 10` and the elements `11, 21, 44, 31, 22, 45, 43`:

![Open addressing with linear probing](svgs/hi_linear.svg)

### The problem: primary clustering

Filled places next to each other form a **cluster**. Every key that hashes into the cluster slides to its end. So the place behind a large cluster is filled with a higher probability, and the cluster grows faster and faster, like a snowball.

Example: the indexes 1, 2, 3, 6, 7 are filled.

| Next element lands at | Hash values | Probability |
|---|---|---|
| 4 | 1, 2, 3, 4 | 40% |
| 8 | 6, 7, 8 | 30% |
| 0, 5, 9 | only their own | 10% each |

![The problem of linear probing: clustering](svgs/hi_cluster.svg)

### Search and delete: the tombstone

- **Search:** start at the hash index and go on until the key is found or an **empty** place is reached.
- **Delete:** the place must not become empty, because then a later search stops too early. Put a **marker** (tombstone) there. A search continues when it sees a marker.

![Deleting in open addressing: the tombstone](svgs/hi_tomb.svg)

**Time:** `O(1)` on average if the load factor is low. In the worst case `O(n)`, when there is one giant cluster.

## Quadratic probing

The jumps become larger: 1, 4, 9, 16, … So no long cluster grows around one place.

**Careful:** quadratic probing does not always reach every place. It can fail to find a free place although there is one. With a prime number as table size and a load factor of at most 0.5, a free place is always found.

![Quadratic probing](svgs/hi_quad.svg)

## Secondary clustering and double hashing

**Problem of quadratic probing:** two keys with the same start index follow exactly the same places. They fight for the same places all the time. This is **secondary clustering**. The reason is that the jump depends only on `i`, not on the key.

**Solution: double hashing.** The size of the jump comes from a second hash function `h2(k)`. Two keys with the same start index usually get different jumps, so their ways separate.

**Rules for `h2`:**
- It must **never be 0**, otherwise the key stays at the same place.
- It should reach every place of the table. This is the case when the table size is a prime number.
- A common choice is `h2(k) = 1 + (k % (size - 1))`.

![Secondary clustering and double hashing](svgs/hi_double.svg)

**Triple hashing** is possible, but it needs more time and is more complex. Double hashing is normally enough.

---

# Part 3. HashMap from scratch

A HashMap is an **array of linked lists**. The places of the array are called **buckets**.

| Function | What it does | Time |
|---|---|---|
| `put(key, value)` | updates the value if the key is there, otherwise adds it | `O(λ)` |
| `get(key)` | returns the value, or `null` | `O(λ)` |
| `containsKey(key)` | `true` or `false` | `O(λ)` |
| `remove(key)` | removes the pair and returns its value, or `null` | `O(λ)` |
| `size()` | number of elements | `O(1)` |
| `keyset()` | all keys in an ArrayList | `O(n + N)` |

## Version 1 — with an index inside the bucket

This is the recommended version.

### Java code

```java
import java.util.*;

class HashMap<K, V> {
    private class HMNode {
        K key;
        V value;

        HMNode(K key, V value) {
            this.key = key;
            this.value = value;
        }
    }

    private int size;                        // n
    private LinkedList<HMNode>[] buckets;    // N = buckets.length

    public HashMap() {
        initbuckets(4);
        size = 0;
    }

    private void initbuckets(int N) {
        buckets = new LinkedList[N];
        for (int bi = 0; bi < buckets.length; bi++) {
            buckets[bi] = new LinkedList<>();
        }
    }

    private int hashfn(K key) {
        int hc = key.hashCode();
        return Math.abs(hc) % buckets.length;
    }

    private int getIndexWithinBucket(K key, int bi) {
        int di = 0;
        for (HMNode node : buckets[bi]) {
            if (node.key.equals(key)) {
                return di;
            }
            di++;
        }

        return -1;
    }

    public void put(K key, V value) throws Exception {
        int bi = hashfn(key);
        int di = getIndexWithinBucket(key, bi);

        if (di != -1) {
            HMNode node = buckets[bi].get(di);
            node.value = value;
        } else {
            HMNode node = new HMNode(key, value);
            buckets[bi].add(node);
            size++;
        }

        double lambda = size * 1.0 / buckets.length;
        if (lambda > 2.0) {
            rehash();
        }
    }

    public V get(K key) throws Exception {
        int bi = hashfn(key);
        int di = getIndexWithinBucket(key, bi);

        if (di != -1) {
            HMNode node = buckets[bi].get(di);
            return node.value;
        } else {
            return null;
        }
    }

    public boolean containsKey(K key) {
        int bi = hashfn(key);
        int di = getIndexWithinBucket(key, bi);

        if (di != -1) {
            return true;
        } else {
            return false;
        }
    }

    public V remove(K key) throws Exception {
        int bi = hashfn(key);
        int di = getIndexWithinBucket(key, bi);

        if (di != -1) {
            HMNode node = buckets[bi].remove(di);
            size--;
            return node.value;
        } else {
            return null;
        }
    }

    public int size() {
        return size;
    }

    public ArrayList<K> keyset() throws Exception {
        ArrayList<K> keys = new ArrayList<>();
        for (int i = 0; i < buckets.length; i++) {
            for (HMNode node : buckets[i]) {
                keys.add(node.key);
            }
        }
        return keys;
    }

    private void rehash() throws Exception {
        LinkedList<HMNode>[] oba = buckets;   // oba → old bucket array

        initbuckets(oba.length * 2);
        size = 0;

        for (int i = 0; i < oba.length; i++) {
            for (HMNode node : oba[i]) {
                put(node.key, node.value);
            }
        }
    }

    public void display() {
        System.out.println("Display Begins");
        for (int bi = 0; bi < buckets.length; bi++) {
            System.out.print("Bucket" + bi + " ");
            for (HMNode node : buckets[bi]) {
                System.out.print(node.key + "@" + node.value + " ");
            }
            System.out.println(".");
        }
        System.out.println("Display Ends");
    }
}
```

### The logic

**`hashfn`: from the key to the bucket index.**
- `hashCode()` returns any `int`, also a negative one.
- `Math.abs` removes the minus sign, and `% buckets.length` makes an index from 0 to N − 1.

> **A rare trap:** `Math.abs(Integer.MIN_VALUE)` is still negative. With 4, 8, 16, … buckets the result of `%` is 0, so version 1 works. With 10 buckets (versions 2 and 3) the index is −8, and the program stops with an `ArrayIndexOutOfBoundsException`. Always safe: `(hc & 0x7fffffff) % buckets.length`.

![hashfn: from the key to the bucket](svgs/mp_hash.svg)

**`put`:**
1. `bi` = bucket index, from the hash function.
2. `di` = data index, the position of the key inside this list, or −1.
3. `di != -1`: update the value. Otherwise add a new node and do `size++`.
4. If `λ = size / buckets.length` is larger than 2.0, call `rehash()`.

![put: find the bucket, then update or add](svgs/mp_put.svg)

**`rehash`:** keep the old array, create one with double the size, and `put` every old node again. The keys get new indexes, because now the remainder is calculated with the new length. With double the buckets, a key from bucket `i` goes to `i` or to `i + old length`.

![rehash: double the buckets and put everything again](svgs/mp_rehash.svg)

**`get`, `containsKey`, `remove`:** find `bi` and `di` in the same way. Only one bucket is searched.

![get, containsKey, remove, keyset](svgs/mp_get.svg)

### Time and space complexity

- **Time:** `O(λ) = O(1)` on average, because rehashing keeps `λ <= 2`.
- **Rehashing** costs `O(n)`, but it happens only when the number of elements has doubled. So it adds only `O(1)` per `put` on average, like the doubling of an ArrayList.
- **Space:** `O(n + N)`

![HashMap edge cases](svgs/mpedge_cases.svg)

### A main program to try it

```java
import java.io.*;

public class Main {
    public static void main(String[] args) throws Exception {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        HashMap<String, Integer> map = new HashMap();

        String str = br.readLine();
        while (str.equals("quit") == false) {
            if (str.startsWith("put")) {
                String[] parts = str.split(" ");
                String key = parts[1];
                Integer val = Integer.parseInt(parts[2]);
                map.put(key, val);
            } else if (str.startsWith("get")) {
                String[] parts = str.split(" ");
                String key = parts[1];
                System.out.println(map.get(key));
            } else if (str.startsWith("containsKey")) {
                String[] parts = str.split(" ");
                String key = parts[1];
                System.out.println(map.containsKey(key));
            } else if (str.startsWith("remove")) {
                String[] parts = str.split(" ");
                String key = parts[1];
                System.out.println(map.remove(key));
            } else if (str.startsWith("size")) {
                System.out.println(map.size());
            } else if (str.startsWith("keyset")) {
                System.out.println(map.keyset());
            } else if (str.startsWith("display")) {
                map.display();
            }
            str = br.readLine();
        }
    }
}
```

---

## Version 2 — Integer keys, with rotation

### Java code

```java
import java.util.LinkedList;
import java.util.ArrayList;

public class HashMap {
    // Data Members===========================================

    private class Node {
        Integer key = null;
        Integer value = null;

        Node(Integer key, Integer value) {
            this.key = key;
            this.value = value;
        }
    }

    private LinkedList<Node>[] Buckets;
    private int totalNoOfNodes = 0;
    private int bucketLen = 0;

    // Constructor=============================================

    private void intilize(int size) {
        bucketLen = size;
        Buckets = new LinkedList[size];
        for (int i = 0; i < size; i++)
            Buckets[i] = new LinkedList<>();

        totalNoOfNodes = 0;
    }

    public HashMap() {
        intilize(10);
    }

    // Basic Functions==========================================

    public int size() {
        return this.totalNoOfNodes;
    }

    public boolean isEmpty() {
        return this.totalNoOfNodes == 0;
    }

    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder();
        sb.append("{");
        int tempSize = this.totalNoOfNodes;
        for (int i = 0; i < this.bucketLen; i++) {
            LinkedList<Node> group = this.Buckets[i];
            int size = group.size();
            while (size-- > 0) {
                // Instead:
                // Node node = group.getFirst();
                Node node = group.removeFirst();
                sb.append(node.key + "=" + node.value);
                group.addLast(node);

                if (--tempSize != 0)
                    sb.append(",");
            }
        }
        sb.append("}");
        return sb.toString();
    }

    private LinkedList<Node> getGroup(Integer key) {   // returns LL that has particular key
        int hc = getHashCode(key);
        return Buckets[hc];
    }

    private int getHashCode(Integer key) {
        return Math.abs(key.hashCode()) % bucketLen;
    }

    public ArrayList<Integer> keySet() {
        ArrayList<Integer> ans = new ArrayList<>();
        for (int i = 0; i < this.bucketLen; i++) {
            LinkedList<Node> group = this.Buckets[i];
            int size = group.size();
            while (size-- > 0) {
                Node node = group.removeFirst();
                ans.add(node.key);
                group.addLast(node);
            }
        }
        return ans;
    }

    // Put key if absent & value is default value
    public void put(Integer key, Integer value) {
        boolean res = containsKey(key);
        LinkedList<Node> group = getGroup(key);

        if (res) {
            group.getFirst().value = value;   // update
        } else {
            Node node = new Node(key, value);  // insert
            group.addLast(node);
            this.totalNoOfNodes++;

            double lambda = group.size() / (1.0 * this.bucketLen);
            if (lambda > 0.4)
                rehash();
        }
    }

    public void putIfAbsent(Integer key, Integer defaultValue) {
        boolean res = containsKey(key);
        LinkedList<Node> group = getGroup(key);
        if (!res) {
            Node node = new Node(key, defaultValue);
            group.addLast(node);
            this.totalNoOfNodes++;
        }
    }

    // Simple
    public Integer get(Integer key) {
        boolean res = containsKey(key);
        LinkedList<Node> group = getGroup(key);
        return res ? group.getFirst().value : null;
    }

    public Integer getOrDefault(Integer key, Integer defaultValue) {
        Integer val = get(key);
        return val != null ? val : defaultValue;
    }

    public boolean containsKey(Integer key) {
        LinkedList<Node> group = getGroup(key);
        int gs = group.size();
        boolean res = false;
        while (gs-- > 0) {
            if (group.getFirst().key.equals(key)) {
                res = true;
                break;
            }

            group.addLast(group.removeFirst());
        }

        return res;
    }

    public Integer remove(Integer key) {
        boolean res = containsKey(key);
        LinkedList<Node> group = getGroup(key);

        if (res) {
            this.totalNoOfNodes--;
            return group.removeFirst().key;
        }
        return null;
    }

    private void rehash() {
        LinkedList<Node>[] temp = this.Buckets;
        intilize((int) (this.bucketLen * 2));    // 1 <= ...

        for (int i = 0; i < temp.length; i++) {
            LinkedList<Node> group = temp[i];
            int size = group.size();
            while (size-- > 0) {
                Node node = group.removeFirst();
                put(node.key, node.value);
            }
        }
    }
}
```

### The logic

This version has no index inside the bucket. `containsKey` **rotates** the list: it moves the first node to the end until the key is at the front. Then `put`, `get` and `remove` simply use the first node.

![Versions 2 and 3: the rotation trick](svgs/mp_rotate.svg)

> **Problems found by testing:**
> 1. **`remove` returns the key, not the value.** It should be `return group.removeFirst().value;`. With this change all tests pass.
> 2. **Wrong load factor.** `group.size() / bucketLen` uses the length of **one** list, not the number of all elements. The answers are correct, but the lists become long: 391 nodes on average for 1 000 000 keys (version 1: 1.9). Correct: `this.totalNoOfNodes / (1.0 * this.bucketLen) > 0.75`.
> 3. `putIfAbsent` never calls `rehash`.
> 4. The key `Integer.MIN_VALUE` causes an exception (see `hashfn` above).

![A wrong load factor makes the map slow](svgs/mp_lambda.svg)

### Client

```java
public class client {
    public static void test() {
        HashMap map = new HashMap();
        map.put(100, 1);
        map.put(200, 3);
        map.put(300, 7);
        map.put(400, 18);
        map.remove(400);
        map.put(200, 30);

        System.out.println(map.keySet());
    }

    public static void main(String[] args) {
        test();
    }
}
```

Output: `[200, 300, 100]`. The order comes from the rotation.

---

## Version 3 — generic, with rotation

The same logic as version 2, but for any key and value type.

### Java code

```java
import java.util.ArrayList;
import java.util.LinkedList;

public class HashMap<K, V> {

    private class Node {
        K key = null;
        V value = null;

        Node(K key, V value) {
            this.key = key;
            this.value = value;
        }

        @Override
        public String toString() {
            return key + "=" + value;
        }
    }

    private LinkedList<Node>[] buckets;
    private int NoOFElements = 0;
    private int maxSizeOfBucket = 0;

    private void intialize(int size) {
        buckets = new LinkedList[size];
        for (int i = 0; i < size; i++) {
            buckets[i] = new LinkedList<>();
        }

        this.maxSizeOfBucket = size;
        this.NoOFElements = 0;
    }

    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder();
        sb.append("[");
        int sizeOfMap = this.NoOFElements;
        for (int i = 0; i < this.maxSizeOfBucket; i++) {
            LinkedList<Node> group = this.buckets[i];
            int size = group.size();
            while (size-- > 0) {
                sb.append(group.getFirst());
                if (sizeOfMap > 1)
                    sb.append(",");

                group.addLast(group.removeFirst());
                sizeOfMap--;
            }
        }

        sb.append("]");

        return sb.toString();
    }

    public HashMap() {
        intialize(10);
    }

    public Integer size() {
        return this.NoOFElements;
    }

    public boolean isEmpty() {
        return this.size() == 0;
    }

    private void rehash() {
        LinkedList<Node>[] temp = this.buckets;
        intialize(2 * this.maxSizeOfBucket);
        for (int i = 0; i < temp.length; i++) {
            LinkedList<Node> group = temp[i];
            int size = group.size();
            while (size-- > 0) {
                Node node = group.removeFirst();
                put(node.key, node.value);
            }
        }
    }

    public void put(K key, V value) {
        LinkedList<Node> group = group(key);
        boolean res = containsKey(key);
        if (res) {
            group.getFirst().value = value;
        } else {
            Node node = new Node(key, value);
            group.addLast(node);
            this.NoOFElements++;

            double lambda = (0.4 * this.maxSizeOfBucket);
            if (group.size() >= lambda)
                rehash();
        }
    }

    // if you found return value if not return null.
    public V get(K key) {
        LinkedList<Node> group = group(key);
        boolean res = containsKey(key);
        if (res)
            return group.getFirst().value;

        return null;
    }

    public V remove(K key) {
        LinkedList<Node> group = group(key);
        boolean res = containsKey(key);
        if (res) {
            this.NoOFElements--;
            return group.removeFirst().value;
        }
        return null;
    }

    public boolean containsKey(K key) {
        LinkedList<Node> group = group(key);
        int size = group.size();
        while (size-- > 0) {
            if (group.getFirst().key == key)
                return true;
            group.addLast(group.removeFirst());
        }
        return false;
    }

    private void allkeysOfGroup(LinkedList<Node> group, ArrayList<K> ans) {
        int size = group.size();
        while (size-- > 0) {
            ans.add(group.getFirst().key);
            group.addLast(group.removeFirst());
        }
    }

    public ArrayList<K> keySet() {
        ArrayList<K> ans = new ArrayList<>();
        for (int i = 0; i < this.maxSizeOfBucket; i++) {
            allkeysOfGroup(this.buckets[i], ans);
        }

        return ans;
    }

    public V getOrDefault(K key, V defaultValue) {
        V value = get(key);
        if (value == null)
            return defaultValue;
        return value;
    }

    public void putIfAbsent(K key, V value) {
        LinkedList<Node> group = group(key);
        boolean res = containsKey(key);
        if (!res)
            put(key, value);
    }

    private LinkedList<Node> group(K key) {
        int groupNo = groupNo(key);
        return this.buckets[groupNo];
    }

    private Integer groupNo(K key) {
        Integer hc = Math.abs(key.hashCode());
        return hc % maxSizeOfBucket;
    }

}
```

> **Problems found by testing:**
> 1. **`containsKey` compares the keys with `==`.** It must be `group.getFirst().key.equals(key)`. With `==`, Strings and large Integers are often **not found**, and the same key is added twice. With `equals`, all tests pass.
> 2. The load factor is wrong in the same way as in version 2. Correct: `if (this.NoOFElements > 0.75 * this.maxSizeOfBucket) rehash();`
> 3. A key with the hash code `Integer.MIN_VALUE` causes an exception.

![== or equals](svgs/mp_equals.svg)

### Client — all positions of every character

```java
import java.util.Scanner;
import java.util.ArrayList;

public class client {
    public static Scanner scn = new Scanner(System.in);

    public static void main(String[] args) {
        HashMap<Character, ArrayList<Integer>> map = new HashMap<>();
        String str = "asdasasaaasskacbasmcbasmcasbcjhcbsahcjhcsvhcsHVcsvhjcks";
        for (int i = 0; i < str.length(); i++) {
            char ch = str.charAt(i);
            map.putIfAbsent(ch, new ArrayList<>());
            map.get(ch).add(i);
        }

        for(Character ch : map.keySet()){
            System.out.println(ch + " -> " + map.get(ch));
        }

    }
}
```

It works with `==` only because Java reuses the `Character` objects for normal letters.

---

# Part 4. LC 706 — Design HashMap (Easy)

### Problem description

Design a HashMap without using any built-in hash table libraries. Implement the `MyHashMap` class:

- `MyHashMap()` initializes the object with an empty map.
- `void put(int key, int value)` inserts a `(key, value)` pair. If the `key` already exists, update its `value`.
- `int get(int key)` returns the `value` of the `key`, or `-1` if the map does not contain the `key`.
- `void remove(key)` removes the `key` and its `value` if the map contains the `key`.

### Constraints

- `0 <= key, value <= 10^6`
- At most `10^4` calls will be made to `put`, `get` and `remove`.

### Example 1

```
Input
["MyHashMap", "put", "put", "get", "get", "put", "get", "remove", "get"]
[[], [1, 1], [2, 2], [1], [3], [2, 1], [2], [2], [2]]
Output
[null, null, null, 1, -1, null, 1, null, -1]
```

### Java code

```java
class MyHashMap {
    private int size;
    private LinkedList<HMNode>[] bucket;
    private class HMNode{
        int key;
        int val;
        HMNode(int key,int val){
            this.key=key;
            this.val=val;
        }
    }

    private void initBucket(int k){
        bucket=new LinkedList[k];
        for(int i=0;i<k;i++){
            bucket[i]=new LinkedList<>();
        }
    }
    public MyHashMap() {
        size=0;
        initBucket(4);
    }
    private int getWithInLL(int key,int i){
        int res=0;
        for(HMNode node:bucket[i]){
            if(node.key==key) return res;
            res++;
        }
        return -1;
    }
    private void rehash(){
        LinkedList<HMNode>[] oldBucket=bucket;
        initBucket(oldBucket.length*2);
        this.size=0;
        for(int i=0;i<oldBucket.length;i++){
            for(var node:oldBucket[i]){
                put(node.key,node.val);
            }
        }
    }
    public void put(int key, int value) {
        int idx=key%bucket.length;
        int llidx=getWithInLL(key,idx);
        if(llidx!=-1){
            bucket[idx].get(llidx).val=value;
        }else{
            bucket[idx].add(new HMNode(key,value));
            size++;
        }
        double lambda=size*1.0/bucket.length;
        if(lambda>2.0) rehash();
    }
    
    public int get(int key) {
        int idx=key%bucket.length;
        int llidx=getWithInLL(key,idx);
        if(llidx!=-1){
            return bucket[idx].get(llidx).val;
        }else{
           return -1;
        }
    }
    
    public void remove(int key) {
        int idx=key%bucket.length;
        int llidx=getWithInLL(key,idx);
        if(llidx!=-1){
            bucket[idx].remove(llidx);
            size--;
        }
    }
}
```

### The logic

The same idea as version 1. Two things are simpler:
- The keys are never negative, so the index is just `key % bucket.length`.
- The keys are `int`, so `==` is correct here.

### Dry run — Example 1

![LC 706 Design HashMap: Example 1](svgs/ld_dry.svg)

### Dry run — collisions and a rehash

![LC 706 dry run: collisions and a rehash](svgs/ld_dry2.svg)

### Time and space complexity

- **Time:** `O(1)` on average for every operation.
- **Space:** `O(n + N)`

![LC 706 edge cases](svgs/ldedge_cases.svg)

---

# Part 5. Questions about the internals

### 1. Security: hash flooding

An attacker sends many keys with the same hash value. All of them land in one bucket, and every operation becomes `O(n)`.

**Solutions:** a random seed in the hash function, or a balanced tree instead of a long list.

![Security: hash flooding](svgs/in_flood.svg)

### 2. Hardware: cache lines

Linear probing is often **faster** than chaining on modern CPUs. The CPU loads memory in blocks (cache lines). With linear probing, the next place is usually in the same block. With chaining, every node can be somewhere else in the memory.

So linear probing is used in practice, but with a low load factor, so that the clusters stay small.

![Hardware: cache lines](svgs/in_cache.svg)

### 3. Real time: incremental rehashing

Moving 1 000 000 elements at once makes a single `put` very slow.

**Solution:** keep both tables for some time, and move only a few elements during each `put` and `get`.

![Real time: incremental rehashing](svgs/in_incr.svg)

---

# Part 6. Refresher: heap and heapSort

## Heap

### Java code

```java
import java.util.ArrayList;

public class heap {
    // Data Members===========================================

    private ArrayList<Integer> arr;
    private int noOfEle = 0;
    private boolean isMaxHeap = true;

    // Constructors============================================

    private void intialize(boolean isMaxHeap) {
        this.arr = new ArrayList<>();
        this.noOfEle = 0;
        this.isMaxHeap = isMaxHeap;
    }

    public heap(boolean isMaxHeap) {
        intialize(isMaxHeap);
    }

    public heap() {
        this(true);
    }

    // Creating heap from Array, O(n)
    public heap(int[] data, boolean isMaxHeap) {
        this(isMaxHeap);

        for (int ele : data)
            this.arr.add(ele);

        this.noOfEle = this.arr.size();

        for (int i = this.noOfEle - 1; i >= 0; i--) { // NlogN -> N
            downHeapify(i);
        }
    }

    // exceptions.==============================================

    private void UnderFlowPointerException() throws Exception {
        if (this.noOfEle == 0)
            throw new Exception("HeapUnderFlowException");
    }

    // Basics Functions.=========================================

    public int size() {
        return this.noOfEle;
    }

    public boolean isEmpty() {
        return this.noOfEle == 0;
    }

    public int compareTo(int t, int o) {
        if (isMaxHeap) {
            return this.arr.get(t) - this.arr.get(o);
        } else {
            return this.arr.get(o) - this.arr.get(t);
        }
    }

    private void swap(int i, int j) {
        int e1 = this.arr.get(i);
        int e2 = this.arr.get(j);

        this.arr.set(i, e2);
        this.arr.set(j, e1);
    }

    // O(LogN)
    private void downHeapify(int pi) {
        int maxIdx = pi, lci = 2 * pi + 1, rci = 2 * pi + 2;
        if (lci < this.noOfEle && compareTo(lci, maxIdx) > 0)
            maxIdx = lci;
        if (rci < this.noOfEle && compareTo(rci, maxIdx) > 0)
            maxIdx = rci;

        if (maxIdx != pi) {
            swap(pi, maxIdx);
            downHeapify(maxIdx);
        }
    }

    // O(LogN)
    private void upheapify(int ci) {
        int pi = (ci - 1) / 2;
        if (compareTo(ci, pi) > 0) {
            swap(ci, pi);
            upheapify(pi);
        }
    }

    // O(1)
    public int peek() throws Exception {
        UnderFlowPointerException();
        return this.arr.get(0);
    }

    // O(LogN)
    public int remove() throws Exception {
        UnderFlowPointerException();

        int rEle = this.arr.get(0);
        swap(0, this.noOfEle - 1);
        this.arr.remove(this.noOfEle - 1);

        this.noOfEle--;
        downHeapify(0);

        return rEle;
    }

    // O(LogN)
    public void add(int data) {
        this.arr.add(data);
        this.noOfEle++;
        upheapify(this.noOfEle - 1);
    }
}
```

### The logic

- The heap is stored in an ArrayList. Parent of `i`: `(i - 1) / 2`. Children of `i`: `2i + 1` and `2i + 2`.
- `add`: put the element at the end, then `upheapify`: swap with the parent as long as it has a higher priority.
- `remove`: swap the first and the last element, remove the last one, then `downHeapify` from the top.

![Heap: add and upheapify](svgs/hq_add.svg)

![Heap: remove and downHeapify](svgs/hq_remove.svg)

### Time and space complexity

| Function | Time |
|---|---|
| `peek`, `size`, `isEmpty` | `O(1)` |
| `add`, `remove` | `O(log n)` |
| build from an array | `O(n)` |

- **Space:** `O(n)`

> **Very large numbers:** `compareTo` subtracts two values. This can overflow. For example, after adding `Integer.MIN_VALUE` and `5`, the max heap returns the wrong top element. `Integer.compare(a, b)` is always safe.

## heapSort

### Java code

```java
public class heapSort {

    public static int compareTo(int[] arr, int t, int o, boolean isIncreasing) {
        if (isIncreasing) {
            return arr[t] - arr[o];
        } else {
            return arr[o] - arr[t];
        }
    }

    public static void downHeapify(int[] arr, int pi, int lidx, boolean isIncreasing) {
        int maxIdx = pi, lci = 2 * pi + 1, rci = 2 * pi + 2;
        if (lci <= lidx && compareTo(arr, lci, maxIdx, isIncreasing) > 0)
            maxIdx = lci;
        if (rci <= lidx && compareTo(arr, rci, maxIdx, isIncreasing) > 0)
            maxIdx = rci;

        if (pi != maxIdx) {
            int temp = arr[pi];
            arr[pi] = arr[maxIdx];
            arr[maxIdx] = temp;
            downHeapify(arr, maxIdx, lidx, isIncreasing);
        }
    }

    public static void heapSort(int[] arr, boolean isIncreasing) {
        int n = arr.length, lidx = n - 1;
        for (int i = lidx; i >= 0; i--) {
            downHeapify(arr, i, lidx, isIncreasing);
        }

        while (lidx >= 0) {
            int temp = arr[lidx];
            arr[lidx] = arr[0];
            arr[0] = temp;
            downHeapify(arr, 0, --lidx, isIncreasing);
        }
    }
}
```

### The logic

- `isIncreasing = true` uses `arr[t] - arr[o]`, a max heap, and sorts in increasing order.
- `isIncreasing = false` uses `arr[o] - arr[t]`, a min heap, and sorts in decreasing order.
- (`t` = this, `o` = other.)

1. Build the heap.
2. Swap the first element with the last one of the heap. It is now in its final place.
3. Make the heap smaller by one, repair it with `downHeapify`, and repeat.

### Dry run

![heapSort dry run](svgs/hq_sort.svg)

### Time and space complexity

- **Time:** `O(n log n)`
- **Space:** `O(log n)` for the recursion of `downHeapify`. No second array is needed.
