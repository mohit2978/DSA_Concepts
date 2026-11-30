# Q1. LRU Cache (LeetCode 146) [Medium]

Link--> https://leetcode.com/problems/lru-cache/

## Question

Design a data structure that follows the rules of a **Least Recently Used (LRU) cache**. Implement the `LRUCache` class:

- `LRUCache(int capacity)`: make the cache with a positive size `capacity`.
- `int get(int key)`: return the value of `key` if it exists, otherwise return `-1`.
- `void put(int key, int value)`: update the value if `key` exists. Otherwise add the pair. If the number of keys becomes more than `capacity`, remove (evict) the **least recently used** key.

`get` and `put` must each run in `O(1)` average time.

### Example

```text
LRUCache(2)
put(1, 10)
put(2, 20)
get(1)       ->  10
put(3, 30)   ->  removes key 2
get(2)       ->  -1
put(4, 40)   ->  removes key 1
get(1)       ->  -1
get(3)       ->  30
get(4)       ->  40
```

### Constraints

- `1 <= capacity <= 3000`
- `0 <= key <= 10^4`
- `0 <= value <= 10^5`
- At most `2 * 10^5` calls will be made to `get` and `put`.

## Explanation

### What is LRU Cache?

**LRU = Least Recently Used**

When cache is full and you need to add something new, evict the item that was **used least recently** — the one sitting idle the longest.

> Think of it like your browser tabs. When RAM is full, the browser kills the tab you haven't touched in the longest time.

![LRU cache, the idea](svgs/01_lru_idea.svg)

---

### The Core Operations (both must be O(1))

```
get(key)        → return value if exists, else -1
                  mark this key as "recently used"

put(key, value) → insert or update key
                  if cache full → evict least recently used first
```

---

### Why This Data Structure?

We need **two things simultaneously**:

```
1. O(1) lookup by key          → HashMap
2. O(1) track usage order      → Doubly Linked List
                                  (move to front = recently used)
                                  (tail = least recently used)
```

Neither alone works. Together they do:

![Why HashMap and doubly linked list](svgs/02_lru_structure.svg)



---

### What must the cache do in O(1)?

| Job | Needed in | Simple meaning |
|---|---|---|
| **Find** a key | `get`, `put` | Is this key present? What is its value? |
| **Mark** it as recently used | `get`, `put` | Move it to the front |
| **Add** a new key | `put` | Place it at the front |
| **Evict** the LRU key | `put`, when full | Remove the key at the back |

All four jobs must be `O(1)`. This one rule decides which data structures we use.

---

### Why is one data structure not enough?

| Structure | Find a key | Mark as recent | Evict LRU | What goes wrong? |
|---|---|---|---|---|
| **HashMap** only | `O(1)` ✅ | `O(n)` ❌ | `O(n)` ❌ | It does not remember the order of use. With a "last used" time for each key, marking becomes `O(1)`, but finding the oldest is still `O(n)` |
| **Array** (recent first) | `O(n)` ❌ | `O(n)` ❌ | `O(1)` ✅ | Finding needs a scan, and moving to the front shifts elements |
| **Doubly linked list** only | `O(n)` ❌ | `O(n)` ❌ | `O(1)` ✅ | Moving a node is `O(1)`, but we must walk to **find** it first |
| **Queue** | `O(n)` ❌ | `O(n)` ❌ | `O(1)` ✅ | It remembers the order, but cannot remove from the middle in `O(1)` |
| **Stack** | `O(n)` ❌ | `O(n)` ❌ | `O(n)` ❌ | The oldest element is at the bottom |
| **HashMap + doubly linked list** | `O(1)` ✅ | `O(1)` ✅ | `O(1)` ✅ | Nothing, all jobs are `O(1)` |

The problem needs **two things together**:

1. **Find a key fast.** The HashMap does this.
2. **Keep the order of use, and change it fast.** The doubly linked list does this.

---

### What does the HashMap store?

It stores `key -> address of its node`, **not** `key -> value`.

```text
HashMap                  Doubly linked list

key 1  ----------------> Node(key = 1, value = 10)
key 2  ----------------> Node(key = 2, value = 20)
```

**Why the address?** If it stored only the value, we could answer `get(1)`, but to move node `1` to the front we would have to search for it in the list, which is `O(n)`. With the address, we reach the node **directly**, read its value and move it.

---

### Why a linked list, and why doubly?

**Why a linked list?** It keeps the order of use, and moving a node changes only a few pointers. Nothing is shifted.

- Just after `head`: the **most** recently used node.
- Just before `tail`: the **least** recently used node. Evict from here.

