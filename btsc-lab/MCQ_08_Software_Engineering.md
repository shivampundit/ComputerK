# ⚙️ MCQ Practice — Subject 8: Software Engineering
### Lab Assistant (CSE/IT/CA) Competitive Exam
> **60 Questions | All Topics Covered | With Detailed Explanations**

---

**Q1.** What does SDLC stand for?

- A) Software Development and Learning Cycle
- B) Software Development Life Cycle
- C) System Design and Logic Circuit
- D) Sequential Development and Launch Cycle

**Answer: B**
**Explanation:** SDLC (Software Development Life Cycle): Structured process for planning, creating, testing, and deploying software. Standard phases: Planning → Requirements Analysis → System Design → Implementation (Coding) → Testing → Deployment → Maintenance. Different models (Waterfall, Agile, Spiral) organize these phases differently.

---

**Q2.** Which SDLC model follows a strictly sequential, non-iterative process?

- A) Agile
- B) Spiral
- C) Waterfall
- D) Prototype

**Answer: C**
**Explanation:** Waterfall model: Strictly sequential — each phase must be completed before the next begins. No going back to previous phases. Phases: Requirements → Design → Implementation → Testing → Deployment → Maintenance. Best for: Small, well-defined projects with stable requirements. Weakness: Inflexible; errors discovered late; customer sees product only at the end.

---

**Q3.** What is the primary advantage of Agile over Waterfall?

- A) Agile has better documentation
- B) Agile is iterative and adaptive, allowing changes to requirements throughout development
- C) Agile is cheaper in all scenarios
- D) Agile has fewer development phases

**Answer: B**
**Explanation:** Agile is iterative and incremental — delivers working software in short sprints (2-4 weeks). Welcomes changing requirements, even late in development. Customer/stakeholder involvement throughout. Waterfall is rigid — requirements must be complete upfront, changes are costly. Agile is better for complex, evolving projects; Waterfall for stable, well-defined projects.

---

**Q4.** The Agile Manifesto prioritizes:

- A) Processes and tools over individuals and interactions
- B) Comprehensive documentation over working software
- C) Individuals and interactions, working software, customer collaboration, responding to change
- D) Contract negotiation over customer collaboration

**Answer: C**
**Explanation:** Agile Manifesto (2001) four values: Individuals and interactions **over** processes and tools; Working software **over** comprehensive documentation; Customer collaboration **over** contract negotiation; Responding to change **over** following a plan. Items on the right have value, but items on the left are valued MORE.

---

**Q5.** In Scrum, what is a "Sprint"?

- A) A team meeting to review progress
- B) A time-boxed iteration (usually 2-4 weeks) in which a potentially shippable product increment is created
- C) A rush to complete project deadline
- D) A phase in Waterfall development

**Answer: B**
**Explanation:** Sprint: Core Scrum event — fixed-length iteration (typically 2-4 weeks). At end, team delivers a potentially shippable product increment. Sprint planning → Daily Scrums → Sprint Review → Sprint Retrospective. Key: Never extend a sprint; if scope is unachievable, remove items from Sprint Backlog (not extend time).

---

**Q6.** The Scrum roles are:

- A) Manager, Developer, Tester
- B) Product Owner, Scrum Master, Development Team
- C) CEO, CTO, Developer
- D) Project Manager, Business Analyst, Developer

**Answer: B**
**Explanation:** Scrum roles: **Product Owner** — represents stakeholders, manages Product Backlog, prioritizes features by business value. **Scrum Master** — facilitates Scrum, removes impediments, coaches the team on Scrum. **Development Team** — self-organizing, cross-functional team (3-9 people) that builds the product. No traditional "manager" role in Scrum.

---

**Q7.** What is the Product Backlog in Scrum?

- A) Bugs found during testing
- B) Ordered list of everything that might be needed in the product
- C) Work completed in the current sprint
- D) List of team members' tasks

**Answer: B**
**Explanation:** Product Backlog: Ordered (prioritized) list of features, bug fixes, and technical work needed to deliver the product. Owned and prioritized by Product Owner. Never complete — evolves as requirements change. Items are user stories: "As a [user type], I want [feature] so that [benefit]." Higher-priority items have more detail (refinement).

---

**Q8.** What is the V-Model (Verification and Validation Model)?

