# Q1. Copy List with Random Pointer (LeetCode 138) [Medium]

Link--> https://leetcode.com/problems/copy-list-with-random-pointer/

## Question

A linked list of length `n` is given. Each node has an extra `random` pointer, which can point to **any** node in the list, or to `null`.

Make a **deep copy** of the list:

- It should have exactly `n` **brand new** nodes, with the same values.
- `next` and `random` of the new nodes should point to **new** nodes, so that both lists look the same.
- **No pointer** of the new list should point to a node of the original list.
- If `X.random -> Y` in the original list, then `x.random -> y` in the copied list.

Return the head of the copied list. Only the `head` of the original list is given.

Each node below is written as `[val, random_index]`.

### Examples

```text
Input:  [[7,null],[13,0],[11,4],[10,2],[1,0]]
Output: [[7,null],[13,0],[11,4],[10,2],[1,0]]

Input:  [[1,1],[2,1]]
Output: [[1,1],[2,1]]

Input:  [[3,null],[3,0],[3,null]]
Output: [[3,null],[3,0],[3,null]]
```

### Constraints

- `0 <= n <= 1000`
- `-10^4 <= Node.val <= 10^4`
- `random` is `null` or points to a node in the list.

## Explanation

**Deep copy** means: if we change something in the new list, nothing changes in the old list.

![What is a deep copy](svgs/01_deep_copy_idea.svg)

`val` and `next` are easy to copy. The problem is `random`: it can point to a node **ahead**, whose copy is not made yet. So we need a way to answer: **"What is the copy of this old node?"**

| Approach | How we find the copy of a node | Extra space |
|---|---|---|
| 1. HashMap | `map.get(oldNode)` | `O(n)` |
| 2. Insert the copies in between | `oldNode.next` | `O(1)` |

---

## Approach 1: HashMap

1. **Pass 1:** go through the original list. For each node make a new node, join it to the new list, and store `old node -> new node` in the map.
2. **Pass 2:** go through both lists together. `new.random = map.get(old.random)`.

A **dummy** node is used so that we do not have to handle the head separately. If `head` is `null`, both loops do not run and `dummy.next` is `null`, so no base case is needed.

### Code

```java
/*
// Definition for a Node.
class Node {
    int val;
    Node next;
    Node random;

    public Node(int val) {
        this.val = val;
        this.next = null;
        this.random = null;
    }
}
*/

class Solution {
    public Node copyRandomList(Node head) {
        Node curr=head;
        Map<Node,Node>map=new HashMap<>();
        Node dummy=new Node(-1);
        Node tmp=dummy;
        while(curr!=null){
            Node node=new Node(curr.val);
            map.put(curr,node);
            tmp.next=node;
            tmp=tmp.next;
            curr=curr.next;
        }
        curr=head;
        tmp=dummy.next;
        while(curr!=null){
            Node rn=curr.random;
            Node rntmp=map.get(rn);
            tmp.random=rntmp;
            curr=curr.next;
            tmp=tmp.next;
        }
        return dummy.next;
    }
}
```

### Dry Run

![Copy random pointer using HashMap](svgs/02_copy_random_hashmap.svg)

### Complexity

- **Time:** `O(n)`. Two passes, and each map operation is `O(1)` on average.
- **Space:** `O(n)` for the map (the answer list is not counted).

---

## Approach 2: Without extra space

Put each copy **just after** its original node. Then the list itself works like the map:

```text
1 -> 1' -> 2 -> 2' -> 3 -> 3' -> 4 -> 4'

copy of any node  =  node.next
```

1. **Pass 1:** insert the copies in between.
2. **Pass 2:** set `random`. `curr.next` is my copy, and `curr.random.next` is the copy of my random. So:

   ```java
   curr.next.random = curr.random.next;
   ```

   If `curr.random` is `null`, we must handle it separately. The map did this for us in Approach 1, because `map.get(null)` gives `null`.
3. **Pass 3:** separate the two lists. The **original list must also become normal again**. Joining only the copies is not enough.

### Code

```java

/*
// Definition for a Node.
class Node {
    int val;
    Node next;
    Node random;

    public Node(int val) {
        this.val = val;
        this.next = null;
        this.random = null;
    }
}
*/

class Solution {
    public Node copyRandomList(Node head) {
       Node curr=head;
       while(curr!=null)
       {
           Node str=curr.next;
           Node node=new Node(curr.val);
           curr.next=node;
           node.next=str;
           curr=str;
       }
       curr=head;
       while(curr!=null){
          if(curr.random!=null) curr.next.random=curr.random.next;
          else curr.next.random=null;
           curr=curr.next.next;
       }
       Node dummy=new Node(-1);
       Node tmp=dummy;
       curr=head;
       while(curr!=null){
         Node nxt=curr.next;
         tmp.next=nxt;
         curr.next=nxt.next;
         if(curr.next!=null) nxt.next=curr.next.next;
         curr=curr.next;
         tmp=tmp.next;
       }
       return dummy.next;
    }
}
```

