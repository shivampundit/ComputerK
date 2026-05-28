# 💻 MCQ Practice — Subject 7: Programming Fundamentals
### Lab Assistant (CSE/IT/CA) Competitive Exam
> **60 Questions | All Topics Covered | With Detailed Explanations**

---

**Q1.** Which of the following is a compiled language?

- A) Python
- B) JavaScript
- C) C
- D) PHP

**Answer: C**
**Explanation:** Compiled languages translate source code to machine code before execution (compiler). C, C++, Java (to bytecode), Go, Rust. Interpreted languages execute source code line-by-line at runtime (interpreter). Python, JavaScript, Ruby, PHP. Java compiles to bytecode (JVM interprets/JIT compiles it) — hybrid model.

---

**Q2.** What is the difference between pass by value and pass by reference?

- A) Both are identical; different terminology
- B) Pass by value: copy of value is passed; Pass by reference: memory address (reference) is passed
- C) Pass by value is faster in all cases
- D) Pass by reference only works in C++

**Answer: B**
**Explanation:** Pass by value: A copy of the variable is passed to the function; changes inside don't affect the original. Pass by reference: The memory address (or reference) is passed; changes inside the function DO affect the original variable. C defaults to pass by value; C++ supports both. Python passes object references (mutable objects can be modified).

---

**Q3.** What is the output of: `5 % 2` in most languages?

- A) 2
- B) 2.5
- C) 1
- D) 0

**Answer: C**
**Explanation:** `%` is the modulo (remainder) operator. 5 ÷ 2 = 2 remainder **1**. So 5 % 2 = 1. Common uses: Check even/odd (n % 2 == 0 → even), cyclic indexing, hash tables. 10 % 3 = 1, 12 % 4 = 0, 7 % 7 = 0.

---

**Q4.** What is operator precedence?

- A) The order in which operators are defined in a language
- B) Rules determining the order in which operators are evaluated in an expression
- C) The speed at which operators execute
- D) Priority given to hardware operations

**Answer: B**
**Explanation:** Operator precedence determines evaluation order in expressions: `2 + 3 * 4 = 14` (not 20), because * has higher precedence than +. General order (high to low): Parentheses `()` → Unary (!, -) → `* / %` → `+ -` → Relational `< > <= >=` → Equality `== !=` → Logical AND `&&` → Logical OR `||` → Assignment `=`.

---

**Q5.** Which of the following is a bitwise operator?

- A) `&&`
- B) `||`
- C) `&`
- D) `!`

**Answer: C**
**Explanation:** Bitwise operators work on individual bits: `&` (AND), `|` (OR), `^` (XOR), `~` (NOT/complement), `<<` (left shift), `>>` (right shift). Logical operators work on boolean values: `&&` (AND), `||` (OR), `!` (NOT). Example: 5 & 3 = 101 & 011 = 001 = 1. 5 | 3 = 101 | 011 = 111 = 7.

---

**Q6.** What is the result of `5 & 3` (bitwise AND)?

- A) 8
- B) 7
- C) 1
- D) 15

**Answer: C**
**Explanation:** Bitwise AND: Compare each bit, result is 1 only if both bits are 1. 5 = 0101, 3 = 0011. 0101 & 0011 = 0001 = **1**. 5 | 3 = 0101 | 0011 = 0111 = 7. 5 ^ 3 = 0101 ^ 0011 = 0110 = 6. ~5 = -(5+1) = -6 (two's complement).

---

**Q7.** Which loop is guaranteed to execute at least once?

- A) for loop
- B) while loop
- C) do-while loop
- D) foreach loop

**Answer: C**
**Explanation:** `do-while` loop: Executes the body first, THEN checks the condition. So it always runs at least once. `while` and `for` loops check the condition before executing, so they may execute 0 times. Use `do-while` when you need at least one execution (e.g., input validation — ask for input, then check if valid).

---

**Q8.** In C, what does `sizeof(int)` typically return on a 32-bit system?

- A) 1
- B) 2
- C) 4
- D) 8

**Answer: C**
**Explanation:** `sizeof` returns the size in bytes. On most 32-bit and 64-bit systems: int = 4 bytes, char = 1 byte, float = 4 bytes, double = 8 bytes, long long = 8 bytes, pointer = 4 bytes (32-bit) or 8 bytes (64-bit). Note: C standard says int must be at least 2 bytes — actual size is implementation-defined.