- A) A Waterfall variant where testing phases are planned in parallel with development phases
- B) A model that uses version control at each stage
- C) An Agile model with vertical sprints
- D) A model with validation at only the final stage

**Answer: A**
**Explanation:** V-Model: Extended Waterfall where each development phase has a corresponding testing phase. Left side (coding-down): Requirements → System Design → Architecture → Module Design → Coding. Right side (testing-up): Unit Testing → Integration Testing → System Testing → Acceptance Testing. Used in safety-critical systems (medical, defense). Disadvantage: Still not flexible for changing requirements.

---

**Q9.** Which SDLC model is best suited for risk-driven, large projects?

- A) Waterfall
- B) Spiral
- C) Prototype
- D) RAD

**Answer: B**
**Explanation:** Spiral Model (Boehm, 1986): Combines iterative with risk-driven approach. Each spiral loop: Planning → Risk Analysis → Engineering → Evaluation. Risk is continuously assessed and mitigated. Best for: Large, complex, high-risk projects. Disadvantage: Expensive (risk analysis requires expertise), complex to manage.

---

**Q10.** Feasibility study in SDLC evaluates which types of feasibility?

- A) Only financial feasibility
- B) Technical, Economic, Operational, Legal, Schedule feasibility
- C) User, Developer, and Market feasibility
- D) Technical and aesthetic feasibility

**Answer: B**
**Explanation:** Feasibility study evaluates: **Technical** (can we build it with current technology?), **Economic** (cost-benefit analysis — is it worth it?), **Operational** (will users use and accept it?), **Legal** (compliance with laws, licensing), **Schedule** (can it be delivered in time?). Result is a feasibility report guiding go/no-go decision.

---

**Q11.** What is a "use case" in software engineering?

- A) A specific use of programming language syntax
- B) A description of how a user interacts with a system to achieve a specific goal
- C) A test case designed for user acceptance testing
- D) A database query example

**Answer: B**
**Explanation:** Use case: Describes an interaction between an actor (user or external system) and the system to achieve a specific goal. Components: Actor, System boundary, Use case (action/goal), Relationships (include, extend). Use case diagrams (UML) show the system's functional requirements from the user's perspective.

---

**Q12.** What is the difference between functional and non-functional requirements?

- A) Functional requirements are written by developers; non-functional by managers
- B) Functional: what the system does (features/behavior); Non-functional: how well it does it (quality attributes)
- C) Functional = hardware requirements; Non-functional = software requirements
- D) Non-functional requirements cannot be tested

**Answer: B**
**Explanation:** Functional requirements: Specific behaviors/features (login, payment, search). Non-functional (quality attributes): Performance (response time), Scalability, Reliability, Security, Usability, Portability, Maintainability. FURPS model. Non-functional requirements are often harder to implement and can be tested (performance benchmarks, security audits, usability testing).

---

**Q13.** What is SOLID in software engineering?

- A) A testing methodology
- B) Five object-oriented design principles for maintainable, scalable code
- C) A project management framework
- D) A security standard

**Answer: B**
**Explanation:** SOLID principles (Robert C. Martin): **S** = Single Responsibility Principle (one reason to change). **O** = Open/Closed (open for extension, closed for modification). **L** = Liskov Substitution (subclass can replace parent). **I** = Interface Segregation (many specific interfaces > one general). **D** = Dependency Inversion (depend on abstractions, not concretions).

---

**Q14.** "Open/Closed Principle" means:

- A) Software should be open source and closed to unauthorized changes
- B) Classes should be open for extension (add new behavior) but closed for modification (don't change existing code)
- C) All methods should be open (public) but classes closed (private)
- D) Open for testing, closed for production

**Answer: B**
**Explanation:** Open/Closed Principle: Once a class is working and tested, avoid modifying it (risk of introducing bugs). Instead, extend behavior through inheritance or composition. Example: Add new shapes without modifying existing `CalculateArea()` method — use polymorphism, add new `Shape` subclass. Promotes stability and extensibility.

---

**Q15.** What is the difference between coupling and cohesion?

- A) Coupling = within a module; Cohesion = between modules
- B) Coupling = interdependency between modules (low is better); Cohesion = how focused a module is (high is better)
- C) Both should be high for good software design
- D) Coupling and cohesion are the same concept