### Dry Run

**Pass 1: insert the copies**

![Pass 1](svgs/03_copy_random_pass1_insert.svg)

**Pass 2: set random**

![Pass 2](svgs/04_copy_random_pass2_random.svg)

**Pass 3: separate the lists**

![Pass 3](svgs/05_copy_random_pass3_separate.svg)

### Complexity

- **Time:** `O(n)`. Three passes.
- **Space:** `O(1)` extra (the answer list is not counted).

---

# Q2. All O`one Data Structure (LeetCode 432) [Hard]

Link--> https://leetcode.com/problems/all-oone-data-structure/

## Question

Design a data structure that stores the **count** of strings, and can return the strings with the minimum and maximum counts. Implement the `AllOne` class:

- `AllOne()`: initializes the object.
- `inc(String key)`: increase the count of `key` by `1`. If it does not exist, insert it with count `1`.
- `dec(String key)`: decrease the count of `key` by `1`. If the count becomes `0`, remove it. It is guaranteed that `key` exists.
- `getMaxKey()`: return one of the keys with the maximum count, or `""` if there are no keys.
- `getMinKey()`: return one of the keys with the minimum count, or `""` if there are no keys.

Each function must run in `O(1)` average time.

### Example

```text
AllOne()
inc("hello")
inc("hello")
getMaxKey()   ->  "hello"
getMinKey()   ->  "hello"
inc("leet")
getMaxKey()   ->  "hello"
getMinKey()   ->  "leet"
```

### Constraints

- `1 <= key.length <= 10`
- `key` has only lowercase English letters.
- At most `5 * 10^4` calls will be made in total.

## Explanation

![All O one, the idea](svgs/06_all_one_idea.svg)

### Why not something simpler?

| Structure | `inc` / `dec` | `getMaxKey` / `getMinKey` |
|---|---|---|
| HashMap `key -> count` only | `O(1)` ✅ | `O(n)` ❌ must check every key |
| HashMap + heap | `O(log n)` ❌ | `O(1)` ✅ |
| HashMap + TreeMap `count -> keys` | `O(log n)` ❌ | `O(log n)` ❌ |
| **HashMap + doubly linked list of buckets** | `O(1)` ✅ | `O(1)` ✅ |

### The structure

- **Doubly linked list:** each node is a **bucket**, with a `count` and all the keys having that count. Buckets are sorted by count: the **min** side is near `tail`, the **max** side is near `head`.
- **HashMap:** `key -> its bucket`.

**Why is it `O(1)`?** The count changes only by `1`, so a key always goes to the **neighbour** bucket. If that bucket does not exist, we make it right there. No searching is needed.

**Three rules:**

1. `inc`: move the key to bucket `count + 1`, which is the next one (or make it).
2. `dec`: move the key to bucket `count - 1`, which is the previous one (or make it). If the count becomes `0`, remove the key.
3. If the old bucket becomes **empty**, remove it. Then the first and last buckets always have a key.

**Why `LinkedHashSet` for the keys of a bucket?** We must remove a key from the middle, and also get any one key. In an `ArrayList`, `remove(key)` is `O(n)`. A plain `HashSet` can be slow to give its first key after many removals. `LinkedHashSet` does both in `O(1)`.

## Code (complete)

