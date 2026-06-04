# Object Oriented Concepts — Practice Questions

> 30 questions covering OOP pillars, polymorphism, inheritance, design patterns, SOLID principles, and UML.

---

## Section A: OOP Fundamentals

**Q1.** Which of the following is NOT one of the four core pillars of Object-Oriented Programming?

(A) Encapsulation
(B) Abstraction
(C) Compilation
(D) Polymorphism

**>> Correct Answer: (C) Compilation**
**Explanation:** The four pillars of OOP: 1) Encapsulation (bundling data + methods, hiding internals). 2) Abstraction (exposing only necessary interfaces). 3) Inheritance (reusing parent class properties/methods). 4) Polymorphism (same interface, different implementations). Compilation is a language processing concept, not an OOP principle.

---

**Q2.** Encapsulation in OOP refers to:

(A) Converting one data type to another
(B) Bundling data and methods together and restricting direct access to internal state
(C) Creating multiple objects from a single class
(D) Extending a class to create a subclass

**>> Correct Answer: (B) Bundling data and methods; restricting internal state access**
**Explanation:** Encapsulation: class acts as a "capsule" — data (fields) and behavior (methods) are together. Access modifiers (private, protected, public) control visibility. Benefits: prevents invalid state, reduces coupling, enables changing implementation without affecting clients. Example: BankAccount with private balance and public deposit()/withdraw() methods.

---

**Q3.** The difference between an abstract class and an interface in Java:

(A) Abstract class can have instance variables and concrete methods; interface (pre-Java 8) has only abstract methods
(B) Interface can have constructors; abstract class cannot
(C) Abstract class cannot be extended; interface cannot be implemented
(D) Both can be instantiated directly

**>> Correct Answer: (A) Abstract class has instance vars & concrete methods; interface has abstract methods**
**Explanation:** Abstract class: can have constructors, instance variables, concrete and abstract methods, any access modifiers. Interface (pre-Java 8): only public abstract methods, public static final constants. Interface (Java 8+): can have default and static methods. Key difference: a class can implement MULTIPLE interfaces but extends only ONE class (no multiple inheritance of state).

---

**Q4.** "Programming to an interface, not an implementation" means:

(A) Use only interface types in function signatures, not concrete classes
(B) Write code that depends on the behavior contract (interface/abstract class) rather than specific implementations
(C) Only use interface keyword in Java code
(D) Avoid concrete classes entirely

**>> Correct Answer: (B) Depend on behavior contracts, not specific implementations**
**Explanation:** This principle promotes loose coupling. Example: `List<String> list = new ArrayList<>()` (programming to List interface). You can swap ArrayList for LinkedList without changing the code that uses list. Enables Dependency Injection, easier testing (mock implementations), and flexible design.

---

## Section B: Polymorphism

**Q5.** Method overloading is an example of which type of polymorphism?

(A) Runtime polymorphism (dynamic dispatch)
(B) Compile-time polymorphism (static dispatch)
(C) Covariant polymorphism
(D) Parametric polymorphism

**>> Correct Answer: (B) Compile-time polymorphism**
**Explanation:** Overloading: same method name, different parameter signatures in the same class. Resolved at compile time based on argument types/count. Also called static dispatch or ad hoc polymorphism. Overriding: same method signature in subclass — resolved at runtime (dynamic dispatch). Example: `add(int, int)` vs `add(double, double)`.

---

**Q6.** Dynamic dispatch in OOP refers to:

(A) Allocating memory dynamically at runtime
(B) Selecting the correct method implementation at runtime based on the actual object type
(C) Loading classes on demand
(D) Distributing objects across multiple threads

**>> Correct Answer: (B) Selecting method at runtime based on actual object type**
**Explanation:** Dynamic dispatch (runtime polymorphism): when a method is called on a reference of a parent type, the actual method executed depends on the runtime type of the object. Example: `Animal a = new Dog(); a.speak()` → calls Dog's speak(). Implemented via vtable (virtual function table) in C++; inherent in Java.

