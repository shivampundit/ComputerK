# Operating Systems — Questions & Answers

> **Total questions**: 56

---


## Architecture (MVC)

### Q1. Drawback of web forms model that MVC helped to address?

         **(A)** Web forms were more secure
         **(B)** Web forms hid details of HTTP requests/responses
         **(C)** Web forms were less scalable
         **(D)** Web forms required knowledge of HTTP protocol

**>> Correct Answer**: *(Refer official answer key)*

---


## C Programming (Call by Reference)

### Q2. Which one of the following statements is not relevant to the call by references in C?

         **(A)** The addresses of the variables are passed by the calling function to the called function
         **(B)** The values of the variables are passed by the calling function to the called function
         **(C)** Since arguments are not copied into the new variables, it provides greater time and space efficiency
         **(D)** If inadvertent changes are caused to variables... original values would have been overwritten

**>> Correct Answer**: *(Refer official answer key)*

---


## C Programming (Passing Arrays)

### Q3. Which one of the following statements is correct regarding the rules to pass an array to a function?

         **(A)** The actual arguments must be addresses of variables that are local to the calling function
         **(B)** The formal arguments in the function header must be prefixed by the indirection operator
[CORRECT] **(C)** The function prototype must show that the arguments are a pointer
         **(D)** The formal parameter must be an array type; the size of the array does not need to be specified

**>> Correct Answer**: **(C) The function prototype must show that the arguments are a pointer**

**Explanation**: TLS is the modern successor to SSL (SSL 3.0 → TLS 1.0 → TLS 1.3). However, the industry still casually uses 'SSL' to refer to TLS-based secure connections (e.g., 'SSL certificates'). SSL 2.0 and 3.0 are deprecated; TLS 1.2 and 1.3 are current standards.

---


## Consistency Checking

### Q4. 3. Which of the following logging algorithms have been applied successfully to the problem of consistency checking ?

         **(A)** File-based transaction-oriented file systems
[CORRECT] **(B)** Log-based transaction-oriented file systems
         **(C)** Snapshot file systems
         **(D)** File allocation systems

**>> Correct Answer**: **(B) Log-based transaction-oriented file systems**

**Explanation**: Log-based transaction-oriented file systems use write-ahead logging (WAL) to maintain consistency. Before any data is written, the change is logged. If a crash occurs, the log is replayed to restore consistency. This is the foundation of ACID transaction management in databases.

---


## HTTP/1.1 (TRACE)

### Q5. Statements regarding TRACE Method: Return resource specified, Pass body of request, Return copy of request message?

         **(A)** 1 only
         **(B)** 2 only
         **(C)** 3 only
         **(D)** 1, 2 and 3

**>> Correct Answer**: *(Refer official answer key)*

---


## Java (Array Initialization)

### Q6. Output of class TwoDAgain using twoD[0] = new int[1], etc., and k++ loop?

         **(A)** 1 2
         **(B)** 3 4 5
         **(C)** Compile time error
         **(D)** Syntax error

**>> Correct Answer**: *(Refer official answer key)*

---


## Java (Array Logic)

### Q7. Output of class ForEach3 with sum += y in nested loop for int nums[3][5]?

         **(A)** 90
         **(B)** 75
         **(C)** 15
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## Java (Bitwise)

### Q8. Output of BitwiseDemo class using result = (byte) (b1 ^ b2) for 117 and 95?

         **(A)** 101010
         **(B)** 1110101
         **(C)** 1011111
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## Java (Bitwise/Logic)

### Q9. Output of class BitLogic using binary[] = {"0000", ...} and d = a & b?

         **(A)** 111
         **(B)** 10
         **(C)** Compilation error
         **(D)** 101

**>> Correct Answer**: *(Refer official answer key)*

---


## Java (Block Scope)

### Q10. Output of class Scope with x=10, if(x==10){ int y=20; ... } y=100;?

         **(A)** 40
         **(B)** 11
         **(C)** 30
         **(D)** Compile time error

**>> Correct Answer**: *(Refer official answer key)*

---


## Java (Exceptions)

### Q11. Related to Throwable getCause() runtime exception subclass?

         **(A)** Clone object without interface
         **(B)** Returns exception underlying current
         **(C)** Requested operation not compatible
         **(D)** Environment or application incorrect