---

**Q9.** What is recursion in programming?

- A) Looping through an array multiple times
- B) A function that calls itself directly or indirectly
- C) A method of sorting that loops recursively
- D) Repeating code blocks using for loops

**Answer: B**
**Explanation:** Recursion: A function that calls itself. Requires a base case (stops recursion) and recursive case (calls itself with modified input). Example: factorial(n) = n * factorial(n-1); base case: factorial(0) = 1. Uses call stack — too deep recursion = stack overflow. Elegant for tree traversal, divide and conquer.

---

**Q10.** What are the four pillars of Object-Oriented Programming?

- A) Classes, Objects, Methods, Properties
- B) Encapsulation, Inheritance, Polymorphism, Abstraction
- C) Composition, Aggregation, Association, Dependency
- D) Compile, Execute, Debug, Deploy

**Answer: B**
**Explanation:** OOP Four Pillars: **Encapsulation** (bundling data + methods, hiding internal state), **Inheritance** (class inheriting properties from parent class), **Polymorphism** (same method name, different behavior based on object type), **Abstraction** (hiding implementation details, showing only essential features). These form the foundation of OOP design.

---

**Q11.** Encapsulation in OOP means:

- A) Putting all classes in a capsule (package)
- B) Bundling data and methods together while restricting direct access to internal state
- C) Inheriting multiple parent classes
- D) Creating objects from abstract classes

**Answer: B**
**Explanation:** Encapsulation: Wrapping data (attributes) and methods operating on that data within a class, and controlling access through access modifiers (private, public, protected). Private fields are accessed via public getters/setters. Benefits: Data hiding, reduces coupling, easier maintenance, controlled access.

---

**Q12.** Which concept allows a child class to acquire properties and methods from a parent class?

- A) Polymorphism
- B) Abstraction
- C) Encapsulation
- D) Inheritance

**Answer: D**
**Explanation:** Inheritance: Child class (subclass) inherits attributes and methods from parent class (superclass). Promotes code reuse. Types: Single, Multiple (C++ only), Multilevel, Hierarchical, Hybrid. Java uses `extends`. C++ uses `:`. Python passes parent class in `class Child(Parent):`. IS-A relationship (Dog IS-A Animal).

---

**Q13.** Method overloading vs method overriding: which involves the same method name in the same class with different parameters?

- A) Method overriding
- B) Method overloading
- C) Both are the same concept
- D) Neither — different class names are required

**Answer: B**
**Explanation:** Method overloading (compile-time/static polymorphism): Same method name, different parameter types/count in the SAME class. Example: `add(int a, int b)` and `add(double a, double b)`. Method overriding (runtime/dynamic polymorphism): Child class provides different implementation of a method inherited from parent class — same name, same parameters, different class.

---

**Q14.** What is an abstract class?

- A) A class with no data members
- B) A class that cannot be instantiated and may contain abstract (unimplemented) methods
- C) A class that inherits from multiple parents
- D) A class with only private members

**Answer: B**
**Explanation:** Abstract class: Cannot be instantiated directly. May contain: abstract methods (no body, must be overridden by subclasses) and concrete methods (with implementation). Purpose: Define a template/contract for subclasses. Java: `abstract class`. C++: class with at least one pure virtual function (`= 0`). Python: `abc.ABC`.

---

**Q15.** What is the key difference between an abstract class and an interface in Java?

- A) Interfaces can have constructors; abstract classes cannot
- B) Abstract class can have state (fields) and implemented methods; interface (pre-Java 8) can only have abstract methods and constants
- C) A class can inherit multiple abstract classes
- D) Interface can only be implemented by abstract classes

**Answer: B**
**Explanation:** Abstract class: Can have fields, constructors, both abstract and concrete methods. Single inheritance. Interface: (Pre-Java 8) only abstract methods + constants. A class can implement multiple interfaces (solves Java's no-multiple-inheritance). Java 8+: interfaces can have default and static methods. Use abstract class for IS-A; interface for CAN-DO.

---

**Q16.** In C++, what is a pointer?

- A) A variable that stores a data value
- B) A variable that stores the memory address of another variable
- C) A reference to another variable
- D) A function parameter