---

**Q7.** In Java, the `final` keyword applied to a method means:

(A) The method returns a constant value
(B) The method cannot be overridden in subclasses
(C) The method is static
(D) The method executes at compile time

**>> Correct Answer: (B) Cannot be overridden in subclasses**
**Explanation:** `final` method: prevents subclasses from overriding — useful for methods where the behavior must remain fixed (security-sensitive code, template method pattern). `final` class: cannot be subclassed (e.g., String in Java). `final` variable: constant (must be initialized once). `final` parameter: cannot be reassigned in the method.

---

## Section C: Inheritance

**Q8.** In Java, multiple inheritance of implementation is NOT allowed because:

(A) Java compilers don't support it
(B) It can cause the "diamond problem" — ambiguity about which parent's method to use
(C) It would slow down execution
(D) It violates encapsulation

**>> Correct Answer: (B) Diamond problem — ambiguous method resolution**
**Explanation:** Diamond problem: if class D inherits from B and C, both of which inherit from A, and B and C override A's method differently — D has ambiguous behavior. Java solves this by: allowing only single class inheritance, but multiple interface implementation (interfaces don't carry state). Java 8 default methods can create similar issues but Java resolves them with explicit override requirement.

---

**Q9.** The `super` keyword in Java is used to:

(A) Create an instance of the superclass
(B) Call the parent class's constructor or method from a subclass
(C) Access static members of the parent class
(D) Cast an object to its superclass type

**>> Correct Answer: (B) Call parent's constructor or method from subclass**
**Explanation:** `super()`: calls parent class constructor (must be first statement in subclass constructor). `super.methodName()`: calls parent's version of an overridden method. Used when a subclass wants to extend (not replace) parent behavior. `this()` calls another constructor in the same class.

---

**Q10.** What is method hiding in Java (vs method overriding)?

(A) Declaring a method as private in the parent class
(B) Declaring a static method with same signature in a subclass (resolved by reference type, not object type)
(C) Overloading a method in a subclass
(D) Using `final` to prevent method access

**>> Correct Answer: (B) Static method with same signature — resolved by reference type**
**Explanation:** Method hiding: if a subclass declares a static method with the same name and signature as a parent's static method — the subclass method HIDES the parent method. Which version is called is determined by the REFERENCE TYPE (compile-time), not the object type. This is NOT polymorphism (no dynamic dispatch for static methods).

---

## Section D: Design Patterns

**Q11.** The Singleton design pattern ensures:

(A) Only one method exists per class
(B) Only one instance of a class exists in the JVM, with a global access point
(C) One object is created per thread
(D) A class cannot be instantiated

**>> Correct Answer: (B) Only one instance, globally accessible**
**Explanation:** Singleton: private constructor, static instance variable, static getInstance() method. Thread-safe implementations: eager initialization, synchronized getInstance(), double-checked locking, or enum-based singleton (best practice in Java). Used for: logging, configuration managers, thread pools, database connection pools.

---

**Q12.** The Factory Method design pattern:

(A) Creates objects without specifying the exact class to create, delegating to subclasses
(B) Ensures only one instance exists
(C) Adds behavior to objects dynamically without subclassing
(D) Converts one interface to another

**>> Correct Answer: (A) Delegates object creation to subclasses**
**Explanation:** Factory Method: defines an interface for creating objects but lets subclasses decide which class to instantiate. Example: `DocumentCreator.createDocument()` → subclasses `WordDocumentCreator`, `PDFDocumentCreator` return different Document types. Promotes loose coupling — client code doesn't know concrete class.

---

**Q13.** The Observer design pattern is used when:

(A) An object needs to notify multiple dependents automatically when its state changes
(B) Only one instance of a class should exist
(C) An object needs to be cloned efficiently
(D) Access to an object needs to be controlled