**Answer: B**
**Explanation:** Coupling: Degree of interdependence between modules. Low coupling = modules are independent, easy to change one without affecting others. Cohesion: How closely related elements within a single module are. High cohesion = module has a single, well-defined purpose. Design goal: Low coupling + High cohesion for maintainable, reusable code.

---

**Q16.** What is "black-box testing"?

- A) Testing done in a dark environment
- B) Testing without knowledge of internal code — only tests inputs/outputs based on specifications
- C) Testing network security vulnerabilities
- D) Testing after the system crashes (black screen)

**Answer: B**
**Explanation:** Black-box testing: Tester has NO knowledge of internal code/structure. Tests behavior based on requirements/specifications. Techniques: Equivalence partitioning, Boundary Value Analysis, decision tables. Used in: System testing, acceptance testing. White-box: Knows internal code (tests paths, branches, conditions). Grey-box: Partial knowledge.

---

**Q17.** Boundary Value Analysis (BVA) is a testing technique that:

- A) Tests all possible input values
- B) Tests input values at the exact boundary of valid/invalid partitions and just beyond
- C) Tests only the middle values of input range
- D) Analyzes code boundaries between modules

**Answer: B**
**Explanation:** BVA: Tests at boundaries of input ranges where errors are most likely. For range 1-100: test values 0, 1, 2 (lower boundary) and 99, 100, 101 (upper boundary). Complements equivalence partitioning (test representative values from each class). BVA is especially effective for range-based conditions.

---

**Q18.** Which testing type verifies that a previously working feature still works after code changes?

- A) Unit testing
- B) Smoke testing
- C) Regression testing
- D) Integration testing

**Answer: C**
**Explanation:** Regression testing: Re-executes previously passing tests after code changes to ensure nothing is broken. Prevents "regression" — new code inadvertently breaking existing functionality. Often automated using test suites. Unit tests (test individual functions), Smoke tests (basic sanity checks before full testing), Integration tests (test modules together).

---

**Q19.** What is Unit Testing?

- A) Testing the entire system as one unit
- B) Testing individual functions, methods, or classes in isolation
- C) Testing user-facing features
- D) Testing hardware units

**Answer: B**
**Explanation:** Unit testing: Smallest level of testing — test individual functions/methods/classes in isolation, with mocked dependencies. Written by developers. Benefits: Find bugs early (cheap to fix), enables refactoring safely, serves as documentation. Frameworks: JUnit (Java), NUnit (.NET), pytest (Python), Jest (JavaScript).

---

**Q20.** System Testing verifies that:

- A) Individual modules work correctly
- B) The complete integrated system meets specified requirements
- C) The system is acceptable to end users
- D) Network systems communicate correctly

**Answer: B**
**Explanation:** System testing: Tests the complete, integrated system against specified requirements. Checks: Functional requirements (all features work), Performance, Security, Reliability. Performed by a dedicated testing team (not developers). Black-box approach. Precedes UAT (User Acceptance Testing — final validation by end users).

---

**Q21.** What does UAT stand for?

- A) Unit Application Testing
- B) User Acceptance Testing
- C) Unified Automation Testing
- D) Universal Access Technology

**Answer: B**
**Explanation:** UAT (User Acceptance Testing): Final testing phase where actual end users test the system to verify it meets their business needs. Performed before deployment. If passed, users "accept" the software. Types: Alpha testing (internal users, controlled environment), Beta testing (external users, real environment). UAT validates "is this what the business wanted?"

---

**Q22.** What is "smoke testing" in software testing?

- A) Testing software performance under high server temperature
- B) Quick, basic set of tests to verify that the critical functions work (build verification test)
- C) Testing for memory leaks
- D) Automated testing using smoke scripts

**Answer: B**
**Explanation:** Smoke test (build verification test): Initial testing to check whether the most important functions work. If smoke tests fail, build is rejected for further testing. Like checking if an electronic device turns on before testing its features. "Does the system start without catching fire?" Run after each build to decide if it's stable enough for full testing.

---

**Q23.** In Scrum, what happens during a Daily Scrum (Stand-up)?

- A) Full sprint review and planning
- B) 15-minute daily meeting where each team member answers 3 questions (done yesterday, doing today, any impediments)
- C) Bug triaging session
- D) Performance reviews with management

