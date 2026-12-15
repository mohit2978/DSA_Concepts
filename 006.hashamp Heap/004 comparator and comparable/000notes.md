# Comparable and Comparator

1. `toString()`: how an object is printed
2. `Comparable`: the natural order, written inside the class
3. `Comparator`: more orders, written outside the class
4. Sorting by name with `String.compareTo`
5. A generic priority queue that supports both

---

# Part 1. toString()

A class `Student` has the attributes `name`, `height` and `weight`:

```java
Student s = new Student("A", 179, 80);
//                        ↑ height  ↑ weight
```

`System.out.println(s)` prints whatever `s.toString()` returns. Without our own `toString()`, Java prints the class name and a hash code, for example `Main$Student@4517d9a3`, and not the data.

So we override it. It must be `public String toString()`: **not** `static`, and it returns a `String`. To print the data, it returns:

```java
this.name + " " + this.ht + " " + this.wt;
```

> **Correction:** the old text wrote `public static toString()`. This does not compile: `toString` must not be static, and it needs the return type `String`.

```java
static class Student {
    String name;
    int ht;
    int wt;

    Student(String name, int ht, int wt) {
        this.name = name;
        this.ht = ht;
        this.wt = wt;
    }

    public String toString() {
        return this.name + "-> " + this.ht + "," + this.wt;
    }
}

public static void main(String[] args) throws Exception {
    Student s = new Student("A", 179, 80);
    System.out.println(s);
}
```

Output: `A-> 179,80`

![toString: what println prints](svgs/cc_tostring.svg)

---

# Part 2. Comparable: the natural order

We have an array of students and want them ordered by height:

```java
Student[] students = new Student[5];
students[0] = new Student("A", 180, 75);
students[1] = new Student("B", 150, 85);
students[2] = new Student("C", 185, 72);
students[3] = new Student("D", 165, 65);
students[4] = new Student("E", 177, 55);
```

A `PriorityQueue` of objects must know how to compare two of them. One way: the class implements **`Comparable`** and its method `compareTo`.

**`a.compareTo(b)` returns an `int`. Only its sign matters:**

| Result | Meaning |
|---|---|
| negative | `a` comes first (higher priority) |
| zero | equal |
| positive | `b` comes first |

`return this.ht - other.ht;` puts the smaller height first.

![Comparable: compareTo and its sign](svgs/cc_comparable.svg)

### Full program

```java
import java.util.*;

public class Main {
    static class Student implements Comparable<Student> {
        String name;
        int ht;
        int wt;

        Student(String name, int ht, int wt) {
            this.name = name;
            this.ht = ht;
            this.wt = wt;
        }

        public String toString() {
            return this.name + " " + this.ht + " " + this.wt;
        }

        public int compareTo(Student other) {
            return this.ht - other.ht;
        }
    }

    public static void main(String[] args) {
        Student[] s = new Student[5];
        s[0] = new Student("A", 180, 75);
        s[1] = new Student("B", 150, 85);
        s[2] = new Student("C", 185, 72);
        s[3] = new Student("D", 165, 65);
        s[4] = new Student("E", 177, 55);

        PriorityQueue<Student> pq = new PriorityQueue<>();
        for (var stu : s) {
            pq.add(stu);
        }

        while (pq.size() > 0) {
            Student s1 = pq.peek();
            pq.remove();
            System.out.println(s1);
        }
    }
}
```

**Output:** `B 150 85`, `D 165 65`, `E 177 55`, `A 180 75`, `C 185 72`

A `PriorityQueue` does **not** sort its elements inside. It only keeps the smallest at the top. Removing the elements one by one gives them in sorted order.

![A PriorityQueue of students by height](svgs/cc_pq_dry.svg)

---

# Part 3. Comparator: more than one order

`compareTo` can have only **one** order. What if we need students by height in one place and by weight in another?

A **`Comparator`** is a **separate class** with the method `compare(s1, s2)`. It is outside `Student`, so it gets both students as parameters and does not use `this`:

```java
static class StudentWeightComparator implements Comparator<Student> {
    public int compare(Student s1, Student s2) {
        return s1.wt - s2.wt;
    }
}
```

- `s1.wt > s2.wt` → positive → `s2` first
- `s1.wt < s2.wt` → negative → `s1` first

