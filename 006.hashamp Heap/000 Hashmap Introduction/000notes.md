# HashMap Introduction

1. HashMap basics: `put`, `get`, `containsKey`, `keySet`, `remove`
2. Q1. Highest frequency character
3. Q2. Common elements of two arrays (LC 349 and LC 350)

---

# HashMap basics

A HashMap is a table-like data structure. It stores pairs: **key → value**.

- **Keys are unique.** In the picture, each `RollNo` appears only once.
- **Values may repeat.** Two students can have the same grade.
- A HashMap is **key-indexed**: the "index" of a HashMap is the key. So the key can be a word, a character or any number.
- The Dictionary of Python is the same idea.

![HashMap: key to value](svgs/hm_table.svg)

### `put(key, value)` — add or update

```java
import java.util.*;

public class Main {
    public static void main(String[] args) throws Exception {
        HashMap<String, Integer> pmap = new HashMap<>();
        pmap.put("India", 130);
        pmap.put("China", 200);
        pmap.put("Aus", 50);
        pmap.put("Utopia", 0);

        System.out.println(pmap);   // {China=200, Utopia=0, Aus=50, India=130}

        pmap.put("India", 140);     // updates India from 130 to 140
    }
}
```

- If the key is **not** in the map, `put` **adds** it.
- If the key **is** already in the map, `put` **updates** its value.

![put: add or update](svgs/hm_put.svg)

### `get(key)` and `containsKey(key)`

```java
int iPop = pmap.get("India");                   // 140
System.out.println(pmap.containsKey("China"));  // true
System.out.println(pmap.containsKey("US"));     // false
System.out.println(pmap.get("US"));             // null
```

- For a missing key, `get()` returns **`null`**. It does not throw an exception by itself.
- But `int x = pmap.get("US");` throws a **`NullPointerException`**, because `null` cannot be changed into an `int`.
- So test with `containsKey()` first, or use `pmap.getOrDefault("US", 0)`.

![get and containsKey](svgs/hm_get.svg)

### Why is it `O(1)`? The buckets

- Inside, a HashMap is an array. Each place is called a **bucket**. A new HashMap starts with 16 buckets.
- From the key, Java calculates a number (`hashCode()`), and from that the bucket number. So it goes directly to the right bucket, without searching through the other keys.
- Two keys can land in the same bucket. This is a **collision**, and both are stored there.

![Why is it O(1): the buckets](svgs/hm_bucket.svg)

### The order is not guaranteed

The map is printed in the order of the buckets, **not** in the order in which the keys were added. So never rely on the order of a HashMap.

![Why the order looks random](svgs/hm_order.svg)

### `keySet()` — all keys

```java
Set<String> keys = pmap.keySet();
for (String key : keys) {
    System.out.println(key);
}
```

- All keys are returned as a **Set**. A Set holds every value only once.
- A Set has no index, so `keys.get(i)` does not exist. Use a `for-each` loop.

![keySet: visit all keys](svgs/hm_keyset.svg)

### `remove(key)`

```java
pmap.remove("China");
System.out.println(pmap);                       // {Utopia=0, Aus=50, India=140}
System.out.println(pmap.containsKey("China"));  // false
```

It removes the whole pair: the key and its value.

![remove a key](svgs/hm_remove.svg)

### Time complexity of the functions

| Function | Time |
|---|---|
| `put`, `get`, `containsKey`, `remove` | `O(1)` on average |
| loop over `keySet()` | `O(n)`, where `n` is the number of keys |

`O(1)` is the average. If very many keys land in the same bucket, a single operation becomes slower.

---

# Q1. Highest Frequency Character

### Problem description

Given a string, find the character that occurs the highest number of times.

### Constraints

- All characters have different frequencies, so there is only one answer.
- The string is not empty.

### Examples

- **Example 1:** `"banana"` → `a` (3 times)
- **Example 2:** `"abracadabra"` → `a` (5 times)

![Highest frequency character: what it asks](svgs/fq_ask.svg)

### The logic

Use a HashMap: the **key** is the character, and the **value** is its frequency.
1. Go through the string. A new character is put with 1. For a known character, add 1 to its count.
2. Go through the keys and keep the one with the largest count.

![The logic: count first, then find the maximum](svgs/fq_logic.svg)

### Java code — solution 1

```java
import java.io.*;
import java.util.*;

public class Main {
    public static void main(String[] args) throws Exception {
        Scanner scn = new Scanner(System.in);
        String s = scn.nextLine();
        HashMap<Character, Integer> freq = new HashMap<>();
        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);
            if (freq.containsKey(ch) == false) {
                freq.put(ch, 1);
            } else {
                int frequency = freq.get(ch);
                frequency++;
                freq.put(ch, frequency);
            }
        }
        // TC -> O(n)
        Set<Character> keys = freq.keySet();
        char mxch = '\0';
        int mxfreq = 0;
        for (var key : keys) {
            if (freq.get(key) > mxfreq) {
                mxfreq = freq.get(key);
                mxch = key;
            }
        }
        System.out.println(mxch);
    }
}
```