**Answer: B**
**Explanation:** Daily Scrum (Daily Stand-up): 15-minute time-boxed meeting for the Development Team. Each member answers: 1) What did I do yesterday that helped the Sprint Goal? 2) What will I do today? 3) Are there any impediments? Not a status meeting for management — it's for the team to synchronize and identify blockers for the Scrum Master to address.

---

**Q24.** What is the "Sprint Retrospective" in Scrum?

- A) Final product demo to stakeholders
- B) Meeting for the team to inspect their process and plan improvements for the next sprint
- C) Review of the product backlog
- D) Status report to management

**Answer: B**
**Explanation:** Sprint Retrospective: Scrum event at the end of each sprint where the team reflects on their process (not the product). Questions: What went well? What didn't? What should we improve? Results in actionable improvement items. Purpose: Continuous process improvement. Separate from Sprint Review (which focuses on the product).

---

**Q25.** What is Kanban in Agile?

- A) A Japanese sprint planning technique
- B) A visual workflow management method using boards and cards to limit work-in-progress
- C) A version of Scrum with longer iterations
- D) A risk management technique

**Answer: B**
**Explanation:** Kanban: Visual workflow method using a Kanban board (columns: To Do, In Progress, Done) and cards representing work items. Key principle: WIP (Work In Progress) limits prevent overloading. No fixed iterations (unlike Scrum sprints). Continuous flow. Originated in Toyota manufacturing. Tools: Trello, Jira. Good for support/maintenance teams.

---

**Q26.** In software testing, what is a "test case"?

- A) A bug report
- B) A documented set of inputs, execution conditions, and expected results to verify a feature
- C) A code module for testing
- D) A production incident case

**Answer: B**
**Explanation:** Test case: Formal document specifying: Test case ID, description, preconditions, test steps (inputs), expected result, actual result, pass/fail status. Used for systematic testing to ensure all requirements are verified. Test suite = collection of test cases. Traceability matrix maps requirements to test cases ensuring coverage.

---

**Q27.** What does "code coverage" measure?

- A) How many lines of code were written
- B) Percentage of source code executed during testing
- C) The quality of the code written
- D) Number of developers who reviewed the code

**Answer: B**
**Explanation:** Code coverage: Percentage of code (lines, branches, functions, statements) executed during test suite. Types: Statement coverage (100% lines executed), Branch coverage (all if-else paths), Condition coverage, Path coverage. High coverage ≠ no bugs; tests can execute code without asserting correct behavior. Target: 80%+ coverage for critical code.

---

**Q28.** Git is:

- A) A project management tool
- B) A distributed version control system for tracking code changes
- C) A deployment automation tool
- D) A testing framework

**Answer: B**
**Explanation:** Git: Distributed version control system (DVCS) — every developer has a full copy of the repository. Commands: `git init`, `git add`, `git commit`, `git push/pull`, `git branch`, `git merge`, `git clone`. Created by Linus Torvalds (2005). GitHub/GitLab/Bitbucket are hosting platforms. Enables collaboration, version history, branching, merging.

---

**Q29.** What does `git commit` do?

- A) Sends changes to remote repository
- B) Saves staged changes to the local repository with a message
- C) Creates a new branch
- D) Merges branches

**Answer: B**
**Explanation:** `git commit -m "message"`: Creates a snapshot of staged changes and saves them to the local repository with a descriptive message. Commits are local until `git push` sends them to remote. `git add` stages changes; `git commit` records them; `git push` shares them. Commit messages should describe WHAT and WHY.

---

**Q30.** What is a "merge conflict" in Git?

- A) Two developers trying to merge branches simultaneously
- B) When two branches have conflicting changes to the same file region, Git cannot auto-merge
- C) A failed network connection during push
- D) Merging incompatible languages

**Answer: B**
**Explanation:** Merge conflict: Occurs when two branches modify the same region of a file differently; Git cannot automatically determine which version to keep. Git marks the conflict with `<<<<<<`, `=======`, `>>>>>>>` markers. Developer must manually resolve by editing the file, then `git add` and `git commit` to complete merge.

---

**Q31.** What is the "Prototype Model" in SDLC?

- A) Building a prototype hardware device first
- B) Creating an early working model of the system to gather feedback before full development
- C) Using a template for software documentation
- D) A model for developing prototype code libraries

