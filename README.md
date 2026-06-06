# 🔗 Linked List — Complete Reference Guide

> **A complete, professional reference for Linked Lists** — from theory to implementation in Java, C, and C++, covering memory management, pointers, CRUD operations, and 50+ interview questions.

---

## 📚 Table of Contents

1. [What is a Linked List?](#1-what-is-a-linked-list)
2. [Types of Linked Lists](#2-types-of-linked-lists)
3. [Linked List vs Array](#3-linked-list-vs-array)
4. [Memory — Static vs Dynamic Allocation](#4-memory--static-vs-dynamic-allocation)
5. [Pointers in C and C++](#5-pointers-in-c-and-c)
6. [malloc, calloc, realloc, free — C Memory Functions](#6-malloc-calloc-realloc-free--c-memory-functions)
7. [C++ Memory — new and delete](#7-c-memory--new-and-delete)
8. [Call by Value, Call by Reference, Call by Pointer](#8-call-by-value-call-by-reference-call-by-pointer)
9. [Passing Pointers to Methods — C and C++](#9-passing-pointers-to-methods--c-and-c)
10. [How Arrays and Strings Live in Memory](#10-how-arrays-and-strings-live-in-memory)
11. [Java Memory Model — Heap, Stack, References](#11-java-memory-model--heap-stack-references)
12. [Node Structure — C, C++, Java](#12-node-structure--c-c-java)
13. [CRUD Operations on Singly Linked List](#13-crud-operations-on-singly-linked-list)
14. [CRUD Operations on Doubly Linked List](#14-crud-operations-on-doubly-linked-list)
15. [CRUD Operations on Circular Linked List](#15-crud-operations-on-circular-linked-list)
16. [C Standard Library Implementation](#16-c-standard-library-implementation)
17. [C++ STL — list, forward_list](#17-c-stl--list-forward_list)
18. [Java LinkedList — java.util.LinkedList](#18-java-linkedlist--javautillinkedlist)
19. [Interview Questions — Beginner](#19-interview-questions--beginner)
20. [Interview Questions — Intermediate](#20-interview-questions--intermediate)
21. [Interview Questions — Advanced](#21-interview-questions--advanced)
22. [Repository Structure](#22-repository-structure)

---

## 1. What is a Linked List?

A **Linked List** is a linear data structure where elements (called **nodes**) are stored at **non-contiguous memory locations**. Each node holds:

1. **Data** — the value stored
2. **Pointer/Reference** — the address of the next node (and previous, for doubly linked lists)

```
  ┌────────────┐    ┌────────────┐    ┌────────────┐    ┌────────────┐
  │ Data: 10   │───►│ Data: 20   │───►│ Data: 30   │───►│ Data: 40   │───► NULL
  │ Next: ──── │    │ Next: ──── │    │ Next: ──── │    │ Next: NULL │
  └────────────┘    └────────────┘    └────────────┘    └────────────┘
     Node 1            Node 2            Node 3            Node 4
  (head)
```

Each node is allocated **dynamically** at runtime. The only entry point to the list is the **head pointer** — lose it and you lose the entire list.

### Real-World Analogies

| Analogy | Linked List Concept |
|---|---|
| 🚂 Train carriages | Each carriage (node) connects to the next |
| 🎵 Music playlist | Each song links to the "next song" |
| 🏠 Treasure hunt clues | Each clue (node) points to the next location |
| 📖 Browser history | Each page links to the previous and next page |

---

## 2. Types of Linked Lists

### 2.1 Singly Linked List

Each node has one pointer — pointing to the **next** node only. Traversal is **one-directional** (forward only).

```
HEAD
 │
 ▼
[10|next]──►[20|next]──►[30|next]──►[40|NULL]
```

**Pros:** Simple, low memory (one pointer per node)
**Cons:** Cannot traverse backward; to access previous node, must re-traverse from head

---

### 2.2 Doubly Linked List

Each node has **two pointers** — one to `next` and one to `prev`. Traversal is **bi-directional**.

```
HEAD                                                   TAIL
 │                                                      │
 ▼                                                      ▼
[NULL|10|next]⇌[prev|20|next]⇌[prev|30|next]⇌[prev|40|NULL]
```

**Pros:** Can traverse forward and backward; deletion is O(1) if node is given
**Cons:** Extra memory (two pointers per node); more complex insert/delete logic

---

### 2.3 Circular Singly Linked List

Like a singly linked list, but the **last node's next pointer** points back to the **head** instead of NULL.

```
HEAD
 │
 ▼
[10|next]──►[20|next]──►[30|next]──►[40|next]
 ▲                                       │
 └───────────────────────────────────────┘
```

**Use cases:** Round-robin scheduling, circular buffer, multiplayer turn-based games

---

### 2.4 Circular Doubly Linked List

Combines doubly linked list + circular. The **last node's next** points to head, and **head's prev** points to the last node.

```
┌──────────────────────────────────────────────┐
│                                              │
▼                                              │
[prev|10|next]⇌[prev|20|next]⇌[prev|30|next]──┘
      ▲
      │
      └── head->prev points to last node
```

**Use cases:** Browser navigation (forward/back with wrap), media player playlists

---

### 2.5 Header / Sentinel Linked List

Has a **dummy head node** that holds no real data but simplifies insert/delete operations (no need to handle the "empty list" edge case separately).

```
[DUMMY|next]──►[10|next]──►[20|next]──►NULL
  sentinel
```

---

### Type Comparison

| Feature | Singly | Doubly | Circular Singly | Circular Doubly |
|---|---|---|---|---|
| Direction | Forward only | Both | Forward only | Both |
| Memory per node | 1 pointer | 2 pointers | 1 pointer | 2 pointers |
| Find previous | O(n) | O(1) | O(n) | O(1) |
| Delete given node | O(n) | O(1) | O(n) | O(1) |
| Detect cycle | Not applicable | Not applicable | Always present | Always present |
| Null termination | Yes (NULL) | Yes (NULL both ends) | No (points to head) | No |

---

## 3. Linked List vs Array

| Aspect | Array | Linked List |
|---|---|---|
| **Memory layout** | Contiguous | Non-contiguous (scattered) |
| **Size** | Fixed at creation | Dynamic (grows/shrinks at runtime) |
| **Access by index** | O(1) — direct indexing | O(n) — must traverse |
| **Insert at beginning** | O(n) — shift all elements | O(1) — update head |
| **Insert at end** | O(1) amortized (with tail pointer) | O(n) without tail / O(1) with |
| **Insert in middle** | O(n) — shift elements | O(n) traversal + O(1) insert |
| **Delete by value** | O(n) search + O(n) shift | O(n) search + O(1) relink |
| **Memory waste** | May waste (unused pre-allocated slots) | No waste, but pointer overhead |
| **Cache performance** | ✅ Excellent (contiguous memory) | ⚠️ Poor (cache misses) |
| **Random access** | ✅ Supported | ❌ Sequential only |

---

## 4. Memory — Static vs Dynamic Allocation

Understanding memory allocation is **essential** for understanding linked lists, since every node is dynamically allocated.

### 4.1 Memory Segments

```
  High address
  ┌──────────────────────────────────────────────┐
  │              STACK                           │
  │  Local variables, function parameters        │
  │  Grows DOWNWARD ↓                            │
  ├──────────────────────────────────────────────┤
  │              ↑ (grows up)                    │
  │              HEAP                            │
  │  Dynamically allocated memory                │
  │  malloc/new → allocates here                 │
  │  free/delete → releases here                 │
  ├──────────────────────────────────────────────┤
  │              BSS SEGMENT                     │
  │  Uninitialised global/static variables       │
  ├──────────────────────────────────────────────┤
  │              DATA SEGMENT                    │
  │  Initialised global/static variables         │
  ├──────────────────────────────────────────────┤
  │              TEXT / CODE SEGMENT             │
  │  Compiled program instructions               │
  └──────────────────────────────────────────────┘
  Low address
```

### 4.2 Static Memory Allocation

- Size decided at **compile time**
- Lives on the **stack** (local) or **data/BSS segment** (global/static)
- Automatically freed when function returns
- **Fast** but **inflexible** — cannot resize

```c
// Static — size fixed at compile time
int arr[10];              // stack, 10 ints forever
static int count = 0;    // data segment, lives for program duration
```

### 4.3 Dynamic Memory Allocation

- Size decided at **runtime**
- Lives on the **heap**
- Must be **manually freed** (C/C++) or is garbage-collected (Java)
- **Flexible** but requires careful management

```c
// Dynamic — size chosen at runtime
int n = 10;
int* arr = (int*) malloc(n * sizeof(int));   // heap
// use arr...
free(arr);    // MUST free manually!
```

### 4.4 Why Linked Lists Use Dynamic Allocation

```
Static approach (NOT used):
  Node nodes[1000];   // pre-allocate max nodes — wasteful!

Dynamic approach (USED):
  Node* newNode = (Node*) malloc(sizeof(Node));  // allocate exactly one node
  // Each node lives independently on the heap
  // Chain them together with pointers
```

---

## 5. Pointers in C and C++

A **pointer** is a variable that stores the **memory address** of another variable.

### 5.1 Pointer Basics in C

```c
int x = 42;
int* ptr = &x;       // ptr holds the ADDRESS of x (e.g. 0x7fff123)

printf("%d\n", x);   // 42       — value of x
printf("%p\n", ptr); // 0x7fff123 — address stored in ptr
printf("%d\n", *ptr); // 42      — VALUE at the address (dereferencing)

*ptr = 100;          // Modify x through the pointer
printf("%d\n", x);   // 100
```

### 5.2 Pointer Arithmetic

```c
int arr[] = {10, 20, 30, 40};
int* p = arr;         // p points to arr[0]

printf("%d\n", *p);     // 10
printf("%d\n", *(p+1)); // 20  — p+1 moves forward by sizeof(int) bytes
printf("%d\n", *(p+2)); // 30
p++;                    // move pointer forward
printf("%d\n", *p);     // 20  — now points to arr[1]
```

### 5.3 Null Pointer

```c
int* ptr = NULL;     // pointer to nothing (address 0)
if (ptr == NULL) {
    printf("Pointer is null — do not dereference!\n");
}
// Dereferencing NULL causes Segmentation Fault (crash)
```

### 5.4 Pointer to Pointer (Double Pointer)

Used when you need to modify a pointer itself from inside a function (e.g., modifying the `head` of a linked list).

```c
int x = 5;
int* p  = &x;    // pointer to int
int** pp = &p;   // pointer to pointer to int

printf("%d\n", **pp);   // 5  — double dereference

// In linked lists:
// Node** head — pointer to the head pointer
// Allows modifying head from inside insert/delete functions
```

### 5.5 Pointers in C++

C++ inherits all C pointer syntax, and adds **references** as a safer alternative:

```cpp
int x = 42;
int* ptr = &x;    // C-style pointer
int& ref = x;     // C++ reference — alias for x (NOT a copy)

ref = 100;        // modifies x directly
std::cout << x;   // 100

// Reference rules:
// - Must be initialized at declaration
// - Cannot be re-bound to another variable
// - No null references
// - No pointer arithmetic on references
```

---

## 6. malloc, calloc, realloc, free — C Memory Functions

These are defined in `<stdlib.h>`.

### 6.1 malloc — Memory Allocation

Allocates a **single block** of memory of the given size. Memory is **uninitialized** (contains garbage values).

```c
#include <stdlib.h>

// Syntax: void* malloc(size_t size)
int* ptr = (int*) malloc(5 * sizeof(int));
//                       ^^^^^^^^^^^^^^^^^^^
//                       allocates 5 × 4 = 20 bytes

if (ptr == NULL) {
    printf("Memory allocation failed!\n");
    exit(1);
}

ptr[0] = 10;
ptr[1] = 20;
// ptr[2], ptr[3], ptr[4] contain garbage until assigned

free(ptr);    // Release memory back to OS
ptr = NULL;   // Best practice: avoid dangling pointer
```

### 6.2 calloc — Contiguous Allocation

Allocates memory for an **array of elements**, and **initializes all bytes to zero**.

```c
// Syntax: void* calloc(size_t num_elements, size_t element_size)
int* arr = (int*) calloc(5, sizeof(int));
//                        ^  ^^^^^^^^^^^
//                        5 elements, each sizeof(int) bytes
//                        Total: 20 bytes, all set to 0

printf("%d\n", arr[0]);  // 0  (guaranteed zero)
printf("%d\n", arr[1]);  // 0

free(arr);
```

### 6.3 malloc vs calloc Comparison

| Feature | malloc | calloc |
|---|---|---|
| Arguments | 1 (total bytes) | 2 (count, element_size) |
| Initialization | ❌ Uninitialized (garbage) | ✅ Zero-initialized |
| Speed | Faster | Slightly slower (zeroing takes time) |
| Use case | When you'll overwrite immediately | When zero-init matters (arrays, nodes) |

### 6.4 realloc — Resize Allocation

Resizes a previously allocated block. Contents are preserved up to the smaller of old/new size.

```c
// Syntax: void* realloc(void* ptr, size_t new_size)
int* arr = (int*) malloc(3 * sizeof(int));  // 3 elements
arr[0] = 1; arr[1] = 2; arr[2] = 3;

// Grow to 5 elements
arr = (int*) realloc(arr, 5 * sizeof(int));
// arr[0]=1, arr[1]=2, arr[2]=3 preserved
// arr[3], arr[4] uninitialized

// Shrink to 2 elements
arr = (int*) realloc(arr, 2 * sizeof(int));
// arr[0]=1, arr[1]=2 preserved
// arr[2] through arr[4] are gone

free(arr);
```

### 6.5 free — Deallocate Memory

```c
int* p = (int*) malloc(sizeof(int));
*p = 42;
free(p);      // Returns memory to OS — p is now a dangling pointer
p = NULL;     // Set to NULL immediately to prevent accidental use

// Common mistakes:
free(p);      // ❌ Double free — undefined behavior (crash or corruption)
*p = 10;      // ❌ Use after free — undefined behavior
free(arr+1);  // ❌ Free non-starting address — undefined behavior
```

### 6.6 Linked List Node Allocation in C

```c
// Node structure
typedef struct Node {
    int data;
    struct Node* next;
} Node;

// Create a new node dynamically
Node* createNode(int value) {
    Node* newNode = (Node*) malloc(sizeof(Node));
    if (newNode == NULL) {
        fprintf(stderr, "Memory allocation failed\n");
        exit(EXIT_FAILURE);
    }
    newNode->data  = value;
    newNode->next  = NULL;
    return newNode;
}

// Free an entire linked list
void freeList(Node* head) {
    Node* current = head;
    while (current != NULL) {
        Node* temp = current;
        current = current->next;
        free(temp);           // free each node individually
    }
}
```

---

## 7. C++ Memory — new and delete

C++ provides **type-safe** memory operators: `new` and `delete`.

### 7.1 new — Allocate

```cpp
// Single object
int* p = new int;         // allocate 1 int (uninitialized)
int* q = new int(42);     // allocate 1 int, initialized to 42

// Array
int* arr = new int[5];    // allocate array of 5 ints (uninitialized)
int* z   = new int[5]();  // allocate + zero-initialize all 5

// Object
Node* node = new Node();  // calls default constructor
```

### 7.2 delete — Deallocate

```cpp
delete p;        // free single object  (matches new T)
delete[] arr;    // free array          (matches new T[n])

// ❌ WRONG — mismatched delete/delete[]
delete arr;      // undefined behavior — must use delete[]

// Best practice after delete:
delete p;
p = nullptr;     // avoid dangling pointer (C++11: nullptr instead of NULL)
```

### 7.3 new vs malloc Comparison

| Feature | malloc (C) | new (C++) |
|---|---|---|
| Type safety | ❌ Returns void* (cast required) | ✅ Returns typed pointer |
| Initialization | ❌ No constructor called | ✅ Calls constructor |
| Error handling | Returns NULL on failure | Throws `std::bad_alloc` |
| Header needed | `<stdlib.h>` | None (built-in) |
| Counterpart | free() | delete / delete[] |
| Can be overloaded | ❌ No | ✅ Yes |

### 7.4 Linked List Node in C++

```cpp
struct Node {
    int data;
    Node* next;

    // Constructor — called automatically by new
    Node(int val) : data(val), next(nullptr) {}
};

// Create node
Node* newNode = new Node(10);   // data=10, next=nullptr

// Delete entire list
void deleteList(Node* head) {
    while (head != nullptr) {
        Node* temp = head;
        head = head->next;
        delete temp;    // calls destructor, frees memory
    }
}
```

### 7.5 Smart Pointers (Modern C++ — Recommended)

```cpp
#include <memory>

// unique_ptr — sole owner, auto-deleted when out of scope
std::unique_ptr<Node> node = std::make_unique<Node>(10);

// shared_ptr — reference counted, deleted when last owner gone
std::shared_ptr<Node> shared = std::make_shared<Node>(20);

// NO manual delete needed — memory managed automatically
// Smart pointers are preferred over raw pointers in modern C++
```

---

## 8. Call by Value, Call by Reference, Call by Pointer

This is fundamental to understanding how linked list functions work.

### 8.1 Call by Value

A **copy** of the argument is passed. Modifying the parameter does NOT affect the original.

```c
// C
void addOne(int x) {
    x = x + 1;     // modifies the LOCAL copy only
}

int main() {
    int a = 5;
    addOne(a);
    printf("%d\n", a);  // still 5 — original unchanged
}
```

### 8.2 Call by Pointer (C and C++)

The **address** of the variable is passed. Modifying through the pointer changes the original.

```c
// C — Call by Pointer
void addOne(int* x) {
    *x = *x + 1;    // dereference and modify the ORIGINAL
}

int main() {
    int a = 5;
    addOne(&a);         // pass address of a
    printf("%d\n", a);  // 6 — original changed!
}
```

### 8.3 Call by Reference (C++ only)

An **alias** (reference) to the original variable is passed. Cleaner syntax than pointer, same effect.

```cpp
// C++ — Call by Reference
void addOne(int& x) {
    x = x + 1;    // modifies original through reference (no dereference needed)
}

int main() {
    int a = 5;
    addOne(a);          // no & needed at call site
    std::cout << a;     // 6 — original changed!
}
```

### 8.4 Comparison Table

| Aspect | Call by Value | Call by Pointer | Call by Reference |
|---|---|---|---|
| What is passed | Copy of value | Address of variable | Alias (reference) |
| Original modified | ❌ No | ✅ Yes (via *ptr) | ✅ Yes (directly) |
| Syntax at call site | `f(a)` | `f(&a)` | `f(a)` |
| Syntax in function | `int x` | `int* x` | `int& x` |
| Can be NULL | N/A | ✅ Can be NULL | ❌ Cannot be NULL |
| Language | C and C++ | C and C++ | C++ only |
| Use case | Simple values | When NULL is possible | Preferred in C++ |

---

## 9. Passing Pointers to Methods — C and C++

### 9.1 Passing a Pointer to Modify a Single Value (C)

```c
void doubleValue(int* ptr) {
    *ptr = *ptr * 2;    // dereference to access and modify original
}

int x = 5;
doubleValue(&x);
printf("%d\n", x);  // 10
```

### 9.2 Passing Pointer to Pointer — Modifying Head (Critical for Linked Lists!)

When you insert at the head, the head pointer itself changes. You must pass `Node**` (pointer to pointer) to modify the caller's `head`.

```c
// ❌ WRONG — head change doesn't propagate back to caller
void insertAtBeginning_Wrong(Node* head, int value) {
    Node* newNode = createNode(value);
    newNode->next = head;
    head = newNode;   // modifies LOCAL copy of head pointer — caller unchanged!
}

// ✅ CORRECT — pass pointer to head pointer
void insertAtBeginning(Node** head, int value) {
    Node* newNode = createNode(value);
    newNode->next = *head;
    *head = newNode;   // dereference to modify the ORIGINAL head pointer
}

// Call site:
Node* head = NULL;
insertAtBeginning(&head, 10);   // pass address of head
insertAtBeginning(&head, 20);
// list is now: 20 → 10 → NULL
```

### 9.3 Passing Pointer by Reference in C++

Cleaner than `**` — use `Node*&` (reference to a pointer):

```cpp
void insertAtBeginning(Node*& head, int value) {
    Node* newNode = new Node(value);
    newNode->next = head;
    head = newNode;    // modifies original head pointer directly
}

// Call site (no & needed):
Node* head = nullptr;
insertAtBeginning(head, 10);
insertAtBeginning(head, 20);
```

### 9.4 Passing Arrays to Functions

Arrays **decay** to pointers when passed to functions — the function receives the address of the first element.

```c
// Array passed as pointer — no copy of the array is made
void printArray(int* arr, int n) {
    for (int i = 0; i < n; i++) {
        printf("%d ", arr[i]);   // arr[i] is equivalent to *(arr + i)
    }
}

int numbers[] = {1, 2, 3, 4, 5};
printArray(numbers, 5);   // numbers decays to &numbers[0]

// Modifying array inside function DOES affect original
void addTen(int* arr, int n) {
    for (int i = 0; i < n; i++) arr[i] += 10;   // modifies original
}
```

### 9.5 Static Methods and Linked Lists

A **static method** in C++ (or static function in C) belongs to the class/file, not to an instance. Useful for utility functions like `createNode` or `merge`.

```cpp
class LinkedList {
public:
    // Static factory method — no instance needed
    static Node* createNode(int value) {
        return new Node(value);
    }

    // Static merge — takes two lists, returns merged
    static Node* mergeSorted(Node* l1, Node* l2) {
        if (!l1) return l2;
        if (!l2) return l1;
        if (l1->data <= l2->data) {
            l1->next = mergeSorted(l1->next, l2);
            return l1;
        } else {
            l2->next = mergeSorted(l1, l2->next);
            return l2;
        }
    }
};

// Usage — no object needed
Node* n = LinkedList::createNode(42);
```

---

## 10. How Arrays and Strings Live in Memory

### 10.1 Arrays in Memory

```c
int arr[5] = {10, 20, 30, 40, 50};

Memory layout (assuming sizeof(int) = 4 bytes):
Address:  1000   1004   1008   1012   1016
Value:     10     20     30     40     50
           ↑
         arr (base address)

arr[0] is at address 1000
arr[1] is at address 1004  (= 1000 + 1*4)
arr[2] is at address 1008  (= 1000 + 2*4)
arr[i] is at address (base + i * sizeof(int))
```

### 10.2 Strings in Memory — C

In C, a string is a **null-terminated char array**. The null terminator `\0` marks the end.

```c
char str[] = "Hello";
// Memory: ['H','e','l','l','o','\0']
//  Addresses: 2000 2001 2002 2003 2004 2005

// String literal (read-only, in data segment):
char* s = "World";   // s points to read-only memory
// s[0] = 'w';       // ❌ CRASH — modifying read-only memory

// Mutable string (on stack or heap):
char buf[] = "Hello";  // copied to stack — can be modified
buf[0] = 'h';          // ✅ OK
```

### 10.3 Strings in Memory — C++

```cpp
// C-style string (char*)   — raw memory, manual management
char cstr[] = "Hello";

// std::string              — manages memory automatically
std::string s = "Hello";
// Internally: heap-allocated char array + length + capacity
s += " World";   // may reallocate if capacity exceeded

// String Interning (literals):
const char* a = "abc";
const char* b = "abc";
// a and b may point to the SAME address (compiler optimization)
```

### 10.4 Strings in Memory — Java

```java
// String literals → String Pool (special heap area)
String a = "hello";
String b = "hello";
System.out.println(a == b);          // true  — same pool object
System.out.println(a.equals(b));     // true  — same content

// new String() → separate heap object (bypasses pool)
String c = new String("hello");
String d = new String("hello");
System.out.println(c == d);          // false — different heap objects
System.out.println(c.equals(d));     // true  — same content

// String is IMMUTABLE in Java
// Every modification creates a new String object
String s = "Hello";
s = s + " World";   // s now points to a NEW String object
                     // "Hello" becomes eligible for GC
```

---

## 11. Java Memory Model — Heap, Stack, References

Java does **not have pointers** in the C sense. It uses **references** — similar to pointers but safer (no pointer arithmetic, no manual free).

### 11.1 Java Memory Regions

```
┌─────────────────────────────────────────────────────────────────┐
│                       JVM MEMORY                                │
│                                                                 │
│  ┌───────────────────────────┐  ┌───────────────────────────┐  │
│  │         HEAP              │  │         STACK             │  │
│  │                           │  │ (per thread)              │  │
│  │  All objects live here    │  │                           │  │
│  │  Node objects             │  │  Local variables          │  │
│  │  String objects           │  │  Primitive values (int)   │  │
│  │  Array objects            │  │  Object references        │  │
│  │                           │  │  (the address, not obj)   │  │
│  │  Managed by GC            │  │  Auto-cleaned on return   │  │
│  └───────────────────────────┘  └───────────────────────────┘  │
│                                                                 │
│  ┌───────────────────────────┐  ┌───────────────────────────┐  │
│  │    METHOD AREA            │  │   PC REGISTERS            │  │
│  │  Class metadata           │  │   Current instruction     │  │
│  │  Static variables         │  │   per thread              │  │
│  │  Constant pool            │  └───────────────────────────┘  │
│  └───────────────────────────┘                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 11.2 Java References vs C Pointers

```java
// Java — references
Node node1 = new Node(10);  // node1 is a REFERENCE (address) to the heap object
Node node2 = node1;         // node2 holds the SAME address — both point to same object

node2.data = 99;
System.out.println(node1.data);  // 99 — same object modified through node2!

// Null reference
Node head = null;           // equivalent to C's NULL pointer
// head.data = 10;          // NullPointerException — equivalent to segfault
```

### 11.3 Java LinkedList Node in Memory

```java
class Node {
    int data;       // 4 bytes — stored directly in the object
    Node next;      // 4/8 bytes — reference (address) to next Node on heap
                    // NOT the Node itself — just its address
}

Node n1 = new Node();   // allocates on heap: [data field | next reference]
n1.data = 10;
n1.next = null;

Node n2 = new Node();
n2.data = 20;

n1.next = n2;   // n1's 'next' field now holds n2's heap address

// Memory layout (heap):
// Addr 0x100: [data=10 | next=0x200]    ← n1
// Addr 0x200: [data=20 | next=null]     ← n2
// Stack: n1 = 0x100, n2 = 0x200 (just addresses)
```

### 11.4 Garbage Collection — No Manual Free

```java
Node head = new Node(10);   // heap object created
head.next = new Node(20);

head = null;   // head no longer references the first node
               // Both nodes are now UNREACHABLE
               // GC will reclaim their memory automatically

// Java guarantees:
// ✅ No dangling pointers
// ✅ No memory leaks (as long as you don't hold unnecessary references)
// ✅ No double-free bugs
// ⚠️ GC pauses can affect performance
```

---

## 12. Node Structure — C, C++, Java

### 12.1 Singly Linked List Node

**C:**
```c
typedef struct Node {
    int data;
    struct Node* next;
} Node;

// Create node
Node* createNode(int val) {
    Node* n = (Node*) malloc(sizeof(Node));
    n->data = val;
    n->next = NULL;
    return n;
}
```

**C++:**
```cpp
struct Node {
    int data;
    Node* next;
    Node(int val) : data(val), next(nullptr) {}
};
```

**Java:**
```java
class Node {
    int data;
    Node next;
    Node(int val) {
        this.data = val;
        this.next = null;
    }
}
```

### 12.2 Doubly Linked List Node

**C:**
```c
typedef struct DNode {
    int data;
    struct DNode* prev;
    struct DNode* next;
} DNode;
```

**C++:**
```cpp
struct DNode {
    int data;
    DNode* prev;
    DNode* next;
    DNode(int val) : data(val), prev(nullptr), next(nullptr) {}
};
```

**Java:**
```java
class DNode {
    int data;
    DNode prev, next;
    DNode(int val) { this.data = val; }
}
```

---

## 13. CRUD Operations on Singly Linked List

### Java Implementation

```java
public class SinglyLinkedList {

    // ── Node ──────────────────────────────────────────────────────
    static class Node {
        int data;
        Node next;
        Node(int val) { this.data = val; this.next = null; }
    }

    Node head;  // entry point to the list

    // ── CREATE ────────────────────────────────────────────────────

    /** Insert at the beginning — O(1) */
    public void insertAtHead(int val) {
        Node newNode = new Node(val);
        newNode.next = head;
        head = newNode;
    }

    /** Insert at the end — O(n) */
    public void insertAtTail(int val) {
        Node newNode = new Node(val);
        if (head == null) { head = newNode; return; }
        Node curr = head;
        while (curr.next != null) curr = curr.next;
        curr.next = newNode;
    }

    /** Insert after a given value — O(n) */
    public void insertAfter(int target, int val) {
        Node curr = head;
        while (curr != null && curr.data != target) curr = curr.next;
        if (curr == null) { System.out.println("Target not found"); return; }
        Node newNode = new Node(val);
        newNode.next = curr.next;
        curr.next = newNode;
    }

    /** Insert at a given position (0-indexed) — O(n) */
    public void insertAtPosition(int pos, int val) {
        if (pos == 0) { insertAtHead(val); return; }
        Node curr = head;
        for (int i = 0; i < pos - 1 && curr != null; i++) curr = curr.next;
        if (curr == null) { System.out.println("Position out of bounds"); return; }
        Node newNode = new Node(val);
        newNode.next = curr.next;
        curr.next = newNode;
    }

    // ── READ ──────────────────────────────────────────────────────

    /** Print entire list — O(n) */
    public void display() {
        Node curr = head;
        while (curr != null) {
            System.out.print(curr.data + (curr.next != null ? " → " : " → NULL\n"));
            curr = curr.next;
        }
        if (head == null) System.out.println("List is empty");
    }

    /** Search for a value — O(n) */
    public boolean search(int val) {
        Node curr = head;
        while (curr != null) {
            if (curr.data == val) return true;
            curr = curr.next;
        }
        return false;
    }

    /** Get node at position (0-indexed) — O(n) */
    public int get(int pos) {
        Node curr = head;
        for (int i = 0; i < pos && curr != null; i++) curr = curr.next;
        if (curr == null) throw new IndexOutOfBoundsException("Invalid position");
        return curr.data;
    }

    /** Return length of list — O(n) */
    public int length() {
        int count = 0;
        Node curr = head;
        while (curr != null) { count++; curr = curr.next; }
        return count;
    }

    // ── UPDATE ────────────────────────────────────────────────────

    /** Update first occurrence of oldVal to newVal — O(n) */
    public boolean update(int oldVal, int newVal) {
        Node curr = head;
        while (curr != null) {
            if (curr.data == oldVal) { curr.data = newVal; return true; }
            curr = curr.next;
        }
        return false;
    }

    // ── DELETE ────────────────────────────────────────────────────

    /** Delete from head — O(1) */
    public void deleteAtHead() {
        if (head == null) { System.out.println("List is empty"); return; }
        head = head.next;
    }

    /** Delete from tail — O(n) */
    public void deleteAtTail() {
        if (head == null) return;
        if (head.next == null) { head = null; return; }
        Node curr = head;
        while (curr.next.next != null) curr = curr.next;
        curr.next = null;
    }

    /** Delete first occurrence of value — O(n) */
    public void deleteByValue(int val) {
        if (head == null) return;
        if (head.data == val) { head = head.next; return; }
        Node curr = head;
        while (curr.next != null && curr.next.data != val) curr = curr.next;
        if (curr.next != null) curr.next = curr.next.next;
    }

    /** Delete at position (0-indexed) — O(n) */
    public void deleteAtPosition(int pos) {
        if (head == null) return;
        if (pos == 0) { head = head.next; return; }
        Node curr = head;
        for (int i = 0; i < pos - 1 && curr.next != null; i++) curr = curr.next;
        if (curr.next != null) curr.next = curr.next.next;
    }

    // ── MAIN ──────────────────────────────────────────────────────
    public static void main(String[] args) {
        SinglyLinkedList list = new SinglyLinkedList();

        list.insertAtTail(10);
        list.insertAtTail(20);
        list.insertAtTail(30);
        list.insertAtHead(5);
        list.insertAfter(20, 25);
        list.display();        // 5 → 10 → 20 → 25 → 30 → NULL

        System.out.println("Length: " + list.length());        // 5
        System.out.println("Search 25: " + list.search(25));   // true

        list.update(25, 99);
        list.display();        // 5 → 10 → 20 → 99 → 30 → NULL

        list.deleteAtHead();
        list.deleteAtTail();
        list.deleteByValue(99);
        list.display();        // 10 → 20 → NULL
    }
}
```

---

## 14. CRUD Operations on Doubly Linked List

```java
public class DoublyLinkedList {

    static class Node {
        int data;
        Node prev, next;
        Node(int val) { this.data = val; }
    }

    Node head, tail;

    /** Insert at head — O(1) */
    public void insertAtHead(int val) {
        Node newNode = new Node(val);
        if (head == null) { head = tail = newNode; return; }
        newNode.next = head;
        head.prev = newNode;
        head = newNode;
    }

    /** Insert at tail — O(1) with tail pointer */
    public void insertAtTail(int val) {
        Node newNode = new Node(val);
        if (tail == null) { head = tail = newNode; return; }
        tail.next = newNode;
        newNode.prev = tail;
        tail = newNode;
    }

    /** Delete a given node — O(1) since we have prev pointer */
    public void deleteNode(Node node) {
        if (node == null) return;
        if (node.prev != null) node.prev.next = node.next;
        else head = node.next;           // deleting head
        if (node.next != null) node.next.prev = node.prev;
        else tail = node.prev;           // deleting tail
    }

    /** Print forward */
    public void displayForward() {
        Node curr = head;
        System.out.print("HEAD ↔ ");
        while (curr != null) {
            System.out.print(curr.data + (curr.next != null ? " ↔ " : " ↔ NULL\n"));
            curr = curr.next;
        }
    }

    /** Print backward */
    public void displayBackward() {
        Node curr = tail;
        System.out.print("TAIL ↔ ");
        while (curr != null) {
            System.out.print(curr.data + (curr.prev != null ? " ↔ " : " ↔ NULL\n"));
            curr = curr.prev;
        }
    }
}
```

---

## 15. CRUD Operations on Circular Linked List

```java
public class CircularLinkedList {

    static class Node {
        int data;
        Node next;
        Node(int val) { this.data = val; }
    }

    Node tail;  // only keep tail — tail.next = head

    /** Insert at beginning — O(1) */
    public void insertAtHead(int val) {
        Node newNode = new Node(val);
        if (tail == null) { tail = newNode; tail.next = tail; return; }
        newNode.next = tail.next;   // new node points to current head
        tail.next = newNode;        // tail points to new head
    }

    /** Insert at end — O(1) */
    public void insertAtTail(int val) {
        insertAtHead(val);          // insert at head first
        tail = tail.next;           // then advance tail to the new node
    }

    /** Display circular list — O(n) */
    public void display() {
        if (tail == null) { System.out.println("Empty"); return; }
        Node curr = tail.next;   // start from head
        do {
            System.out.print(curr.data + " → ");
            curr = curr.next;
        } while (curr != tail.next);
        System.out.println("(back to head)");
    }

    /** Delete by value — O(n) */
    public void delete(int val) {
        if (tail == null) return;
        Node curr = tail.next, prev = tail;
        do {
            if (curr.data == val) {
                if (curr == tail.next && curr == tail) { tail = null; return; }
                prev.next = curr.next;
                if (curr == tail) tail = prev;
                return;
            }
            prev = curr;
            curr = curr.next;
        } while (curr != tail.next);
    }
}
```

---

## 16. C Standard Library Implementation

Full singly linked list in C using malloc/free:

```c
#include <stdio.h>
#include <stdlib.h>

/* ── Node definition ───────────────────────────────────────── */
typedef struct Node {
    int data;
    struct Node* next;
} Node;

/* ── Create a new node ────────────────────────────────────── */
Node* createNode(int val) {
    Node* n = (Node*) malloc(sizeof(Node));
    if (!n) { perror("malloc"); exit(EXIT_FAILURE); }
    n->data = val;
    n->next = NULL;
    return n;
}

/* ── Insert at head ───────────────────────────────────────── */
void insertHead(Node** head, int val) {
    Node* n = createNode(val);
    n->next = *head;
    *head = n;
}

/* ── Insert at tail ───────────────────────────────────────── */
void insertTail(Node** head, int val) {
    Node* n = createNode(val);
    if (*head == NULL) { *head = n; return; }
    Node* curr = *head;
    while (curr->next) curr = curr->next;
    curr->next = n;
}

/* ── Delete by value ──────────────────────────────────────── */
void deleteByValue(Node** head, int val) {
    if (!*head) return;
    if ((*head)->data == val) {
        Node* temp = *head;
        *head = (*head)->next;
        free(temp);
        return;
    }
    Node* curr = *head;
    while (curr->next && curr->next->data != val) curr = curr->next;
    if (curr->next) {
        Node* temp = curr->next;
        curr->next = temp->next;
        free(temp);
    }
}

/* ── Display ──────────────────────────────────────────────── */
void display(Node* head) {
    while (head) {
        printf("%d%s", head->data, head->next ? " -> " : " -> NULL\n");
        head = head->next;
    }
}

/* ── Free entire list ─────────────────────────────────────── */
void freeList(Node** head) {
    Node* curr = *head;
    while (curr) {
        Node* temp = curr;
        curr = curr->next;
        free(temp);
    }
    *head = NULL;   // prevent dangling pointer
}

/* ── Main ─────────────────────────────────────────────────── */
int main() {
    Node* head = NULL;

    insertTail(&head, 10);
    insertTail(&head, 20);
    insertTail(&head, 30);
    insertHead(&head, 5);
    display(head);           // 5 -> 10 -> 20 -> 30 -> NULL

    deleteByValue(&head, 20);
    display(head);           // 5 -> 10 -> 30 -> NULL

    freeList(&head);
    printf("head after free: %p\n", (void*)head);  // NULL
    return 0;
}
```

---

## 17. C++ STL — list, forward_list

### 17.1 std::forward_list (Singly Linked List)

```cpp
#include <forward_list>
#include <iostream>

std::forward_list<int> flist = {10, 20, 30};

flist.push_front(5);           // insert at head: 5, 10, 20, 30
flist.insert_after(flist.begin(), 7);  // after first: 5, 7, 10, 20, 30
flist.remove(10);              // remove value 10
flist.reverse();               // reverse in place
flist.sort();                  // sort ascending

for (int x : flist) std::cout << x << " ";
```

### 17.2 std::list (Doubly Linked List)

```cpp
#include <list>
#include <iostream>

std::list<int> lst = {10, 20, 30};

lst.push_back(40);             // insert at end
lst.push_front(5);             // insert at head
lst.insert(++lst.begin(), 7);  // insert at position

lst.pop_back();                // remove tail
lst.pop_front();               // remove head

// Iterator traversal
for (auto it = lst.begin(); it != lst.end(); ++it) {
    std::cout << *it << " ";
}

// Reverse iteration (only possible with std::list, not forward_list)
for (auto it = lst.rbegin(); it != lst.rend(); ++it) {
    std::cout << *it << " ";
}

lst.sort();
lst.reverse();
lst.remove(20);          // remove all nodes with value 20
lst.unique();            // remove consecutive duplicates (after sort)
```

---

## 18. Java LinkedList — java.util.LinkedList

Java's `LinkedList` implements both `List` and `Deque` interfaces — backed by a doubly linked list.

```java
import java.util.LinkedList;
import java.util.Iterator;

LinkedList<Integer> ll = new LinkedList<>();

// ── Add ──────────────────────────────────────────────────────
ll.add(20);              // add at end
ll.addFirst(10);         // add at head
ll.addLast(30);          // add at tail
ll.add(1, 15);           // add at index 1

// ── Access ───────────────────────────────────────────────────
System.out.println(ll.get(0));        // 10 — O(n) traversal
System.out.println(ll.getFirst());    // 10
System.out.println(ll.getLast());     // 30
System.out.println(ll.size());        // 4
System.out.println(ll.contains(15));  // true
System.out.println(ll.indexOf(15));   // 1

// ── Update ───────────────────────────────────────────────────
ll.set(1, 99);           // replace index 1 with 99

// ── Remove ───────────────────────────────────────────────────
ll.remove();             // remove head (like removeFirst)
ll.removeFirst();        // remove head
ll.removeLast();         // remove tail
ll.remove(Integer.valueOf(99)); // remove first occurrence of value 99
ll.remove(0);            // remove at index 0

// ── Deque operations ─────────────────────────────────────────
ll.push(5);              // equivalent to addFirst
ll.pop();                // equivalent to removeFirst
ll.peek();               // returns head without removing
ll.offer(50);            // add at tail (Queue interface)
ll.poll();               // remove head (Queue interface)

// ── Iteration ────────────────────────────────────────────────
for (int x : ll) System.out.print(x + " ");

Iterator<Integer> it = ll.iterator();
while (it.hasNext()) System.out.print(it.next() + " ");

// Reverse iteration
java.util.ListIterator<Integer> lit = ll.listIterator(ll.size());
while (lit.hasPrevious()) System.out.print(lit.previous() + " ");
```

---

## 19. Interview Questions — Beginner

These questions test fundamental understanding of linked list structure and basic operations.

| # | Question | Key Concept | Approach |
|---|---|---|---|
| 1 | What is a linked list? How does it differ from an array? | Structure, memory | Contiguous vs scattered memory |
| 2 | What is a node? What fields does it contain? | Node structure | data + pointer(s) |
| 3 | How do you create a linked list in Java? In C? | Implementation | new Node() vs malloc |
| 4 | What is the head pointer? Why is it so important? | Traversal entry point | Losing head = losing the list |
| 5 | How do you insert a node at the beginning? What is its time complexity? | Insert at head | Update head — O(1) |
| 6 | How do you insert a node at the end? | Insert at tail | Traverse to last node — O(n) |
| 7 | How do you delete a node by value? | Delete | Find previous node, relink |
| 8 | How do you find the length of a linked list? | Traversal | Count while traversing — O(n) |
| 9 | How do you search for a value in a linked list? | Linear search | Traverse comparing values |
| 10 | What is a singly linked list? Doubly? Circular? | Types | Direction and cycle properties |
| 11 | What are the advantages of a linked list over an array? | Trade-offs | Dynamic size, O(1) insert at head |
| 12 | What are the disadvantages of a linked list? | Trade-offs | No random access, extra memory |
| 13 | What is a NULL pointer in a linked list? Why does it matter? | Termination | Marks end; NULL deref = crash |
| 14 | What is the time complexity of accessing the kth element? | Access | O(k) — must traverse |
| 15 | Reverse a linked list iteratively. | Classic | 3-pointer: prev, curr, next |

---

## 20. Interview Questions — Intermediate

These questions are commonly asked at product-based companies and coding rounds.

| # | Question | Approach | Time |
|---|---|---|---|
| 1 | Reverse a linked list recursively | Base: head.next==null; Reverse rest then fix pointers | O(n) |
| 2 | Detect a cycle in a linked list | Floyd's tortoise & hare: slow/fast pointers | O(n) |
| 3 | Find the starting node of a cycle | Floyd's algorithm phase 2 | O(n) |
| 4 | Find the middle of a linked list | Slow/fast pointer: when fast reaches end, slow is at middle | O(n) |
| 5 | Merge two sorted linked lists | Compare heads, link smaller, recurse | O(m+n) |
| 6 | Remove Nth node from the end | Two pointer with N gap between them | O(n) |
| 7 | Check if a linked list is a palindrome | Find middle + reverse second half + compare | O(n) |
| 8 | Remove duplicates from sorted linked list | Skip nodes where curr.data == curr.next.data | O(n) |
| 9 | Remove duplicates from unsorted linked list | HashSet to track seen values | O(n) |
| 10 | Find intersection of two linked lists | Length difference + align starts, then traverse together | O(m+n) |
| 11 | Add two numbers represented as linked lists | Traverse both, carry forward | O(max(m,n)) |
| 12 | Rotate a linked list by k positions | Find k-th from end, relink head and tail | O(n) |
| 13 | Flatten a multilevel doubly linked list | DFS at each child pointer | O(n) |
| 14 | Clone a linked list with random pointer | HashMap old→new or in-place interleaving | O(n) |
| 15 | Partition a linked list around value X | Two sub-lists (< X and >= X), then merge | O(n) |

### Selected Solutions in Java

```java
// ── Reverse Linked List (Iterative) ──────────────────────────
public Node reverse(Node head) {
    Node prev = null, curr = head, next;
    while (curr != null) {
        next = curr.next;
        curr.next = prev;   // reverse the link
        prev = curr;
        curr = next;
    }
    return prev;            // new head
}

// ── Detect Cycle (Floyd's Algorithm) ─────────────────────────
public boolean hasCycle(Node head) {
    Node slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;         // moves 1 step
        fast = fast.next.next;    // moves 2 steps
        if (slow == fast) return true;  // they met → cycle!
    }
    return false;
}

// ── Find Middle Node ──────────────────────────────────────────
public Node findMiddle(Node head) {
    Node slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow;   // slow is at middle when fast reaches end
}

// ── Merge Two Sorted Lists ────────────────────────────────────
public Node mergeSorted(Node l1, Node l2) {
    if (l1 == null) return l2;
    if (l2 == null) return l1;
    if (l1.data <= l2.data) {
        l1.next = mergeSorted(l1.next, l2);
        return l1;
    } else {
        l2.next = mergeSorted(l1, l2.next);
        return l2;
    }
}
```

---

## 21. Interview Questions — Advanced

These questions appear in senior rounds, system design interviews, and competitive programming.

| # | Question | Approach |
|---|---|---|
| 1 | Sort a linked list using Merge Sort | Divide at middle (slow/fast), recurse, merge — O(n log n) |
| 2 | Sort a linked list using Quick Sort | Partition around pivot, recurse each partition |
| 3 | Reverse nodes in k-groups | Reverse k nodes at a time, recurse on the rest |
| 4 | Find the length of the loop in a cycle | After Floyd detects meeting point, count steps in loop |
| 5 | LRU Cache implementation using DLL + HashMap | HashMap for O(1) access, DLL for O(1) eviction |
| 6 | Implement a stack using a linked list | Push = insertAtHead; Pop = deleteAtHead |
| 7 | Implement a queue using a linked list | Enqueue = insertAtTail; Dequeue = deleteAtHead |
| 8 | Serialize and deserialize a linked list | Convert to string/array and rebuild |
| 9 | XOR Linked List — memory-efficient doubly LL | each node stores prev XOR next address |
| 10 | Skip List — probabilistic search in O(log n) | Multiple levels of express lanes |
| 11 | Detect if two linked lists have the same structure | Recursive shape comparison |
| 12 | Flattening a linked list (2D to 1D) | Merge sorted child lists bottom-up |
| 13 | Median of a stream using two linked lists | Maintain sorted halves |
| 14 | Memory-efficient deletion without head pointer | Copy next node's data into current, delete next |
| 15 | Design a linked list that supports O(1) insert, delete, and getRandom | HashMap + DLL |

### Memory-Efficient Deletion (O(1) — No head pointer)

```java
// Classic trick: when given only the node to delete (not head)
// Copy next node's data into current node, then delete next node
public void deleteNodeInPlace(Node node) {
    // Works only if node is NOT the last node
    node.data = node.next.data;    // copy next's data
    node.next = node.next.next;    // skip next node (effectively deletes it)
}
```

### LRU Cache Skeleton

```java
import java.util.HashMap;

class LRUCache {
    class DNode { int key, val; DNode prev, next; }

    DNode head = new DNode(), tail = new DNode();
    HashMap<Integer, DNode> map = new HashMap<>();
    int capacity;

    LRUCache(int cap) {
        capacity = cap;
        head.next = tail;
        tail.prev = head;
    }

    private void remove(DNode n) {
        n.prev.next = n.next;
        n.next.prev = n.prev;
    }

    private void insertFront(DNode n) {
        n.next = head.next; n.prev = head;
        head.next.prev = n; head.next = n;
    }

    public int get(int key) {
        if (!map.containsKey(key)) return -1;
        DNode n = map.get(key);
        remove(n); insertFront(n);   // move to front (most recent)
        return n.val;
    }

    public void put(int key, int value) {
        if (map.containsKey(key)) remove(map.get(key));
        if (map.size() == capacity) {
            DNode lru = tail.prev;
            remove(lru); map.remove(lru.key);   // evict LRU (closest to tail)
        }
        DNode n = new DNode(); n.key = key; n.val = value;
        insertFront(n); map.put(key, n);
    }
}
```

---

## 22. Repository Structure

```
linkedlist-masterclass/
│
├── README.md                          ← You are here (Complete guide)
│
├── java/
│   ├── SinglyLinkedList.java          ← Full CRUD + standard operations
│   ├── DoublyLinkedList.java          ← CRUD with prev pointer
│   ├── CircularLinkedList.java        ← Circular singly LL
│   ├── LinkedListProblems.java        ← Reverse, cycle detect, merge, middle
│   └── LRUCache.java                  ← LRU Cache (DLL + HashMap)
│
├── c/
│   ├── singly_linked_list.c           ← malloc/free, full CRUD
│   ├── doubly_linked_list.c           ← DLL in C with calloc
│   └── pointer_examples.c            ← call by value/pointer demos
│
└── cpp/
    ├── singly_linked_list.cpp         ← new/delete, constructor
    ├── stl_list_demo.cpp              ← std::list and std::forward_list
    └── smart_pointer_list.cpp        ← unique_ptr and shared_ptr nodes
```

---

## 🔖 Quick Reference Cheat Sheet

```
LINKED LIST COMPLEXITY CHEAT SHEET
─────────────────────────────────────────────────────────────────
Operation          │ Singly LL │ Doubly LL │ Array
─────────────────────────────────────────────────────────────────
Access by index    │   O(n)    │   O(n)    │  O(1)
Insert at head     │   O(1)    │   O(1)    │  O(n)
Insert at tail     │   O(n)    │   O(1)*   │  O(1)*
Insert in middle   │   O(n)    │   O(n)    │  O(n)
Delete at head     │   O(1)    │   O(1)    │  O(n)
Delete at tail     │   O(n)    │   O(1)*   │  O(1)*
Delete given node  │   O(n)    │   O(1)    │  O(n)
Search             │   O(n)    │   O(n)    │  O(n)
─────────────────────────────────────────────────────────────────
* O(1) with tail pointer

MEMORY PER NODE
  Singly LL:  data + 1 pointer  (e.g. 4 + 8 = 12 bytes for int node)
  Doubly LL:  data + 2 pointers (e.g. 4 + 16 = 20 bytes for int node)

KEY RULES
  ✅ Always check for NULL before dereferencing a pointer
  ✅ Always free/delete every malloc/new to prevent memory leaks
  ✅ Store next pointer before relinking in delete operations
  ✅ In C, pass Node** to modify head inside a function
  ✅ In C++, pass Node*& for cleaner pointer modification
  ✅ In Java, objects are references — no manual memory management
```

---

*Complete implementations in the `java/`, `c/`, and `cpp/` folders with detailed inline comments.*