**Answer: B**
**Explanation:** Pointer: Variable that stores the memory address of another variable. Declaration: `int *ptr;` Assignment: `ptr = &x;` (`&x` gives address of x). Dereference: `*ptr` gives the value at the stored address. Pointer arithmetic: `ptr++` moves to next int (4 bytes). Used for dynamic memory, arrays, and passing by reference.

---

**Q17.** What is the difference between `==` and `===` in JavaScript?

- A) Both check value and type
- B) `==` compares value with type coercion; `===` compares value AND type (strict equality)
- C) `===` is for strings; `==` is for numbers
- D) There is no `===` operator in JavaScript

**Answer: B**
**Explanation:** `==` (loose equality): Compares values after type coercion. `"5" == 5` → true (string converted to number). `===` (strict equality): No type coercion — both value AND type must match. `"5" === 5` → false. Best practice: Always use `===` to avoid unexpected type coercion bugs. Python uses `==` only (no `===`).

---

**Q18.** What is a destructor in C++?

- A) A function that creates objects
- B) A function that modifies objects
- C) A function that is called automatically when an object goes out of scope/is deleted, to clean up resources
- D) A function that destroys data files

**Answer: C**
**Explanation:** Destructor: Special member function called automatically when an object is destroyed. Named `~ClassName()`. Used to: release dynamically allocated memory (`delete`), close file handles, free resources. Crucial for preventing memory leaks. Java/Python have garbage collection instead (no explicit destructor needed). C++: RAII (Resource Acquisition Is Initialization) pattern.

---

**Q19.** In Python, which data types are immutable?

- A) List, Set, Dictionary
- B) Integer, Float, String, Tuple
- C) List, Tuple, Dictionary
- D) String, List, Integer

**Answer: B**
**Explanation:** Python immutable types: int, float, complex, bool, str, bytes, tuple, frozenset. Immutable: cannot be changed after creation (any "modification" creates a new object). Mutable types: list, dict, set, bytearray. Example: `s = "hello"; s[0] = "H"` raises TypeError. `my_list[0] = "H"` works fine.

---

**Q20.** What is a lambda function?

- A) A function named "lambda"
- B) An anonymous (nameless), small inline function
- C) A recursive function
- D) A function that returns lambda expressions

**Answer: B**
**Explanation:** Lambda (anonymous function): A small function without a name, defined inline. Python: `lambda x: x * 2`. JavaScript: `(x) => x * 2` (arrow function). Used for short operations, callbacks, function arguments (sort key, map/filter). Cannot contain statements, only expressions (Python lambda).

---

**Q21.** What is the scope of a variable in programming?

- A) The data type of the variable
- B) The region of code where the variable is visible/accessible
- C) The memory size of the variable
- D) The lifetime of the variable in memory

**Answer: B**
**Explanation:** Scope: Where in code a variable can be accessed. Local scope: Inside a function (not accessible outside). Global scope: Accessible throughout the program. Block scope (C, Java, modern JS): Limited to `{}` block. Function scope (Python, old JS `var`): Limited to the function. Scope determines variable visibility and helps prevent naming conflicts.

---

**Q22.** In Python, `var` declared with `global` keyword:

- A) Makes the variable immutable
- B) Allows a function to modify a global variable
- C) Creates a new variable in global scope
- D) Exports the variable to other modules

**Answer: B**
**Explanation:** In Python, to modify a global variable inside a function, use `global var_name`. Without it, Python creates a new local variable instead of modifying global. `nonlocal` for nested functions. JavaScript (ES6): `let`/`const` have block scope; `var` has function scope; neither needs `global` keyword.

---

**Q23.** What is a constructor in OOP?

- A) A method that destroys objects
- B) A special method called automatically when an object is created, for initialization
- C) A method that copies objects
- D) A static method of the class

**Answer: B**
**Explanation:** Constructor: Special method called when an object is instantiated. Used to initialize object attributes. Java/C++: same name as class, no return type. Python: `__init__(self, ...)`. If no constructor defined, default constructor (no-arg) is used. Types: Default (no parameters), Parameterized, Copy constructor (C++).

---

**Q24.** In Java, what is the purpose of `static` keyword?

