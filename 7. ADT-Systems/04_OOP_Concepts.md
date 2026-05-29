# [Back to Index](README.md)

# 🧱 OBJECT ORIENTED CONCEPTS — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. OOP Fundamentals & Principles
2. Classes, Objects & Constructors
3. Inheritance
4. Polymorphism
5. Abstraction & Interfaces
6. Exception Handling
7. Design Patterns
8. SOLID Principles & UML

---

# 🎯 MODULE 1: OOP FUNDAMENTALS & FOUR PILLARS

## 1.1 What is OOP?
- **Object-Oriented Programming:** Paradigm that organizes software around **objects** (data + behavior) rather than functions and logic.
- **Key Concept:** Real-world entities modeled as objects with **state** (attributes) and **behavior** (methods).

## 1.2 The Four Pillars of OOP

| Pillar | Definition | Real-World Analogy |
|--------|------------|-------------------|
| **Encapsulation** | Bundling data (attributes) and methods (behavior) together; restricting direct access | Medicine capsule — contents enclosed inside |
| **Abstraction** | Hiding implementation details; showing only essential features | Car steering wheel — you turn it, don't know internals |
| **Inheritance** | Child class acquires properties/methods of parent class | Child inherits traits from parents |
| **Polymorphism** | Same interface, different behavior; one name many forms | Shape.draw() differs for Circle, Square, Triangle |

## 1.3 OOP vs Procedural Programming

| Aspect | Procedural | Object-Oriented |
|--------|-----------|-----------------|
| Focus | Functions/procedures | Objects |
| Data | Exposed, passed as args | Encapsulated in objects |
| Reuse | Code reuse via functions | Reuse via inheritance |
| Security | Low (global data) | High (private members) |
| Modeling | Task-based | Entity-based |
| Examples | C, Pascal, FORTRAN | Java, C++, Python, C# |

---

### MCQs — Section 1

## Q1. Which OOP principle ensures that internal implementation details are hidden from the user?
A. Inheritance  
B. Polymorphism  
C. Encapsulation  
D. Abstraction

> **Correct Option: D**
> **Explanation:** Abstraction hides *what* is done internally. Encapsulation hides *how* the data is stored. Both are related but abstraction focuses on the interface exposed to the user.

## Q2. Binding data and methods together into a single unit is called:
A. Abstraction  
B. Inheritance  
C. Encapsulation  
D. Polymorphism

> **Correct Option: C**
> **Explanation:** Encapsulation = wrapping data (variables) and methods (functions) into a class.

---

# 🏗️ MODULE 2: CLASSES, OBJECTS & CONSTRUCTORS

## 2.1 Class vs Object

| Aspect | Class | Object |
|--------|-------|--------|
| Definition | Blueprint/template | Instance of a class |
| Memory | No memory allocated | Memory allocated |
| Example | `class Car {}` | `Car myCar = new Car()` |
| Nature | Logical entity | Physical entity |

## 2.2 Access Modifiers

| Modifier | Class | Package | Subclass | World |
|----------|-------|---------|----------|-------|
| **private** | ✅ | ❌ | ❌ | ❌ |
| **default** (package) | ✅ | ✅ | ❌ | ❌ |
| **protected** | ✅ | ✅ | ✅ | ❌ |
| **public** | ✅ | ✅ | ✅ | ✅ |

## 2.3 Constructors
- **Constructor:** Special method called when an object is created; same name as class; no return type.
- **Default Constructor:** No-arg constructor; auto-provided if no constructor defined.
- **Parameterized Constructor:** Takes arguments.
- **Copy Constructor (C++):** Creates object from another object of same class.
- **Constructor Overloading:** Multiple constructors with different signatures.

## 2.4 Static vs Instance Members

| | Static | Instance |
|-|--------|----------|
| Belongs to | Class | Object |
| Memory | Once per class | Once per object |
| Access | ClassName.member | objectName.member |
| Access instance vars | ❌ | ✅ |

---

### MCQs — Section 2

## Q3. A constructor differs from a regular method in that:
A. It has a return type  
B. It must be public  
C. It has the same name as the class and no return type  
D. It cannot be overloaded