**Why doubly?** Suppose the list is `A <-> B <-> C`, and we want to take out `B`. We must join `A` and `C`:

```java
B.prev.next = B.next;   // A.next = C
B.next.prev = B.prev;   // C.prev = A
```

For this we need **both neighbours** of `B`:

| List | Next node `C` | Previous node `A` | Remove `B` |
|---|---|---|---|
| **Singly** | `B.next` | not stored, so walk from `head` | `O(n)` ❌ |
| **Doubly** | `B.next` | `B.prev` | `O(1)` ✅ |

Evicting needs it too: to remove the last node, we need the node **before** it.

![How a node moves to the front](svgs/03_lru_move_to_front_pointers.svg)

---

### Why Not Other Ordered Structures

```
TreeMap / Balanced BST:
  ordered ✅
  but O(log n) operations ❌  not fast enough

Array with timestamps:
  store last-used time with each entry
  find minimum timestamp = O(n) ❌

Deque:
  O(1) at both ends ✅
  but O(n) removal from middle ❌

Doubly Linked List:
  O(1) removal from middle ✅ (with pointer)
  O(1) insert at head ✅
  O(1) remove from tail ✅
  maintains order ✅
```

---

### How They Work Together

```
HashMap stores:      key → pointer to Node in list
LinkedList stores:   Nodes in order of usage

GET operation:
  HashMap finds the node in O(1)     ← HashMap's job
  LinkedList moves it to head O(1)   ← LinkedList's job

PUT operation (new key):
  Create node, add to head of list   ← LinkedList's job
  Store key→node in HashMap          ← HashMap's job
  If full: remove tail node          ← LinkedList's job
           remove key from HashMap   ← HashMap's job

Every single step = O(1) ✅
```




The combination is not arbitrary — each structure covers **exactly the weakness** of the other.

## Code

```java
class LRUCache {
  private HashMap<Integer, Node> mp;

  private class Node {
    int key;
    int val;
    Node prev = null;
    Node next = null;

    Node(int key, int val) {
      this.key = key;
      this.val = val;
    }
  }

  private Node head = null;
  private Node tail = null;
  private int cap;
  private int llSize;

  public LRUCache(int capacity) {
    mp = new HashMap<>();
    cap = capacity;
    llSize = 0;
    head = new Node(-1, -1);
    tail = new Node(-2, -2);
    head.next = tail;
    tail.prev = head;
  }

  private void removeNode(Node node) {
    Node prevNode = node. prev;
    Node nextNode = node .next;
    prevNode.next = nextNode;
    nextNode.prev = prevNode;
    node.next = null;
    node.prev = null;
    llSize--;
  }

  private void addFirst(Node node) {
    Node nextNode = head.next;
    node.prev = head;
    node.next = nextNode;
    nextNode.prev = node;
    head.next = node;
    llSize++;
  }

  private void makeRecent(Node node) {
    if (head.next == node) return;
    removeNode(node);
    addFirst(node);
  }

  private Node fetchValue(int key) {
    Node node = mp.get(key);
    makeRecent(node);
    return node;
  }

  public int get(int key) {
    if (!mp.containsKey(key)) return -1;
    return fetchValue(key).val;
  }

  public void put(int key, int value) {
    if (mp.containsKey(key)) {
      fetchValue(key).val = value;
      return;
    }
    Node node = new Node(key, value);
    addFirst(node);
    mp.put(key, node);
    if (mp.size() > this.cap) {
      Node lruNode = this.tail.prev;
      removeNode(lruNode);
      mp.remove(lruNode.key);
    }
  }
}

```

## Dry Run: how the map and the linked list work together

![LRU cache dry run](svgs/04_lru_dry_run.svg)

## Complexity

- **Time:** `get` and `put` are `O(1)` on average. The map finds the node, and the list changes only a few pointers.
- **Space:** `O(capacity)`. The map and the list hold at most `capacity + 1` nodes (one extra for a moment, just before removing).

---

# Q2. LFU Cache (LeetCode 460) [Hard]

Link--> https://leetcode.com/problems/lfu-cache/

## Question

Design a data structure for a **Least Frequently Used (LFU) cache**. Implement the `LFUCache` class:

- `LFUCache(int capacity)`: make the cache with the given capacity.
- `int get(int key)`: return the value of `key` if it exists, otherwise return `-1`.
- `void put(int key, int value)`: update the value if `key` exists. Otherwise add the pair. If the cache is already full, first remove the **least frequently used** key. If two or more keys have the same frequency, remove the **least recently used** one among them.

The frequency of a new key is `1`. Every `get` or `put` on an existing key increases its frequency by `1`. `get` and `put` must each run in `O(1)` average time.

### Example