- A) Make a variable immutable
- B) Variable/method belongs to the class itself (not to instances); shared across all objects
- C) Prevent inheritance
- D) Make variable persistent

**Answer: B**
**Explanation:** `static` in Java: Member belongs to the class, not individual instances. Static variables: Shared among all objects (class-level state). Static methods: Can be called without creating an instance (`ClassName.method()`). `main()` is static — JVM calls it without creating an object. `static final` = constant.

---

**Q25.** What is polymorphism in OOP?

- A) Having multiple classes in one file
- B) Ability of different objects to respond to the same message/method call in different ways
- C) Inheriting from multiple parent classes
- D) Defining many methods in one class

**Answer: B**
**Explanation:** Polymorphism ("many forms"): Same method name behaves differently based on the object type. Compile-time (static): Method overloading, operator overloading. Runtime (dynamic): Method overriding + late binding (virtual functions). Example: `shape.draw()` — if shape is Circle, draws a circle; if Rectangle, draws rectangle. Achieved via interfaces/inheritance.

---

**Q26.** In C, `printf("%d", x)` — what does `%d` represent?

- A) Double precision float
- B) Decimal (integer) format specifier
- C) Data type specifier
- D) Directory address

**Answer: B**
**Explanation:** Format specifiers in C printf/scanf: `%d` (int), `%f` (float), `%lf` (double), `%c` (char), `%s` (string/char array), `%p` (pointer), `%x` (hexadecimal), `%o` (octal), `%u` (unsigned int), `%ld` (long int). `%d` specifically means decimal integer.

---

**Q27.** What does the `break` statement do in a switch-case?

- A) Exits the program
- B) Skips to next iteration
- C) Exits the switch block; prevents fall-through to next case
- D) Breaks the loop containing the switch

**Answer: C**
**Explanation:** Without `break`, execution "falls through" from one case to all subsequent cases until a `break` or end of switch. `break` exits the switch block after handling the matched case. Sometimes fall-through is intentional (multiple cases executing same code). In a loop, `break` exits the loop; `continue` skips to next iteration.

---

**Q28.** What is a variable declaration vs definition in C?

- A) Same thing — both terms are used interchangeably
- B) Declaration introduces the variable name/type; definition allocates memory
- C) Declaration allocates memory; definition assigns value
- D) Definition is used for pointers only

**Answer: B**
**Explanation:** Declaration: Tells compiler the name and type of variable without allocating storage. `extern int x;` — declares x exists somewhere else. Definition: Actually allocates storage. `int x;` or `int x = 5;` — both define (allocate memory) AND optionally initialize. A variable can be declared many times but defined only once.

---

**Q29.** Strings in C are:

- A) A built-in string type
- B) Arrays of characters terminated by a null character `\0`
- C) Always stored in heap memory
- D) Limited to 255 characters

**Answer: B**
**Explanation:** In C, strings are char arrays terminated by null character `\0`. `char name[] = "hello"` stores: `['h','e','l','l','o','\0']` — 6 bytes for 5 characters. `strlen()` counts characters up to (not including) `\0`. `strcpy()`, `strcat()`, `strcmp()` work with null-terminated strings. C++ `std::string` class manages this automatically.

---

**Q30.** What is the difference between `++i` and `i++` (pre vs post increment)?

- A) No difference in value; only performance differs
- B) `++i` increments first then returns value; `i++` returns current value then increments
- C) `i++` increments by 2; `++i` increments by 1
- D) `++i` works only in C; `i++` in Java

**Answer: B**
**Explanation:** `++i` (pre-increment): Increment i, then return new value. In `j = ++i;` with i=5: i becomes 6, j=6. `i++` (post-increment): Return current value, then increment. In `j = i++;` with i=5: j=5, i becomes 6. In a standalone statement (`i++` vs `++i`) the result is same. Difference matters when used in an expression.

---

**Q31.** In Java, what is the `final` keyword used for?

- A) Mark code as the last code to execute
- B) Prevent: variable from being reassigned, method from being overridden, class from being extended
- C) Finalize garbage collection
- D) Mark methods as complete

**Answer: B**
**Explanation:** Java `final`: `final variable` = constant (cannot reassign). `final method` = cannot override in subclass. `final class` = cannot be subclassed (e.g., String, Integer are final). Python equivalent: Convention (ALL_CAPS for constants), no enforcement. C++ equivalent: `const` (variables), `final` (C++11, classes/methods).