> **Correction:** the fields are called `wt` and `ht`. The old snippet used `s1.weight`, which does not compile.

A `PriorityQueue` that gets a Comparator uses it **instead of** `compareTo`:

```java
PriorityQueue<Student> pqHt = new PriorityQueue<>();
PriorityQueue<Student> pqWt = new PriorityQueue<>(new StudentWeightComparator());
```

| | Comparable | Comparator |
|---|---|---|
| Where | inside the class | in a separate class |
| Method | `compareTo(other)` | `compare(s1, s2)` |
| How many | one order (the natural order) | as many as you want |
| Used by | `new PriorityQueue<>()` | `new PriorityQueue<>(new MyComparator())` |

![Comparator: a second order outside the class](svgs/cc_comparator.svg)

### Full example: 2 orders, 2 PriorityQueues

```java
import java.util.*;

public class Main {
    static class Student implements Comparable<Student> {
        String name;
        int ht;
        int wt;

        Student(String name, int ht, int wt) {
            this.name = name;
            this.ht = ht;
            this.wt = wt;
        }

        public String toString() {
            return this.name + " " + this.ht + " " + this.wt;
        }

        public int compareTo(Student other) {
            return this.ht - other.ht;
        }
    }

    static class stuwtcomparator implements Comparator<Student> {
        public int compare(Student s1, Student s2) {
            return s1.wt - s2.wt;
        }
    }

    public static void main(String[] args) {
        Student[] s = new Student[5];
        s[0] = new Student("A", 180, 75);
        s[1] = new Student("B", 150, 85);
        s[2] = new Student("C", 185, 72);
        s[3] = new Student("D", 165, 65);
        s[4] = new Student("E", 177, 55);

        PriorityQueue<Student> pqht = new PriorityQueue<>();
        PriorityQueue<Student> pqwt = new PriorityQueue<>(new stuwtcomparator());

        for (var stu : s) {
            pqht.add(stu);
            pqwt.add(stu);
        }

        System.out.println("Sort on base of height");
        while (pqht.size() > 0) {
            Student s1 = pqht.peek();
            System.out.println(s1);
            pqht.remove();
        }

        System.out.println("Sort on base of weight");
        while (pqwt.size() > 0) {
            Student s1 = pqwt.remove();
            System.out.println(s1);
        }
    }
}
```

**Output:**

```
Sort on base of height      Sort on base of weight
B 150 85                    E 177 55
D 165 65                    D 165 65
E 177 55                    C 185 72
A 180 75                    A 180 75
C 185 72                    B 150 85
```

> **Correction:** the old output showed a fourth number (marks) in every line. This program has no marks. The output above is what it really prints.

### 3 orders: height, weight and marks

Height is the natural order (`Comparable`). Weight and marks get one `Comparator` each, so there are three PriorityQueues:

```java
import java.util.*;

public class Main {
    static class Student implements Comparable<Student> {
        String name;
        int wt;
        int ht;
        int marks;

        Student(String name, int ht, int wt, int marks) {
            this.name = name;
            this.wt = wt;
            this.ht = ht;
            this.marks = marks;
        }

        public String toString() {
            return this.name + " " + this.ht + " " + this.wt + " " + this.marks;
        }

        public int compareTo(Student other) {
            return this.ht - other.ht;
        }
    }

    static class stuwtcompare implements Comparator<Student> {
        public int compare(Student s1, Student s2) {
            return s1.wt - s2.wt;
        }
    }

    static class stumarkscompare implements Comparator<Student> {
        public int compare(Student s1, Student s2) {
            return s1.marks - s2.marks;
        }
    }

    public static void main(String[] args) {
        Student[] s = new Student[5];
        s[0] = new Student("A", 180, 75, 90);
        s[1] = new Student("B", 150, 85, 33);
        s[2] = new Student("C", 185, 72, 99);
        s[3] = new Student("D", 165, 65, 75);
        s[4] = new Student("E", 177, 55, 88);

        PriorityQueue<Student> pqht = new PriorityQueue<>();
        PriorityQueue<Student> pqwt = new PriorityQueue<>(new stuwtcompare());
        PriorityQueue<Student> pqmarks = new PriorityQueue<>(new stumarkscompare());

        for (var val : s) {
            pqht.add(val);
            pqwt.add(val);
            pqmarks.add(val);
        }

        System.out.println("sort according to height");
        while (pqht.size() > 0) {
            Student s1 = pqht.peek();
            System.out.println(s1);
            pqht.remove();
        }

        System.out.println("sort according to weight");
        while (pqwt.size() > 0) {
            Student s1 = pqwt.remove();
            System.out.println(s1);
        }

        System.out.println("sort according to marks");
        while (pqmarks.size() > 0) {
            Student s1 = pqmarks.remove();
            System.out.println(s1);
        }
    }
}
```