**>> Correct Answer: (A) Notify multiple dependents on state change**
**Explanation:** Observer (Publish-Subscribe): Subject maintains a list of Observers and notifies them on state changes. Java: java.util.Observable (deprecated), java.util.EventListener. Examples: GUI event handling (button → listener), stock price updates to multiple displays, MVC (Model notifies View). MQTT pub/sub is an IoT realization of Observer pattern.

---

**Q14.** The Decorator design pattern:

(A) Controls access to an object
(B) Dynamically adds behavior to an object at runtime without modifying the class
(C) Defines a family of algorithms and makes them interchangeable
(D) Creates a simplified interface to a complex subsystem

**>> Correct Answer: (B) Dynamically adds behavior at runtime**
**Explanation:** Decorator: wraps an object to extend its behavior. Each decorator implements the same interface, holds a reference to the wrapped component. Example: Java I/O streams — `BufferedReader(new FileReader("file.txt"))` — BufferedReader decorates FileReader. Alternative to subclassing for adding features.

---

**Q15.** The difference between the Adapter and Facade patterns:

(A) Both convert interfaces; they are identical
(B) Adapter makes one interface compatible with another; Facade provides a simplified interface to a subsystem
(C) Facade creates objects; Adapter controls access
(D) Adapter works at runtime; Facade works at compile time

**>> Correct Answer: (B) Adapter = interface compatibility; Facade = simplified interface**
**Explanation:** Adapter: converts interface of a class into another interface clients expect (like a power adapter converting UK plug to US socket). Facade: provides a unified, simplified interface to a set of interfaces in a subsystem — hides complexity. Example: Facade for a home theater (one startMovie() hides turning on TV, sound, lights, etc.).

---

## Section E: SOLID Principles

**Q16.** The Single Responsibility Principle (SRP) states:

(A) A class should only use single inheritance
(B) A class should have only one reason to change
(C) A method should have a single parameter
(D) A class should implement only one interface

**>> Correct Answer: (B) A class should have only one reason to change**
**Explanation:** SRP: every module/class should have responsibility over a single part of the program's functionality. A class that handles both database access AND email sending violates SRP — two reasons to change. Split into: Repository (data access) and EmailService. Benefits: easier to maintain, test, and understand.

---

**Q17.** The Open/Closed Principle states:

(A) Classes should be open for modification and closed for extension
(B) Classes should be open for extension but closed for modification
(C) Public methods should be open; private should be closed
(D) Classes should have open constructors and closed destructors

**>> Correct Answer: (B) Open for extension, closed for modification**
**Explanation:** OCP (Bertrand Meyer): add new behavior by extending code (adding new classes/methods), NOT modifying existing tested code. Achieved via: abstraction/interfaces, inheritance, composition, Strategy pattern. Example: add new payment methods (Bitcoin, UPI) by adding new classes implementing PaymentProcessor interface — no change to existing code.

---

**Q18.** The Liskov Substitution Principle (LSP) states:

(A) Objects of a derived class must be replaceable for objects of the base class without altering correctness
(B) Subclasses must have the same number of methods as the base class
(C) A class should inherit from at most one parent
(D) Method signatures in subclasses must be identical to parent

**>> Correct Answer: (A) Derived objects must be substitutable for base class objects**
**Explanation:** LSP (Barbara Liskov): if S is a subtype of T, S should be usable wherever T is expected without changing program correctness. Violation: Square extends Rectangle but setWidth()/setHeight() break the invariant (square must have equal sides). Better: both implement a Shape interface. LSP enables reliable polymorphism.

---

**Q19.** The Interface Segregation Principle (ISP) states:

(A) A class should implement at least one interface
(B) Clients should not be forced to depend on interfaces they don't use
(C) All interfaces must be segregated into separate files
(D) Interfaces should have no more than 5 methods

**>> Correct Answer: (B) Clients shouldn't depend on unused interface methods**
**Explanation:** ISP: prefer many specific interfaces over one large "fat" interface. If a class implements an interface but some methods don't apply to it (empty or throw UnsupportedOperationException), the interface should be split. Example: split `Animal` interface into `Flyable`, `Swimmable`, `Runnable` — not all animals do all things.