---

**Q32.** In Python, what is the difference between a list and a tuple?

- A) List is ordered; tuple is unordered
- B) List is mutable (can be modified); tuple is immutable (cannot be modified after creation)
- C) Tuple is faster for computation; list is for storage
- D) List uses square brackets; tuple uses parentheses — both are otherwise identical

**Answer: B**
**Explanation:** List `[]`: Mutable — elements can be added, removed, changed. Tuple `()`: Immutable — cannot be modified after creation. Tuples are faster and use less memory. Use tuples for data that shouldn't change (coordinates, RGB values, DB records). Both are ordered and allow duplicates.

---

**Q33.** What does `int main()` return in C, and what does the return value signify?

- A) Returns the program name; 0 means error
- B) Returns an integer; 0 means success, non-zero means error
- C) Returns void in standard C
- D) Returns total memory used by program

**Answer: B**
**Explanation:** `int main()` returns an integer to the operating system. Return 0 = program executed successfully. Return non-zero (e.g., 1, -1, EXIT_FAILURE) = error. OS can capture this via `$?` (Linux/macOS) or `%ERRORLEVEL%` (Windows). `return 0` at end of main is a convention; C99+ allows omitting it.

---

**Q34.** What is a void function?

- A) A function with no parameters
- B) A function that returns no value
- C) A function with an empty body
- D) A function that cannot be called

**Answer: B**
**Explanation:** `void` return type means the function does not return a value. Used for functions that perform actions (print, modify global state, draw graphics) rather than computing a result. In Java, `void` methods cannot be used in expressions. C `void*` = pointer to any type (generic pointer).

---

**Q35.** What is a "stack overflow" in the context of programming?

- A) When a Stack data structure has too many elements
- B) When recursive function calls exceed the call stack size limit
- C) When integer overflow occurs in stack memory
- D) When the program uses more stack than heap memory

**Answer: B**
**Explanation:** Stack overflow: The call stack (memory for function calls) runs out of space. Caused by: infinite recursion (missing base case), extremely deep recursion. Each function call pushes a frame onto the call stack; when stack is full (typically few MB), stack overflow error. Prevention: Add base cases, use iterative solutions for deep recursion.

---

**Q36.** The STL (Standard Template Library) in C++ includes which container?

- A) ArrayList
- B) LinkedList
- C) `std::vector`
- D) Array

**Answer: C**
**Explanation:** C++ STL containers: `vector` (dynamic array), `list` (doubly linked list), `deque`, `stack`, `queue`, `priority_queue`, `set`/`multiset`, `map`/`multimap`, `unordered_map`, `unordered_set`. `std::vector` is the most commonly used — dynamic array with amortized O(1) push_back. Java has ArrayList, LinkedList, HashMap.

---

**Q37.** What is "type casting" in programming?

- A) Declaring a variable's data type
- B) Converting a value from one data type to another
- C) Checking the type of a variable at runtime
- D) Creating templates for different data types

**Answer: B**
**Explanation:** Type casting: Converting a value from one type to another. Implicit (automatic): `int x = 3.14;` → x = 3 (truncated). Explicit: `(int)3.14` (C-style), `static_cast<int>(3.14)` (C++), `int(3.14)` (Python). Widening (safe): int → float. Narrowing (risky, may lose data): float → int.

---

**Q38.** In Java, access modifier `private` means:

- A) Accessible only within the same package
- B) Accessible only within the same class
- C) Accessible to all classes
- D) Accessible to subclasses and same package

**Answer: B**
**Explanation:** Java access modifiers: `private` = same class only. `default` (no modifier) = same package. `protected` = same package + subclasses. `public` = everywhere. Best practice (encapsulation): Fields should be `private`, with public getters/setters. C++: `private`, `protected`, `public` in class definition.

---

**Q39.** What is a class in OOP?

- A) A function that creates objects
- B) A blueprint/template defining attributes and behaviors for objects of that type
- C) An instance of an object
- D) A collection of unrelated functions

**Answer: B**
**Explanation:** Class: Blueprint/template defining: attributes (data members — what an object HAS), and methods (member functions — what an object DOES). Objects are instances of a class. Example: Class `Car` defines attributes (color, speed) and methods (accelerate, brake). Each `Car` object (myCar, yourCar) has its own attribute values.