**Output:**

```
sort according to height:  B D E A C
sort according to weight:  E D C A B
sort according to marks:   B D E A C
```

---

# Part 4. Sorting by name: String.compareTo

`String` already implements `Comparable<String>`. Its `compareTo` compares character by character:
- The first **different** character decides: `"apple".compareTo("apricot")` = `'p' - 'r'` = −2.
- If one word ends first, the shorter word comes first: `"app".compareTo("apple")` = 3 − 5 = −2.
- Capital letters come before small letters: `"B".compareTo("a")` = 66 − 97 = −31.

```java
/*
 * public int compareTo(String anotherString) { ... }
 */
```

So to order students by name, we use it inside our own `compareTo`:

```java
public int compareTo(Student other) {
    return this.name.compareTo(other.name);
}
```

**Output (by name):** `A`, `B`, `C`, `D`, `E`

![String compareTo: sorting by name](svgs/cc_string.svg)

---

# Part 5. A generic priority queue from scratch

### First version: only for int

The same min heap as in the heap implementation notes:

```java
public static class PriorityQueue {
    ArrayList<Integer> data;

    public PriorityQueue() {
        data = new ArrayList<>();
    }

    public void swap(int i, int j) {
        int ith = data.get(i);
        int jth = data.get(j);
        data.set(i, jth);
        data.set(j, ith);
    }

    public void upheapify(int i) {
        if (i == 0) return;
        int pari = (i - 1) / 2;
        int pardata = data.get(pari);
        int cdata = data.get(i);
        if (pardata > cdata) {
            swap(i, pari);
            upheapify(pari);
        }
    }

    public void add(int val) {
        if (data.size() == 0) {
            data.add(val);
            return;
        }
        data.add(val);
        upheapify(data.size() - 1);
    }

    public void downheapify(int i) {
        int li = 2 * i + 1;
        int ri = 2 * i + 2;
        int priority = i;
        if (li < data.size() && data.get(li) < data.get(priority))
            priority = li;
        if (ri < data.size() && data.get(ri) < data.get(priority))
            priority = ri;
        if (priority != i) {
            swap(priority, i);
            downheapify(priority);
        }
    }

    public int remove() {
        if (data.size() == 0) {
            System.out.println("Underflow");
            return -1;
        }
        if (data.size() == 1) {
            return data.remove(0);
        }
        swap(data.size() - 1, 0);
        int rval = data.remove(data.size() - 1);
        downheapify(0);
        return rval;
    }

    public int peek() {
        if (data.size() == 0) {
            System.out.println("Underflow");
            return -1;
        }
        return data.get(0);
    }

    public int size() {
        return data.size();
    }
}
```

### Make it generic: MyPriorityQueue&lt;T&gt;

`<T>` means: the type is chosen when the queue is created. The ArrayList becomes `ArrayList<T>`, and `swap` uses `T`:

```java
public static class MyPriorityQueue<T> {
    ArrayList<T> data;

    public MyPriorityQueue() {
        data = new ArrayList<>();
    }

    // public MyPriorityQueue(int[] arr) {
    //     data = new ArrayList<>();
    //     for(int val: arr){
    //         data.add(val);
    //     }
    //     for(int i = data.size() / 2 - 1; i >= 0; i--){
    //         downheapify(i);
    //     }
    // }

    public void add(T val) {
        data.add(val);
        upheapify(data.size() - 1);
    }

    public void swap(int i, int j) {
        T ith = data.get(i);
        T jth = data.get(j);
        data.set(i, jth);
        data.set(j, ith);
    }
}
```

`add` takes a `T`, and `remove` and `peek` return a `T`. For an empty queue they return `null`:

```java
public T remove() {
    if (data.size() == 0) {
        System.out.println("Underflow");
        return null;
    }
    // ...
}

public T peek() {
    // write your code
}
```

### Comparing two T values