---

**Q20.** Dependency Inversion Principle (DIP) states:

(A) Subclasses should not depend on parent classes
(B) High-level modules should not depend on low-level modules; both should depend on abstractions
(C) Dependencies should be injected at runtime only
(D) Private fields should not have dependencies

**>> Correct Answer: (B) Both high and low-level modules depend on abstractions**
**Explanation:** DIP: high-level policy code should not depend on low-level detail code — both depend on abstractions (interfaces). "Abstractions should not depend on details; details should depend on abstractions." Enables Dependency Injection. Example: OrderService depends on IPaymentProcessor (interface), not on CreditCardProcessor (concrete class).

---

## Section F: Java-Specific OOP

**Q21.** In Java, the `instanceof` operator:

(A) Checks if two objects are the same instance
(B) Tests if an object is an instance of a specific class or implements an interface
(C) Checks if a class is instantiable
(D) Counts the number of instances of a class

**>> Correct Answer: (B) Tests if object is instance of class/interface**
**Explanation:** `obj instanceof ClassName`: returns true if `obj` is an instance of ClassName, a subclass, or implements the interface. Used before casting to avoid ClassCastException. Java 16+ pattern matching: `if (obj instanceof String s) { ... }` — eliminates explicit cast.

---

**Q22.** The `equals()` method in Java, if not overridden:

(A) Compares object content (field values)
(B) Compares object references (same memory address) — equivalent to ==
(C) Always returns false for different instances
(D) Compares hash codes

**>> Correct Answer: (B) Compares references (memory address) by default**
**Explanation:** Object.equals() default: reference equality (same as ==). Should be overridden to provide value equality. When overriding equals(), MUST also override hashCode() (contract: equal objects must have equal hash codes). String, Integer, etc. override equals() for value comparison.

---

**Q23.** In Java, when is the `static` keyword appropriate for a method?

(A) When the method needs to access instance variables
(B) When the method doesn't depend on instance state (belongs to the class, not an object)
(C) When the method needs to be overridden
(D) When the method should only be called once

**>> Correct Answer: (B) When method doesn't depend on instance state**
**Explanation:** Static methods belong to the class itself, not any instance. Called via ClassName.method(). Cannot access instance variables/methods (no `this`). Appropriate for: utility/helper methods (Math.sqrt()), factory methods, singleton getInstance(). Cannot be overridden (only hidden by subclass static methods).

---

## Section G: Object-Oriented Design

**Q24.** "Composition over inheritance" as a design principle means:

(A) Always use composition; never use inheritance
(B) Prefer building complex behavior by combining simple objects (has-a) rather than extending classes (is-a)
(C) Compile-time composition is better than runtime inheritance
(D) Inherited methods should always be overridden

**>> Correct Answer: (B) Prefer has-a (composition) over is-a (inheritance) for flexibility**
**Explanation:** Inheritance creates tight coupling — changes to parent break subclasses. Composition: a class contains references to objects providing needed functionality. Example: instead of Car extends Engine, use Car has-a Engine (composition). Benefits: runtime flexibility (change behavior by swapping components), less coupling, easier testing.

---

**Q25.** The Strategy design pattern allows:

(A) Controlling access to objects
(B) Defining a family of algorithms, encapsulating each one, and making them interchangeable at runtime
(C) Ensuring only one instance of each strategy exists
(D) Converting one strategy interface to another

**>> Correct Answer: (B) Interchangeable algorithms at runtime**
**Explanation:** Strategy: define interface for an algorithm; create concrete strategy classes. Context class holds a reference to the strategy and delegates. Client can swap strategies at runtime. Example: SortContext with strategies: BubbleSort, QuickSort, MergeSort. Payment processing: CreditCard, PayPal, Bitcoin strategies. Eliminates conditional logic.

---

**Q26.** UML class diagram — a filled diamond (▲) association represents:

(A) Aggregation (has-a with independent lifecycle)
(B) Composition (has-a with dependent lifecycle — child cannot exist without parent)
(C) Inheritance (is-a)
(D) Dependency (uses-a)

