# 💻 Subject 7: Programming Fundamentals
### Lab Assistant (CSE/IT/CA) — Complete Theory Notes
> **Exam Type:** MCQ | Focus: Concepts, syntax patterns, OOP, C/C++/Python/Java basics

---

## 📑 Table of Contents
1. [Introduction to Programming](#1-introduction-to-programming)
2. [Variables & Data Types](#2-variables--data-types)
3. [Operators](#3-operators)
4. [Control Structures](#4-control-structures)
5. [Functions](#5-functions)
6. [Arrays & Strings](#6-arrays--strings)
7. [Pointers (C/C++)](#7-pointers-cc)
8. [Object-Oriented Programming (OOP)](#8-object-oriented-programming-oop)
9. [C Language Specifics](#9-c-language-specifics)
10. [C++ Specifics](#10-c-specifics)
11. [Python Specifics](#11-python-specifics)
12. [Java Specifics](#12-java-specifics)
13. [Programming Language Comparison](#13-programming-language-comparison)
14. [Quick-Fire MCQ Facts](#14-quick-fire-mcq-facts)

---

## 1. Introduction to Programming

### What is a Program?
A set of instructions that tells a computer what to do.

### Types of Programming Languages

| Type | Description | Examples |
|---|---|---|
| **Machine Language** | Binary (0s and 1s); directly executed by CPU | 01001000 |
| **Assembly Language** | Low-level; mnemonics for machine instructions | MOV AX, 5 |
| **High-Level Language** | Human-readable; compiled or interpreted | C, C++, Java, Python |
| **Scripting Language** | Interpreted; automation/web | Python, JavaScript, Bash |

### Compiled vs Interpreted

| Feature | Compiled | Interpreted |
|---|---|---|
| Translation | Translated all at once to machine code | Translated line by line at runtime |
| Speed | Faster execution | Slower execution |
| Error detection | At compile time | At runtime |
| Portability | Less (platform-specific binary) | More (needs interpreter) |
| Examples | C, C++, Java (to bytecode) | Python, JavaScript, Ruby |

> **Java is both**: compiled to bytecode (portable), then JVM interprets/JIT compiles it.

### Programming Paradigms

| Paradigm | Description | Languages |
|---|---|---|
| **Procedural** | Step-by-step instructions; top-down approach | C, Pascal |
| **Object-Oriented** | Based on objects with data and methods | Java, C++, Python |
| **Functional** | Functions as first-class; avoids state changes | Haskell, Lisp, (Python) |
| **Declarative** | Describe WHAT, not HOW | SQL, HTML |
| **Scripting** | Automate tasks; interpreted | Python, Bash, JavaScript |

---

## 2. Variables & Data Types

### Variables

```
A variable is a named memory location that stores a value.

Declaration: datatype variableName;
Assignment:  variableName = value;
Both:        datatype variableName = value;

Rules for variable names:
- Must start with letter or underscore (_)
- Can contain letters, digits, underscores
- Case sensitive (age ≠ Age)
- Cannot use reserved keywords
```

### Primitive Data Types

| Data Type | Size | Range | Example |
|---|---|---|---|
| **int** | 4 bytes | -2,147,483,648 to 2,147,483,647 | `int x = 10;` |
| **short** | 2 bytes | -32,768 to 32,767 | `short s = 100;` |
| **long** | 4/8 bytes | Larger than int | `long l = 100000L;` |
| **float** | 4 bytes | ~7 decimal digits | `float f = 3.14f;` |
| **double** | 8 bytes | ~15 decimal digits | `double d = 3.14159;` |
| **char** | 1/2 bytes | Single character | `char c = 'A';` |
| **bool/boolean** | 1 bit (1 byte) | true / false | `bool b = true;` |

### Type Conversion

| Type | Description | Example |
|---|---|---|
| **Implicit (Widening)** | Automatic; no data loss | int → long → float → double |
| **Explicit (Narrowing/Casting)** | Manual; may lose data | `int x = (int) 3.14;` → x=3 |

```
Widening hierarchy: byte → short → int → long → float → double
```

---

## 3. Operators

### Types of Operators

| Category | Operators | Description |
|---|---|---|
| **Arithmetic** | +, -, *, /, % | Math operations; % = modulus (remainder) |
| **Relational/Comparison** | ==, !=, >, <, >=, <= | Returns boolean |
| **Logical** | && (AND), \|\| (OR), ! (NOT) | Logical operations |
| **Bitwise** | &, \|, ^, ~, <<, >> | Bit-level operations |
| **Assignment** | =, +=, -=, *=, /=, %= | Assign with operation |
| **Increment/Decrement** | ++, -- | Pre/Post increment |
| **Ternary** | condition ? value1 : value2 | Shorthand if-else |
| **sizeof** | sizeof(type) | Size of data type in bytes |

### Pre vs Post Increment

```c
int x = 5;
int a = ++x;  // Pre-increment: x becomes 6, a = 6
int b = x++;  // Post-increment: b = 6, then x becomes 7

// Post: use current value THEN increment
// Pre: increment THEN use value
```

### Operator Precedence (High to Low)

| Precedence | Operators |
|---|---|
| Highest | `()` parentheses, `[]` array, `->` `++` `--` (postfix) |
| | `++` `--` (prefix), `!` `~` `-` (unary), `sizeof`, `*` (dereference) |
| | `*` `/` `%` |
| | `+` `-` |
| | `<<` `>>` (bitwise shift) |
| | `<` `<=` `>` `>=` |
| | `==` `!=` |
| | `&` (bitwise AND) |
| | `^` (bitwise XOR) |
| | `\|` (bitwise OR) |
| | `&&` (logical AND) |
| | `\|\|` (logical OR) |
| Lowest | `=` `+=` `-=` etc. (assignment) |

### Bitwise Operations

| Operation | Example (A=60=0011 1100, B=13=0000 1101) | Result |
|---|---|---|
| AND (&) | A & B | 0000 1100 = 12 |
| OR (\|) | A \| B | 0011 1101 = 61 |
| XOR (^) | A ^ B | 0011 0001 = 49 |
| NOT (~) | ~A | 1100 0011 = -61 (2's complement) |
| Left Shift (<<) | A << 2 | 1111 0000 = 240 (×4) |
| Right Shift (>>) | A >> 2 | 0000 1111 = 15 (÷4) |

> `n << k` = n × 2^k; `n >> k` = n ÷ 2^k

---

## 4. Control Structures

### Conditional Statements

```c
// if-else
if (condition) {
    // code if true
} else if (other_condition) {
    // code
} else {
    // code if all false
}

// switch-case
switch (expression) {
    case value1:
        // code
        break;      // Important! Without break → fall-through
    case value2:
        // code
        break;
    default:
        // code
}
```

### Loops

| Loop | Syntax | When to Use | Min Executions |
|---|---|---|---|
| **for** | `for(init; condition; update)` | Known number of iterations | 0 (if condition false initially) |
| **while** | `while(condition)` | Unknown iterations; test before | 0 (if condition false initially) |
| **do-while** | `do{...}while(condition);` | Must execute at least once | **1** (test after first run) |

```c
// for loop
for (int i = 0; i < 5; i++) {
    printf("%d ", i);  // 0 1 2 3 4
}

// while loop
int i = 0;
while (i < 5) {
    printf("%d ", i++);
}

// do-while (executes at least once)
do {
    printf("Runs at least once");
} while (false);
```

### Loop Control Statements

| Statement | Effect |
|---|---|
| `break` | Exits the loop/switch immediately |
| `continue` | Skips rest of current iteration; goes to next |
| `goto` | Jumps to labeled statement (discouraged) |
| `return` | Exits function with optional value |

---

## 5. Functions

### Why Functions?
- **Reusability**: Write once, use many times
- **Modularity**: Break program into smaller pieces
- **Abstraction**: Hide implementation details

### Function Syntax (C/C++)

```c
// Function declaration (prototype)
return_type function_name(parameter_type param1, ...);

// Function definition
int add(int a, int b) {
    return a + b;
}

// Function call
int result = add(3, 5);  // result = 8
```

### Parameter Passing

| Method | Description | Changes original? | Languages |
|---|---|---|---|
| **Pass by Value** | Copy of value passed | No | C, Java (primitives) |
| **Pass by Reference** | Reference/address passed | Yes | C++ (&), Python objects |
| **Pass by Pointer** | Pointer (address) passed | Yes (via deref) | C, C++ |

```c
// Pass by Value (does NOT change original)
void doubleVal(int x) { x = x * 2; }  // x is a copy

// Pass by Pointer (DOES change original)
void doublePtr(int *x) { *x = *x * 2; }  // x is address
doublePtr(&num);  // pass address of num
```

### Recursion

```c
// A function that calls itself
int factorial(int n) {
    if (n == 0) return 1;    // Base case (MUST have!)
    return n * factorial(n-1); // Recursive case
}
// factorial(5) = 5 × 4 × 3 × 2 × 1 = 120
```

**Requirements for recursion:**
1. **Base case**: Condition to stop recursion
2. **Recursive case**: Calls itself with modified argument toward base case

---

## 6. Arrays & Strings

### Arrays

```c
// Declaration
int arr[5];               // Array of 5 integers
int arr[] = {1,2,3,4,5}; // Initialize

// Access
arr[0] = 10;  // First element (index 0)
arr[4] = 50;  // Last element (index n-1)

// 2D array
int matrix[3][4];
matrix[1][2] = 7;  // Row 1, Column 2
```

### Strings in C

```c
// String = array of char, terminated by '\0' (null character)
char str[10] = "Hello";  // Stored as: H,e,l,l,o,\0
// Length of "Hello" = 5; Array size needed = 6 (for \0)

// Common string functions (string.h)
strlen(s)        // Length of string (NOT counting \0)
strcpy(dest, src)// Copy src to dest
strcat(dest, src)// Append src to dest
strcmp(s1, s2)   // Compare: 0 if equal, <0 if s1<s2, >0 if s1>s2
strrev(s)        // Reverse string
```

---

## 7. Pointers (C/C++)

### What is a Pointer?
A variable that stores the **memory address** of another variable.

```c
int x = 10;
int *ptr;        // Declare pointer to int
ptr = &x;        // ptr stores address of x (&x means "address of x")

printf("%d", x);    // 10 (value of x)
printf("%p", ptr);  // 0x... (address of x)
printf("%d", *ptr); // 10 (dereference: value at address)

*ptr = 20;       // Modifies x through pointer → x is now 20
```

### Pointer Operations

| Operation | Symbol | Description |
|---|---|---|
| **Address-of** | `&var` | Gets address of variable |
| **Dereference** | `*ptr` | Gets value at address stored in ptr |
| **Pointer Arithmetic** | `ptr++` | Moves to next element (by element size) |

### Common Pointer Issues

| Issue | Description |
|---|---|
| **Null Pointer** | Pointer not initialized; dereferencing causes crash |
| **Dangling Pointer** | Points to freed memory |
| **Memory Leak** | Allocated memory not freed (`malloc` without `free`) |
| **Wild Pointer** | Uninitialized pointer; unpredictable behavior |

---

## 8. Object-Oriented Programming (OOP)

### Core OOP Concepts

### 1. Class and Object

```
CLASS = Blueprint/Template
OBJECT = Instance of a class (actual entity)

class Car {
    // Attributes (data members)
    String brand;
    int year;
    
    // Methods (member functions)
    void start() { ... }
    void stop()  { ... }
}

Car myCar = new Car();  // Object (instance)
```

### 2. Encapsulation

**Wrapping data (attributes) and methods together** in a class; hiding implementation details.

```java
class BankAccount {
    private double balance;  // Hidden from outside (private)
    
    // Public methods to access/modify balance
    public void deposit(double amount) { balance += amount; }
    public double getBalance() { return balance; }
}
```

**Benefits:**
- Data hiding (private members)
- Controlled access through getters/setters
- Easier maintenance

### 3. Inheritance

**New class (child/derived) acquires properties of existing class (parent/base).**

```
Inheritance types:
- Single:     A → B (B inherits from A)
- Multiple:   A, B → C (C inherits from both A and B) [C++, Python; NOT Java]
- Multilevel: A → B → C
- Hierarchical: A → B, A → C
- Hybrid:     Combination

Terminology:
- Base/Parent/Super class → Provides attributes and methods
- Derived/Child/Sub class → Inherits and may extend/override
```

```java
class Animal {
    String name;
    void eat() { System.out.println("Eating..."); }
}

class Dog extends Animal {     // Dog inherits from Animal
    void bark() { System.out.println("Woof!"); }
}

Dog d = new Dog();
d.eat();  // Inherited from Animal
d.bark(); // Dog's own method
```

### 4. Polymorphism

**One interface, multiple implementations.** "One name, many forms."

| Type | Description | How |
|---|---|---|
| **Compile-time (Static)** | Method Overloading | Same name, different parameters |
| **Runtime (Dynamic)** | Method Overriding | Child class redefines parent method; resolved at runtime |

```java
// Method Overloading (Compile-time polymorphism)
int add(int a, int b)     { return a + b; }
double add(double a, double b) { return a + b; }
String add(String a, String b) { return a + b; }

// Method Overriding (Runtime polymorphism)
class Animal { void sound() { System.out.println("..."); } }
class Dog extends Animal { 
    @Override
    void sound() { System.out.println("Woof!"); }  // Overrides parent
}
Animal a = new Dog();
a.sound();  // Calls Dog's version (dynamic dispatch) → "Woof!"
```

### 5. Abstraction

**Hiding complex implementation details; showing only essential features.**

| Mechanism | Description |
|---|---|
| **Abstract Class** | Cannot be instantiated; has abstract methods (no body) |
| **Interface** | 100% abstract; defines contract (only method signatures) |

```java
// Abstract class
abstract class Shape {
    abstract double area();  // No implementation
    void display() { System.out.println("Shape"); }
}

// Interface
interface Drawable {
    void draw();  // Implicitly abstract
    int MAX_SIZE = 100;  // Implicitly static final
}
```

### Abstract Class vs Interface

| Feature | Abstract Class | Interface |
|---|---|---|
| Instantiation | No | No |
| Methods | Both abstract and concrete | Abstract only (Java 8+: default methods) |
| Variables | Any type | Only public static final |
| Inheritance | Single (extends) | Multiple (implements) |
| Access modifiers | Any | Public only |
| When to use | Related classes sharing behavior | Unrelated classes needing same behavior |

### OOP Relationships

| Relationship | Type | Description |
|---|---|---|
| **IS-A** | Inheritance | Dog IS-A Animal |
| **HAS-A** | Composition/Aggregation | Car HAS-A Engine |
| **USES-A** | Association | Employee USES-A Printer |

---

## 9. C Language Specifics

### Basic C Program Structure

```c
#include <stdio.h>    // Header file (standard input/output)

int main() {          // Entry point of program
    printf("Hello, World!\n");  // Print to console
    return 0;         // Return 0 = success
}
```

### Important C Libraries

| Library | Include | Common Functions |
|---|---|---|
| **stdio.h** | `#include <stdio.h>` | printf, scanf, gets, puts, fopen, fclose |
| **string.h** | `#include <string.h>` | strlen, strcpy, strcat, strcmp |
| **math.h** | `#include <math.h>` | sqrt, pow, abs, ceil, floor |
| **stdlib.h** | `#include <stdlib.h>` | malloc, calloc, free, exit, atoi |
| **ctype.h** | `#include <ctype.h>` | isalpha, isdigit, toupper, tolower |

### Dynamic Memory Allocation in C

| Function | Description | Returns |
|---|---|---|
| `malloc(size)` | Allocates `size` bytes; uninitialized | void* pointer |
| `calloc(n, size)` | Allocates n×size bytes; initialized to 0 | void* pointer |
| `realloc(ptr, size)` | Resize previously allocated memory | void* pointer |
| `free(ptr)` | Releases allocated memory | void |

```c
int *arr = (int*) malloc(5 * sizeof(int));  // 5 ints
if (arr == NULL) { /* memory allocation failed */ }
arr[0] = 10;
free(arr);  // MUST free to avoid memory leak
```

---

## 10. C++ Specifics

### Key C++ Additions Over C

| Feature | Description |
|---|---|
| **Classes** | OOP support |
| **References** | Alternative to pointers (`int &ref = x`) |
| **Function Overloading** | Multiple functions with same name, different params |
| **Templates** | Generic programming (`template <typename T>`) |
| **Exception Handling** | try/catch/throw |
| **Namespaces** | Avoid name conflicts (`std::cout`) |
| **STL** | Standard Template Library (vector, map, set, etc.) |
| **new/delete** | Dynamic allocation (vs malloc/free in C) |
| **cin/cout** | Stream I/O (vs scanf/printf) |

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello, World!" << endl;  // cout instead of printf
    int x;
    cin >> x;                          // cin instead of scanf
    return 0;
}
```

### C++ STL Containers

| Container | Type | Description |
|---|---|---|
| `vector<T>` | Sequential | Dynamic array |
| `list<T>` | Sequential | Doubly linked list |
| `deque<T>` | Sequential | Double-ended queue |
| `stack<T>` | Adapter | LIFO |
| `queue<T>` | Adapter | FIFO |
| `map<K,V>` | Associative | Key-value pairs (sorted) |
| `unordered_map<K,V>` | Hash-based | Key-value pairs (unsorted, faster) |
| `set<T>` | Associative | Unique sorted elements |

---

## 11. Python Specifics

### Python Characteristics

| Feature | Description |
|---|---|
| **Dynamically typed** | No need to declare variable type |
| **Interpreted** | Executed line by line |
| **Indentation-based** | Uses indentation (not `{}`) for code blocks |
| **Everything is object** | Integers, strings, functions are all objects |
| **Multiple assignment** | `a, b = 1, 2` |
| **No semicolons** | Line breaks end statements |

```python
# Python examples
x = 10           # Dynamically typed (no 'int' keyword)
name = "Alice"   # String
lst = [1, 2, 3]  # List (mutable)
tup = (1, 2, 3)  # Tuple (immutable)
d = {"key": "val"} # Dictionary

# Control
if x > 5:
    print("Greater")
elif x == 5:
    print("Equal")
else:
    print("Less")

# Loop
for i in range(5):  # 0,1,2,3,4
    print(i)

# Function
def greet(name="World"):
    return f"Hello, {name}!"

# List comprehension
squares = [x**2 for x in range(5)]  # [0,1,4,9,16]

# Lambda
square = lambda x: x**2
```

### Python Data Types

| Type | Mutable? | Example |
|---|---|---|
| `int` | Immutable | `5`, `-3` |
| `float` | Immutable | `3.14` |
| `str` | Immutable | `"hello"` |
| `list` | Mutable | `[1, 2, 3]` |
| `tuple` | Immutable | `(1, 2, 3)` |
| `dict` | Mutable | `{"k": "v"}` |
| `set` | Mutable | `{1, 2, 3}` |
| `bool` | Immutable | `True`, `False` |

---

## 12. Java Specifics

### Java Characteristics

| Feature | Description |
|---|---|
| **Platform Independent** | "Write once, run anywhere" — compiled to bytecode; JVM executes |
| **Strictly typed** | Must declare variable type |
| **No pointers** | Uses references; garbage collector manages memory |
| **Pure OOP** | Everything in classes (except primitives) |
| **No multiple inheritance** | But supports multiple interface implementation |

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
        
        // Variables
        int x = 10;
        String name = "Alice";
        
        // Array
        int[] arr = {1, 2, 3, 4, 5};
        
        // ArrayList (dynamic)
        import java.util.ArrayList;
        ArrayList<Integer> list = new ArrayList<>();
        list.add(10);
    }
}
```

### Java Memory Areas

| Area | Description |
|---|---|
| **Heap** | Objects stored here; garbage collected |
| **Stack** | Method calls and local variables |
| **Method Area** | Class information, static variables |
| **PC Register** | Current instruction pointer per thread |

### Java Access Modifiers

| Modifier | Same Class | Same Package | Subclass | Anywhere |
|---|---|---|---|---|
| `private` | ✅ | ❌ | ❌ | ❌ |
| `default` (none) | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

---

## 13. Programming Language Comparison

| Feature | C | C++ | Java | Python |
|---|---|---|---|---|
| **Paradigm** | Procedural | Multi-paradigm (OOP+Procedural) | OOP | Multi-paradigm |
| **Typing** | Static | Static | Static | Dynamic |
| **Memory Mgmt** | Manual (malloc/free) | Manual (new/delete) | Automatic (GC) | Automatic (GC) |
| **Pointers** | Yes | Yes | No (references) | No |
| **Multiple Inheritance** | N/A | Yes | No (interfaces only) | Yes |
| **Compiled/Interpreted** | Compiled | Compiled | Both (bytecode+JVM) | Interpreted |
| **Speed** | Fastest | Very Fast | Moderate | Slowest |
| **Use Case** | OS, embedded | Game dev, system | Enterprise, Android | AI/ML, scripting, web |
| **File Extension** | .c | .cpp | .java | .py |
| **Hello World** | `printf()` | `cout <<` | `System.out.println()` | `print()` |

---

## 14. Quick-Fire MCQ Facts

| # | Fact |
|---|---|
| 1 | OOP pillars: Encapsulation, Inheritance, Polymorphism, Abstraction |
| 2 | Compile-time polymorphism = method overloading; Runtime = method overriding |
| 3 | Abstract class can have both abstract and concrete methods |
| 4 | Interface: all methods abstract (Java 8+: default methods allowed) |
| 5 | Java: no multiple inheritance of classes, but multiple interface implementation |
| 6 | C++: multiple inheritance supported |
| 7 | Pass by value: copy passed (original unchanged); by reference: original changes |
| 8 | Recursion needs a base case to stop; without it → stack overflow |
| 9 | Python: list is mutable; tuple is immutable |
| 10 | In C, strings end with '\0' (null character) |
| 11 | malloc allocates uninitialized memory; calloc initializes to 0 |
| 12 | pre-increment (++x): increment first; post-increment (x++): use first |
| 13 | do-while loop executes body at least once (condition checked after) |
| 14 | break exits loop; continue skips to next iteration |
| 15 | sizeof(int) = 4 bytes typically; sizeof(char) = 1 byte |
| 16 | Java is platform-independent due to JVM (Java Virtual Machine) |
| 17 | Python is dynamically typed (no type declaration needed) |
| 18 | Operator precedence: `*` `/` `%` before `+` `-`; `&&` before `\|\|` |
| 19 | IS-A = inheritance; HAS-A = composition/aggregation |
| 20 | Constructor: same name as class, no return type; called on object creation |
| 21 | Destructor (C++): ~ClassName(); called when object destroyed |
| 22 | `final` in Java: variable = constant; method = cannot override; class = cannot extend |
| 23 | `static` members belong to class, not to instances |
| 24 | `this` keyword refers to current object instance |
| 25 | Garbage collection in Java/Python: automatic memory management |

---

*Subject 7 Complete | Next: Software Engineering*
