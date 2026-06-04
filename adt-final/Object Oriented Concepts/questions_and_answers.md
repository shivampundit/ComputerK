# Object Oriented Concepts — Questions & Answers

> **Total questions**: 28

---


## Exceptions

### Q1. 56. Which one of the following is related to Throwable getCause( ) runtime exception subclass defined in java language ?

         **(A)** Attempt to clone an object that does not implement the Cloneable interface
         **(B)** Returns the exception that underlies the current exception. If there is no underlying exception, null is returned
         **(C)** Requested operation not compatible with current thread state
         **(D)** Environment or application is in incorrect state

**>> Correct Answer**: *(Refer official answer key)*

---


## Java Bitwise

### Q2. 57. What is the output of the following java code ?<br>class BitLogic {<br>public static void main(String args[]) {<br>String binary[] = { "0000", "0001", "0010", "0011", "0100", "0101", "0110", "0111", "1000", "1001", "1010", "1011", "1100", "1101", "1110", "1111" };<br>int a = 3, b = 6;<br>int c = a | b;<br>int d = a & b;<br>int e = (~a & b) | (a & ~b);<br>System.out.println("~a&b|a&~b = " + binary[e]);<br>}<br>}

         **(A)** 0111
         **(B)** 0010
         **(C)** Compilation Error
         **(D)** 0101

**>> Correct Answer**: *(Refer official answer key)*

---


## Java Bitwise Logic

### Q3. 127. What is the output of the following java code ? <br>   public class BitwiseDemo { <br>     public static void main(String... args) { <br>       byte b1 = 117; <br>       byte b2 = 95; <br>       byte result = (byte) (b1 ^ b2); <br>       String str = String.format("%8s", Integer.toBinaryString(result & 0xFF)).replace(' ', '0'); <br>       System.out.println("binary result : " + str); <br>     } <br>   }

         **(A)** 00101010
         **(B)** 01110101
         **(C)** 01011111
         **(D)** Compiler error

**>> Correct Answer**: *(Refer official answer key)*

---

### Q4. 157. What is the output of the following java code ? <br>   class BitLogic { public static void main(String args[]) { <br>     String binary[] = { "0000", "0001", "0010", "0011", "0100", "0101", "0110", "0111", <br>     "1000", "1001", "1010", "1011", "1100", "1101", "1110", "1111" }; <br>     int a = 3, b = 6; <br>     int c = a | b; int d = a & b; <br>     int e = (~a & b) | (a & ~b); <br>     System.out.println("~a&b|a&~b = " + binary[e]); } }

         **(A)** 0111
         **(B)** 0010
         **(C)** Compilation Error
         **(D)** 0101

**>> Correct Answer**: *(Refer official answer key)*

---


## Java Inheritance

### Q5. 60 (Booklet 4). Which one of the following is not relevant extendable superclass in java ?

         **(A)** Subclass creators save development time
         **(B)** Superclass code is unchanged but security is compromised
         **(C)** Subclass creators save testing time
         **(D)** The superclass maintains its integrity

**>> Correct Answer**: *(Refer official answer key)*

---


## Java Interfaces

### Q6. 30 (Booklet 4). Which one of the following is related to int compareTo(Object obj) in java ?

         **(A)** It compares the numerical value of the invoking object with that of f. Returns 0 if equal.
         **(B)** It returns true if the invoking Float object is equivalent to FloatObj.
         **(C)** It returns the value of the invoking object as a byte
         **(D)** It operates identically to compareTo(Float) if obj is of class Float. Otherwise, throws a ClassCastException

**>> Correct Answer**: *(Refer official answer key)*

---


## Java Loops

### Q7. 59. What is the output of the following java code ?<br>class NoBody {<br>public static void main(String args[]) {<br>int i = 100, j = 200;<br>while(++i < --j);<br>System.out.println("point is " + i);<br>} }

         **(A)** 102
         **(B)** 198
         **(C)** 150
         **(D)** Compiler error