---

**Q40.** In C, dynamic memory is allocated using:

- A) `new` and `delete`
- B) `malloc()`, `calloc()`, `realloc()`, `free()`
- C) `alloc()` and `dealloc()`
- D) `create()` and `destroy()`

**Answer: B**
**Explanation:** C dynamic memory (heap allocation): `malloc(size)` — allocate bytes; `calloc(n, size)` — allocate + zero-initialize; `realloc(ptr, new_size)` — resize; `free(ptr)` — deallocate. Always `free()` what you `malloc()` to prevent memory leaks. C++: `new`/`delete` (and `new[]`/`delete[]` for arrays). Java/Python: Garbage collection handles deallocation.

---

**Q41.** What does `#include <stdio.h>` do in C?

- A) Creates a new standard I/O library
- B) Includes the standard I/O library header so functions like printf/scanf are available
- C) Defines all global variables
- D) Links the compiled code to I/O drivers

**Answer: B**
**Explanation:** `#include` is a preprocessor directive that inserts the contents of the specified header file. `<stdio.h>` = standard I/O functions (printf, scanf, fopen, fclose, fgets, fputc). `<string.h>` = string functions. `<stdlib.h>` = malloc, free, exit, rand. `<math.h>` = sqrt, pow, sin. `<stdio.h>` uses `<>` (system header) vs `"file.h"` (local header).

---

**Q42.** What is "inheritance" in terms of an IS-A relationship?

- A) A child class HAS-A parent class object
- B) A child class IS-A type of the parent class (e.g., Dog IS-A Animal)
- C) Parent class IS-A child class
- D) Inheritance has no relationship to IS-A

**Answer: B**
**Explanation:** IS-A relationship: When class B extends class A, B IS-A type of A. Dog IS-A Animal, Car IS-A Vehicle, Square IS-A Shape. Used to test if inheritance is appropriate. HAS-A relationship: Composition (Car HAS-A Engine). Prefer composition over inheritance when IS-A doesn't semantically hold.

---

**Q43.** In Python, `__str__` method:

- A) Converts string to integer
- B) Returns string representation of an object (called by str() and print())
- C) Compares two strings
- D) Validates string input

**Answer: B**
**Explanation:** Python dunder (double underscore / "magic") methods: `__init__` (constructor), `__str__` (string representation, called by `str()` and `print()`), `__repr__` (unambiguous representation for debugging), `__len__` (called by `len()`), `__add__` (+ operator overloading), `__eq__` (== comparison). Allow customizing built-in behavior.

---

**Q44.** What is the output of: `bool(0)` in Python?

- A) True
- B) False
- C) 0
- D) Error

**Answer: B**
**Explanation:** In Python (and most languages), 0 is "falsy" — evaluates to False in boolean context. Falsy values: `0`, `0.0`, `""` (empty string), `[]` (empty list), `{}` (empty dict), `None`, `False`. Truthy: non-zero numbers, non-empty strings/collections, True. `bool(0)` = False, `bool(1)` = True, `bool(-1)` = True.

---

**Q45.** What is function overloading?

- A) Calling a function more than once
- B) Defining multiple functions with the same name but different parameter lists
- C) A function that calls another function
- D) Making a function execute faster

**Answer: B**
**Explanation:** Function/method overloading: Multiple functions with the same name but different number or types of parameters in the same scope (compile-time polymorphism). Example: `add(int a, int b)` and `add(double a, double b)`. C++ and Java support it. Python does NOT — later definition overwrites earlier one; use default arguments instead.

---

**Q46.** In Python, list comprehension `[x*2 for x in range(5)]` produces:

- A) [0, 2, 4, 6, 8]
- B) [2, 4, 6, 8, 10]
- C) [0, 1, 2, 3, 4]
- D) [1, 2, 3, 4, 5]

**Answer: A**
**Explanation:** `range(5)` generates 0, 1, 2, 3, 4. For each `x`, compute `x*2`: 0*2=0, 1*2=2, 2*2=4, 3*2=6, 4*2=8 → **[0, 2, 4, 6, 8]**. List comprehension: `[expression for var in iterable if condition]`. Equivalent to: `result = []; for x in range(5): result.append(x*2)`. More Pythonic and faster.