```text
LFUCache(2)
put(1, 10)
put(2, 20)
get(1)       ->  10
put(3, 30)   ->  removes key 2 (frequency 1 is the smallest)
get(2)       ->  -1
get(3)       ->  30
put(4, 40)   ->  keys 1 and 3 both have frequency 2, so removes key 1 (LRU)
get(1)       ->  -1
get(3)       ->  30
get(4)       ->  40
```

### Constraints

- `1 <= capacity <= 10^4`
- `0 <= key <= 10^5`
- `0 <= value <= 10^9`
- At most `2 * 10^5` calls will be made to `get` and `put`.

## Explanation

![LFU cache, the idea](svgs/05_lfu_idea.svg)

### LRU vs LFU — The Core Difference

```
LRU  →  evict the item unused for the LONGEST TIME
         "who was idle the longest?"

LFU  →  evict the item used the FEWEST TIMES overall
         "who was accessed the least?"
```

**Concrete example, cache capacity 2:**

![LRU vs LFU](svgs/06_lru_vs_lfu.svg)

The difference shows up when **old but frequently used** items compete with **new but rarely used** ones.

---

### Why LFU Needs a Completely Different Structure

LRU only tracks **one dimension** — time. One linked list handles it.

LFU tracks **two dimensions** — frequency AND time (for tie-breaking). You need:

```
1. key → (value, frequency)          HashMap 1
2. frequency → [list of keys]        HashMap 2  (each list = LRU within that freq)
3. minFreq tracker                   single integer
```

![LFU structure](svgs/07_lfu_structure_put.svg)

---

### Quick Recap — LFU vs LRU

```
LRU → evict item unused for LONGEST TIME
LFU → evict item used FEWEST TIMES

LRU asks: "when was it last used?"
LFU asks: "how many times was it used?"
```

---

### Why LFU Needs More Data Structures

```
LRU needs:
  1 HashMap  (key → node)
  1 DLL      (order by time)

LFU needs:
  HashMap 1  (key → node)           find node by key
  HashMap 2  (freq → DLL of nodes)  group nodes by frequency
  int minFreq                        track which freq to evict from
```

The extra complexity comes from tracking **two dimensions** — frequency AND time (for tie-breaking within same frequency).

---

### The Three Rules

```
Rule 1: get(key)
  → find node
  → increment its frequency
  → move it from freqMap[f] to freqMap[f+1]
  → update minFreq if freqMap[f] becomes empty

Rule 2: put(key) — key exists
  → update value
  → same as get (increment frequency)

Rule 3: put(key) — new key, cache full
  → evict from freqMap[minFreq]
  → evict the TAIL of that list (LRU within same freq)
  → insert new node into freqMap[1]
  → minFreq = 1 (new node always starts at freq 1)
```

---

## Code

### Java

```java
import java.util.*;

class LFUCache {

    // Node for doubly linked list
    private class Node {
        int key, val, freq;
        Node prev, next;

        Node(int key, int val) {
            this.key  = key;
            this.val  = val;
            this.freq = 1;       // new node always starts at freq 1
            this.prev = null;
            this.next = null;
        }
    }

    // Doubly Linked List — tracks order within same frequency
    // head.next = MRU,  tail.prev = LRU
    private class DLL {
        Node head, tail;
        int size;

        DLL() {
            head = new Node(-1, -1);   // dummy head
            tail = new Node(-2, -2);   // dummy tail
            head.next = tail;
            tail.prev = head;
            size = 0;
        }

        // add node right after dummy head (MRU position)
        void addFirst(Node node) {
            Node next = head.next;
            node.prev = head;
            node.next = next;
            next.prev  = node;
            head.next  = node;
            size++;
        }

        // remove any node from list
        void removeNode(Node node) {
            node.prev.next = node.next;
            node.next.prev = node.prev;
            node.prev = null;
            node.next = null;
            size--;
        }

        // remove and return LRU node (tail.prev)
        Node removeLast() {
            if (size == 0) return null;
            Node lru = tail.prev;
            removeNode(lru);
            return lru;
        }

        boolean isEmpty() {
            return size == 0;
        }
    }

    private HashMap<Integer, Node> keyMap;    // key → node
    private HashMap<Integer, DLL>  freqMap;   // freq → DLL
    private int capacity;
    private int minFreq;

    public LFUCache(int capacity) {
        this.capacity = capacity;
        this.minFreq  = 0;
        keyMap  = new HashMap<>();
        freqMap = new HashMap<>();
    }

    // ── core helper: increment frequency of a node ──────────
    private void updateFreq(Node node) {
        int oldFreq = node.freq;

        // remove from old freq bucket
        DLL oldList = freqMap.get(oldFreq);
        oldList.removeNode(node);

        // if old bucket is now empty AND it was the minFreq bucket
        // minFreq must increase by 1
        if (oldList.isEmpty() && oldFreq == minFreq) {
            minFreq++;
        }

        // move to new freq bucket
        node.freq++;
        freqMap.putIfAbsent(node.freq, new DLL());
        freqMap.get(node.freq).addFirst(node);
    }

    // ── get ─────────────────────────────────────────────────
    public int get(int key) {
        if (!keyMap.containsKey(key)) return -1;

        Node node = keyMap.get(key);
        updateFreq(node);           // increment frequency
        return node.val;
    }

    // ── put ─────────────────────────────────────────────────
    public void put(int key, int value) {

        if (capacity <= 0) return;

        // key exists → update value and frequency
        if (keyMap.containsKey(key)) {
            Node node = keyMap.get(key);
            node.val  = value;
            updateFreq(node);
            return;
        }

        // cache full → evict LFU node
        if (keyMap.size() >= capacity) {
            DLL minList = freqMap.get(minFreq);
            Node evicted = minList.removeLast();  // LRU within minFreq
            keyMap.remove(evicted.key);
        }

        // insert new node
        Node newNode = new Node(key, value);
        keyMap.put(key, newNode);
        freqMap.putIfAbsent(1, new DLL());
        freqMap.get(1).addFirst(newNode);
        minFreq = 1;                // new node always resets minFreq to 1
    }
}
```

