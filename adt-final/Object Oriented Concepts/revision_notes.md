# Object Oriented Concepts — Revision Notes

## 1. Four Pillars of OOP
1. **Encapsulation**: Bundling data + methods; hide internal state (access modifiers).
2. **Abstraction**: Expose only essential features; hide complexity (abstract classes, interfaces).
3. **Inheritance**: Child class inherits properties of parent; promotes reuse.
4. **Polymorphism**: Same interface, different behavior (overloading vs overriding).

## 2. Polymorphism Types
- **Compile-time (Static)**: Method overloading — same name, different parameters.
- **Runtime (Dynamic)**: Method overriding — child class provides different implementation; resolved via vtable.

## 3. Access Modifiers (Java/C++)
| Modifier | Same Class | Same Package | Subclass | Everywhere |
|---|---|---|---|---|
| private | ✅ | ❌ | ❌ | ❌ |
| (default) | ✅ | ✅ | ❌ | ❌ |
| protected | ✅ | ✅ | ✅ | ❌ |
| public | ✅ | ✅ | ✅ | ✅ |

## 4. Classes & Objects
- **Class**: Blueprint/template; defines attributes (fields) and behaviors (methods).
- **Object**: Instance of a class; created with `new` in Java/C++.
- **Constructor**: Special method called at object creation; same name as class.
- **Destructor**: Called at object destruction (C++ `~ClassName()`; Java uses GC).

## 5. Inheritance Types
- **Single**: One parent, one child.
- **Multiple** (C++ only, not Java): Multiple parents.
- **Multilevel**: A → B → C chain.
- **Hierarchical**: One parent, multiple children.
- **Hybrid**: Combination (C++ only).
- Java uses **interfaces** to simulate multiple inheritance.

## 6. Abstract Classes vs Interfaces
| Aspect | Abstract Class | Interface |
|---|---|---|
| Instantiate | No | No |
| Multiple inheritance | No (Java) | Yes |
| Can have fields | Yes | Only constants (Java 8-) |
| Methods | Abstract + concrete | Abstract (+ default/static Java 8+) |
| Use when | "Is-a" + shared code | "Can-do" (capability) |

## 7. Design Principles (SOLID)
- **S** Single Responsibility Principle
- **O** Open/Closed (open for extension, closed for modification)
- **L** Liskov Substitution (subclass usable in place of superclass)
- **I** Interface Segregation (small, specific interfaces)
- **D** Dependency Inversion (depend on abstractions, not concretions)

## 8. Design Patterns (GoF)
- **Creational**: Singleton, Factory, Abstract Factory, Builder, Prototype.
- **Structural**: Adapter, Bridge, Composite, Decorator, Facade, Proxy.
- **Behavioral**: Observer, Strategy, Command, Iterator, Template Method.

## 9. UML Class Diagram Relationships
- **Association**: General relationship (has-a).
- **Aggregation**: Weak "whole-part" (part can exist independently).
- **Composition**: Strong "whole-part" (part cannot exist without whole).
- **Inheritance**: "is-a" relationship.
- **Dependency**: One class uses another.

## 10. Design Patterns — Detailed
### Creational Patterns
| Pattern | Intent | Example |
|---|---|---|
| Singleton | One instance, global access | Logger, Config, DB Connection Pool |
| Factory Method | Subclass decides which class to instantiate | Document creator (Word/PDF) |
| Abstract Factory | Create families of related objects | UI widgets (Windows/Mac) |
| Builder | Step-by-step complex object construction | StringBuilder, SQL query builder |
| Prototype | Clone existing object | Deep copy of complex object |

### Structural Patterns
| Pattern | Intent |
|---|---|
| Adapter | Make incompatible interfaces compatible (wrapper) |
| Decorator | Add behaviour at runtime (wrapping) |
| Facade | Simplified interface to complex subsystem |
| Proxy | Control access to another object (lazy load, security) |
| Composite | Tree structure; treat individual and groups uniformly |

### Behavioural Patterns
| Pattern | Intent |
|---|---|
| Observer | Notify multiple objects of state changes (pub/sub) |
| Strategy | Swap algorithms at runtime |
| Template Method | Algorithm skeleton in base; steps in subclasses |
| Command | Encapsulate request as object (undo/redo support) |
| Iterator | Sequential access without exposing internal structure |
| State | Object changes behaviour based on internal state |

## 11. Cohesion & Coupling
- **High cohesion**: class has one clear, well-defined responsibility. Goal: HIGH.
- **Low coupling**: classes are minimally dependent on each other. Goal: LOW.
- **God class** anti-pattern: one class does everything → low cohesion, high coupling.
- **Law of Demeter**: a method should only call methods of: itself, its fields, its parameters, objects it creates — "don't talk to strangers".

## 12. equals() and hashCode() Contract (Java)
- If `a.equals(b)` is true → `a.hashCode() == b.hashCode()` must be true.
- If hashCodes differ → objects are definitely NOT equal.
- Violating this contract breaks `HashMap`, `HashSet`, `Hashtable`.
- `String`, `Integer`, `Long` override both correctly; custom classes must override both together.

## 13. Java-Specific OOP
| Feature | Notes |
|---|---|
| `final` class | Cannot be subclassed (e.g., String, Integer) |
| `final` method | Cannot be overridden |
| `final` variable | Must be initialised once; effectively constant |
| `static` method | Belongs to class, not instance; cannot be overridden (only hidden) |
| `abstract` class | Cannot be instantiated; may have concrete methods |
| `interface` (Java 8+) | Can have `default` and `static` methods |
| `sealed` class (Java 17+) | Restricts which classes can extend it |

## 14. Composition Over Inheritance
- **Inheritance ("is-a")**: tight coupling; changes in parent break children.
- **Composition ("has-a")**: loose coupling; swap behaviour by replacing components.
- Example: Instead of `Car extends Engine`, use `Car has Engine engine` (field).
- Strategy pattern is the pure composition approach: behaviour = injectable object.
- **Favour composition** when: behaviour varies, multiple behaviours needed, or superclass changes frequently.

## Exam Tips (Enhanced)
- Polymorphism: overloading = **compile-time** (resolved by parameter types), overriding = **run-time** (vtable/dynamic dispatch).
- Abstract class can have constructor; interface cannot (Java — until Java 9 private interface methods).
- Java does NOT support multiple **class** inheritance; uses **interfaces** for multiple inheritance.
- Encapsulation hides data (private fields + public getters/setters).
- **LSP (Liskov)**: subclass must be substitutable for superclass without breaking correctness.
- **OCP (Open/Closed)**: extend behaviour by adding new classes, NOT modifying existing code.
- **equals() override rule**: MUST also override hashCode() — very common exam/interview question.
- `final` method: cannot be overridden. `static` method: cannot be overridden, only hidden.
- **Diamond problem**: reason Java forbids multiple class inheritance; interfaces solve this.
- UML: filled diamond = **composition** (strong); open diamond = **aggregation** (weak).
- Observer pattern = publisher/subscriber; decouples event source from event handlers.
- Watch out: **`super()`** must be first statement in subclass constructor.