---

**Q47.** What is the difference between `while True:` and an infinite `for` loop?

- A) `while True:` runs forever; `for` loop has finite iterations
- B) They are equivalent; both can be used for infinite loops with `break`
- C) Only `while True:` can use `break`
- D) `for` loops are faster than `while True:`

**Answer: B**
**Explanation:** Both can create infinite loops. `while True: ... if condition: break` is the idiomatic Python infinite loop. `for` in Python iterates over iterables — `for i in itertools.count():` is infinite. Both can use `break` to exit. `while True:` is more commonly used for server loops, event loops, and game loops.

---

**Q48.** In C++, the `virtual` keyword is used to:

- A) Create virtual memory pointers
- B) Enable runtime polymorphism — ensure the correct overridden method is called based on actual object type
- C) Declare abstract methods
- D) Create virtual classes

**Answer: B**
**Explanation:** `virtual` enables dynamic dispatch (runtime polymorphism). Without `virtual`: Base class method is called based on pointer type (static binding). With `virtual`: Overridden method in actual object's class is called (dynamic binding). `virtual method() = 0` is a pure virtual function (makes class abstract). Java methods are virtual by default.

---

**Q49.** What does it mean for a variable to be "local" to a function?

- A) Variable defined in the same file as the function
- B) Variable defined inside a function, only accessible within that function; exists only during function execution
- C) Variable that holds a local IP address
- D) Variable that doesn't use global memory

**Answer: B**
**Explanation:** Local variable: Defined inside a function (or block). Exists only while that function is executing (on the call stack). Not accessible from outside the function. Each function call creates fresh local variables. Global variable: Defined outside all functions, accessible throughout the program. Local variables shadow global ones with the same name.

---

**Q50.** What is "type inference" in modern programming languages?

- A) Guessing the type based on variable name
- B) Compiler automatically determining the variable type from the assigned value without explicit annotation
- C) Converting types automatically at runtime
- D) Inferring the type after compilation

**Answer: B**
**Explanation:** Type inference: Compiler deduces the type from context. C++11: `auto x = 5;` (x is int). Python: Dynamically typed — no declaration needed, type determined at assignment. JavaScript: `const x = 5` (x is number). Kotlin: `val x = 5` (x is Int). Reduces verbosity while maintaining type safety (in statically typed languages).

---

**Q51.** What is a "class attribute" vs an "instance attribute" in Python?

- A) Same concept, different terminology
- B) Class attribute: shared by all instances; instance attribute: unique to each object
- C) Class attributes use `self`; instance attributes don't
- D) Instance attributes are immutable; class attributes are mutable

**Answer: B**
**Explanation:** Class attribute: Defined in class body (outside `__init__`), shared by all instances. If changed on class, all instances see the change. Instance attribute: Defined with `self.attr` in `__init__`, unique per object. Example: `Car.wheels = 4` (class attr, all cars have 4 wheels); `self.color = color` (instance attr, each car's color differs).

---

**Q52.** What is the purpose of `try-catch-finally` (or try-except-finally in Python)?

- A) Only catch errors to prevent crashes
- B) Structured exception handling: try code that may fail; catch handle specific exceptions; finally always executes (cleanup)
- C) Test code performance and catch slow execution
- D) Try multiple algorithms and catch the successful one

**Answer: B**
**Explanation:** Exception handling: `try` block contains code that might throw an exception. `catch`/`except` handles specific exceptions gracefully. `finally` always executes (even if exception occurs) — used for cleanup (close file, release DB connection). `throw`/`raise` creates exceptions. Prevents abrupt program termination due to runtime errors.

---

**Q53.** What is "short-circuit evaluation" in logical operators?

- A) Skipping complex calculations
- B) In `A && B`, if A is false, B is not evaluated (result is already determined false)
- C) Executing the shorter branch of an if-else
- D) Optimizing boolean expressions at compile time

**Answer: B**
**Explanation:** Short-circuit evaluation: `&&`/`and`: If left operand is false, right is NOT evaluated (already false). `||`/`or`: If left is true, right NOT evaluated (already true). Useful: `if (ptr != null && ptr->value > 5)` — avoids null dereference if ptr is null. `if (x != 0 && y/x > 2)` — avoids division by zero.