### C++

```cpp
class LFUCache {
    struct Node {
        int key, val, freq;
        Node(int k, int v) : key(k), val(v), freq(1) {}
    };

    int capacity, minFreq;
    unordered_map<int, list<Node>::iterator> keyMap;  // key → iterator
    unordered_map<int, list<Node>> freqMap;           // freq → DLL

    void touch(int key) {
        auto it = keyMap[key];
        int f = it->freq;
        Node node = *it;                             // copy BEFORE erase, erase makes it invalid
        freqMap[f].erase(it);                        // remove from old freq bucket
        if (freqMap[f].empty()) {
            freqMap.erase(f);
            if (minFreq == f) minFreq++;             // update minFreq only if bucket gone
        }
        freqMap[f+1].push_front(node);               // add to front of new freq bucket
        freqMap[f+1].front().freq = f + 1;
        keyMap[key] = freqMap[f+1].begin();          // update iterator in keyMap
    }

public:
    LFUCache(int cap) : capacity(cap), minFreq(0) {}

    int get(int key) {
        if (!keyMap.count(key)) return -1;
        touch(key);                                  // increment frequency
        return keyMap[key]->val;
    }

    void put(int key, int val) {
        if (capacity <= 0) return;
        if (keyMap.count(key)) {
            keyMap[key]->val = val;
            touch(key);                              // update existing key
            return;
        }
        if ((int)keyMap.size() == capacity) {        // evict LFU
            auto& lruList = freqMap[minFreq];
            keyMap.erase(lruList.back().key);        // back = LRU within min freq
            lruList.pop_back();
            if (lruList.empty()) freqMap.erase(minFreq);
        }
        freqMap[1].push_front({key, val});           // new node always freq=1
        keyMap[key] = freqMap[1].begin();
        minFreq = 1;                                 // new node resets minFreq to 1
    }
};
```

## Dry Run: how keyMap, freqMap and the lists work together

![LFU cache dry run](svgs/08_lfu_dry_run.svg)

---

### How Every Piece Works

#### keyMap — finds node in O(1)

```
keyMap = {
  1 → Node(key=1, val=10, freq=2)
  2 → Node(key=2, val=20, freq=1)
  3 → Node(key=3, val=30, freq=3)
}

get(2) → keyMap.get(2) → node directly → O(1)
```

#### freqMap — groups nodes by frequency

```
freqMap = {
  1 → DLL: [HEAD ↔ node2 ↔ TAIL]
  2 → DLL: [HEAD ↔ node1 ↔ TAIL]
  3 → DLL: [HEAD ↔ node3 ↔ TAIL]
}

within each DLL:
  head.next = most recently used
  tail.prev = least recently used (evict this on tie)
```

#### minFreq — tells us where to evict from

```
minFreq = 1

evict → freqMap.get(1).removeLast()
        ↑ the LRU node among all freq=1 nodes

why minFreq is always correct:
  only decreases when new node inserted (resets to 1)
  only increases by 1 when minFreq bucket becomes empty
  never jumps or skips
```

---

### The updateFreq — Most Critical Method