**Answer: B**
**Explanation:** Prototype model: Build a quick, incomplete working version of the system → show to users for feedback → refine based on feedback → repeat until requirements are clear → build final system. Advantages: Reduces requirements risk, user involvement. Types: Throwaway (discard after), Evolutionary (prototype becomes product). Good when requirements are unclear.

---

**Q32.** RAD (Rapid Application Development) emphasizes:

- A) Thorough documentation before coding
- B) Rapid delivery through short iterative development cycles and user feedback
- C) Sequential development with rapid testing
- D) Automated deployment for rapid releases

**Answer: B**
**Explanation:** RAD: Fast software development through reuse, prototyping, and incremental delivery. Components: Business Modeling → Data Modeling → Process Modeling → Application Generation → Testing/Turnover. Utilizes: CASE tools, code generators, workshops. Best for: Small-medium projects with tight deadlines and flexible (but available) users. Not suitable for batch processing or technically complex systems.

---

**Q33.** What are the CMMI maturity levels (in order)?

- A) Initial, Managed, Defined, Quantitatively Managed, Optimizing
- B) Beginner, Intermediate, Advanced, Expert, Master
- C) Planning, Development, Testing, Deployment, Maintenance
- D) Initial, Defined, Managed, Optimizing, Repeating

**Answer: A**
**Explanation:** CMMI (Capability Maturity Model Integration) levels: 1-Initial (chaotic, unpredictable), 2-Managed (project management, planned, tracked), 3-Defined (organization-wide standard processes), 4-Quantitatively Managed (statistical control, measurable), 5-Optimizing (continuous improvement, defect prevention). Higher level = more mature software processes.

---

**Q34.** What is "refactoring" in software development?

- A) Rewriting software from scratch
- B) Restructuring existing code without changing external behavior to improve internal quality
- C) Adding new features to existing code
- D) Fixing bugs in deployed software

**Answer: B**
**Explanation:** Refactoring: Improving code structure (readability, maintainability, performance) without changing its external behavior. Examples: Extract method, rename variable, remove duplication, simplify conditional. Done continuously in Agile/TDD. Requires good test coverage to ensure behavior is preserved. Opposite: Technical debt accumulation.

---

**Q35.** What is "technical debt" in software engineering?

- A) Financial debt from buying software licenses
- B) The cost of rework caused by taking shortcuts or not following best practices now
- C) Time debt from missed project deadlines
- D) Hardware debt from using outdated infrastructure

**Answer: B**
**Explanation:** Technical debt: The implied future cost of rework when you take shortcuts now (quick and dirty code). Like financial debt — accumulates interest (becomes harder to fix over time, slows future development). Sources: Rushed deadlines, poor design, lack of tests, no refactoring. Managed by: Dedicated refactoring sprints, code reviews, following best practices.

---

**Q36.** What is the difference between verification and validation in testing?

- A) They are the same process
- B) Verification: Are we building the product right? (internal quality). Validation: Are we building the right product? (meets user needs)
- C) Verification is done by users; Validation by developers
- D) Validation comes before Verification in SDLC

**Answer: B**
**Explanation:** Verification: "Are we building the product right?" — conformance to specifications, design reviews, code reviews, walkthroughs. Process-oriented. Validation: "Are we building the right product?" — does it meet user expectations and real-world needs? Product-oriented. Done through testing with actual users (UAT). V-Model covers both.

---

**Q37.** What is a "sprint backlog"?

- A) Unfinished work from a previous sprint
- B) Subset of Product Backlog items selected for the current sprint plus the plan for delivering them
- C) All unfinished user stories in the project
- D) List of bugs found during the sprint

**Answer: B**
**Explanation:** Sprint Backlog: Created at Sprint Planning. Contains: User stories committed for the current sprint (selected from Product Backlog) + tasks to deliver them. Owned by Development Team. Should not be changed during sprint except by team. Shows progress via burndown chart (remaining work vs time).

---

**Q38.** What is Integration Testing?

- A) Testing individual code units
- B) Testing combined modules to verify they work together correctly
- C) Testing with real end users
- D) Testing across different operating systems

**Answer: B**
**Explanation:** Integration testing: Tests the interaction between modules/components after unit testing. Finds interface defects (data format mismatches, incorrect API calls, communication errors). Approaches: Big bang (integrate all at once), Incremental (top-down with stubs, bottom-up with drivers, sandwich). Sandbox/test environments are used.

---

**Q39.** Which testing approach is used by the developer who writes the code?