---

**Q54.** What does `public static void main(String[] args)` mean in Java?

- A) The main function, only accessible by public
- B) Entry point: public (accessible anywhere), static (no object needed), void (no return), main (method name), String[] args (command line arguments)
- C) A method that creates static objects
- D) The default constructor for the main class

**Answer: B**
**Explanation:** Java program entry point: `public` — JVM can call it from anywhere. `static` — JVM can call without creating class instance. `void` — doesn't return a value. `main` — name JVM looks for. `String[] args` — command-line arguments array. In Python: `if __name__ == "__main__": main()` idiom serves similar purpose.

---

**Q55.** In C, what is a `struct`?

- A) A structured loop construct
- B) A user-defined data type grouping related variables of different types
- C) A type of pointer
- D) A structured comment block

**Answer: B**
**Explanation:** `struct`: User-defined type that groups variables (fields/members) of different types. Example: `struct Student { int id; char name[50]; float gpa; };` — groups related data. In C, `struct` is the basis for custom data types. C++ extends struct with methods. Java/Python use classes instead.

---

**Q56.** What is an enum (enumeration)?

- A) A function that counts iterations
- B) A named set of related integer constants
- C) An array of strings
- D) A loop that enumerates elements

**Answer: B**
**Explanation:** Enum: User-defined type consisting of named integer constants. C: `enum Day { MON=1, TUE, WED, THU, FRI, SAT, SUN };` — values default to 0, 1, 2... Java: Type-safe enums with methods possible. Python: `from enum import Enum`. Improves readability vs magic numbers. `if day == MON` is clearer than `if day == 1`.

---

**Q57.** What is a "closure" in programming?

- A) A function that closes the program
- B) A function that retains access to variables from its enclosing scope even after that scope ends
- C) The process of closing a file handle
- D) A design pattern for object destruction

**Answer: B**
**Explanation:** Closure: Inner function that "closes over" (captures) variables from its enclosing (outer) function's scope. The captured variables persist as long as the closure exists, even after the outer function returns. Used in: callbacks, decorators (Python), event handlers, partial application, factory functions. Python example: `def make_adder(n): return lambda x: x + n`.

---

**Q58.** What does `*args` in Python function definition allow?

- A) Passing pointer arguments
- B) Passing any number of positional arguments (stored as a tuple)
- C) Passing keyword arguments
- D) Making all arguments optional

**Answer: B**
**Explanation:** `*args`: Allows a function to accept variable number of positional arguments. They're collected into a tuple. Example: `def sum(*args): return sum(args)` can be called with `sum(1,2,3,4,5)`. `**kwargs`: Accepts variable keyword arguments as a dictionary. Convention: `*args` and `**kwargs` are the names; `*` and `**` are the syntax.

---

**Q59.** What is "garbage collection" in programming?

- A) Removing unused variables from code
- B) Automatic memory management — automatically reclaims memory occupied by objects no longer referenced
- C) Collecting and compressing unused disk space
- D) Deleting temporary files

**Answer: B**
**Explanation:** Garbage collection (GC): Automatic memory management feature in Java, Python, C#, JavaScript. Tracks object references; when no more references to an object exist, GC automatically frees its memory. Prevents memory leaks without manual `free()`/`delete`. Techniques: Reference counting (Python), Mark-and-sweep, Generational GC. Tradeoff: GC pauses can cause latency.

---

**Q60.** What is meant by "loosely typed" vs "strongly typed" language?

- A) Loosely typed languages have fewer data types
- B) Loosely typed: implicit type conversions allowed freely; Strongly typed: strict type rules enforced
- C) Strongly typed languages run faster
- D) Loosely typed languages don't use variables

**Answer: B**
**Explanation:** Loosely typed (weakly typed): Implicit conversions done freely — can mix types in operations. JavaScript: `"5" + 3 = "53"` (string concat), `"5" - 3 = 2` (arithmetic). Strongly typed: Strict type rules; implicit conversions restricted. Python is strongly typed: `"5" + 3` raises TypeError. Also: Static (compile-time type checking: Java, C++) vs Dynamic (runtime: Python, JavaScript).

---
*End of MCQ Set — Programming Fundamentals | 60 Questions*