```java
private void updateFreq(Node node) {
    int oldFreq = node.freq;

    // Step 1: remove from current bucket
    DLL oldList = freqMap.get(oldFreq);
    oldList.removeNode(node);

    // Step 2: update minFreq ONLY if this bucket
    //         is now empty AND was the minimum
    if (oldList.isEmpty() && oldFreq == minFreq) {
        minFreq++;             // can only go up by 1
    }                          // because next freq = oldFreq+1

    // Step 3: add to next frequency bucket
    node.freq++;
    freqMap.putIfAbsent(node.freq, new DLL());
    freqMap.get(node.freq).addFirst(node);
}
```

**Why minFreq only increases by 1:**

```
node moves from freq f → freq f+1
if freq f bucket is now empty:
  minimum possible freq = f+1
  so minFreq = f+1 = minFreq+1

it CANNOT jump to f+2 or higher because:
  we only moved ONE node
  that node went to f+1 specifically
  so f+1 bucket definitely has at least one node
```

---

### Complexity

| Operation | Time | Why |
|---|---|---|
| `get` | O(1) | keyMap lookup + DLL operations |
| `put` | O(1) | keyMap + freqMap + DLL all O(1) |
| Space | O(capacity) | keyMap + freqMap store at most capacity nodes |

---

### LRU vs LFU — When Each Fails

```
LRU failure case:
  put(1), put(2)
  get(1) × 100 times   ← node 1 used heavily
  put(3)               ← evicts node 2 (LRU) ✅ correct

  but what if node 2 is important and node 1 is just
  being polled in a loop? LRU doesn't care about frequency

LFU failure case:
  put(1), put(2)
  get(1) × 5           ← node 1 freq=6
  ← now node 1 is "famous" and never gets evicted
  even if it's not needed anymore
  LFU suffers from "frequency bias" for old popular items
```

```
Use LRU when: recent access = relevant (browser cache)
Use LFU when: frequency = relevant (CDN, music streaming)
```

### LRU vs LFU — Complete Comparison

| | LRU | LFU |
|---|---|---|
| Evicts | Least recently used | Least frequently used |
| Tie-breaking | N/A — time is unique | LRU within same frequency |
| Data structure | HashMap + 1 DLL | HashMap + HashMap of DLLs |
| Complexity | O(1) get/put | O(1) get/put |
| Code complexity | Simple | Much harder |
| minFreq tracker | Not needed | Critical — tracks which bucket to evict from |
| Best for | Temporal locality (recent = relevant) | Frequency locality (popular = relevant) |
| Real use case | Browser cache, OS page cache | CDN cache, music streaming |

---

### The One Tricky Part — minFreq Update Rules

This is where most LFU implementations go wrong:

```cpp
// minFreq increases by 1 only when:
// the old freq bucket becomes EMPTY after touch
if (freqMap[oldFreq].empty() && minFreq == oldFreq)
    minFreq++;

// minFreq resets to 1 always when:
// a brand new key is inserted (new keys always start at freq=1)
minFreq = 1;  // on every new put
```

> New insertions always reset `minFreq` to 1 because the new node starts at frequency 1 — which is by definition the new minimum.


### `putIfAbsent(key, value)`

Simple one liner:

```java
map.putIfAbsent(key, value)
// "put this value ONLY IF key doesn't already exist"
```

---

### Compared to regular `put`

```java
// regular put — ALWAYS overwrites
map.put(key, value);        // replaces existing value ❌

// putIfAbsent — only inserts if missing
map.putIfAbsent(key, value); // keeps existing value ✅
```

---

### Concrete Example

```java
HashMap<Integer, String> map = new HashMap<>();
map.put(1, "hello");

map.put(1, "world");          // overwrites → map = {1:"world"}

map.putIfAbsent(1, "again");  // key exists → does NOTHING
                               // map stays {1:"world"}

map.putIfAbsent(2, "new");    // key missing → inserts
                               // map = {1:"world", 2:"new"}
```

---

### How it's Used in LFU Code

```java
freqMap.putIfAbsent(node.freq, new DLL());
freqMap.get(node.freq).addFirst(node);
```

```
Line 1: "if freqMap doesn't have a list for this frequency
         create a new empty DLL for it
         if it already has one — leave it alone"

Line 2: now safely get that list and add node to it

Without putIfAbsent you'd have to write:
  if (!freqMap.containsKey(node.freq)) {
      freqMap.put(node.freq, new DLL());
  }
  freqMap.get(node.freq).addFirst(node);

putIfAbsent collapses those 3 lines into 1 ✅
```

---

### Return Value

```java
// putIfAbsent returns the EXISTING value if key present
// returns null if key was absent (just inserted)

String old = map.putIfAbsent(1, "hello");
// old = null    → key was absent, inserted successfully
// old = "hello" → key existed, nothing changed
```