- A) Black-box testing
- B) Grey-box testing
- C) White-box (structural) testing
- D) UAT

**Answer: C**
**Explanation:** White-box testing (glass box / structural testing): Tester has full knowledge of internal code structure. Tests: code paths, branches, loops, conditions, function calls. Techniques: Statement coverage, branch coverage, path coverage. Performed by developers. Finds code-level bugs. Grey-box: Partial knowledge (e.g., DB schema known, but not application code).

---

**Q40.** What does a "burndown chart" show in Scrum?

- A) Team member performance over time
- B) Remaining work vs time in a sprint or project
- C) Budget spent vs planned
- D) Number of bugs found during testing

**Answer: B**
**Explanation:** Burndown chart: Visual tool showing remaining work (story points/hours) on Y-axis vs time on X-axis. Ideal line shows linear burn from total story points to zero by sprint end. Actual line shows real progress. If actual is above ideal → behind schedule. Used in Sprint planning and tracking. Burnup chart shows completed work.

---

**Q41.** What is a "user story" in Agile?

- A) Documentation of user behavior during testing
- B) Short, informal description of a feature from the user's perspective: "As a [user], I want [feature] so that [benefit]"
- C) A narrative describing the system's full features
- D) A log of user interactions with the system

**Answer: B**
**Explanation:** User story: Short description of functionality from user's perspective. Format: "As a **[type of user]**, I want **[feature]** so that **[business value/benefit]**." Includes acceptance criteria (definition of done). Example: "As a customer, I want to reset my password so that I can regain access to my account." Agile alternative to heavy requirement documents.

---

**Q42.** What is the difference between Alpha and Beta testing?

- A) Alpha is external; Beta is internal
- B) Alpha is done in-house by internal users in a controlled environment; Beta is done by external real users in the real environment
- C) Alpha tests performance; Beta tests functionality
- D) Alpha is black-box; Beta is white-box

**Answer: B**
**Explanation:** Alpha testing: Performed by internal staff (or selected users) at the developer's site, in a controlled environment. Usually before beta. Beta testing: Performed by actual end users in their real environment (uncontrolled). Released to a subset of real users. Feedback collected and used to fix issues before general release.

---

**Q43.** What is the purpose of a "code review"?

- A) Count lines of code written
- B) Systematic examination of code by peers to find bugs, improve quality, ensure standards compliance
- C) Auto-formatting the code
- D) Reviewing user interface design

**Answer: B**
**Explanation:** Code review: Developer's code is examined by one or more peers before merging. Benefits: Find bugs early (cheapest time to fix), knowledge sharing, consistent coding standards, mentoring junior developers, security vulnerability detection. Formal (inspection, walkthrough) or informal (pair programming, pull request review on GitHub).

---

**Q44.** In the context of software design, what is a "design pattern"?

- A) A UML diagram template
- B) A reusable solution to a commonly occurring problem in software design
- C) A pattern for drawing flowcharts
- D) A coding style guide

**Answer: B**
**Explanation:** Design patterns: Reusable solutions to common design problems, documented in "Gang of Four" (Gamma, Helm, Johnson, Vlissides) book. Categories: Creational (Singleton, Factory, Abstract Factory, Builder), Structural (Adapter, Decorator, Facade, Proxy), Behavioral (Observer, Strategy, Command, Iterator). Not code you copy-paste — conceptual templates.

---

**Q45.** What is the Singleton design pattern?

- A) A class with only one method
- B) A pattern ensuring a class has only one instance and provides a global access point to it
- C) A pattern for single-threaded applications
- D) A pattern where one object creates all others

**Answer: B**
**Explanation:** Singleton: Ensures only ONE instance of a class is created, with a global access point. Use cases: Database connection pool, logger, configuration object. Implementation: Private constructor, static instance, static `getInstance()` method. Concerns: Global state, testing difficulty, multi-threading issues (double-checked locking in Java).

---

**Q46.** What does DFD (Data Flow Diagram) represent?

- A) Database foreign data relationships
- B) Flow of data through a system — processes, data stores, external entities, and data flows
- C) Development file dependencies
- D) Deployment flow for distributed systems

**Answer: B**
**Explanation:** DFD: Graphical representation showing how data flows through a system. Components: Process (circle/bubble) — transforms data; Data store (open-ended rectangle) — stores data; External entity (rectangle) — outside system boundary; Data flow (arrow) — movement of data. Level 0 = context diagram (whole system as one process). Level 1 = detailed.

