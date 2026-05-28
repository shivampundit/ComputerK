# ⚙️ Subject 8: Software Engineering
### Lab Assistant (CSE/IT/CA) — Complete Theory Notes
> **Exam Type:** MCQ | Focus: SDLC models, Agile, testing, design principles

---

## 📑 Table of Contents
1. [Introduction to Software Engineering](#1-introduction-to-software-engineering)
2. [Software Development Life Cycle (SDLC)](#2-software-development-life-cycle-sdlc)
3. [Software Development Models](#3-software-development-models)
4. [Agile Methodology](#4-agile-methodology)
5. [Requirements Engineering](#5-requirements-engineering)
6. [Software Design](#6-software-design)
7. [Software Testing](#7-software-testing)
8. [Software Quality](#8-software-quality)
9. [Project Management](#9-project-management)
10. [Version Control](#10-version-control)
11. [Quick-Fire MCQ Facts](#11-quick-fire-mcq-facts)

---

## 1. Introduction to Software Engineering

### What is Software Engineering?
Application of **engineering principles** to the design, development, testing, and maintenance of software.

### Why Software Engineering?
- Software projects often fail due to:
  - Poor requirements
  - Bad design
  - Inadequate testing
  - Poor project management
- SE applies systematic methods to reduce failures

### Software Types

| Type | Description | Examples |
|---|---|---|
| **System Software** | Manages computer resources | OS, device drivers, compilers |
| **Application Software** | Solves user problems | MS Office, browsers, games |
| **Web Software** | Internet-based applications | Gmail, Facebook, e-commerce |
| **Embedded Software** | Runs inside hardware | Microwave controller, car ECU |
| **Scientific Software** | Numerical algorithms, simulations | MATLAB, weather modeling |

---

## 2. Software Development Life Cycle (SDLC)

### SDLC Phases

```
    ┌─────────────────────────────────────────────┐
    │              SDLC CYCLE                      │
    │                                              │
    │  1. Planning ─────────────────────────────  │
    │  2. Requirements Analysis (Feasibility)      │
    │  3. System Design (HLD + LLD)                │
    │  4. Implementation (Coding)                  │
    │  5. Testing (Unit → Integration → System)    │
    │  6. Deployment (Release to production)       │
    │  7. Maintenance (Bug fixes, enhancements)    │
    └─────────────────────────────────────────────┘
```

### SDLC Phases — Detailed

| Phase | Activities | Deliverables |
|---|---|---|
| **Planning** | Define scope, feasibility, resources, schedule | Project plan, feasibility report |
| **Requirements** | Gather and document what system must do | SRS (Software Requirement Specification) |
| **System Design** | Architecture, database design, UI design | HLD (High-Level Design), LLD |
| **Implementation** | Write code based on design documents | Source code |
| **Testing** | Find and fix defects | Test reports, bug reports |
| **Deployment** | Release software to users | Deployed application |
| **Maintenance** | Bug fixes, updates, enhancements | Updated releases |

### Types of Feasibility

| Type | Question Asked |
|---|---|
| **Technical Feasibility** | Can we build it with existing technology? |
| **Economic Feasibility** | Is it worth the cost? (ROI) |
| **Operational Feasibility** | Will users accept and use it? |
| **Schedule Feasibility** | Can it be done in the required time? |
| **Legal Feasibility** | Are there any legal/regulatory issues? |

---

## 3. Software Development Models

### 3.1 Waterfall Model

```
Requirements
    ↓
System Design
    ↓
Implementation
    ↓
Testing
    ↓
Deployment
    ↓
Maintenance
```

| Feature | Detail |
|---|---|
| Type | Sequential (linear) |
| Phase progression | One phase at a time; no going back |
| Documentation | Heavy documentation required |
| Customer involvement | Only at beginning and end |
| Best for | Well-defined, stable requirements |
| NOT suitable | Changing requirements |
| When to use | Small projects with clear requirements |

**Advantages:** Simple, easy to understand, well-documented  
**Disadvantages:** Rigid; late defect discovery; no working software until end

---

### 3.2 Iterative and Incremental Model

```
Plan → Design → Build → Test → (repeat with more features)
```
- System built in increments
- Each increment adds functionality
- Early delivery of partial product

---

### 3.3 Spiral Model

```
Each spiral loop = one iteration of 4 phases:
1. Objectives & Planning
2. Risk Assessment & Reduction
3. Development & Testing
4. Customer Evaluation
```

| Feature | Detail |
|---|---|
| Focus | **Risk management** |
| Type | Iterative with risk analysis at every iteration |
| Best for | Large, complex, high-risk projects |
| Customer involvement | Frequent reviews |
| Cost | High (risk analysis adds overhead) |

---

### 3.4 V-Model (Verification and Validation)

```
Requirements ──────────────────────────── Acceptance Testing
    System Design ─────────────────── System Testing
        HLD ─────────────────── Integration Testing
            LLD ─────────── Unit Testing
                  Implementation (Coding)
```

| Feature | Detail |
|---|---|
| Shape | V-shape |
| Testing | Each development phase has corresponding test phase |
| Type | Sequential |
| Documentation | Heavy |
| Best for | Safety-critical systems (medical, aviation) |
| Principle | Verification (build right product) + Validation (build product right) |

> **Left side** = Verification (design documents)  
> **Right side** = Validation (testing activities)

---

### 3.5 RAD (Rapid Application Development)

```
Business Modeling → Data Modeling → Process Modeling → 
Application Generation → Testing (rapid, 60-90 days)
```

| Feature | Detail |
|---|---|
| Speed | Very fast (60-90 days per component) |
| Tools | CASE tools, reusable components |
| Best for | Small-medium projects needing rapid delivery |
| Limitation | Not for large-scale systems |

---

### 3.6 Prototype Model

```
Requirements → Build Prototype → User Evaluates → 
Refine Prototype → Final System
```

- Build incomplete working prototype first
- User reviews; feedback incorporated
- Prototype may be discarded or evolved
- Good for unclear requirements

---

### Model Comparison Table

| Model | Requirements | Documentation | Risk | Speed | Flexibility |
|---|---|---|---|---|---|
| Waterfall | Must be fixed | Heavy | High (late discovery) | Slow | Very Low |
| V-Model | Must be fixed | Heavy | Medium | Slow | Low |
| Iterative | Can evolve | Medium | Medium | Medium | Medium |
| Spiral | Can evolve | Heavy | **Low** (risk managed) | Slow | Medium |
| RAD | Known | Light | Medium | **Fast** | Medium |
| Agile | Can change | Light | Low | Fast | **High** |
| Prototype | Unclear OK | Light | Medium | Medium | High |

---

## 4. Agile Methodology

### Agile Manifesto Values (2001)

```
Individuals and interactions  OVER  processes and tools
Working software             OVER  comprehensive documentation
Customer collaboration       OVER  contract negotiation
Responding to change         OVER  following a plan
```

### Agile Principles

- Deliver working software frequently (weeks, not months)
- Welcome changing requirements
- Business and developers work together daily
- Build projects around motivated individuals
- Face-to-face conversation is best
- Working software = primary measure of progress
- Sustainable development pace
- Continuous technical excellence
- Simplicity — maximize work NOT done

### Agile vs Waterfall

| Feature | Waterfall | Agile |
|---|---|---|
| Requirements | Fixed upfront | Evolve throughout |
| Delivery | Once at end | Frequent increments |
| Customer involvement | Beginning & end | Continuous |
| Documentation | Heavy | Light (just enough) |
| Team size | Any | Small, cross-functional |
| Changes | Expensive/difficult | Welcomed |
| Testing | At end | Throughout |
| Risk | High (late discovery) | Low (early feedback) |
| Best for | Stable requirements | Changing requirements |

### Scrum Framework

```
┌──────────────────────────────────────────────────┐
│                  SCRUM PROCESS                    │
│                                                   │
│  Product Backlog (prioritized wish list)          │
│       ↓                                           │
│  Sprint Planning (select items for sprint)        │
│       ↓                                           │
│  Sprint (1-4 weeks — fixed time-box)              │
│  ├── Daily Scrum (15-min standup meeting)         │
│  ├── Sprint Backlog (tasks for this sprint)       │
│  ↓                                                │
│  Sprint Review (demo to stakeholders)             │
│       ↓                                           │
│  Sprint Retrospective (team improvement)          │
│       ↓                                           │
│  Potentially Shippable Product Increment          │
└──────────────────────────────────────────────────┘
```

### Scrum Roles

| Role | Responsibilities |
|---|---|
| **Product Owner** | Defines and prioritizes product backlog; represents stakeholders |
| **Scrum Master** | Facilitates process; removes blockers; NOT a manager |
| **Development Team** | Cross-functional; self-organizing; delivers increment |

### Scrum Artifacts

| Artifact | Description |
|---|---|
| **Product Backlog** | Master list of all features/requirements; prioritized by Product Owner |
| **Sprint Backlog** | Subset of Product Backlog selected for current sprint |
| **Increment** | Potentially shippable product at end of each sprint |

### Kanban

| Feature | Description |
|---|---|
| Visual board | To Do → In Progress → Done |
| No fixed iterations | Continuous flow |
| WIP limits | Limit work in progress to prevent bottlenecks |
| Pull system | Team pulls work when capacity available |

---

## 5. Requirements Engineering

### Types of Requirements

| Type | Description | Example |
|---|---|---|
| **Functional** | What system should do | "User can login with email/password" |
| **Non-Functional** | How system should perform | "Response time < 2 seconds" |
| **Domain** | Requirements from application domain | "System must comply with banking regulations" |

### Non-Functional Requirements (Quality Attributes)

| Attribute | Description |
|---|---|
| **Performance** | Response time, throughput |
| **Scalability** | Handle growing load |
| **Reliability** | Failure rate, uptime |
| **Availability** | % time system is operational (99.9% = ~8.7 hrs downtime/yr) |
| **Security** | Authentication, authorization, encryption |
| **Maintainability** | Ease of modification |
| **Portability** | Run on different platforms |
| **Usability** | Ease of use |

---

## 6. Software Design

### Design Principles

| Principle | Description |
|---|---|
| **SOLID Principles** | 5 OOP design principles |
| **DRY** | Don't Repeat Yourself — avoid code duplication |
| **KISS** | Keep It Simple, Stupid |
| **YAGNI** | You Aren't Gonna Need It — don't add unnecessary features |
| **Separation of Concerns** | Each module should address a single concern |

### SOLID Principles

| Letter | Principle | Description |
|---|---|---|
| **S** | Single Responsibility | Each class has one reason to change |
| **O** | Open/Closed | Open for extension, closed for modification |
| **L** | Liskov Substitution | Child classes can replace parent without breaking code |
| **I** | Interface Segregation | No class should depend on methods it doesn't use |
| **D** | Dependency Inversion | Depend on abstractions, not concretions |

### Coupling & Cohesion

| Concept | Goal | Description |
|---|---|---|
| **Coupling** | **LOW** coupling | Degree of dependency between modules |
| **Cohesion** | **HIGH** cohesion | How closely related functions within a module are |

```
Good design: LOW coupling + HIGH cohesion

High cohesion: Module does one thing well
Low coupling: Modules are independent of each other
```

### Design Levels

| Level | Description |
|---|---|
| **High-Level Design (HLD)** | Architecture, modules, technology stack, data flow |
| **Low-Level Design (LLD)** | Detailed class/function design, algorithms, DB schema |

---

## 7. Software Testing

### Why Testing?
To find defects before software reaches end users.

### Testing Hierarchy (V-Model)

```
Unit Testing
    └── Integration Testing
            └── System Testing
                    └── Acceptance Testing
```

### Types of Testing

| Type | Level | Description | Who Performs |
|---|---|---|---|
| **Unit Testing** | Code | Test individual functions/methods | Developer |
| **Integration Testing** | Modules | Test interactions between units | Developer/QA |
| **System Testing** | Full system | Test entire application | QA Team |
| **Acceptance Testing (UAT)** | Business | Users verify against requirements | End Users |
| **Regression Testing** | Any | Re-test after changes to ensure nothing broke | QA |
| **Smoke Testing** | Basic | Quick sanity check of critical functionality | QA |
| **Sanity Testing** | Specific | Verify specific functionality after minor change | QA |
| **Performance Testing** | Load/Stress | Test under load (speed, stability) | QA/Performance Team |
| **Security Testing** | Vulnerabilities | Find security holes | Security Team |

### Black-Box vs White-Box vs Grey-Box

| Feature | Black-Box | White-Box | Grey-Box |
|---|---|---|---|
| Knowledge of code | None (unknown) | Full (known) | Partial |
| Based on | Specifications/requirements | Code structure | Mix |
| Tester knows | Inputs and expected outputs only | Internal code, paths, conditions | Some internals |
| Who | QA testers (non-developers) | Developers | Both |
| Focus | Functionality | Code coverage, paths | Vulnerabilities |
| Techniques | Equivalence partitioning, BVA | Statement/branch/path coverage | Mix |
| Examples | Functional, system testing | Unit testing | Integration testing |

### Black-Box Testing Techniques

| Technique | Description |
|---|---|
| **Equivalence Partitioning** | Divide input into valid/invalid equivalence classes |
| **Boundary Value Analysis (BVA)** | Test at boundaries of input domains (e.g., 0, 1, max-1, max) |
| **Decision Table Testing** | Test all combinations of conditions |
| **State Transition Testing** | Test state changes in system |

### White-Box Testing Techniques

| Technique | Description |
|---|---|
| **Statement Coverage** | Every statement executed at least once |
| **Branch Coverage** | Every decision branch (true/false) executed |
| **Path Coverage** | Every possible path through program executed |
| **Condition Coverage** | Every condition in decision evaluated both T and F |

### Test Plan vs Test Case vs Test Suite

| Term | Description |
|---|---|
| **Test Plan** | Document describing testing approach, scope, resources, schedule |
| **Test Case** | Specific input, expected output, and test steps for one scenario |
| **Test Suite** | Collection of test cases |
| **Test Script** | Automated test steps |
| **Bug/Defect** | Difference between actual and expected behavior |

### Defect Life Cycle

```
New → Assigned → Open → Fixed → Retest → 
Verified → Closed
          ↓ (if retest fails)
        Reopened
```

---

## 8. Software Quality

### Software Quality Attributes (McCall's Quality Model)

| Attribute | Description |
|---|---|
| **Correctness** | Meets requirements |
| **Reliability** | Performs consistently |
| **Efficiency** | Uses resources well |
| **Integrity** | Security/access control |
| **Usability** | Easy to use |
| **Maintainability** | Easy to fix/modify |
| **Flexibility** | Easy to change |
| **Testability** | Easy to test |
| **Portability** | Works across environments |
| **Reusability** | Components can be reused |

### Software Quality Models

| Standard | Description |
|---|---|
| **ISO 9001** | General quality management system |
| **ISO/IEC 25010 (SQuaRE)** | Software product quality model |
| **CMMI** | Capability Maturity Model Integration — 5 maturity levels |
| **Six Sigma** | Reduce defects to 3.4 per million opportunities |

### CMMI Maturity Levels

| Level | Name | Description |
|---|---|---|
| 1 | Initial | Unpredictable, ad hoc |
| 2 | Managed | Project management in place |
| 3 | Defined | Documented processes |
| 4 | Quantitatively Managed | Measured and controlled |
| 5 | Optimizing | Continuous process improvement |

---

## 9. Project Management

### Project Management Triangle (Iron Triangle)

```
         Scope
           /\
          /  \
         /    \
        /      \
  Time ──────── Cost

Trade-off: Change one, affects others
```

### Software Effort Estimation

| Technique | Description |
|---|---|
| **Expert Judgment** | Experienced people estimate |
| **Function Point Analysis** | Count features; estimate from there |
| **COCOMO** | Constructive Cost Model — formula-based estimation |
| **Use Case Points** | Estimate from use cases |
| **Story Points (Agile)** | Relative complexity estimate |
| **Planning Poker** | Agile estimation game |

### Risk Management

| Step | Description |
|---|---|
| **Identify** | What can go wrong? |
| **Analyze** | Probability and impact? |
| **Plan** | How to respond (avoid/mitigate/transfer/accept)? |
| **Monitor** | Track risks throughout project |

---

## 10. Version Control

### What is Version Control?
A system that tracks changes to files over time; allows collaboration and rollback.

### Git Key Concepts

| Concept | Description |
|---|---|
| **Repository (Repo)** | Storage location for project with full history |
| **Commit** | Snapshot of changes with a message |
| **Branch** | Independent line of development |
| **Merge** | Combine changes from two branches |
| **Clone** | Copy remote repo to local |
| **Push** | Upload local commits to remote |
| **Pull** | Download and merge remote changes |
| **Fork** | Personal copy of someone else's repo |
| **Pull Request (PR)** | Request to merge changes into main branch |

### Git vs SVN

| Feature | Git (Distributed) | SVN (Centralized) |
|---|---|---|
| Type | Distributed | Centralized |
| Repository | Full copy on every machine | Central server only |
| Offline work | Yes | Limited |
| Speed | Faster | Slower |
| Branching | Easy and cheap | Expensive |
| Popular usage | GitHub, GitLab | Legacy enterprise |

---

## 11. Quick-Fire MCQ Facts

| # | Fact |
|---|---|
| 1 | Waterfall model is sequential; phases do not overlap |
| 2 | V-Model: each development phase has a corresponding test phase |
| 3 | Spiral model focuses on RISK management |
| 4 | Agile: working software over documentation; customer collaboration |
| 5 | Scrum sprint = 1-4 weeks fixed time-box |
| 6 | Product Owner prioritizes product backlog |
| 7 | Scrum Master removes impediments; NOT a project manager |
| 8 | Daily Scrum = 15-minute standup meeting |
| 9 | Black-box: tester has no knowledge of code; tests functionality |
| 10 | White-box: tester knows code; tests paths and conditions |
| 11 | Unit testing = individual functions; done by developers |
| 12 | Integration testing = module interactions |
| 13 | UAT (User Acceptance Testing) = done by end users |
| 14 | Regression testing = re-test after changes to catch new bugs |
| 15 | Low coupling + High cohesion = good design |
| 16 | SOLID: Single Responsibility, Open/Closed, Liskov, Interface Segregation, Dependency Inversion |
| 17 | DRY = Don't Repeat Yourself; KISS = Keep It Simple |
| 18 | SRS = Software Requirements Specification document |
| 19 | Functional requirements = what system does; Non-functional = how well |
| 20 | BVA (Boundary Value Analysis) = test at edge values |
| 21 | Defect Life Cycle: New → Assigned → Open → Fixed → Verified → Closed |
| 22 | CMMI has 5 maturity levels: Initial, Managed, Defined, Quantitatively Managed, Optimizing |
| 23 | Git is a distributed version control system |
| 24 | Agile Manifesto: 4 values, 12 principles (published 2001) |
| 25 | Kanban: no fixed iterations; WIP limits; visual Kanban board |

---

*Subject 8 Complete | Next: Web Development Basics*