---

### One Line Summary

```
put(k,v)          → always insert/overwrite
putIfAbsent(k,v)  → insert ONLY if key missing, skip if exists
```

---

# Q3. Design Linked List (LeetCode 707) [Medium]

Link--> https://leetcode.com/problems/design-linked-list/

## Question
Design your implementation of the linked list. You can choose to use a singly or doubly linked list.
A node in a singly linked list should have two attributes: `val` and `next`. `val` is the value of the current node, and `next` is a pointer/reference to the next node.
If you want to use the doubly linked list, you will need one more attribute `prev` to indicate the previous node in the linked list. Assume all nodes in the linked list are **0-indexed**.

Implement the `MyLinkedList` class:
- `MyLinkedList()`: Initializes the `MyLinkedList` object.
- `int get(int index)`: Get the value of the $index^{th}$ node in the linked list. If the index is invalid, return `-1`.
- `void addAtHead(int val)`: Add a node of value `val` before the first element of the linked list. After the insertion, the new node will be the first node of the linked list.
- `void addAtTail(int val)`: Append a node of value `val` as the last element of the linked list.
- `void addAtIndex(int index, int val)`: Add a node of value `val` before the $index^{th}$ node in the linked list. If `index` equals the length of the linked list, the node will be appended to the end. If `index` is greater than the length, the node will not be inserted.
- `void deleteAtIndex(int index)`: Delete the $index^{th}$ node in the linked list, if the index is valid.

---

### Example

```text
MyLinkedList()
addAtHead(1)        ->  1
addAtTail(3)        ->  1 -> 3
addAtIndex(1, 2)    ->  1 -> 2 -> 3
get(1)              ->  2
deleteAtIndex(1)    ->  1 -> 3
get(1)              ->  3
```

### Constraints
- $0 \le index, val \le 1000$
- Please do not use the built-in `LinkedList` library.
- At most $2000$ calls will be made to `get`, `addAtHead`, `addAtTail`, `addAtIndex`, and `deleteAtIndex`.

---

## Explanation

![Design linked list, the idea](svgs/09_design_linked_list_idea.svg)

### Key Takeaways

1. **The Core Invariant — `llSize` tracking**:
   - Tracking `llSize` explicitly prevents infinite loops or out-of-bounds pointer dereferencing.
   - Boundaries:
     - `get(index)`: Valid only if `index >= 0 && index < llSize`. If invalid, return `-1`.
     - `addAtIndex(index, val)`: Valid if `index >= 0 && index <= llSize`. If `index > llSize`, immediately return without inserting.
     - `deleteAtIndex(index)`: Valid only if `index >= 0 && index < llSize`. If `index >= llSize`, immediately return.

2. **Crucial Edge Cases in Deletion**:
   - **Case `llSize == 1`**: Deleting index 0 must set both `head = null` and `tail = null`, and decrement `llSize` to 0.
   - **Case `index == 0` (Delete Head)**: Point `head = head.next`, clean up pointers, and decrement `llSize`.
   - **Case `index == llSize - 1` (Delete Tail)**: In a Singly Linked List, you cannot step backward from `tail`. You must traverse from `head` to `llSize - 2` to update `tail = curr` and `tail.next = null`.
   - **Intermediate Deletion**: Walk to node at `index - 1`, link `node.next = node.next.next`, decrement `llSize`.

3. **Code Quality & Best Practices**:
   - Using `this.val = val;` in constructor prevents variable shadowing and eliminates ambiguity.

---

## Code

### Implementation 1: Singly Linked List (Direct Pointers)