---

**Q47.** What is Continuous Integration (CI) in DevOps?

- A) Constantly integrating new developers
- B) Automatically building and testing code every time a developer commits changes
- C) Integrating multiple projects into one codebase
- D) Continuously deploying to production

**Answer: B**
**Explanation:** CI (Continuous Integration): Developers frequently merge code to shared repository (multiple times per day). Automated build + test suite runs on each commit. Benefits: Early detection of integration bugs, reduces "integration hell," faster feedback. Tools: Jenkins, GitHub Actions, GitLab CI, Travis CI. CI is the first step; CD (Continuous Deployment) extends to auto-deployment.

---

**Q48.** What is the purpose of a "pull request" (PR) or "merge request" (MR) in Git workflows?

- A) Download the latest code from a repository
- B) Formal request to merge feature branch into main branch, enabling code review before merging
- C) Request to pull new user stories from Product Backlog
- D) A request to pull in external dependencies

**Answer: B**
**Explanation:** Pull Request (GitHub) / Merge Request (GitLab): Developer working on a feature branch requests to merge changes into main/master. Triggers: Code review (teammates review changes, add comments), automated CI tests. After approval, merged. Enables collaborative review workflow, prevents direct commits to main branch.

---

**Q49.** What is the "DRY principle" in software engineering?

- A) Don't Repeat Yourself — avoid code duplication by abstracting repeated logic
- B) Design Requirements Yield — requirements drive design
- C) Dynamic Runtime Yield — let runtime handle optimizations
- D) Data Redundancy Yield — allow controlled data duplication

**Answer: A**
**Explanation:** DRY (Don't Repeat Yourself): Every piece of knowledge/logic should exist in a single place. Duplication means: bug fixed in one place but not others, harder to understand, harder to change. Solutions: Extract functions, use constants, create helper classes, inheritance/composition. Opposite: WET (Write Every Time / Write Everything Twice).

---

**Q50.** What is software "maintenance" in SDLC?

- A) Only fixing bugs after deployment
- B) All activities after deployment: bug fixes, adaptations, enhancements, and preventive improvements
- C) Maintaining development documentation
- D) Maintaining test environments

**Answer: B**
**Explanation:** Software maintenance types: **Corrective** (fix bugs), **Adaptive** (adapt to new OS, hardware, APIs), **Perfective** (add features, improve performance — most common, ~50%), **Preventive** (refactor to prevent future issues). Often the most expensive phase of SDLC — typically 60-70% of total cost over product lifetime.

---

**Q51.** What is the purpose of "load testing"?

- A) Testing application startup speed
- B) Testing system behavior under expected and peak load conditions to assess performance
- C) Testing system under network outages
- D) Testing database loading efficiency

**Answer: B**
**Explanation:** Load testing: Evaluate system behavior under anticipated and peak load. Determines: Maximum operating capacity, response times under load, bottlenecks. Types: Load (normal load), Stress (beyond capacity — find breaking point), Spike (sudden load increase), Soak/Endurance (sustained load over time). Tools: JMeter, Gatling, k6, Locust.

---

**Q52.** What is a software requirement specification (SRS)?

- A) Technical specification for database schema
- B) Document describing all functional and non-functional requirements a software system must fulfill
- C) Specification for server hardware requirements
- D) Developer's coding style guide

**Answer: B**
**Explanation:** SRS (Software Requirements Specification): Formal document (IEEE 830 standard) describing: Introduction (purpose, scope), Overall description (product functions, user characteristics), Specific requirements (functional, non-functional, constraints). Bridge between customer needs and development team. Baseline for testing (verify requirements met) and change management.

---

**Q53.** In Git, what does `git revert` do (vs `git reset`)?

- A) Both are identical — undo the last commit
- B) `git revert` creates a NEW commit undoing changes (safe for shared repos); `git reset` moves branch pointer back (rewrites history)
- C) `git reset` is for remote; `git revert` for local
- D) `git revert` is for files; `git reset` for commits

**Answer: B**
**Explanation:** `git revert <commit>`: Creates a new commit that undoes the specified commit. Preserves commit history — safe for shared/remote repos. `git reset --hard <commit>`: Moves branch pointer back, discarding commits. Dangerous on shared repos (rewrites history). Rule: Never `git reset` commits that have been pushed to a shared repository.

