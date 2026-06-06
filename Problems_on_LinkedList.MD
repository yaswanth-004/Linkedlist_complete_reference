# 🔗 Linked List — Complete Reference Guide

> **A Linked List is a linear data structure where elements (nodes) are stored at non-contiguous memory locations, connected through pointers.**

---

## 📚 Table of Contents

**Part 0 — What is a Linked List?**
1. [What is a Linked List?](#1-what-is-a-linked-list)
2. [Types of Linked Lists](#2-types-of-linked-lists)

**Part 1 — Node Structure & Memory**
3. [Node Structure](#3-node-structure)
4. [Memory Representation](#4-memory-representation)
5. [Array vs Linked List](#5-array-vs-linked-list)

**Part 2 — Basic Operations**
6. [Insertion](#6-insertion)
7. [Deletion](#7-deletion)
8. [Search & Traverse](#8-search--traverse)
9. [Java Code — Basic Operations](#9-java-code--basic-operations)

**Part 3 — Reversal**
10. [Reverse a Linked List — Iterative](#10-reverse-a-linked-list--iterative)
11. [Reverse a Linked List — Recursive](#11-reverse-a-linked-list--recursive)
12. [Stack Trace — Recursive Reversal](#12-stack-trace--recursive-reversal)
13. [Java Code — Reversal](#13-java-code--reversal)

**Part 4 — Floyd's Cycle Detection**
14. [What is a Cycle?](#14-what-is-a-cycle)
15. [Floyd's Tortoise & Hare Algorithm](#15-floyds-tortoise--hare-algorithm)
16. [Finding Cycle Start Node](#16-finding-cycle-start-node)
17. [Java Code — Cycle Detection](#17-java-code--cycle-detection)

**Part 5 — Merge Sort & Merge Two Sorted Lists**
18. [Merge Two Sorted Linked Lists](#18-merge-two-sorted-linked-lists)
19. [Merge Sort on Linked List](#19-merge-sort-on-linked-list)
20. [Recursion Tree — Merge Sort](#20-recursion-tree--merge-sort)
21. [Java Code — Merge Sort](#21-java-code--merge-sort)

**Part 6 — Two Pointer Problems**
22. [Find Middle Node](#22-find-middle-node)
23. [Nth Node from End](#23-nth-node-from-end)
24. [Intersection of Two Linked Lists](#24-intersection-of-two-linked-lists)
25. [Java Code — Two Pointer Problems](#25-java-code--two-pointer-problems)

**Part 7 — Interview Preparation**
26. [Common Errors & Pitfalls](#26-common-errors--pitfalls)
27. [Interview Preparation Guide](#27-interview-preparation-guide)

---

# PART 0 — WHAT IS A LINKED LIST?

## 1. What is a Linked List?

A **Linked List** is a sequence of **nodes** where each node stores:
1. **Data** — the actual value
2. **Pointer(s)** — reference(s) to the next (and/or previous) node

```
Singly Linked List with values [10 → 20 → 30 → 40]:

  HEAD
   │
   ▼
 ┌────┬────┐    ┌────┬────┐    ┌────┬────┐    ┌────┬──────┐
 │ 10 │  ──┼───►│ 20 │  ──┼───►│ 30 │  ──┼───►│ 40 │ NULL │
 └────┴────┘    └────┴────┘    └────┴────┘    └────┴──────┘
  Node 1         Node 2         Node 3         Node 4 (tail)
```

### Key Properties

| Property | Value |
|----------|-------|
| Dynamic size | Grows/shrinks at runtime |
| Memory | Non-contiguous (scattered in heap) |
| Access | Sequential only (no random access) |
| Head pointer | Entry point to the list |
| Tail node | Points to `null` (end of list) |

---

## 2. Types of Linked Lists

### Singly Linked List
Each node has one pointer → **next**.

```
HEAD → [A|→] → [B|→] → [C|→] → [D|NULL]
```

### Doubly Linked List
Each node has two pointers → **prev** and **next**.

```
HEAD → [NULL|A|→] ↔ [←|B|→] ↔ [←|C|→] ↔ [←|D|NULL] ← TAIL
```

### Circular Singly Linked List
Last node's **next** points back to **head** (no `null`).

```
HEAD → [A|→] → [B|→] → [C|→] → [D|→]
  ▲                                │
  └────────────────────────────────┘
```

### Circular Doubly Linked List
Last node's **next** = head, head's **prev** = last node.

```
   ┌──────────────────────────────────────┐
   ▼                                      │
HEAD → [←|A|→] ↔ [←|B|→] ↔ [←|C|→] ↔ [←|D|→]
         ▲                                │
         └────────────────────────────────┘
```

---

# PART 1 — NODE STRUCTURE & MEMORY

## 3. Node Structure

### Singly Linked List Node

```java
class Node {
    int data;       // The value stored
    Node next;      // Reference to the next node

    Node(int data) {
        this.data = data;
        this.next = null;  // New node points to nothing
    }
}
```

### Doubly Linked List Node

```java
class DNode {
    int data;
    DNode prev;   // Reference to previous node
    DNode next;   // Reference to next node

    DNode(int data) {
        this.data = data;
        this.prev = null;
        this.next = null;
    }
}
```

### LinkedList Wrapper Class

```java
class LinkedList {
    Node head;    // Entry point — reference to first node

    LinkedList() {
        this.head = null;  // Empty list
    }
}
```

---

## 4. Memory Representation

When you create a Linked List, nodes are allocated on the **heap** at arbitrary memory addresses. The `next` pointer stores the **memory address** of the following node.

### Example: List [10 → 20 → 30]

```
Heap Memory (addresses are illustrative):

Address  │ Content
─────────┼──────────────────────────────
0x100    │  data=10,  next=0x250   ← Node 1 (head points here)
0x101    │  (padding)
...      │
0x250    │  data=20,  next=0x480   ← Node 2
0x251    │  (padding)
...      │
0x480    │  data=30,  next=null    ← Node 3 (tail)
0x481    │  (padding)

Stack:
  head = 0x100    ← The head variable holds address of first node
```

### Java Variable Representation

```
LinkedList object:
  head ──────────────────────────────────────────────────────┐
                                                              │
Node objects on heap:                                         │
  ┌──────────────────┐    ┌──────────────────┐    ┌──────────▼─────────┐
  │ Node@0x100       │    │ Node@0x250       │    │ Node@0x480         │
  │ data = 10        │    │ data = 20        │    │ data = 30          │
  │ next = 0x250 ────┼───►│ next = 0x480 ───┼───►│ next = null        │
  └──────────────────┘    └──────────────────┘    └────────────────────┘
         ▲
    head points here
```

### What Happens When a Node is Deleted?

```
Delete node with data=20 from [10 → 20 → 30]:

Before:  head → [10|0x250] → [20|0x480] → [30|null]

Step:    node(10).next = node(20).next   (skip over node 20)
         i.e. node(10).next = 0x480

After:   head → [10|0x480] → [30|null]
         Node @0x250 (data=20) is now unreachable → garbage collected
```

---

## 5. Array vs Linked List

```
┌──────────────────────┬────────────────────────┬────────────────────────┐
│ Operation            │ Array                  │ Linked List            │
├──────────────────────┼────────────────────────┼────────────────────────┤
│ Access by index      │ O(1) ← direct          │ O(n) ← traverse        │
│ Insert at beginning  │ O(n) ← shift elements  │ O(1) ← update head     │
│ Insert at end        │ O(1) amortized          │ O(n) or O(1) with tail │
│ Insert at middle     │ O(n) ← shift elements  │ O(n) traverse + O(1)   │
│ Delete at beginning  │ O(n) ← shift elements  │ O(1) ← update head     │
│ Delete at middle     │ O(n) ← shift elements  │ O(n) traverse + O(1)   │
│ Search               │ O(n) linear / O(log n) │ O(n)                   │
│ Memory               │ Contiguous, fixed size  │ Non-contiguous, dynamic│
│ Cache performance    │ Excellent (locality)    │ Poor (scattered)       │
│ Extra memory per el  │ None                    │ One pointer (8 bytes)  │
└──────────────────────┴────────────────────────┴────────────────────────┘

Use Array when:    → frequent random access, known size, cache matters
Use Linked List when: → frequent insertions/deletions at head, unknown size
```

---

# PART 2 — BASIC OPERATIONS

## 6. Insertion

Three positions: **at head**, **at tail**, **at a given position**.

### Insert at Head — O(1)

```
Before: HEAD → [20] → [30] → null
Insert 10 at head:

Step 1: Create new node(10)
Step 2: new_node.next = head       →  [10] → [20] → [30] → null
Step 3: head = new_node

After: HEAD → [10] → [20] → [30] → null
```

### Insert at Tail — O(n)

```
Before: HEAD → [10] → [20] → null
Insert 30 at tail:

Step 1: Traverse to last node (node where next == null) → node(20)
Step 2: last_node.next = new_node(30)

After: HEAD → [10] → [20] → [30] → null
```

### Insert at Position k — O(k)

```
Before: HEAD → [10] → [20] → [40] → null
Insert 30 at position 2 (0-indexed):

Step 1: Traverse to node at position k-1 → node(20)
Step 2: new_node.next = node(20).next    →  [30] → [40]
Step 3: node(20).next = new_node         →  [20] → [30] → [40]

After: HEAD → [10] → [20] → [30] → [40] → null
```

---

## 7. Deletion

### Delete at Head — O(1)

```
Before: HEAD → [10] → [20] → [30] → null
Delete head:

Step 1: head = head.next

After: HEAD → [20] → [30] → null
       Node(10) is garbage collected
```

### Delete at Tail — O(n)

```
Before: HEAD → [10] → [20] → [30] → null
Delete tail:

Step 1: Traverse to second-to-last node → node(20)
Step 2: node(20).next = null

After: HEAD → [10] → [20] → null
```

### Delete by Value — O(n)

```
Before: HEAD → [10] → [20] → [30] → null
Delete node with value 20:

Step 1: Find node BEFORE the target → node(10)
Step 2: node(10).next = node(10).next.next  →  node(30)

After: HEAD → [10] → [30] → null
```

---

## 8. Search & Traverse

### Linear Search — O(n)

```
Search for value 30 in [10 → 20 → 30 → 40]:

current = head (10) → data==30? NO → move to next
current = node(20)  → data==30? NO → move to next
current = node(30)  → data==30? YES → return node (or index 2)
```

### Traverse (Print All) — O(n)

```
current = head
while current != null:
    print current.data
    current = current.next

Output: 10 20 30 40
```

---

## 9. Java Code — Basic Operations

```java
public class LinkedList {

    // ─── Node Definition ──────────────────────────────────────────
    static class Node {
        int data;
        Node next;

        Node(int data) {
            this.data = data;
            this.next = null;
        }
    }

    Node head;

    // ─── INSERT ───────────────────────────────────────────────────

    // Insert at head — O(1)
    public void insertAtHead(int data) {
        Node newNode = new Node(data);
        newNode.next = head;  // New node points to old head
        head = newNode;       // Head now points to new node
    }

    // Insert at tail — O(n)
    public void insertAtTail(int data) {
        Node newNode = new Node(data);
        if (head == null) {         // Empty list edge case
            head = newNode;
            return;
        }
        Node current = head;
        while (current.next != null) {  // Walk to last node
            current = current.next;
        }
        current.next = newNode;     // Last node points to new node
    }

    // Insert at position (0-indexed) — O(k)
    public void insertAtPosition(int data, int position) {
        if (position == 0) {
            insertAtHead(data);
            return;
        }
        Node newNode = new Node(data);
        Node current = head;
        for (int i = 0; i < position - 1; i++) {
            if (current == null) throw new IndexOutOfBoundsException("Position out of range");
            current = current.next;
        }
        newNode.next = current.next;  // New node points to next
        current.next = newNode;       // Previous node points to new node
    }

    // ─── DELETE ───────────────────────────────────────────────────

    // Delete at head — O(1)
    public void deleteAtHead() {
        if (head == null) return;
        head = head.next;  // Head jumps over deleted node
    }

    // Delete at tail — O(n)
    public void deleteAtTail() {
        if (head == null) return;
        if (head.next == null) { head = null; return; }  // One element
        Node current = head;
        while (current.next.next != null) {  // Stop at second-to-last
            current = current.next;
        }
        current.next = null;  // Cut off last node
    }

    // Delete by value (first occurrence) — O(n)
    public void deleteByValue(int data) {
        if (head == null) return;
        if (head.data == data) { head = head.next; return; }  // Head match

        Node current = head;
        while (current.next != null) {
            if (current.next.data == data) {
                current.next = current.next.next;  // Skip the target node
                return;
            }
            current = current.next;
        }
        System.out.println(data + " not found in list.");
    }

    // ─── SEARCH ───────────────────────────────────────────────────

    // Search for value — returns index or -1 if not found — O(n)
    public int search(int data) {
        Node current = head;
        int index = 0;
        while (current != null) {
            if (current.data == data) return index;
            current = current.next;
            index++;
        }
        return -1;
    }

    // ─── TRAVERSE ─────────────────────────────────────────────────

    // Print all elements — O(n)
    public void printList() {
        Node current = head;
        System.out.print("HEAD → ");
        while (current != null) {
            System.out.print("[" + current.data + "] → ");
            current = current.next;
        }
        System.out.println("NULL");
    }

    // Return length of list — O(n)
    public int length() {
        int count = 0;
        Node current = head;
        while (current != null) { count++; current = current.next; }
        return count;
    }

    // ─── MAIN ─────────────────────────────────────────────────────
    public static void main(String[] args) {
        LinkedList ll = new LinkedList();

        ll.insertAtTail(20);
        ll.insertAtTail(30);
        ll.insertAtTail(40);
        ll.insertAtHead(10);
        ll.printList();               // HEAD → [10] → [20] → [30] → [40] → NULL

        ll.insertAtPosition(25, 2);
        ll.printList();               // HEAD → [10] → [20] → [25] → [30] → [40] → NULL

        ll.deleteByValue(25);
        ll.printList();               // HEAD → [10] → [20] → [30] → [40] → NULL

        System.out.println("Search 30: index " + ll.search(30));  // 2
        System.out.println("Length: " + ll.length());             // 4
    }
}
```

---

# PART 3 — REVERSAL

## 10. Reverse a Linked List — Iterative

**Goal**: Flip all `next` pointers so the list goes in the opposite direction.

### How It Works — 3 Pointers

```
Use three pointers: prev, current, nextNode

Initial:  prev=null   current=head=[10]   [10]→[20]→[30]→null

Step 1:
  nextNode = current.next     (save [20])
  current.next = prev         ([10] now points to null)
  prev = current              (prev moves to [10])
  current = nextNode          (current moves to [20])

  State: null ← [10]    [20]→[30]→null
                 prev    current

Step 2:
  nextNode = current.next     (save [30])
  current.next = prev         ([20] now points to [10])
  prev = current              (prev moves to [20])
  current = nextNode          (current moves to [30])

  State: null ← [10] ← [20]    [30]→null
                          prev   current

Step 3:
  nextNode = null             (no next)
  current.next = prev         ([30] now points to [20])
  prev = current              (prev moves to [30])
  current = null              (done)

  State: null ← [10] ← [20] ← [30]
                                prev

head = prev = [30]
Result: HEAD → [30] → [20] → [10] → null ✓
```

### Pointer Movement Diagram

```
Original:   HEAD→[10]→[20]→[30]→null

After rev:  HEAD→[30]→[20]→[10]→null

  Each arrow (next pointer) is flipped:
  [10]→[20] becomes [20]→[10]
  [20]→[30] becomes [30]→[20]
  [10]→null stays [10]→null (tail becomes null end)
```

---

## 11. Reverse a Linked List — Recursive

### The Recursive Idea

```
reverse(head):
    BASE: if head == null OR head.next == null → return head

    Recursively reverse the rest of the list (from head.next onward).
    Then make head.next.next point back to head (flip the pointer).
    Set head.next = null (head becomes new tail).
    Return the new head (returned from the base case).
```

### Step-by-Step for [10 → 20 → 30]

```
reverse(10):
  → call reverse(20)
       → call reverse(30)
            → 30.next == null → BASE CASE → return node(30)
            ← newHead = node(30)
       ← Back in reverse(20):
            node(20).next.next = node(20)   →  [30] now points to [20]
            node(20).next = null            →  [20] points to null
            return newHead (30)
  ← Back in reverse(10):
       node(10).next.next = node(10)        →  [20] now points to [10]
       node(10).next = null                 →  [10] points to null
       return newHead (30)

head = 30
Result: [30] → [20] → [10] → null  ✓
```

---

## 12. Stack Trace — Recursive Reversal

For list `[10 → 20 → 30]`:

```
CALL PHASE (going down):
┌──────────────────────────────────────────────────────────┐
│  reverse(node=10)                                        │
│  calls reverse(node=20)                                  │
│  ┌────────────────────────────────────────────────────┐  │
│  │  reverse(node=20)                                  │  │
│  │  calls reverse(node=30)                            │  │
│  │  ┌──────────────────────────────────────────────┐  │  │
│  │  │  reverse(node=30)                            │  │  │
│  │  │  30.next == null → BASE CASE                 │  │  │
│  │  │  return node(30) as newHead                  │  │  │
│  │  └──────────────────────────────────────────────┘  │  │
│  │  ← newHead = node(30) received                     │  │
│  │  node(20).next.next = node(20)  → 30→20            │  │
│  │  node(20).next = null           → 20→null          │  │
│  │  return node(30)                                   │  │
│  └────────────────────────────────────────────────────┘  │
│  ← newHead = node(30) received                           │
│  node(10).next.next = node(10)    → 20→10               │
│  node(10).next = null             → 10→null             │
│  return node(30)                                         │
└──────────────────────────────────────────────────────────┘

RETURN PHASE (unwinding) — list builds in reverse:
  After base: [30]
  After 20:   [30]→[20]→null
  After 10:   [30]→[20]→[10]→null  ← final result
```

---

## 13. Java Code — Reversal

```java
public class ReverseLinkedList {

    static class Node {
        int data;
        Node next;
        Node(int data) { this.data = data; }
    }

    // ─── Iterative Reversal — O(n) time, O(1) space ───────────────
    public static Node reverseIterative(Node head) {
        Node prev    = null;
        Node current = head;

        while (current != null) {
            Node nextNode   = current.next; // Save next before overwriting
            current.next    = prev;          // Flip the pointer
            prev            = current;       // Move prev forward
            current         = nextNode;      // Move current forward
        }
        return prev; // prev is new head when current == null
    }

    // ─── Recursive Reversal — O(n) time, O(n) space (call stack) ──
    public static Node reverseRecursive(Node head) {
        // Base case: empty list or single node
        if (head == null || head.next == null) return head;

        // Recursively reverse everything after head
        Node newHead = reverseRecursive(head.next);

        // Flip the pointer: head.next (currently points forward) should now point back
        head.next.next = head;  // e.g., node(20).next = node(10)
        head.next = null;       // head becomes the new tail

        return newHead; // Propagate the new head up the call stack
    }

    // ─── Reverse in Groups of K ────────────────────────────────────
    // [1→2→3→4→5], k=2 → [2→1→4→3→5]
    public static Node reverseKGroup(Node head, int k) {
        if (head == null || k == 1) return head;

        Node current = head;
        Node prev = null;
        Node next = null;
        int count = 0;

        // Reverse k nodes
        while (current != null && count < k) {
            next = current.next;
            current.next = prev;
            prev = current;
            current = next;
            count++;
        }

        // head is now the tail of this reversed group
        // Recursively reverse the rest and attach
        if (next != null) {
            head.next = reverseKGroup(next, k);
        }
        return prev; // prev is new head of this group
    }

    // ─── Utility ──────────────────────────────────────────────────
    static Node buildList(int... vals) {
        Node dummy = new Node(0);
        Node tail = dummy;
        for (int v : vals) { tail.next = new Node(v); tail = tail.next; }
        return dummy.next;
    }

    static void printList(Node head) {
        Node cur = head;
        while (cur != null) { System.out.print(cur.data + (cur.next != null ? " → " : "")); cur = cur.next; }
        System.out.println();
    }

    // ─── Main ─────────────────────────────────────────────────────
    public static void main(String[] args) {
        Node list = buildList(10, 20, 30, 40, 50);

        System.out.print("Original:           "); printList(list);

        Node rev1 = reverseIterative(buildList(10, 20, 30, 40, 50));
        System.out.print("Iterative Reverse:  "); printList(rev1);

        Node rev2 = reverseRecursive(buildList(10, 20, 30, 40, 50));
        System.out.print("Recursive Reverse:  "); printList(rev2);

        Node rev3 = reverseKGroup(buildList(1, 2, 3, 4, 5), 2);
        System.out.print("Reverse K=2 groups: "); printList(rev3);
    }
}
```

---

# PART 4 — FLOYD'S CYCLE DETECTION

## 14. What is a Cycle?

A cycle (loop) in a linked list occurs when a node's `next` pointer points back to a **previously visited node**, creating an infinite loop.

```
Normal list:    [1] → [2] → [3] → [4] → null

List with cycle:
  [1] → [2] → [3] → [4]
                ▲         │
                └─────────┘
  Node(4).next = Node(3) → traversal loops forever!
```

Naively traversing such a list → **infinite loop**.  
We need an algorithm that detects the cycle **without** extra memory.

---

## 15. Floyd's Tortoise & Hare Algorithm

### The Idea

Use **two pointers**:
- **Slow (tortoise)** — moves **1 step** at a time
- **Fast (hare)** — moves **2 steps** at a time

If a cycle exists, the fast pointer will lap the slow pointer — **they will eventually meet inside the cycle**.

If no cycle, the fast pointer reaches `null` first.

### Why They Must Meet Inside a Cycle

```
Think of a circular running track:
  Tortoise runs at 1 m/s, Hare runs at 2 m/s.
  Hare is always gaining 1 m/s on the tortoise.
  Eventually hare laps tortoise → they meet!

Same logic applies in a linked list cycle.
```

### Step-by-Step Trace

```
List: 1 → 2 → 3 → 4 → 5 → 3 (cycle: 5 points back to 3)

Nodes: [1]→[2]→[3]→[4]→[5]
                 ▲          │
                 └──────────┘

Step │ Slow    │ Fast
─────┼─────────┼──────────
  0  │ 1       │ 1
  1  │ 2       │ 3        (fast moved 2 steps)
  2  │ 3       │ 5
  3  │ 4       │ 4        (fast: 5→3→4 = 2 steps, lands on 4)
  4  │ 5       │ 3        (slow: 5, fast: 4→5→3)
  5  │ 3       │ 5        (slow: 3, fast: 3→4→5)
  6  │ 4       │ 4        ← SLOW == FAST → CYCLE DETECTED ✓
```

### No Cycle Case

```
List: 1 → 2 → 3 → null

Step │ Slow  │ Fast
─────┼───────┼──────────
  0  │ 1     │ 1
  1  │ 2     │ 3
  2  │ 3     │ null    ← Fast hit null → NO CYCLE
```

---

## 16. Finding Cycle Start Node

After Floyd's algorithm detects a meeting point, we can find the **exact node where the cycle begins**.

### The Mathematical Proof

```
Let:
  F = distance from head to cycle start
  C = length of cycle
  M = distance from cycle start to meeting point

When slow and fast meet:
  Slow traveled:  F + M
  Fast traveled:  F + M + k*C  (fast went around cycle k times)

Since fast = 2 × slow:
  2(F + M) = F + M + k*C
  F + M = k*C
  F = k*C - M
  F = (C - M) + (k-1)*C     ← key insight

This means: distance from HEAD to cycle start (F)
            equals distance from MEETING POINT to cycle start
            (going forward in the cycle).
```

### Algorithm to Find Cycle Start

```
Step 1: Detect meeting point using Floyd's (slow & fast).
Step 2: Reset one pointer to HEAD.
Step 3: Move BOTH pointers one step at a time.
Step 4: Where they meet again = CYCLE START.
```

### Trace — Finding Cycle Start

```
List: 1 → 2 → 3 → 4 → 5 → 3 (cycle starts at node 3)
Meeting point from Floyd's: node(4)

Reset ptr1 = head (node 1)
Keep  ptr2 = meeting point (node 4)

Step │ ptr1  │ ptr2
─────┼───────┼──────────
  0  │   1   │   4
  1  │   2   │   5
  2  │   3   │   3    ← ptr1 == ptr2 → CYCLE START = node(3) ✓
```

---

## 17. Java Code — Cycle Detection

```java
public class CycleDetection {

    static class Node {
        int data;
        Node next;
        Node(int data) { this.data = data; }
    }

    // ─── Detect if cycle exists — O(n) time, O(1) space ───────────
    public static boolean hasCycle(Node head) {
        if (head == null || head.next == null) return false;

        Node slow = head;
        Node fast = head;

        while (fast != null && fast.next != null) {
            slow = slow.next;          // Move 1 step
            fast = fast.next.next;     // Move 2 steps

            if (slow == fast) return true; // Cycle detected
        }
        return false; // fast reached null → no cycle
    }

    // ─── Find the node where cycle starts — O(n) time, O(1) space ─
    public static Node detectCycleStart(Node head) {
        if (head == null || head.next == null) return null;

        Node slow = head;
        Node fast = head;
        boolean cycleFound = false;

        // Phase 1: Find meeting point
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;

            if (slow == fast) {
                cycleFound = true;
                break;
            }
        }

        if (!cycleFound) return null; // No cycle

        // Phase 2: Find cycle start
        // Reset one pointer to head, keep other at meeting point
        Node ptr1 = head;
        Node ptr2 = slow; // meeting point

        while (ptr1 != ptr2) {
            ptr1 = ptr1.next;
            ptr2 = ptr2.next;
        }

        return ptr1; // Cycle start node
    }

    // ─── Find cycle length — O(n) time, O(1) space ────────────────
    public static int cycleLength(Node head) {
        Node slow = head;
        Node fast = head;

        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;

            if (slow == fast) {
                // Count steps until slow returns to meeting point
                int length = 1;
                Node current = slow.next;
                while (current != slow) {
                    length++;
                    current = current.next;
                }
                return length;
            }
        }
        return 0; // No cycle
    }

    // ─── Remove cycle — O(n) time, O(1) space ─────────────────────
    public static void removeCycle(Node head) {
        Node cycleStart = detectCycleStart(head);
        if (cycleStart == null) return; // No cycle

        // Find the last node in the cycle (node that points to cycleStart)
        Node current = cycleStart;
        while (current.next != cycleStart) {
            current = current.next;
        }
        current.next = null; // Break the cycle
    }

    // ─── Main ─────────────────────────────────────────────────────
    public static void main(String[] args) {
        // Build list: 1→2→3→4→5→3 (cycle at node 3)
        Node n1 = new Node(1), n2 = new Node(2), n3 = new Node(3),
             n4 = new Node(4), n5 = new Node(5);
        n1.next = n2; n2.next = n3; n3.next = n4;
        n4.next = n5; n5.next = n3; // Cycle: 5 → 3

        System.out.println("=== Floyd's Cycle Detection ===");
        System.out.println("Has cycle: " + hasCycle(n1));               // true

        Node start = detectCycleStart(n1);
        System.out.println("Cycle starts at: " + start.data);           // 3

        System.out.println("Cycle length: " + cycleLength(n1));         // 3 (3→4→5→3)

        removeCycle(n1);
        System.out.println("After removing cycle, has cycle: " + hasCycle(n1)); // false
    }
}
```

---

# PART 5 — MERGE SORT & MERGE TWO SORTED LISTS

## 18. Merge Two Sorted Linked Lists

**Problem**: Given two sorted linked lists, merge them into one sorted list.

```
List 1: 1 → 3 → 5 → null
List 2: 2 → 4 → 6 → null
Result: 1 → 2 → 3 → 4 → 5 → 6 → null
```

### Algorithm (Dummy Head Technique)

```
Use a dummy node as the starting anchor of the result list.
Use a 'tail' pointer to build the merged list.

l1 = [1→3→5], l2 = [2→4→6], dummy = [0]

Compare l1.data vs l2.data, attach smaller to tail:

Step 1: l1(1) < l2(2) → tail.next=l1, l1=l1.next, tail=tail.next
  dummy → [1], l1=[3→5], l2=[2→4→6]

Step 2: l1(3) > l2(2) → tail.next=l2, l2=l2.next, tail=tail.next
  dummy → [1→2], l1=[3→5], l2=[4→6]

Step 3: l1(3) < l2(4) → attach l1(3)
  dummy → [1→2→3], l1=[5], l2=[4→6]

Step 4: l1(5) > l2(4) → attach l2(4)
  dummy → [1→2→3→4], l1=[5], l2=[6]

Step 5: l1(5) < l2(6) → attach l1(5)
  dummy → [1→2→3→4→5], l1=null, l2=[6]

Step 6: l1=null → attach remaining l2
  dummy → [1→2→3→4→5→6]

Return dummy.next → [1→2→3→4→5→6]
```

---

## 19. Merge Sort on Linked List

Merge Sort is ideal for Linked Lists because:
- **Split**: Finding the middle using slow/fast pointers is O(n)
- **No index shifting**: Rearranging pointers costs O(1) per connection
- **No random access needed**: Works perfectly with sequential structure

### Algorithm

```
mergeSort(head):
  BASE: if head == null OR head.next == null → return head (already sorted)

  Step 1: Find MIDDLE of list (use slow/fast pointers)
  Step 2: Split list into LEFT half and RIGHT half
          leftHead  = head
          rightHead = middle.next
          middle.next = null     ← CUT the list in half

  Step 3: Recursively sort both halves
          left  = mergeSort(leftHead)
          right = mergeSort(rightHead)

  Step 4: Merge the two sorted halves
          return merge(left, right)
```

---

## 20. Recursion Tree — Merge Sort

### Input: [4 → 2 → 1 → 3]

```
SPLIT PHASE (going down):
                    [4→2→1→3]
                   /          \
            [4→2]              [1→3]
           /     \            /     \
         [4]     [2]        [1]     [3]
      (base)   (base)    (base)   (base)

MERGE PHASE (going up):
         [4]     [2]        [1]     [3]
           \     /            \     /
          merge(4,2)         merge(1,3)
           = [2→4]            = [1→3]
               \                  /
             merge([2→4], [1→3])
             = [1→2→3→4]  ✓

How merge([2→4], [1→3]) works:
  l1=[2→4], l2=[1→3]
  1 < 2 → take 1:  [1], l2=[3]
  2 < 3 → take 2:  [1→2], l1=[4]
  3 < 4 → take 3:  [1→2→3], l2=null
  attach l1=[4]:   [1→2→3→4] ✓
```

---

## 21. Java Code — Merge Sort

```java
public class MergeSortLinkedList {

    static class Node {
        int data;
        Node next;
        Node(int data) { this.data = data; }
    }

    // ─── Merge Two Sorted Lists — O(n+m) time, O(1) space ─────────
    public static Node mergeTwoSorted(Node l1, Node l2) {
        Node dummy = new Node(0); // Anchor node
        Node tail  = dummy;

        while (l1 != null && l2 != null) {
            if (l1.data <= l2.data) {
                tail.next = l1;
                l1 = l1.next;
            } else {
                tail.next = l2;
                l2 = l2.next;
            }
            tail = tail.next;
        }

        // Attach remaining nodes (one list may have leftover elements)
        tail.next = (l1 != null) ? l1 : l2;

        return dummy.next; // Skip dummy anchor
    }

    // ─── Find Middle Node (for splitting) — slow/fast pointers ─────
    public static Node findMiddle(Node head) {
        if (head == null) return head;
        Node slow = head;
        Node fast = head.next; // Start fast 1 ahead → gives LEFT-middle for even lists

        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        return slow; // slow is at middle
    }

    // ─── Merge Sort — O(n log n) time, O(log n) space (stack) ──────
    public static Node mergeSort(Node head) {
        // Base case: 0 or 1 node — already sorted
        if (head == null || head.next == null) return head;

        // Step 1: Find middle
        Node middle = findMiddle(head);

        // Step 2: Split into two halves
        Node rightHead = middle.next;
        middle.next = null;         // CUT — separates left and right halves

        // Step 3: Recursively sort both halves
        Node left  = mergeSort(head);
        Node right = mergeSort(rightHead);

        // Step 4: Merge sorted halves
        return mergeTwoSorted(left, right);
    }

    // ─── Recursive merge (alternative elegant style) ───────────────
    public static Node mergeTwoSortedRecursive(Node l1, Node l2) {
        if (l1 == null) return l2;
        if (l2 == null) return l1;

        if (l1.data <= l2.data) {
            l1.next = mergeTwoSortedRecursive(l1.next, l2);
            return l1;
        } else {
            l2.next = mergeTwoSortedRecursive(l1, l2.next);
            return l2;
        }
    }

    // ─── Utility ──────────────────────────────────────────────────
    static Node buildList(int... vals) {
        Node dummy = new Node(0), tail = dummy;
        for (int v : vals) { tail.next = new Node(v); tail = tail.next; }
        return dummy.next;
    }

    static void printList(Node head) {
        for (Node cur = head; cur != null; cur = cur.next)
            System.out.print(cur.data + (cur.next != null ? " → " : ""));
        System.out.println();
    }

    // ─── Main ─────────────────────────────────────────────────────
    public static void main(String[] args) {
        System.out.println("=== Merge Two Sorted Lists ===");
        Node l1 = buildList(1, 3, 5, 7);
        Node l2 = buildList(2, 4, 6, 8);
        System.out.print("L1: "); printList(l1);
        System.out.print("L2: "); printList(l2);
        System.out.print("Merged: "); printList(mergeTwoSorted(l1, l2));

        System.out.println("\n=== Merge Sort ===");
        Node unsorted = buildList(4, 2, 1, 6, 3, 5);
        System.out.print("Before: "); printList(unsorted);
        Node sorted = mergeSort(unsorted);
        System.out.print("After:  "); printList(sorted);
    }
}
```

### Complexity

| | Time | Space | Notes |
|--|------|-------|-------|
| Merge Two Sorted | O(n+m) | O(1) | Iterative pointer manipulation |
| Merge Sort | O(n log n) | O(log n) | log n stack frames for recursion |

---

# PART 6 — TWO POINTER PROBLEMS

## 22. Find Middle Node

**Problem**: Find the middle node of a linked list in **one pass**.

### Slow & Fast Pointer Technique

```
Slow moves 1 step, Fast moves 2 steps.
When fast reaches end, slow is at middle.

List: [1 → 2 → 3 → 4 → 5]

Step │ Slow  │ Fast
─────┼───────┼──────
  0  │   1   │   1
  1  │   2   │   3
  2  │   3   │   5   ← Fast at last node → Slow at MIDDLE ✓

Middle = node(3) ✓

List: [1 → 2 → 3 → 4] (even length)

Step │ Slow  │ Fast
─────┼───────┼──────
  0  │   1   │   1
  1  │   2   │   3
  2  │   3   │ null  ← Fast hit null → Slow at second middle

Middle = node(3)  (for even list, second of two middles)
Adjust: start fast at head.next → gets first middle
```

---

## 23. Nth Node from End

**Problem**: Find the Nth node from the end **without knowing list length**.

### Two-Pointer Technique

```
Move fast pointer N steps ahead.
Then move both slow and fast together.
When fast reaches null, slow is at Nth from end.

List: [1 → 2 → 3 → 4 → 5],  N=2

Step 1: Move fast N=2 steps ahead:
  slow=1, fast=3

Step 2: Move both together:
  slow=2, fast=4
  slow=3, fast=5
  slow=4, fast=null  ← fast hit null

Node(4) is 2nd from end ✓

Verification: list ends at [4→5→null], so 2nd from end = node(4) ✓
```

### Visual Gap Diagram

```
After moving fast N=2 steps:
  [1] → [2] → [3] → [4] → [5] → null
   S           F
   ←── gap of N ──►

When fast hits null, slow is exactly N from end.
```

---

## 24. Intersection of Two Linked Lists

**Problem**: Find the node where two linked lists intersect (share the same node by reference).

```
List A:  a1 → a2 ─────────────┐
                               ▼
                          [c1 → c2 → c3 → null]
                               ▲
List B:  b1 → b2 → b3 ────────┘

Intersection node = c1
```

### Two-Pointer Approach — O(n+m) time, O(1) space

```
Key Insight:
  If lenA + lenB distances are traveled by each pointer
  (switching to the other list when reaching null),
  both pointers will arrive at the intersection simultaneously.

  pA travels: lenA + lenB
  pB travels: lenB + lenA
  Same total distance → they sync up at intersection!

Trace (lenA=4, lenB=5, shared=3):
  pA: a1→a2→c1→c2→c3→null→b1→b2→[c1] ← MEET
  pB: b1→b2→b3→c1→c2→c3→null→a1→a2→[c1] ← MEET
```

### No Intersection Case

```
If lists don't intersect, both pointers reach null at the same time
(both travel lenA + lenB total, both end at null → null == null → return null).
```

---

## 25. Java Code — Two Pointer Problems

```java
public class TwoPointerProblems {

    static class Node {
        int data;
        Node next;
        Node(int data) { this.data = data; }
    }

    // ─── Find Middle Node ─────────────────────────────────────────
    // Returns second middle for even-length lists
    public static Node findMiddle(Node head) {
        if (head == null) return null;
        Node slow = head;
        Node fast = head;

        while (fast != null && fast.next != null) {
            slow = slow.next;       // 1 step
            fast = fast.next.next;  // 2 steps
        }
        return slow; // Slow is at middle when fast reaches end
    }

    // Returns FIRST middle for even-length lists
    public static Node findFirstMiddle(Node head) {
        if (head == null) return null;
        Node slow = head;
        Node fast = head.next; // Fast starts 1 ahead

        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        return slow;
    }

    // ─── Nth Node from End ────────────────────────────────────────
    // Returns null if N > list length
    public static Node nthFromEnd(Node head, int n) {
        if (head == null || n <= 0) return null;

        Node fast = head;
        Node slow = head;

        // Move fast pointer N steps ahead
        for (int i = 0; i < n; i++) {
            if (fast == null) return null; // N > list length
            fast = fast.next;
        }

        // Move both until fast reaches null
        while (fast != null) {
            slow = slow.next;
            fast = fast.next;
        }
        return slow; // Slow is now at Nth from end
    }

    // ─── Delete Nth Node from End ─────────────────────────────────
    public static Node deleteNthFromEnd(Node head, int n) {
        Node dummy = new Node(0);
        dummy.next = head;

        Node fast = dummy;
        Node slow = dummy;

        // Move fast N+1 steps (extra step for dummy)
        for (int i = 0; i <= n; i++) {
            if (fast == null) return head;
            fast = fast.next;
        }

        while (fast != null) {
            slow = slow.next;
            fast = fast.next;
        }

        slow.next = slow.next.next; // Skip the Nth node
        return dummy.next;
    }

    // ─── Intersection of Two Linked Lists ─────────────────────────
    public static Node getIntersectionNode(Node headA, Node headB) {
        if (headA == null || headB == null) return null;

        Node pA = headA;
        Node pB = headB;

        // Traverse both lists; switch to the other list's head when reaching null
        while (pA != pB) {
            pA = (pA == null) ? headB : pA.next;
            pB = (pB == null) ? headA : pB.next;
        }

        // pA == pB: either both null (no intersection)
        //           or both at intersection node
        return pA;
    }

    // ─── Check Palindrome Linked List ─────────────────────────────
    // Uses slow/fast to find middle, reverses second half, compares
    public static boolean isPalindrome(Node head) {
        if (head == null || head.next == null) return true;

        // Find middle
        Node slow = head, fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }

        // Reverse second half
        Node secondHalf = reverse(slow);
        Node firstHalf  = head;
        Node copy       = secondHalf; // To restore later

        // Compare both halves
        boolean isPalin = true;
        while (secondHalf != null) {
            if (firstHalf.data != secondHalf.data) { isPalin = false; break; }
            firstHalf  = firstHalf.next;
            secondHalf = secondHalf.next;
        }

        reverse(copy); // Restore list (optional but good practice)
        return isPalin;
    }

    private static Node reverse(Node head) {
        Node prev = null, cur = head;
        while (cur != null) {
            Node next = cur.next;
            cur.next = prev;
            prev = cur;
            cur = next;
        }
        return prev;
    }

    // ─── Utility ──────────────────────────────────────────────────
    static Node buildList(int... vals) {
        Node dummy = new Node(0), tail = dummy;
        for (int v : vals) { tail.next = new Node(v); tail = tail.next; }
        return dummy.next;
    }

    static void printList(Node head) {
        for (Node cur = head; cur != null; cur = cur.next)
            System.out.print(cur.data + (cur.next != null ? " → " : ""));
        System.out.println();
    }

    // ─── Main ─────────────────────────────────────────────────────
    public static void main(String[] args) {
        System.out.println("=== Two Pointer Problems ===\n");

        // Find Middle
        Node list1 = buildList(1, 2, 3, 4, 5);
        System.out.print("List: "); printList(list1);
        System.out.println("Middle (odd): " + findMiddle(list1).data);      // 3

        Node list2 = buildList(1, 2, 3, 4);
        System.out.print("List: "); printList(list2);
        System.out.println("Middle (even, second): " + findMiddle(list2).data);      // 3
        System.out.println("Middle (even, first):  " + findFirstMiddle(list2).data); // 2

        // Nth from end
        Node list3 = buildList(1, 2, 3, 4, 5);
        System.out.println("\n2nd from end: " + nthFromEnd(list3, 2).data);  // 4
        System.out.println("1st from end: " + nthFromEnd(list3, 1).data);   // 5

        // Intersection
        Node shared = buildList(8, 10);           // Shared tail: 8→10
        Node listA = buildList(4, 1);             // A: 4→1→8→10
        Node listB = buildList(5, 6, 1);          // B: 5→6→1→8→10
        // Attach shared
        Node tailA = listA; while(tailA.next != null) tailA = tailA.next;
        tailA.next = shared;
        Node tailB = listB; while(tailB.next != null) tailB = tailB.next;
        tailB.next = shared;
        Node inter = getIntersectionNode(listA, listB);
        System.out.println("\nIntersection node: " + (inter != null ? inter.data : "none")); // 8

        // Palindrome
        System.out.println("\nPalindrome checks:");
        System.out.println("[1,2,3,2,1]: " + isPalindrome(buildList(1,2,3,2,1))); // true
        System.out.println("[1,2,3,4,5]: " + isPalindrome(buildList(1,2,3,4,5))); // false
        System.out.println("[1,2,2,1]:   " + isPalindrome(buildList(1,2,2,1)));   // true
    }
}
```

---

# PART 7 — INTERVIEW PREPARATION

## 26. Common Errors & Pitfalls

| Error | Problem Area | Symptom | Fix |
|-------|-------------|---------|-----|
| `NullPointerException` | All | Crash when list is empty or reaches end | Always check `head != null` and `current.next != null` before accessing |
| Lost head pointer | Insert/Delete | Entire list lost | Never overwrite `head` before saving it or relinking |
| Infinite loop | Traversal / Cycle | Program hangs | Use `current != null` as while condition; use Floyd's for cycles |
| Off-by-one in N from end | Nth from end | Wrong node returned | Move fast exactly N steps, not N-1 or N+1 |
| Not cutting list in Merge Sort | Merge Sort | Stack overflow | `middle.next = null` to physically split the list |
| Comparing node values vs references | Intersection | Wrong result | Intersection checks `nodeA == nodeB` (reference), not `nodeA.data == nodeB.data` |
| Forgetting dummy node | Delete Nth, Merge | Head deletion edge case fails | Use `Node dummy = new Node(0); dummy.next = head` to simplify edge cases |
| Not handling single-node list | Reversal | `null.next` crash | Check `head.next == null` as base case |
| Modifying list during palindrome check | Palindrome | List corrupted | Restore reversed second half after comparison |

---

## 27. Interview Preparation Guide

### 🎯 Problem Recognition in 20 Seconds

```
"Find middle / split list"           → Slow/fast pointer (2x speed)
"Detect cycle / loop"                → Floyd's tortoise & hare
"Find cycle start"                   → Floyd's phase 2 (reset one pointer)
"Nth from end"                       → Two pointers, gap of N
"Merge / sort linked list"           → Merge sort (find middle + merge)
"Reverse linked list"                → 3 pointers (prev, curr, next)
"Intersection of two lists"          → Two pointers switching lists
"Palindrome check"                   → Find middle + reverse half + compare
"Remove duplicates"                  → Single pass with prev pointer
"Reorder list (L0→Ln→L1→Ln-1...)"  → Find middle + reverse + merge
```

### 🗣️ Interview Script for Any Linked List Problem

```
1. "I'll start with edge cases: null head, single node, two nodes."

2. "My approach: [describe pointers — slow/fast / three-pointer / dummy node]"

3. "I'll use a dummy node to avoid special-casing head deletion."

4. "The invariant is: [describe what's true at each loop iteration]"

5. "Time: O(n), Space: O(1) — no extra data structures needed."
```

### 📋 Top LeetCode Problems to Practice

| # | Problem | Technique | Difficulty |
|---|---------|-----------|------------|
| 206 | Reverse Linked List | 3-pointer / recursion | Easy |
| 21 | Merge Two Sorted Lists | Dummy head + compare | Easy |
| 141 | Linked List Cycle | Floyd's detect | Easy |
| 142 | Linked List Cycle II | Floyd's find start | Medium |
| 876 | Middle of Linked List | Slow/fast pointer | Easy |
| 19 | Remove Nth From End | Two-pointer gap | Medium |
| 160 | Intersection of Lists | Switch-list technique | Easy |
| 148 | Sort List | Merge sort on LL | Medium |
| 234 | Palindrome Linked List | Find middle + reverse | Easy |
| 25 | Reverse Nodes in K-Group | Group reversal | Hard |
| 143 | Reorder List | Middle + reverse + merge | Medium |
| 23 | Merge K Sorted Lists | Priority queue / divide & conquer | Hard |

### ⚡ Patterns Cheat Sheet

```
DUMMY NODE pattern:
  Node dummy = new Node(0);
  dummy.next = head;
  Node tail = dummy;
  // ... build result attached to dummy
  return dummy.next;
  → Eliminates head edge case in delete / merge operations

SLOW/FAST pointer pattern:
  Node slow = head, fast = head;
  while (fast != null && fast.next != null) {
      slow = slow.next;
      fast = fast.next.next;
  }
  → slow at middle when loop ends

TWO-POINTER GAP pattern (Nth from end):
  Node fast = head;
  for (int i = 0; i < n; i++) fast = fast.next;
  Node slow = head;
  while (fast != null) { slow = slow.next; fast = fast.next; }
  → slow at Nth from end

SWITCH-LIST pattern (intersection):
  while (pA != pB) {
      pA = (pA == null) ? headB : pA.next;
      pB = (pB == null) ? headA : pB.next;
  }
  → both pointers sync up at intersection or null

THREE-POINTER REVERSE:
  Node prev = null, curr = head;
  while (curr != null) {
      Node next = curr.next;
      curr.next = prev;
      prev = curr;
      curr = next;
  }
  return prev;
```

### 💡 Key Insights to State in Interviews

```
On Dummy Node:
  "A dummy/sentinel node at the start eliminates all special
  cases for inserting or deleting at the head."

On Floyd's Algorithm:
  "Floyd's runs in O(n) time and O(1) space — it's the optimal
  cycle detection algorithm. The mathematical proof shows that
  after detection, resetting one pointer to head and moving
  both one step at a time finds the cycle start exactly."

On Merge Sort for Linked Lists:
  "Merge sort is the preferred sorting algorithm for linked lists.
  Quick sort requires random access (bad for LL), but merge sort
  only needs sequential access and pointer manipulation — both
  perfect for linked lists. It runs in O(n log n) with O(log n)
  stack space."

On Two Pointers:
  "By using two pointers at different speeds or with a fixed gap,
  we solve in a single pass what would otherwise require knowing
  the list length first — saving an entire traversal."
```

---

## Repository Structure

```
recursion-repository/
│
├── README.md                          ← Core recursion theory
├── PROBLEMS.md                        ← Fibonacci, Palindrome, PowerSet, Subsets
├── COMBINATIONS_AND_PERMUTATIONS.md   ← Combo Sum I/II, Permutations I/II
├── N_QUEENS_AND_SUDOKU.md             ← N-Queens, Sudoku Solver
├── BACKTRACKING.md                    ← Knight's Tour, Rat in Maze, Word Search, Hamiltonian
├── LINKED_LIST.md                     ← You are here
│
└── java/
    ├── LinkedList.java                ← Node structure + basic operations
    ├── ReverseLinkedList.java         ← Iterative + recursive reversal
    ├── CycleDetection.java            ← Floyd's algorithm
    ├── MergeSortLinkedList.java       ← Merge sort + merge two sorted
    └── TwoPointerProblems.java        ← Middle, Nth from end, intersection, palindrome
```

---

> 💡 **Golden Rule for Linked List Problems**: Draw the pointer diagram on paper first. Most bugs come from not visualizing which pointer points where after each step. Trace through 3-4 nodes manually before writing code.