#### C++ Implementation
```cpp
class MyLinkedList {
private:
    struct Node {
        int val;
        Node* next;
        Node(int val) : val(val), next(nullptr) {}
    };

    Node* head;
    Node* tail;
    int size;

    Node* getNode(int index) {
        if (index < 0 || index >= size) return nullptr;
        Node* curr = head;
        for (int i = 0; i < index; i++) {
            curr = curr->next;
        }
        return curr;
    }

public:
    MyLinkedList() {
        this->head = nullptr;
        this->tail = nullptr;
        this->size = 0;
    }

    int get(int index) {
        if (index < 0 || index >= size) return -1;
        if (index == 0) return head->val;
        if (index == size - 1) return tail->val;
        Node* node = getNode(index);
        return node ? node->val : -1;
    }

    void addAtHead(int val) {
        Node* newNode = new Node(val);
        if (head == nullptr) {
            head = tail = newNode;
        } else {
            newNode->next = head;
            head = newNode;
        }
        size++;
    }

    void addAtTail(int val) {
        Node* newNode = new Node(val);
        if (head == nullptr) {
            head = tail = newNode;
        } else {
            tail->next = newNode;
            tail = newNode;
        }
        size++;
    }

    void addAtIndex(int index, int val) {
        if (index < 0 || index > size) return;
        if (index == 0) {
            addAtHead(val);
            return;
        }
        if (index == size) {
            addAtTail(val);
            return;
        }

        Node* prev = getNode(index - 1);
        Node* newNode = new Node(val);
        newNode->next = prev->next;
        prev->next = newNode;
        size++;
    }

    void deleteAtIndex(int index) {
        if (index < 0 || index >= size) return;

        if (size == 1) {
            delete head;
            head = tail = nullptr;
            size--;
            return;
        }

        if (index == 0) {
            Node* temp = head;
            head = head->next;
            delete temp;
            size--;
            return;
        }

        if (index == size - 1) {
            Node* prev = getNode(size - 2);
            Node* temp = tail;
            prev->next = nullptr;
            tail = prev;
            delete temp;
            size--;
            return;
        }

        Node* prev = getNode(index - 1);
        Node* toDelete = prev->next;
        prev->next = toDelete->next;
        delete toDelete;
        size--;
    }
};
```

#### Java Implementation
```java
class MyLinkedList {
    private static class Node {
        int val;
        Node next;

        Node(int val) {
            this.val = val;
            this.next = null;
        }
    }

    private Node head;
    private Node tail;
    private int size;

    public MyLinkedList() {
        this.head = null;
        this.tail = null;
        this.size = 0;
    }

    private Node getNode(int index) {
        if (index < 0 || index >= size) return null;
        Node curr = head;
        for (int i = 0; i < index; i++) {
            curr = curr.next;
        }
        return curr;
    }

    public int get(int index) {
        if (index < 0 || index >= size) return -1;
        if (index == 0) return head.val;
        if (index == size - 1) return tail.val;
        Node node = getNode(index);
        return (node != null) ? node.val : -1;
    }

    public void addAtHead(int val) {
        Node newNode = new Node(val);
        if (head == null) {
            head = tail = newNode;
        } else {
            newNode.next = head;
            head = newNode;
        }
        size++;
    }

    public void addAtTail(int val) {
        Node newNode = new Node(val);
        if (head == null) {
            head = tail = newNode;
        } else {
            tail.next = newNode;
            tail = newNode;
        }
        size++;
    }

    public void addAtIndex(int index, int val) {
        if (index < 0 || index > size) return;
        if (index == 0) {
            addAtHead(val);
            return;
        }
        if (index == size) {
            addAtTail(val);
            return;
        }

        Node prev = getNode(index - 1);
        Node newNode = new Node(val);
        newNode.next = prev.next;
        prev.next = newNode;
        size++;
    }

    public void deleteAtIndex(int index) {
        if (index < 0 || index >= size) return;

        if (size == 1) {
            head = tail = null;
            size--;
            return;
        }

        if (index == 0) {
            head = head.next;
            size--;
            return;
        }

        if (index == size - 1) {
            Node prev = getNode(size - 2);
            prev.next = null;
            tail = prev;
            size--;
            return;
        }

        Node prev = getNode(index - 1);
        prev.next = prev.next.next;
        size--;
    }
}
```

#### Dry Run (singly linked list)

![Singly linked list dry run](svgs/10_singly_linked_list_dry_run.svg)

---

### Implementation 2: Doubly Linked List with Sentinel / Dummy Nodes (Optimal Pattern)

Using dummy `head` and dummy `tail` completely eliminates all boundary edge cases (such as deleting when `size == 1` or inserting into an empty list).