**>> Correct Answer: (B) Composition (child lifecycle depends on parent)**
**Explanation:** UML associations: Open diamond ◇ = Aggregation (weak has-a: Car has Wheels, but Wheels can exist without Car). Filled diamond ◆ = Composition (strong has-a: House has Rooms — Rooms destroyed when House is destroyed). Arrow = Dependency. Triangle/closed arrow = Inheritance. Dashed arrow = implements interface.

---

**Q27.** Cohesion and coupling in OOP — the ideal design aims for:

(A) Low cohesion, high coupling
(B) High cohesion, low coupling
(C) Low cohesion, low coupling
(D) High cohesion, high coupling

**>> Correct Answer: (B) High cohesion, low coupling**
**Explanation:** Cohesion: how strongly related a class's responsibilities are (high cohesion = class has one clear purpose). Coupling: how dependent classes are on each other (low coupling = classes can change independently). High cohesion + Low coupling = maintainable, reusable, testable code. God class anti-pattern = low cohesion, high coupling.

---

## Section H: Exception Handling & OOP

**Q28.** In Java, checked exceptions vs unchecked exceptions:

(A) Checked exceptions must be caught or declared; unchecked (RuntimeException) do not require this
(B) Unchecked exceptions must be caught; checked exceptions are optional
(C) Both must be caught; the difference is in the exception name
(D) Checked exceptions occur at compile time; unchecked at runtime

**>> Correct Answer: (A) Checked must be caught/declared; unchecked (RuntimeException) need not**
**Explanation:** Checked exceptions: extend Exception (not RuntimeException) — compiler enforces try-catch or `throws` declaration. Examples: IOException, SQLException. Unchecked: extend RuntimeException — compiler doesn't require handling. Examples: NullPointerException, ArrayIndexOutOfBoundsException. Debate: checked exceptions add verbosity but enforce error handling.

---

**Q29.** Which OOP concept does the following code demonstrate?
```java
Shape s = new Circle();
s.draw(); // calls Circle's draw()
```

(A) Encapsulation
(B) Abstraction
(C) Polymorphism (runtime)
(D) Overloading

**>> Correct Answer: (C) Polymorphism (runtime)**
**Explanation:** Shape reference holding a Circle object. When `s.draw()` is called, Java's runtime (JVM) uses dynamic dispatch to call Circle's draw() method — even though the reference type is Shape. This is runtime polymorphism / dynamic binding. The JVM uses the vtable to resolve the correct method at runtime.

---

**Q30.** The Template Method design pattern:

(A) Uses templates (generics) for type-safe collections
(B) Defines the skeleton of an algorithm in a base class, deferring some steps to subclasses
(C) Creates template objects for cloning
(D) Provides a template for creating objects (same as Factory)

**>> Correct Answer: (B) Algorithm skeleton in base class; steps deferred to subclasses**
**Explanation:** Template Method: base class defines the overall algorithm structure in a `final` method calling abstract (or overridable) hook methods. Subclasses override hooks to customize specific steps. Example: `DataProcessor.process()` = read() + parse() + save(); subclasses override each step. Inverts control — parent calls child (Hollywood Principle: "Don't call us, we'll call you").

---

## Quick Reference: Design Patterns

| Pattern | Category | Purpose |
|---|---|---|
| Singleton | Creational | One instance only |
| Factory Method | Creational | Delegate instantiation to subclass |
| Abstract Factory | Creational | Family of related objects |
| Builder | Creational | Step-by-step object construction |
| Decorator | Structural | Add behavior without subclassing |
| Adapter | Structural | Make incompatible interfaces compatible |
| Facade | Structural | Simplify complex subsystem |
| Proxy | Structural | Control access to object |
| Observer | Behavioral | Notify dependents of state change |
| Strategy | Behavioral | Interchangeable algorithms |
| Template Method | Behavioral | Algorithm skeleton in base class |
| Command | Behavioral | Encapsulate request as object |