---

**Q54.** What is "pair programming" in Agile?

- A) Two programmers working independently on the same feature
- B) Two developers working together at one workstation: one codes (driver), one reviews and guides (navigator)
- C) Pairing a junior with a senior developer for mentoring only
- D) A code review where two developers review in parallel

**Answer: B**
**Explanation:** Pair programming (XP — eXtreme Programming practice): Two developers, one keyboard/screen. Driver writes code; Navigator thinks strategically, reviews in real-time, catches errors. Roles switch frequently. Benefits: Fewer bugs (four eyes), better design, knowledge transfer, fewer distractions. Cost: Two developers for one task (but quality improvement often justified).

---

**Q55.** What is "test-driven development" (TDD)?

- A) Writing tests after code is complete
- B) Write failing test first, then write minimum code to pass it, then refactor
- C) Using automated testing tools to drive development
- D) Letting testers drive the development priorities

**Answer: B**
**Explanation:** TDD (Kent Beck, XP): Red-Green-Refactor cycle: 1) Write a failing test (Red). 2) Write minimal code to make test pass (Green). 3) Refactor code while tests remain green. Benefits: Forces clear requirements, produces testable code, creates regression suite as side effect, documentation through tests. Used with: JUnit, pytest, Jest.

---

**Q56.** What is the "Definition of Done" (DoD) in Scrum?

- A) Project completion criteria set by management
- B) Shared agreement on the criteria a Product Backlog item must meet to be considered complete
- C) Test cases required to close a bug
- D) Sprint planning checklist

**Answer: B**
**Explanation:** Definition of Done (DoD): Shared understanding of what "complete" means for a user story/increment. May include: Code written, unit tests pass, code reviewed, integration tests pass, documentation updated, deployed to staging. Creates transparency and shared quality standards. Without DoD, "done" means different things to different people.

---

**Q57.** What is "software reusability"?

- A) Reusing the same hardware for new software
- B) Designing software components so they can be used in multiple systems/contexts
- C) Reusing old code by copy-pasting
- D) Using an old software version as a base

**Answer: B**
**Explanation:** Software reusability: Designing components (functions, classes, modules, libraries) that can be used in multiple projects. Benefits: Reduces development time/cost, leverages tested/proven code, improves reliability. Achieved through: Well-designed APIs, design patterns, libraries/frameworks, microservices, open-source. Opposite of reinventing the wheel.

---

**Q58.** What is the purpose of a "walkthrough" in software engineering?

- A) Walking through the software deployment process
- B) Informal peer review where author presents their work to colleagues for discussion and feedback
- C) Walking through all test cases sequentially
- D) A guided tour of a software product for clients

**Answer: B**
**Explanation:** Walkthrough: Informal review process where the author (developer/analyst) presents their work (code, design, requirements, documentation) to peers. Author walks through the material step by step. Attendees ask questions and suggest improvements. Less formal than inspection. Goal: Early defect detection, knowledge sharing, quality improvement.

---

**Q59.** What is the primary goal of software architecture?

- A) Define the UI/UX design
- B) Define the high-level structure of a software system — components, relationships, and how they achieve quality attributes
- C) Write pseudocode for all modules
- D) Plan the project timeline and resources

**Answer: B**
**Explanation:** Software architecture: High-level decisions about system structure — components (subsystems, services, modules), their responsibilities, interfaces, and interactions. Influences quality attributes (performance, security, scalability, maintainability). Patterns: MVC, layered, microservices, event-driven, client-server. Architectural decisions are hard to change later.

---

**Q60.** What does MVC stand for in software architecture?

- A) Multiple View Controller
- B) Model-View-Controller — a design pattern separating application into data (Model), UI (View), and logic (Controller)
- C) Main Version Control
- D) Module Version Checker

**Answer: B**
**Explanation:** MVC separates concerns: **Model** — data, business logic, database interaction. **View** — user interface (HTML, templates). **Controller** — handles user input, coordinates Model and View. Benefits: Separation of concerns, parallel development, easier testing, code reuse. Used in: ASP.NET MVC, Django (MVT variant), Spring MVC, Ruby on Rails.

---
*End of MCQ Set — Software Engineering | 60 Questions*