#### C++ Implementation
```cpp
class MyLinkedList {
private:
    struct Node {
        int val;
        Node* prev;
        Node* next;
        Node(int val) : val(val), prev(nullptr), next(nullptr) {}
    };

    Node* head; // Sentinel head
    Node* tail; // Sentinel tail
    int size;

public:
    MyLinkedList() {
        head = new Node(-1);
        tail = new Node(-1);
        head->next = tail;
        tail->prev = head;
        size = 0;
    }

    int get(int index) {
        if (index < 0 || index >= size) return -1;

        // Optimization: search from head or tail depending on index
        Node* curr;
        if (index < size / 2) {
            curr = head->next;
            for (int i = 0; i < index; i++) curr = curr->next;
        } else {
            curr = tail->prev;
            for (int i = 0; i < size - 1 - index; i++) curr = curr->prev;
        }
        return curr->val;
    }

    void addAtHead(int val) {
        addAtIndex(0, val);
    }

    void addAtTail(int val) {
        addAtIndex(size, val);
    }

    void addAtIndex(int index, int val) {
        if (index < 0 || index > size) return;

        Node* pred;
        Node* succ;

        if (index < size / 2) {
            pred = head;
            for (int i = 0; i < index; i++) pred = pred->next;
            succ = pred->next;
        } else {
            succ = tail;
            for (int i = 0; i < size - index; i++) succ = succ->prev;
            pred = succ->prev;
        }

        Node* toAdd = new Node(val);
        toAdd->prev = pred;
        toAdd->next = succ;
        pred->next = toAdd;
        succ->prev = toAdd;
        size++;
    }

    void deleteAtIndex(int index) {
        if (index < 0 || index >= size) return;

        Node* pred;
        Node* succ;

        if (index < size / 2) {
            pred = head;
            for (int i = 0; i < index; i++) pred = pred->next;
            Node* toDelete = pred->next;
            succ = toDelete->next;
            pred->next = succ;
            succ->prev = pred;
            delete toDelete;
        } else {
            succ = tail;
            for (int i = 0; i < size - 1 - index; i++) succ = succ->prev;
            Node* toDelete = succ->prev;
            pred = toDelete->prev;
            pred->next = succ;
            succ->prev = pred;
            delete toDelete;
        }
        size--;
    }
};
```

#### Java Implementation
```java
class MyLinkedList {
    private static class Node {
        int val;
        Node prev;
        Node next;

        Node(int val) {
            this.val = val;
            this.prev = null;
            this.next = null;
        }
    }

    private final Node head; // Sentinel head
    private final Node tail; // Sentinel tail
    private int size;

    public MyLinkedList() {
        this.head = new Node(-1);
        this.tail = new Node(-1);
        this.head.next = this.tail;
        this.tail.prev = this.head;
        this.size = 0;
    }

    public int get(int index) {
        if (index < 0 || index >= size) return -1;

        Node curr;
        // Optimization: search from head or tail based on closest distance
        if (index < size / 2) {
            curr = head.next;
            for (int i = 0; i < index; i++) curr = curr.next;
        } else {
            curr = tail.prev;
            for (int i = 0; i < size - 1 - index; i++) curr = curr.prev;
        }
        return curr.val;
    }

    public void addAtHead(int val) {
        addAtIndex(0, val);
    }

    public void addAtTail(int val) {
        addAtIndex(size, val);
    }

    public void addAtIndex(int index, int val) {
        if (index < 0 || index > size) return;

        Node pred;
        Node succ;

        if (index < size / 2) {
            pred = head;
            for (int i = 0; i < index; i++) pred = pred.next;
            succ = pred.next;
        } else {
            succ = tail;
            for (int i = 0; i < size - index; i++) succ = succ.prev;
            pred = succ.prev;
        }

        Node toAdd = new Node(val);
        toAdd.prev = pred;
        toAdd.next = succ;
        pred.next = toAdd;
        succ.prev = toAdd;
        size++;
    }

    public void deleteAtIndex(int index) {
        if (index < 0 || index >= size) return;

        Node pred;
        Node succ;

        if (index < size / 2) {
            pred = head;
            for (int i = 0; i < index; i++) pred = pred.next;
            Node toDelete = pred.next;
            succ = toDelete.next;
            pred.next = succ;
            succ.prev = pred;
        } else {
            succ = tail;
            for (int i = 0; i < size - 1 - index; i++) succ = succ.prev;
            Node toDelete = succ.prev;
            pred = toDelete.prev;
            pred.next = succ;
            succ.prev = pred;
        }
        size--;
    }
}
```

#### Dry Run (doubly linked list with dummy nodes)

![Doubly linked list dry run](svgs/11_doubly_linked_list_dry_run.svg)

---

### Complexity Analysis

| Operation | Singly Linked List | Doubly Linked List (with Sentinel) |
|---|---|---|
| `get(index)` | $O(\text{index}) \le O(N)$ | $O(\min(\text{index}, N - \text{index})) \le O(N/2)$ |
| `addAtHead(val)` | $O(1)$ | $O(1)$ |
| `addAtTail(val)` | $O(1)$ (with tail pointer) | $O(1)$ |
| `addAtIndex(index, val)` | $O(\text{index}) \le O(N)$ | $O(\min(\text{index}, N - \text{index})) \le O(N/2)$ |
| `deleteAtIndex(index)` | $O(\text{index}) \le O(N)$ | $O(\min(\text{index}, N - \text{index})) \le O(N/2)$ |
| **Space Complexity** | $O(N)$ total space, $O(1)$ auxiliary | $O(N)$ total space, $O(1)$ auxiliary |