```java
import java.util.*;

class AllOne {

    private class Node {
        Node prev, next;
        int count;
        LinkedHashSet<String> keys = new LinkedHashSet<>(); // add, remove, first key: O(1)

        Node(int count) {
            this.count = count;
        }
    }

    private HashMap<String, Node> map; // key -> its bucket
    private Node head, tail;           // dummy nodes: tail <-> small counts ... big counts <-> head

    public AllOne() {
        map = new HashMap<>();
        head = new Node(-1);
        tail = new Node(0);            // count 0, so a new key goes to bucket 0 + 1 = 1
        tail.next = head;
        head.prev = tail;
    }

    private void addAfter(Node curr, Node node) {
        Node nextNode = curr.next;
        curr.next = node;
        node.prev = curr;
        node.next = nextNode;
        nextNode.prev = node;
    }

    private void removeIfEmpty(Node node) {
        if (!node.keys.isEmpty()) return;
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    public void inc(String key) {
        Node curr = map.containsKey(key) ? map.get(key) : tail;
        Node nextNode = curr.next;

        if (nextNode == head || nextNode.count != curr.count + 1) {
            nextNode = new Node(curr.count + 1);
            addAfter(curr, nextNode);
        }
        nextNode.keys.add(key);
        map.put(key, nextNode);

        if (curr != tail) {
            curr.keys.remove(key);
            removeIfEmpty(curr);
        }
    }

    public void dec(String key) {
        Node curr = map.get(key);

        if (curr.count == 1) {
            map.remove(key);
        } else {
            Node prevNode = curr.prev;
            if (prevNode == tail || prevNode.count != curr.count - 1) {
                prevNode = new Node(curr.count - 1);
                addAfter(curr.prev, prevNode);
            }
            prevNode.keys.add(key);
            map.put(key, prevNode);
        }

        curr.keys.remove(key);
        removeIfEmpty(curr);
    }

    public String getMaxKey() {
        if (head.prev == tail) return "";
        return head.prev.keys.iterator().next();
    }

    public String getMinKey() {
        if (tail.next == head) return "";
        return tail.next.keys.iterator().next();
    }
}
```

## Dry Run: how the map and the bucket list work together

![All O one dry run](svgs/07_all_one_dry_run.svg)

## Complexity

- **Time:** `O(1)` on average for every function.
- **Space:** `O(n)`, where `n` is the number of different keys.

## First attempt (incomplete)

```java
import java.util.*;

class AllOne {

    private class Node {
        Node prev, next;
        int count = 0;
        List<String> list;

        Node(String key, int count) {
            this.count = count;
            list = new ArrayList<>();
            this.list.add(key);
        }
    }

    private HashMap<String, Node> map;
    private Node head = null, tail = null;

    public AllOne() {
        this.map = new HashMap<>();
    }

    private void addAtHead(Node node) {
        if (this.head == null)
            this.head = this.tail = node;
        else {
            this.head.next = node;
            node.prev = this.head;
            this.head = node;
        }
    }

    private void addAtTail(Node node) {
        if (this.head == null)
            this.head = this.tail = node;
        else {
            node.next = this.tail;
            this.tail.prev = node;
            this.tail = node;
        }
    }

    private void addNext(Node currNode, Node node) {
        if (currNode == this.head)
            addAtHead(node);
        else {
            Node nextNode = currNode.next;
            currNode.next = node;
            node.prev = currNode;

            node.next = nextNode;
            nextNode.prev = node;
        }
    }

    public void inc(String key) {
        if (map.size() == 0) {
            Node node = new Node(key, 1);
            map.put(key, node);
            this.head = this.tail = node;
        } else if (map.containsKey(key)) {
            Node node = map.get(key);
            Node nextNode = node.next;
            if (nextNode == null) {
                Node newNode = new Node(key, node.count + 1);
                addAtHead(node);
                map.put(key, newNode);
            } else if (nextNode.count == node.count + 1) {
                map.put(key, nextNode);
                List<String> list = nextNode.list;
                list.add(key);
            } else {
                Node newNode = new Node(key, node.count + 1);
                addNext(node, newNode);
                map.put(key, newNode);
            }

            List<String> list = node.list;
            list.remove(key);
        } else {
            if (this.tail.count == 1) {
                map.put(key, this.tail);
                List<String> list = this.tail.list;
                list.add(key);
            } else {
                Node newNode = new Node(key, 1);
                addAtTail(newNode);
                map.put(key, newNode);
            }
        }
    }

    public void dec(String key) {

    }

    public String getMinKey() {
        if (this.tail == null)
            return "";
        List<String> list = this.tail.list;
        return list.get(list.size() - 1);
    }

    public String getMaxKey() {
        if (this.head == null)
            return "";
        List<String> list = this.head.list;
        return list.get(0);
    }
}

/**
 * Your AllOne object will be instantiated and called as such:
 * AllOne obj = new AllOne();
 * obj.inc(key);
 * obj.dec(key);
 * String param_3 = obj.getMaxKey();
 * String param_4 = obj.getMinKey();
 */
```

**What was wrong or missing in it:**

1. `dec()` was empty.
2. In `inc()`, `addAtHead(node)` adds the **old** node again, so it points to itself. It should be `addAtHead(newNode)`.
3. When a node's list becomes empty, the node is **not removed**. Then `getMinKey()` and `getMaxKey()` fail on an empty list.
4. `list.remove(key)` on an `ArrayList` is `O(n)`, but the question needs `O(1)`.