### Java code — solution 2

The first loop is the same. The maximum is searched by going through the **string** again.

```java
import java.io.*;
import java.util.*;

public class Main {
    public static void main(String[] args) throws Exception {
        Scanner scn = new Scanner(System.in);
        String str = scn.nextLine();

        HashMap<Character, Integer> fmap = new HashMap<>();
        for (int i = 0; i < str.length(); i++) {
            char ch = str.charAt(i);
            if (fmap.containsKey(ch) == false) {
                fmap.put(ch, 1);
            } else {
                int of = fmap.get(ch);
                int nf = of + 1;
                fmap.put(ch, nf);
            }
        }

        char mfch = str.charAt(0);
        for (int i = 1; i < str.length(); i++) {
            char ch = str.charAt(i);
            if (fmap.get(ch) > fmap.get(mfch)) {
                mfch = ch;
            }
        }

        System.out.println(mfch);
    }
}
```

### Improvement of solution 2: loop over the keys only

The second loop of solution 2 runs for every character of the string. It is enough to test each **unique** character once:

```java
char mfch = str.charAt(0);
Set<Character> uChars = fmap.keySet();
for (char ch : uChars) {
    if (fmap.get(ch) > fmap.get(mfch)) {
        mfch = ch;
    }
}
```

![Second loop: over the string or over the keys](svgs/fq_unique.svg)

### An array of 26 instead of a HashMap

If the string has only the letters `a` to `z`, an array with 26 places also works as a HashMap and is faster. It is less readable, and it is often used in competitive programming.

```java
char mfch = str.charAt(0);
int[] freq = new int[26];                 // index 0 = 'a', index 25 = 'z'
for (int i = 0; i < str.length(); i++) {
    freq[str.charAt(i) - 'a']++;
}
for (int i = 0; i < 26; i++) {
    if (freq[i] > freq[mfch - 'a']) {
        mfch = (char) ('a' + i);
    }
}
```

![An array of 26 as a simple HashMap](svgs/fq_array.svg)

### Dry run — Example 1

![Dry run on banana](svgs/fq_dry1.svg)

### Dry run — Example 2

![Dry run on abracadabra](svgs/fq_dry2.svg)

### Time and space complexity

`n` is the length of the string, and `k` is the number of different characters.

- **Time:** `O(n)`. One pass over the string, then one pass over the keys.
- **Space:** `O(k)`, for example at most 26 for lowercase letters.

> **Equal frequencies:** the question does not allow them. If they appear, the solutions can give different answers. For `"bbaa"`, solution 1 prints `a` and solution 2 prints `b`.

![Highest frequency character edge cases](svgs/fqedge_cases.svg)

---

# Q2. Common Elements of Two Arrays (LC 349 and LC 350)

### Problem description

Given two arrays, find their common elements. There are two versions:

- **Output 1 (LC 349, Intersection of Two Arrays, Easy):** each common value **once**.
- **Output 2 (LC 350, Intersection of Two Arrays II, Easy):** each common value **as many times as it appears in both** arrays.

The result may be in any order.

### Constraints

- `1 <= a1.length, a2.length <= 1000`
- `0 <= a1[i], a2[i] <= 1000`

### Example

```
a1 = 1, 1, 1, 2, 2, 3, 5
a2 = 1, 1, 2, 2, 2, 4, 5
```

- **Output 1** → `1, 2, 5`
- **Output 2** → `1, 1, 2, 2, 5`

![Common elements: two different outputs](svgs/ia_ask.svg)

---

## Output 1 — LC 349: each common value once

### Java code

```java
class Solution {
    public int[] intersection(int[] a1, int[] a2) {
        ArrayList<Integer> res = new ArrayList<>();
        HashMap<Integer, Integer> freqmap = new HashMap<>();
        for (int i = 0; i < a1.length; i++) {
            if (freqmap.containsKey(a1[i]) == false)
                freqmap.put(a1[i], 1);
        }
        for (int i = 0; i < a2.length; i++) {
            if (freqmap.containsKey(a2[i]) == true) {
                res.add(a2[i]);
                freqmap.remove(a2[i]);
            }
        }
        int[] arr = new int[res.size()];
        for (int i = 0; i < arr.length; i++) {
            arr[i] = res.get(i);
        }
        return arr;
    }
}
```

The same idea as a full program that prints the values:

```java
import java.io.*;
import java.util.*;

public class Main {
    public static void gce(int[] a1, int[] a2) {
        HashMap<Integer, Integer> freqmap = new HashMap<>();
        for (int i = 0; i < a1.length; i++) {
            if (freqmap.containsKey(a1[i]) == false)
                freqmap.put(a1[i], 1);
        }
        for (int i = 0; i < a2.length; i++) {
            if (freqmap.containsKey(a2[i]) == true) {
                System.out.println(a2[i]);
                freqmap.remove(a2[i]);
            }
        }
    }

    public static void main(String[] args) throws Exception {
        Scanner scn = new Scanner(System.in);
        int n1 = scn.nextInt();

        int[] a1 = new int[n1];
        for (int i = 0; i < n1; i++) {
            a1[i] = scn.nextInt();
        }
        int n2 = scn.nextInt();
        int[] a2 = new int[n2];
        for (int i = 0; i < n2; i++) {
            a2[i] = scn.nextInt();
        }
        gce(a1, a2);
    }
}
```

### The logic

- Put every value of `a1` into the map. Only "is it there?" matters, so the frequency is always 1 and is never increased.
- Go through `a2`. If the value is in the map, add it to the result and **remove it from the map**.
- The next copy of the same value is not found any more, so it is not added twice.

![LC 349 logic: find it, then delete it](svgs/ia_logic.svg)

### Dry run

![LC 349 dry run](svgs/ia_dry.svg)

### Time and space complexity

- **Time:** `O(n + m)`, one pass over each array.
- **Space:** `O(n)` for the map.

![LC 349 edge cases](svgs/iaedge_cases.svg)

---

## Output 2 — LC 350: with repetitions

### Java code

```java
class Solution {
    public int[] intersect(int[] a1, int[] a2) {
        HashMap<Integer, Integer> freqmap = new HashMap<>();
        ArrayList<Integer> al = new ArrayList<>();
        for (int i = 0; i < a1.length; i++) {
            if (freqmap.containsKey(a1[i]) == false)
                freqmap.put(a1[i], 1);
            else {
                int val = freqmap.get(a1[i]);
                val++;
                freqmap.put(a1[i], val);
            }
        }
        for (int i = 0; i < a2.length; i++) {
            if (freqmap.containsKey(a2[i]) == true) {
                al.add(a2[i]);
                int val = freqmap.get(a2[i]);
                val--;
                if (val == 0)
                    freqmap.remove(a2[i]);
                else
                    freqmap.put(a2[i], val);
            }
        }
        int[] res = new int[al.size()];
        for (int i = 0; i < res.length; i++) {
            res[i] = al.get(i);
        }
        return res;
    }
}
```

### The logic

- Count the frequency of every value in `a1`. The frequency is the number of copies that are still available.
- Go through `a2`. If the value is in the map, add it to the result and use one copy: decrease the frequency by 1.
- If the frequency becomes 0, remove the key. Otherwise put the smaller frequency back.

![LC 350 logic: frequency is the number of copies still available](svgs/ib_logic.svg)

### Dry run

![LC 350 dry run](svgs/ib_dry.svg)

### Time and space complexity

- **Time:** `O(n + m)`
- **Space:** `O(n)` for the map.

![LC 350 edge cases](svgs/ibedge_cases.svg)

---

## Two pointers — when both arrays are sorted

If the arrays are already sorted, no HashMap is needed. This solution gives **Output 2** (with repetitions).

### Java code

```java
// Two-pointer approach (when a1 and a2 are already sorted)
public static List<Integer> intersectSorted(int[] a1, int[] a2) {
    List<Integer> res = new ArrayList<>();
    int i = 0, j = 0;
    while (i < a1.length && j < a2.length) {
        if (a1[i] == a2[j]) {
            res.add(a1[i]);
            i++;
            j++;
        } else if (a1[i] < a2[j]) {
            i++; // advance smaller side
        } else {
            j++; // advance smaller side
        }
    }
    return res;
}
```

### The logic

Use one pointer in each array:
- **Equal:** a common element. Add it and move **both** pointers.
- **Not equal:** move the pointer of the **smaller** value. It can never find a partner, because everything later in the other array is even larger.
- Stop when one array is finished.

![Two pointers logic: the smaller side moves](svgs/tp_logic.svg)

### Dry run

```
a1 = 1, 1, 1, 2, 2, 2, 2, 2, 3, 3, 4, 5, 6
a2 = 1, 1, 2, 2, 3, 4, 4, 4, 7
```

![Two pointers dry run](svgs/tp_dry.svg)

### Time and space complexity

- **Time:** `O(n + m)`, because each pointer only moves forward.
- **Space:** `O(1)` extra, without the result.
- If the arrays are **not** sorted, sorting them first costs `O(n log n + m log m)`.

![Two pointers edge cases](svgs/tpedge_cases.svg)

---

# Reading input with Scanner

For the input line `abc def`:

```java
String s1 = scn.next();       // "abc"      stops at the space
String s2 = scn.nextLine();   // " def"     reads the REST of the same line
```

If `nextLine()` is called first, it reads the full line `"abc def"`.

**Common mistake:** after `nextInt()` or `next()`, the end of the line is still waiting. The following `nextLine()` then returns only the rest of that line, which is often empty. Call `nextLine()` once more to get the next line.