**>> Correct Answer**: *(Refer official answer key)*

---


## Java (Inheritance)

### Q12. Which is not a relevant extendable superclass in java?

         **(A)** Subclass creators save development time
         **(B)** Code/bytecode unchanged maintaining security
         **(C)** Superclass code already tested/reliable
         **(D)** Security/integrity maintained when not creating new subclass

**>> Correct Answer**: *(Refer official answer key)*

---


## Java (Loops)

### Q13. Output of class NoBody with while(++i < --j); for i=100, j=200?

         **(A)** 102
         **(B)** 198
         **(C)** 150
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## Java (Object Methods)

### Q14. Which is related to int compareTo(Object obj) in java?

         **(A)** Compares numerical value
         **(B)** Returns true if equivalent to FloatObj
         **(C)** Returns value as byte
         **(D)** Operates identically to compareTo(Float)

**>> Correct Answer**: *(Refer official answer key)*

---


## Java (Polymorphism Support)

### Q15. Method used to support polymorphism in java?

         **(A)** Call by value
         **(B)** Call by reference
         **(C)** Overloading
         **(D)** Inheritance

**>> Correct Answer**: *(Refer official answer key)*

---


## Java (Threads)

### Q16. Output of Class X implements Runnable with loop i=1 to <10?

         **(A)** ThreadX : 8
         **(B)** ThreadX : 9
         **(C)** ThreadX : 10
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## Java Virtual Machine

### Q17. 58 (Booklet 4). Which one of the following data structures is used to store the code during the execution of the programs on JVM by the operating system in java ?

         **(A)** Stack
         **(B)** Queue
         **(C)** Linked list
         **(D)** Tree

**>> Correct Answer**: *(Refer official answer key)*

---


## JavaScript (Global Variables)

### Q18. Output of LocalScope.js involving j=6 global and window.alert(j)?

         **(A)** 7
         **(B)** 6
         **(C)** 8
         **(D)** 13

**>> Correct Answer**: *(Refer official answer key)*

---


## JavaScript (Object Prototypes)

### Q19. Pattern followed in code Quo.prototype.get_status = function() { return this.status; }?

         **(A)** Method Invocation
         **(B)** Function Invocation
         **(C)** Constructor Invocation
         **(D)** Apply Invocation

**>> Correct Answer**: *(Refer official answer key)*

---


## JavaScript (Objects)

### Q20. Output of objArgs involving param1.data = "changed" and param2 = param1?

         **(A)** param1 changed param2 changed
         **(B)** param1 changed
         **(C)** o1 is changed o2 is original
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## JavaScript (Web Browser)

### Q21. Output of HomeController Index() involving total += decimalValue?

         **(A)** $100.95
         **(B)** $404.95
         **(C)** $250.95
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## Non-preemptive Scheduling

### Q22. 4 (GAT-DCIO). Which one of the following statements is related to non-preemptive scheduling ?

         **(A)** It allows a process to be interrupted in the midst of its execution, taking the CPU away and allocating it to another process
         **(B)** It ensures that a process relinquishes control of the CPU only when it finishes with its current CPU burst
         **(C)** The system clock is updated at every clock interrupt. If interrupts were disabled particularly for a long period of time, it is possible the system clock could easily lose the correct time
         **(D)** If clock interrupts were disabled, the scheduler could not accurately assign time quantums. This effect can be minimized by disabling clock interrupts for only very short periods

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP (Backtrace)

### Q23. Output of PHP code using debug_backtrace() and loop for ($i = 1, $j = 0; $i < $j; $i++)?

         **(A)** woo woo woo!
         **(B)** Compilation error
         **(C)** 1
         **(D)** Exception handling

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP (Classes)

### Q24. Output of code involving class User, save_user(), and print_r($object)?

         **(A)** Joe
         **(B)** Mypass
         **(C)** Compilation error
         **(D)** 0

**>> Correct Answer**: *(Refer official answer key)*

---

### Q25. Output of define('pi', 10) and class Circle with const pi = 3.14159?

         **(A)** 10
         **(B)** 20
         **(C)** 3.14159
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP (Control Structures)