**>> Correct Answer**: *(Refer official answer key)*

---


## Java Polymorphism

### Q8. 28 (Booklet 4). Which one of the following methods is another way that Java implements the “one interface, multiple methods” aspect of polymorphism ?

         **(A)** Run-time polymorphism method
         **(B)** Overridden method
         **(C)** Inheritance method
         **(D)** Overloading method

**>> Correct Answer**: *(Refer official answer key)*

---

### Q9. 55 (Booklet 4). Which one of the following methods is used to support polymorphism in java ?

         **(A)** Call by value
         **(B)** Call by reference
         **(C)** Overloading
         **(D)** Inheritance

**>> Correct Answer**: *(Refer official answer key)*

---


## Java Programming

### Q10. 27. What is the output of the following java code ?<br>public class BitwiseDemo {<br>public static void main(String... args) {<br>byte b1 = 117;<br>byte b2 = 95;<br>byte result = (byte) (b1 ^ b2);<br>String str = String.format("%8s", Integer.toBinaryString(result & 0xFF)).replace(' ', '0');<br>System.out.println("binary result: " + str);<br>}<br>}

         **(A)** 00101010
         **(B)** 01110101
         **(C)** 01011111
         **(D)** Compiler error

**>> Correct Answer**: *(Refer official answer key)*

---

### Q11. 52. What is the output of the following java code ?<br>// Demonstrate block scope.<br>class Scope {<br>public static void main(String args[]) {<br>int x=10;<br>if(x == 10) {<br>int y = 20;<br>System.out.println("x and y: " + x + " " + y);<br>x = y * 2;<br>}<br>y = 100;<br>System.out.println("x is " + x);<br>} }

         **(A)** 40
         **(B)** 11
         **(C)** 30
         **(D)** Compile time error

**>> Correct Answer**: *(Refer official answer key)*

---

### Q12. 53. What is the output of the following java code ?<br>class TwoDAgain {<br>public static void main(String args[]) {<br>int twoD[][] = new int[3][];<br>twoD[0] = new int[1];<br>twoD[1] = new int[2];<br>twoD[2] = new int[3];<br>int i, j, k = 0;<br>for(i = 0; i < 3; i++)<br>for(j = 0; j < i + 1; j++) {<br>k++;<br>}<br>for(i = 0; i < 3; i++) {<br>for(j = 0; j < i + 1; j++)<br>System.out.println();<br>} } }

         **(A)** 1 2
         **(B)** 3 4 5
         **(C)** Compile time error
         **(D)** Syntax error

**>> Correct Answer**: *(Refer official answer key)*

---

### Q13. 54. What is the output of the following java code ?<br>class ForEach3 {<br>public static void main(String args[]) {<br>int sum = 0;<br>int nums[][] = new int[3][5];<br>for(int i = 0; i < 3; i++)<br>for(int j = 0; j < 5; j++)<br>nums[i][j] = (i + 1) * (j + 1);<br>for(int x[] : nums) {<br>for(int y : x) {<br>sum += y;<br>}<br>}<br>System.out.println("Summation: " + sum);<br>} }

         **(A)** 90
         **(B)** 75
         **(C)** 15
         **(D)** Compilation Error

**>> Correct Answer**: *(Refer official answer key)*

---


## Java Runnable Interface

### Q14. 129. What is the output of the following java code ? <br>   Class X implements Runnable <br>   { public void run() { <br>     for (int i=1; i<10; i++) <br>     { system.out.println("\t ThreadX : " + i); } <br>     system.out.println("End of Thread X"); <br>   } } <br>   Class Runnabletest <br>   { public static void main(String args[]) <br>     { <br>       Thread threadX = new Thread(% runnable); <br>       threadX.start(); <br>       system.out.println("End of main Thread"); <br>   } }

         **(A)** ThreadX : 8
         **(B)** ThreadX : 9
         **(C)** ThreadX : 10
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## Java Threads