> **Correct Option: C**
> **Explanation:** Constructor name = class name, no return type (not even void). It can be overloaded and can have any access modifier.

## Q4. Static methods cannot access:
A. Static variables  
B. Instance variables  
C. Static methods  
D. Class name

> **Correct Option: B**
> **Explanation:** Static methods belong to the class, not to any instance. So they cannot access non-static (instance) variables.

---

# 👶 MODULE 3: INHERITANCE

## 3.1 Types of Inheritance

| Type | Description | Supported in Java | Supported in C++ |
|------|-------------|-------------------|------------------|
| **Single** | One parent, one child | ✅ | ✅ |
| **Multilevel** | A→B→C (chain) | ✅ | ✅ |
| **Hierarchical** | One parent, multiple children | ✅ | ✅ |
| **Multiple** | Child has 2+ parents | ❌ (via interfaces) | ✅ |
| **Hybrid** | Combination of multiple types | ❌ (via interfaces) | ✅ |

## 3.2 Method Overriding
- Child class provides specific implementation of a method already defined in parent class.
- **Rules:**
  - Same method name, same parameter list, same return type (or covariant).
  - Cannot reduce visibility (e.g., public → private not allowed).
  - Cannot override final methods.
  - Use `@Override` annotation in Java for safety.

## 3.3 super Keyword
- `super.method()` — calls parent class method.
- `super()` — calls parent class constructor (must be first statement).
- `super.field` — accesses parent class field.

## 3.4 Constructor Call Chain in Inheritance
```
Parent constructor runs FIRST, then child constructor.
(super() is implicitly inserted as first statement if not explicitly written)
```

## 3.5 Diamond Problem
- Occurs in multiple inheritance when two parent classes have same method.
- Java solves via interfaces with default methods (interface provides default, class can override).
- C++ resolves via virtual inheritance.

---

### MCQs — Section 3

## Q5. In Java, multiple inheritance through classes is:
A. Fully supported  
B. Supported only for abstract classes  
C. Not supported; achieved through interfaces  
D. Supported through the "multi" keyword

> **Correct Option: C**
> **Explanation:** Java prevents diamond problem by disallowing multiple class inheritance; interfaces (with default methods) are used instead.

## Q6. Method overriding requires:
A. Different method name  
B. Same method name and same parameter list  
C. Same method name but different parameter list  
D. Return type must be different

> **Correct Option: B**
> **Explanation:** Override = same name + same signature (parameters) in a subclass. Different parameters = overloading, not overriding.

---

# 🎭 MODULE 4: POLYMORPHISM

## 4.1 Types of Polymorphism

| Type | Mechanism | Resolved At | Also Called |
|------|-----------|-------------|-------------|
| **Compile-time** | Method overloading, Operator overloading | Compile time | Static/Early binding |
| **Runtime** | Method overriding (via inheritance + virtual) | Runtime | Dynamic/Late binding |

## 4.2 Method Overloading vs Overriding

| Aspect | Overloading | Overriding |
|--------|-------------|------------|
| Where | Same class | Parent & Child class |
| Parameters | Must differ | Must be same |
| Return type | Can differ | Must be same (or covariant) |
| Binding | Static | Dynamic |
| Inheritance | Not required | Required |
| Keyword | None | @Override |
| Also known as | Ad-hoc polymorphism | Subtype polymorphism |

## 4.3 Virtual Functions (C++)
- `virtual` keyword enables runtime polymorphism.
- **vtable (virtual table):** Data structure (array of function pointers) created by compiler for polymorphic dispatch.
- **vptr:** Each object has a hidden pointer to its class's vtable.
- **Pure virtual function:** `virtual void func() = 0;` — makes class abstract.

## 4.4 Runtime Polymorphism Example
```
Shape *s;
s = new Circle();
s->draw();   // Calls Circle::draw() at runtime — dynamic dispatch
s = new Square();
s->draw();   // Calls Square::draw() at runtime
```

---

### MCQs — Section 4

## Q7. Which type of polymorphism is resolved at runtime?
A. Method overloading  
B. Operator overloading  
C. Method overriding  
D. Function templates