### Q26. Output of: $j = 10; while ($j > -10) { $j--; if ($j == 0) continue; echo (10 . "<br>"); }

         **(A)** -10
         **(B)** 10
         **(C)** 0
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP (Database Engines)

### Q27. Correct statement about using PHP with different SQL databases?

         **(A)** Code must be identical
         **(B)** Code remains same, SQL syntax may vary
         **(C)** PDO does not support different engines
         **(D)** PHP cannot be used with multiple engines

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP (Default Visibility)

### Q28. Default visibility for properties and methods in PHP 5?

         **(A)** Private
         **(B)** Protected
         **(C)** Public
         **(D)** Prohibited

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP (Inheritance)

### Q29. Output of Class Wildcat (fur)andClassTigerextendsWildcat(stripes)?

         **(A)** Tigers have.. Fur: TRUE Stripes: TRUE
         **(B)** Tigers have..
         **(C)** 0
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP (Numeric Checks)

### Q30. Output of foreach involving is_numeric() and gettype() for array [5, '5', '05', 12.3, ...]?

         **(A)** Yes
         **(B)** No
         **(C)** 5
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP (Static Properties)

### Q31. Output of class Test involving static $static_property = "I'm static"?

         **(A)** I'm static
         **(B)** static_property
         **(C)** 0
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP (Superglobals)

### Q32. Variable used for items uploaded via HTTP POST method?

         **(A)** $_REQUEST
         **(B)** $_COOKIE
         **(C)** $GLOBALS
         **(D)** $_FILES

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP (Validation)

### Q33. Output of function is_valid_credit_card($s) involving strrev and preg_replace?

         **(A)** Credit card
         **(B)** Drac tiderc
         **(C)** Compilation error
         **(D)** Syntax error

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP (Web Methods)

### Q34. Output of code checking S_SERVER["REQUEST_METHOD"] == 'PUT' and explode('/', ...)?

         **(A)** HTTP/1.1 204 No Content
         **(B)** 0
         **(C)** 1
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## Polymorphism

### Q35. Way Java implements "one interface, multiple methods" aspect?

         **(A)** Run-time polymorphism
         **(B)** Overridden method
         **(C)** Inheritance method
         **(D)** Overloading method

**>> Correct Answer**: *(Refer official answer key)*

---


## Protection Structures

### Q36. 5 (GAT-DCIO). Consider a computing environment where a unique number is associated with each process and each object in the system. Suppose that we allow a process with number n to access an object with number m only if n > m. What type of protection structure do we have ?

         **(A)** Reference structure
         **(B)** Hierarchical structure
         **(C)** Parallel structure
         **(D)** Vertical structure

**>> Correct Answer**: *(Refer official answer key)*

---


## RAID Mirroring

### Q37. 2 (GAT-DCIO). Which one of the following techniques is used to avoid the high rate of data loss in structuring RAID ?

[CORRECT] **(A)** Mirroring
         **(B)** Boot strapping
         **(C)** Mapping data
         **(D)** Burping data

**>> Correct Answer**: **(A) Mirroring**

**Explanation**: RAID uses disk mirroring (RAID-1) to duplicate data across drives, eliminating single points of failure. Bootstrapping is OS startup, mapping data is addressing, and burping is not a real technique.

---


## TLB Hit Ratio

### Q38. 1 (GAT-DCIO). The percentage of times that the page number of interest is found in the translation look-aside buffer (TLB), is called

         **(A)** Hit ratio
         **(B)** Page ratio
         **(C)** Fault ratio
         **(D)** Access time ratio

**>> Correct Answer**: *(Refer official answer key)*

---


## Task Maintenance

### Q39. 35 (GAT-DCIO). Which one of the following data structures is widely used in operating systems for task maintenance ?

         **(A)** Stack
[CORRECT] **(B)** Queue
         **(C)** Circular linked list
         **(D)** Tree

**>> Correct Answer**: **(B) Queue**

**Explanation**: Operating systems use queues (ready queue, I/O wait queue) to maintain tasks awaiting CPU time or I/O. FCFS, SJF, and priority scheduling are all queue-based. Queues follow FIFO order matching the 'waiting to run' semantics of OS process scheduling.

---


## Web Forms (HTTP Methods)

### Q40. Method used to send information from browser form back to web server?

         **(A)** URI
         **(B)** URL
         **(C)** POST
         **(D)** CONNECT

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Frameworks (ASP.NET)