### Q15. 29. What is the output of the following java code ?<br>Class X implements Runnable<br>{ public void run() {<br>for (int i=1; i<10; i++)<br>{ system.out.println ("\t ThreadX :" +i);<br>}<br>system.out.println (" End of Thread X");<br>} }<br>Class Runnabletest<br>{ public static void main(String args[])<br>{<br>Thread threadX = new Thread (r); threadX.start();<br>system.out.println (" End of main Thread");<br>} }

         **(A)** ThreadX : 8
         **(B)** ThreadX : 9
         **(C)** ThreadX : 10
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## Java While Loop

### Q16. 159. What is the output of the following java code ? <br>   class NoBody { public static void main(String args[]) { <br>     int i = 100, j = 200; while(++i < --j) ; <br>     System.out.println("point is " + i); } }

         **(A)** 102
         **(B)** 198
         **(C)** 150
         **(D)** Compiler error

**>> Correct Answer**: *(Refer official answer key)*

---


## JavaScript Invocation Patterns

### Q17. 51 (Booklet 4). Consider the following JavaScript code: <br> javascript <br> var Quo = function (string) { this.status = string; }; <br> Quo.prototype.get_status = function () { return this.status; }; <br> var myQuo = new Quo("confused"); <br> document.writeln(myQuo.get_status()); <br> <br> Which of the patterns is followed in the above code ?

         **(A)** Method Invocation Pattern
         **(B)** Function Invocation Pattern
         **(C)** Constructor Invocation Pattern
         **(D)** Apply Invocation Pattern

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP Backtrace Inspection

### Q18. 22 (Booklet 4). What is the output of the following PHP code ? <br> php <br> function print_parsed_backtrace() { <br> $backtrace = debug_backtrace(); <br> for ($i = 1, $j = 0; $i < $j; $i++) { <br> $frame = $backtrace[$i]; <br> if (isset($frame['class'])) { <br> $function = $frame['class'] . $function . '()'; <br> } else { <br> $function = $frame['function']; <br> } <br> print $function . '()'; <br> if ($i != ($j - 1)) { <br> print ','; <br> } <br> } <br> } <br>

         **(A)** woo woo woo!
         **(B)** Compilation error
         **(C)** 1
         **(D)** Exception handling

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP Classes

### Q19. 25 (Booklet 4). What is the output of the following PHP code ? <br> php <br> <?php <br> $object = new User; <br> print_r($object); echo "<br>"; <br> $object->name = "Joe"; <br> $object->password = "mypass"; <br> print_r($object); echo "<br>"; <br> $object->save_user(); <br> class User { <br> public $name, $password; <br> function save_user() { <br> echo "Save User code goes here"; <br> } <br> } <br> ?> <br>

         **(A)** Joe
         **(B)** Mypass
         **(C)** Compilation error
         **(D)** 0

**>> Correct Answer**: *(Refer official answer key)*

---

### Q20. 25. What is the output of the following PHP code ?<br><?php<br>$object = new User;<br>print_r($object); echo "<br>";<br>$object->name = "Joe";<br>$object->password = "mypass";<br>print_r($object); echo "<br>";<br>$object->save_user();<br>class User<br>{<br>public $name, $password;<br>function save_user()<br>{<br>echo "Save User code goes here";<br>}}<br>?>

         **(A)** Joe
         **(B)** Mypass
         **(C)** Compilation error
         **(D)** 0

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP Constants

### Q21. 44 (Booklet 4). What is the output of the following PHP code ? <br> php <br> define('pi', 10); <br> class Circle { <br> const pi = 3.14159; <br> protected $radius; <br> public function __construct($radius) { $this->radius = $radius; } <br> public function circumference() { return 2 * pi * $this->radius; } <br> } <br> $c = new Circle(1); <br> print $c->circumference(); <br>

         **(A)** 10
         **(B)** 20
         **(C)** 3.14159
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP Inheritance