> **Correct Option: C**
> **Explanation:** Method overriding uses dynamic dispatch (vtable in C++, virtual method table in Java) — resolved at runtime based on actual object type.

## Q8. A pure virtual function in C++:
A. Has no declaration, only definition  
B. Makes the class abstract; cannot instantiate it directly  
C. Can be overloaded  
D. Is called only at compile time

> **Correct Option: B**
> **Explanation:** Pure virtual function (`= 0`) declares that subclasses MUST implement it; the class becomes abstract.

---

# 🔒 MODULE 5: ABSTRACTION & INTERFACES

## 5.1 Abstract Classes

| Feature | Abstract Class | Concrete Class |
|---------|----------------|----------------|
| Instantiation | ❌ Cannot instantiate | ✅ Can instantiate |
| May have | Abstract + concrete methods | Only concrete methods |
| Purpose | Define contract for subclasses | Full implementation |
| Keyword | `abstract` (Java) / pure virtual (C++) | None |

## 5.2 Interface vs Abstract Class

| Feature | Interface | Abstract Class |
|---------|-----------|----------------|
| Methods | All abstract (Java 7); default/static (Java 8+) | Mix of abstract & concrete |
| Variables | `public static final` only | Any type |
| Multiple inheritance | ✅ Supported | ❌ Not supported (Java) |
| Constructor | ❌ | ✅ |
| Use case | Define capability/contract | Define common behavior |
| Keyword | `implements` | `extends` |

## 5.3 Interface Example (Java)
```java
interface Flyable { void fly(); }
interface Swimmable { void swim(); }
class Duck implements Flyable, Swimmable {
    public void fly() { System.out.println("Duck flies"); }
    public void swim() { System.out.println("Duck swims"); }
}
```

---

### MCQs — Section 5

## Q9. Which of the following about abstract classes is TRUE?
A. Abstract classes can be instantiated  
B. Abstract classes can have constructors  
C. Abstract classes can only have abstract methods  
D. A class can extend multiple abstract classes

> **Correct Option: B**
> **Explanation:** Abstract classes CAN have constructors (called by subclass constructors via super). They cannot be instantiated directly.

## Q10. In Java 8+, interfaces can have:
A. Abstract methods only  
B. Instance variables  
C. Default and static method implementations  
D. Constructors

> **Correct Option: C**
> **Explanation:** Java 8 added `default` methods (concrete implementation in interface) and `static` interface methods.

---

# ⚠️ MODULE 6: EXCEPTION HANDLING

## 6.1 Exception Hierarchy (Java)

```
Throwable
├── Error (JVM errors — not handled: OutOfMemoryError)
└── Exception
    ├── Checked (compile-time: IOException, SQLException)
    └── Unchecked/RuntimeException (divide by zero, NullPointerException)
```

## 6.2 Exception Handling Keywords

| Keyword | Purpose |
|---------|---------|
| `try` | Block of code that may throw exception |
| `catch` | Handles the exception |
| `finally` | Always executes (cleanup code) |
| `throw` | Explicitly throw an exception |
| `throws` | Declare method may throw exception |

## 6.3 Checked vs Unchecked Exceptions

| Type | When Detected | Must Handle | Examples |
|------|---------------|-------------|----------|
| **Checked** | Compile-time | ✅ Yes | IOException, ClassNotFoundException |
| **Unchecked (Runtime)** | Runtime | ❌ No | NullPointerException, ArrayIndexOutOfBounds |

---

### MCQs — Section 6

## Q11. The `finally` block in Java:
A. Executes only if no exception occurs  
B. Executes only if an exception occurs  
C. Always executes, even if return is in try block  
D. Executes only after catch block

> **Correct Option: C**
> **Explanation:** `finally` always runs — whether exception occurred or not, even if try/catch has a return statement.

---

# 🏛️ MODULE 7: DESIGN PATTERNS

## 7.1 Categories of Design Patterns (Gang of Four — GoF)

| Category | Purpose | Patterns |
|----------|---------|----------|
| **Creational** | Object creation | Singleton, Factory, Abstract Factory, Builder, Prototype |
| **Structural** | Compose classes/objects | Adapter, Bridge, Composite, Decorator, Facade, Proxy |
| **Behavioral** | Communication between objects | Observer, Strategy, Command, Iterator, Template Method |