`T` can be any class, so `<` cannot be used. Every comparison goes through one function, `isSmaller(i, j)`: is the element at index `i` smaller than the element at index `j`?
- If a **Comparator** was given, use it.
- Otherwise, use the **Comparable** of `T`.

```java
boolean isSmaller(int i, int j) {
    T ith = data.get(i);
    T jth = data.get(j);

    if (cmptr != null) {
        if (cmptr.compare(ith, jth) < 0) {
            return true;
        } else {
            return false;
        }
    } else {
        Comparable cith = (Comparable) ith;
        Comparable cjth = (Comparable) jth;
        if (cith.compareTo(cjth) < 0) {
            return true;
        } else {
            return false;
        }
    }
}
```

The queue keeps the Comparator in a field. The constructor without a parameter sets it to `null`, and the constructor with a Comparator stores it:

```java
public static class MyPriorityQueue<T> {
    ArrayList<T> data;
    Comparator cmptr;

    public MyPriorityQueue() {
        data = new ArrayList<>();
        cmptr = null;
    }

    public MyPriorityQueue(Comparator cmptr) {
        data = new ArrayList<>();
        this.cmptr = cmptr;
    }
}
```

`upheapify` and `downheapify` now call `isSmaller` with **indexes** (for example `isSmaller(li, priority)`), not with values:

```java
public void upheapify(int i) {
    if (i == 0) return;
    int pari = (i - 1) / 2;
    if (issmaller(i, pari)) {
        swap(i, pari);
        upheapify(pari);
    }
}

public void downheapify(int i) {
    int li = 2 * i + 1;
    int ri = 2 * i + 2;
    int priority = i;
    if (li < data.size() && issmaller(li, priority))
        priority = li;
    if (ri < data.size() && issmaller(ri, priority))
        priority = ri;
    if (priority != i) {
        swap(priority, i);
        downheapify(priority);
    }
}
```

![The generic priority queue: Comparator or Comparable](svgs/cc_generic.svg)

### Full MyPriorityQueue&lt;T&gt;

```java
public static class MyPriorityQueue<T> {
    ArrayList<T> data;
    Comparator cmp;

    public MyPriorityQueue() {
        data = new ArrayList<>();
        cmp = null;
    }

    public MyPriorityQueue(Comparator cmp) {
        data = new ArrayList<>();
        this.cmp = cmp;
    }

    public void swap(int i, int j) {
        T ith = data.get(i);
        T jth = data.get(j);
        data.set(i, jth);
        data.set(j, ith);
    }

    boolean issmaller(int i, int j) {
        T ith = data.get(i);
        T jth = data.get(j);
        if (cmp != null) {
            if (cmp.compare(ith, jth) < 0) return true;
            else return false;
        } else {
            Comparable cith = (Comparable) ith;
            Comparable cjth = (Comparable) jth;
            if (cith.compareTo(cjth) < 0) return true;
            else return false;
        }
    }

    public void upheapify(int i) {
        if (i == 0) return;
        int pari = (i - 1) / 2;
        if (issmaller(i, pari)) {
            swap(i, pari);
            upheapify(pari);
        }
    }

    public void add(T val) {
        if (data.size() == 0) {
            data.add(val);
            return;
        }
        data.add(val);
        upheapify(data.size() - 1);
    }

    public void downheapify(int i) {
        int li = 2 * i + 1;
        int ri = 2 * i + 2;
        int priority = i;
        if (li < data.size() && issmaller(li, priority))
            priority = li;
        if (ri < data.size() && issmaller(ri, priority))
            priority = ri;
        if (priority != i) {
            swap(priority, i);
            downheapify(priority);
        }
    }

    public T remove() {
        if (data.size() == 0) {
            System.out.println("Underflow");
            return null;
        }
        if (data.size() == 1) {
            return data.remove(0);
        }
        swap(data.size() - 1, 0);
        T rval = data.remove(data.size() - 1);
        downheapify(0);
        return rval;
    }

    public T peek() {
        if (data.size() == 0) {
            System.out.println("Underflow");
            return null;
        }
        return data.get(0);
    }

    public int size() {
        return data.size();
    }
}
```

### Student with 3 Comparators

The natural order (`Comparable`) is now the **name**. Height, weight and marks get a `Comparator` each:

```java
static class Student implements Comparable<Student> {
    String name;
    int wt;
    int ht;
    int marks;

    Student(String name, int ht, int wt, int marks) {
        this.name = name;
        this.ht = ht;
        this.wt = wt;
        this.marks = marks;
    }

    public String toString() {
        return this.name + " " + this.ht + " " + this.wt + " " + this.marks;
    }

    public int compareTo(Student other) {
        return this.name.compareTo(other.name);
    }
}

static class compareht implements Comparator<Student> {
    public int compare(Student s1, Student s2) {
        return s1.ht - s2.ht;
    }
}

static class comparewt implements Comparator<Student> {
    public int compare(Student s1, Student s2) {
        return s1.wt - s2.wt;
    }
}

static class comparemarks implements Comparator<Student> {
    public int compare(Student s1, Student s2) {
        return s1.marks - s2.marks;
    }
}
```

### main

```java
public static void main(String[] args) {
    Student[] s = new Student[5];
    s[0] = new Student("E", 180, 75, 90);
    s[1] = new Student("O", 150, 85, 33);
    s[2] = new Student("R", 185, 72, 99);
    s[3] = new Student("M", 165, 65, 75);
    s[4] = new Student("A", 177, 55, 88);

    MyPriorityQueue<Student> pqname = new MyPriorityQueue<>();
    MyPriorityQueue<Student> pqht = new MyPriorityQueue<>(new compareht());
    MyPriorityQueue<Student> pqwt = new MyPriorityQueue<>(new comparewt());
    MyPriorityQueue<Student> pqmarks = new MyPriorityQueue<>(new comparemarks());

    for (var stu : s) {
        pqname.add(stu);
        pqht.add(stu);
        pqwt.add(stu);
        pqmarks.add(stu);
    }

    System.out.println("Sort on base of name");
    while (pqname.size() > 0) {
        var val = pqname.remove();
        System.out.println(val);
    }

    System.out.println("Sort on base of height");
    while (pqht.size() > 0) {
        var val = pqht.remove();
        System.out.println(val);
    }

    System.out.println("Sort on base of weight");
    while (pqwt.size() > 0) {
        var val = pqwt.remove();
        System.out.println(val);
    }

    System.out.println("Sort on base of marks");
    while (pqmarks.size() > 0) {
        var val = pqmarks.remove();
        System.out.println(val);
    }
}
```

**Output:**

```
Sort on base of name    Sort on base of height    Sort on base of weight    Sort on base of marks
A 177 55 88             O 150 85 33               A 177 55 88               O 150 85 33
E 180 75 90             M 165 65 75               M 165 65 75               M 165 65 75
M 165 65 75             A 177 55 88               R 185 72 99               A 177 55 88
O 150 85 33             E 180 75 90               E 180 75 90               E 180 75 90
R 185 72 99             R 185 72 99               O 150 85 33               R 185 72 99
```

### Why does Comparable need a cast, but Comparator does not?

- `cmp` has the type `Comparator`, so the compiler knows that `cmp.compare(ith, jth)` exists. No cast is needed.
- `T` has no bound, so the compiler does not know that a `T` has a `compareTo` method. That is why `ith` is cast to `Comparable` first. If `T` does not implement `Comparable` and no Comparator was given, this cast fails with a `ClassCastException`.
- With `class MyPriorityQueue<T extends Comparable<T>>` no cast would be needed, but then the queue could not be used for classes that have only a Comparator.

### Reverse order and overflow

- `Collections.reverseOrder()` returns a Comparator with the opposite order. The largest gets the highest priority, so the queue becomes a **max heap**: `new PriorityQueue<>(Collections.reverseOrder())`.
- `return a - b;` can **overflow** for very large or very small values. For example, `Integer.MIN_VALUE - 5` gives a positive number, so the order becomes wrong. `Integer.compare(a, b)` is always safe. For heights, weights and marks, `a - b` is fine.

![Overflow and reverse order](svgs/cc_overflow.svg)

### Time and space complexity of MyPriorityQueue&lt;T&gt;

- **Time:** `add` and `remove` are `O(log n)`, the same as in the heap implementation notes. `isSmaller` is `O(1)`, one `compare` or `compareTo` call, so it does not change this. `peek` and `size` are `O(1)`.
- **Space:** `O(n)` for the `ArrayList<T>`.

![Comparable and Comparator edge cases](svgs/ccedge_cases.svg)