### Q41. JSON "profiles" code output on web browser?

         **(A)** Production
         **(B)** Development
         **(C)** Production and Development
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Frameworks (Model Binding)

### Q42. Main feature of model binding in ASP.NET?

         **(A)** Incoming data parsed into domain model types
         **(B)** Dealing with individual values sent by browser
         **(C)** GuestResponse manually populated
         **(D)** Dealing with XML requests

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Frameworks (Razor Pages)

### Q43. Statements regarding request form data use, handler methods for HTTP requests, and idempotency?

         **(A)** 1 and 2 only
         **(B)** 2 and 3 only
         **(C)** 1 and 3 only
         **(D)** 1, 2 and 3

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Infrastructure

### Q44. Process that occurs when new HTTP request arrives in ASP.NET core?

         **(A)** Platform sends response immediately
         **(B)** Platform creates object, passes through middleware
         **(C)** Platform directly sends response back
         **(D)** Platform processes in isolation

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Infrastructure (Server Feature)

### Q45. Which statement is not relevant to server feature regarding TCP calls and virtual host maps?

         **(A)** Server calls on TCP software
         **(B)** Virtual host software maps URI
         **(C)** Host determines MIME type
         **(D)** URL completed automatically by browser

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Infrastructure (Servlets)

### Q46. HttpServletResponse Method used to cause HTTP 307 response?

         **(A)** encodeRedirectURL
         **(B)** sendRedirect
         **(C)** sendError
         **(D)** setStatus

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Optimization (CDN)

### Q47. Problem caused by mixing asynchronous script loading with CDN fallback?

         **(A)** Speeds up process but skips execution
         **(B)** Leads to fallback test performed before retrieval
         **(C)** Leads to automatic retry
         **(D)** Causes script execution to be ignored

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Programming (ASP.NET)

### Q48. Output of HTML code with Layout = null and meta name="viewport"?

         **(A)** Hello World!!!!
         **(B)** RsvpForm
         **(C)** Hello World
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Routing (ASP.NET)

### Q49. Method used in ASP.NET to create section of pipeline for specific URLs?

         **(A)** Reduce method
         **(B)** Map method
         **(C)** Predicate method
         **(D)** Pipeline method

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Routing (Middleware)

### Q50. Preference when selecting routes in middleware scoring system?

         **(A)** Segment variables without constraints
         **(B)** Segment variables with constraints
         **(C)** Most general route
         **(D)** Literal segments

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Security (Cookies)

### Q51. ASP.NET core objects used for working with cookies in middleware?

         **(A)** IHttpContext and HttpRequest
         **(B)** HttpRequest and HttpResponse
         **(C)** ICookieService and IHttpCookieManager
         **(D)** HttpRequest and IRequestHandler

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Services (Dependency Injection)

### Q52. Statement relevant to GetServiceOrCreateInstance<T>?

         **(A)** Creates new instance resolving dependencies
         **(B)** Returns service or creates new instance
         **(C)** Resolves dependencies of existing instance
         **(D)** Creates instance resolving dependencies via services

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Standards (HTML/JS)

### Q53. Output of HTML code with JSHelloWorld title and JS source?

         **(A)** Hello world
         **(B)** JSHelloWorld
         **(C)** Hello World!
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Standards (Swashbuckle)

### Q54. Which specification does Swashbuckle package implement in ASP.NET core?

         **(A)** HTTP/2
         **(B)** OpenAPI
         **(C)** WebSocket
         **(D)** SOAP

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Standards (XHTML)

### Q55. Method used to abstract syntax for each flavor of XHTML 1.0?

         **(A)** XML document type definition
         **(B)** Hypertext Mark-up Language
         **(C)** Cascading Style Sheets
         **(D)** Data definition language

**>> Correct Answer**: *(Refer official answer key)*

---


## XML Processing (DOM/SAX)

### Q56. Difference between DOM and SAX approaches to XML?

         **(A)** DOM reads/processes as it reads
         **(B)** DOM processes by creating tree representation
         **(C)** SAX creates tree representation before processing
         **(D)** Both DOM and SAX approaches read/process in same way

**>> Correct Answer**: *(Refer official answer key)*

---