## 7.2 Key Patterns (Most Tested)

| Pattern | Intent | Example |
|---------|--------|---------|
| **Singleton** | Only one instance of a class | Database connection pool, Logger |
| **Factory Method** | Subclass decides which class to instantiate | GUI widget factory |
| **Observer** | Notify all dependents when object changes state | Event listeners, MVC pattern |
| **Strategy** | Define family of algorithms, interchangeable | Sorting algorithm selection |
| **Decorator** | Add behavior to object dynamically | Java I/O streams |
| **Facade** | Simplified interface to complex subsystem | Compiler (hides lexer, parser) |
| **Adapter** | Convert interface to expected interface | Legacy code integration |
| **MVC** | Model-View-Controller separation | Web frameworks (Spring, Django) |

---

### MCQs — Section 7

## Q12. Singleton design pattern ensures:
A. Multiple instances of a class  
B. Only one instance exists throughout the application  
C. Objects can be cloned easily  
D. Objects are created by subclasses

> **Correct Option: B**
> **Explanation:** Singleton restricts instantiation to one object; provides a global access point.

## Q13. Observer pattern is best described as:
A. One class hides its implementation  
B. Objects are notified of state changes in another object  
C. A class defers instantiation to subclasses  
D. Adding functionality to an object at runtime

> **Correct Option: B**
> **Explanation:** Observer = Publisher-Subscriber: when subject (publisher) changes state, all observers (subscribers) are notified.

---

# 🔧 MODULE 8: SOLID PRINCIPLES & UML

## 8.1 SOLID Principles

| Principle | Stands For | Definition |
|-----------|-----------|------------|
| **S** | Single Responsibility | A class should have one, and only one, reason to change |
| **O** | Open/Closed | Open for extension, closed for modification |
| **L** | Liskov Substitution | Subclass should be substitutable for its parent |
| **I** | Interface Segregation | Don't force classes to implement interfaces they don't use |
| **D** | Dependency Inversion | Depend on abstractions, not concretions |

## 8.2 UML Diagrams

| Diagram | Type | Purpose |
|---------|------|---------|
| **Class Diagram** | Structural | Shows classes, attributes, relationships |
| **Object Diagram** | Structural | Shows object instances at a point in time |
| **Use Case Diagram** | Behavioral | Shows actors and system interactions |
| **Sequence Diagram** | Behavioral | Shows message flow between objects over time |
| **Activity Diagram** | Behavioral | Shows workflow, like flowcharts |
| **State Diagram** | Behavioral | Shows object states and transitions |
| **Component Diagram** | Structural | Shows system components and dependencies |
| **Deployment Diagram** | Structural | Shows hardware/software deployment |

## 8.3 Class Diagram Relationships

| Relationship | Symbol | Meaning |
|-------------|--------|---------|
| **Association** | ──── | General relationship |
| **Aggregation** | ◇──── | Has-a (weak ownership; part can exist without whole) |
| **Composition** | ◆──── | Has-a (strong ownership; part cannot exist without whole) |
| **Inheritance** | ────▷ | Is-a relationship |
| **Realization** | - - - ▷ | Implements interface |
| **Dependency** | - - - → | Uses relationship |

---

### MCQs — Section 8

## Q14. The Liskov Substitution Principle states that:
A. Classes should have only one reason to change  
B. Objects of a superclass should be replaceable with objects of its subclasses  
C. High-level modules should not depend on low-level modules  
D. Clients should not be forced to depend on interfaces they do not use

> **Correct Option: B**
> **Explanation:** LSP: if S is a subtype of T, then objects of type T can be replaced with objects of type S without altering correctness.

## Q15. In UML, composition differs from aggregation in that:
A. Composition has weaker ownership  
B. Composition means the part can exist independently  
C. Composition means the part cannot exist without the whole  
D. Aggregation represents inheritance

> **Correct Option: C**
> **Explanation:** Composition = strong ownership. E.g., Heart-Body (heart cannot exist without body). Aggregation: Team-Player (player can exist without the team).

---

*End of Topic 04 — Object Oriented Concepts*  
*[← Back to Index](README.md)*