### Q22. 26 (Booklet 4). What is the output of the following PHP code ? <br> php <br> <?php <br> $object = new Tiger(); <br> echo "Tigers have..<br>"; <br> echo "Fur: " . $object->fur . "<br>"; <br> echo "Stripes: " . $object->stripes; <br> class Wildcat { <br> public $fur; <br> function __construct() { <br> $this->fur = "TRUE"; <br> } <br> } <br> class Tiger extends Wildcat { <br> public $stripes; <br> function __construct() { <br> parent::__construct(); <br> $this->stripes = "TRUE"; <br> } <br> } <br> ?> <br>

         **(A)** Tigers have.. Fur: TRUE Stripes: TRUE
         **(B)** Tigers have..
         **(C)** 0
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---

### Q23. 26. What is the output of the following PHP code ?<br><?php<br>$object = new Tiger();<br>echo "Tigers have..<br>";<br>echo "Fur: " . $object->fur . "<br>";echo "Stripes: " . $object->stripes;<br><br>class Wildcat<br>{public $fur;<br>function __construct()<br>{$this->fur = "TRUE";}}<br>class Tiger extends Wildcat<br>{public $stripes;<br>function __construct()<br>{parent::__construct();<br>$this->stripes = "TRUE";}}<br>?>

         **(A)** Tigers have.. Fur: TRUE Stripes: TRUE
         **(B)** Tigers have..
         **(C)** 0
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP Programming

### Q24. 43. What is the output of the following PHP code ?<br><?php<br>$temp = new Test();<br>echo "Test A: " . Test::$static_property . "<br>";<br>echo "Test B: " . $temp->get_sp() . "<br>";<br>echo "Test C: " . $temp->static_property . "<br>";<br>class Test<br>{ static $static_property = "I'm static";<br>function get_sp()<br>{ return self::$static_property; }<br>}<br>?>

         **(A)** I'm static
         **(B)** static_property
         **(C)** 0
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---

### Q25. 44. What is the output of the following PHP code ?<br>define('pi', 10);<br>class Circle {<br>const pi = 3.14159;<br>protected $radius;<br>public function __construct($radius) {<br>$this->radius = $radius;}<br>public function circumference() {<br>return 2 * pi * $this->radius;<br>}}<br>$c = new circle(1);<br>print $c->circumference();

         **(A)** 10
         **(B)** 20
         **(C)** 3.14159
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP Static Properties

### Q26. 43 (Booklet 4). What is the output of the following PHP code ? <br> php <br> <?php <br> $temp = new Test(); <br> echo "Test A: " . Test::$static_property . "<br>"; <br> echo "Test B: " . $temp->get_sp() . "<br>"; <br> echo "Test C: " . $temp->static_property . "<br>"; <br> class Test { <br> static $static_property = "I'm static"; <br> function get_sp(){} <br> } <br> ?> <br>

         **(A)** I'm static
         **(B)** static_property
         **(C)** 0
         **(D)** Compilation error

**>> Correct Answer**: *(Refer official answer key)*

---


## PHP Visibility

### Q27. 42 (Booklet 4). Which one of the following is the default visibility for properties and methods in PHP 5 ?

         **(A)** Private
         **(B)** Protected
         **(C)** Public
         **(D)** Prohibited

**>> Correct Answer**: *(Refer official answer key)*

---


## Throwable getCause Method

### Q28. 156. Which one of the following is related to Throwable getCause() runtime exception subclass defined in java language ?

         **(A)** Attempt to clone an object that does not implement the Cloneable interface
         **(B)** Returns the exception that underlies the current exception. If there is no underlying exception, null is returned
         **(C)** Requested operation not compatible with current thread state
         **(D)** Environment or application is in incorrect state

**>> Correct Answer**: *(Refer official answer key)*

---
