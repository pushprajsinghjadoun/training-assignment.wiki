# Java Fundamentals:
## Declarations and Access Controls:

<p>In Java, creating a variable is also referred to as declaring a variable. To create a variable in Java, you must specify its type and name. This blog will talk about how declaration in Java works and the steps to create (declare) a variable and its different types such as Local variables, Instance variables. We will also learn constructors, Java access modifiers.<p>

### Source File Declaration:

<p>A Java file can have only one public class. If one source file contains a public class, the Java filename should be the public class name. Also, a Java source file can only have one package statement and unlimited import statements. The package statement (if any) must be the primary (non-comment) line during a source file and the import statements (if any) must come after the package and before the category declaration. </p>

### Identifiers Declaration:

Identifiers in Java can begin with a letter, an underscore, or a currency character. Other types of naming are not allowed. They can be of any length. Only in the case of JavaBeans methods, they must be named using CamelCase, and counting on the method’s purpose, must start with set, get, is, add, or remove. In Java, we have variables, methods, classes, packages, and interfaces as identifiers.

### Conclusion

1. A java Program can contain any number of classes.
2. If there is a public class then the name of the program or source file and name of the class same
3. File name is used in compile time ...class name is used in run time...


## Declare Classes

Following is the syntax to declare a class.

```
class className {
   //Body of the class
}
```
You can declare a class by writing the name of the next to the class keyword, followed by the flower braces. Within these, you need to define the body (contents) of the class i.e. fields and methods.

To make the class accessible to all (classes) you need to make it public.

```
public class MyClass {
   //contents of the class (fields and methods)
}
```

## Declare Interfaces

An interface in Java is a blueprint of a class. It has static constants and abstract methods.

The interface in Java is a mechanism to achieve abstraction. There can be only abstract methods in the Java interface, not method body. It is used to achieve abstraction and multiple inheritance in Java.

In other words, you can say that interfaces can have abstract methods and variables. It cannot have a method body.

Java Interface also represents the IS-A relationship.

It cannot be instantiated just like the abstract class.

Since Java 8, we can have default and static methods in an interface.

Since Java 9, we can have private methods in an interface.

### Why use Java interface

There are mainly three reasons to use interface. They are given below.

    1.It is used to achieve abstraction.
    2.By interface, we can support the functionality of multiple inheritance.
    3.It can be used to achieve loose coupling.

### How to declare an interface
An interface is declared by using the interface keyword. It provides total abstraction; means all the methods in an interface are declared with the empty body, and all the fields are public, static and final by default. A class that implements an interface must implement all the methods declared in the interface.

```
    interface <interface_name>{  
          
        // declare constant fields  
        // declare methods that abstract   
        // by default.  
    }  
```
## Declare Class Members

* Class members are the fields and method declared inside the class.
* A class can have any or unlimited number of methods defined inside it.

```
public class Bicycle {
        
    private int cadence;
    private int gear;
    private int speed;

    public int getCadence() {
        return cadence;
    }
        
    public void setCadence(int newValue) {
        cadence = newValue;
    }
}
```

## Constructors, Deconstructors

Java constructors or constructors in Java is a terminology used to construct something in our programs. A constructor in Java is a special method that is used to initialize objects. The constructor is called when an object of a class is created. It can be used to set initial values for object attributes. 

```
import java.io.*;

class Pushpraj {

        // Constructor 
	Pushpraj() 
        { super(); // here we can set initial value for object attributes  }


	public static void main(String[] args)
	{
		Pushpraj p = new Pushpraj();
	}
}

```

### No-argument constructor

A constructor that has no parameter is known as the No-argument or Zero argument constructor. If we don’t define a constructor in a class, then the compiler creates a constructor(with no arguments) for the class. And if we write a constructor with arguments or no arguments then the compiler does not create a default constructor. 

### Parameterized Constructor

A constructor that has parameters is known as parameterized constructor. If we want to initialize fields of the class with our own values, then use a parameterized constructor.

### Default Constructor

A constructor that has no parameters is known as default the constructor. A default constructor is invisible. And if we write a constructor with arguments or no arguments then the compiler does not create a default constructor. It is taken out. It is being overloaded and called a parameterized constructor. The default constructor changed into the parameterized constructor. But Parameterized constructor can’t change the default constructor.

## Destructor:

It is a special method that automatically gets called when an object is no longer used. When an object completes its life-cycle the garbage collector deletes that object and deallocates or releases the memory occupied by the object.It is also known as finalizers that are non-deterministic.The allocation and deallocation of objects handled by the garbage collector. The invocation of finalizers is not guaranteed because it invokes implicitly.


### Advantages:

   * It releases the resources occupied by the object.
   * No explicit call is required, it is automatically invoked at the end of the program execution.
   * It does not accept any parameter and cannot be overloaded.


## Access Modifiers (Public, Private, Protected)

There are two types of modifiers in Java: access modifiers and non-access modifiers.

The access modifiers in Java specifies the accessibility or scope of a field, method, constructor, or class. We can change the access level of fields, constructors, methods, and class by applying the access modifier on it. 

There are four types of Java access modifiers:

1. **Private**: The access level of a private modifier is only within the class. It cannot be accessed from outside the class.
2. **Default**: The access level of a default modifier is only within the package. It cannot be accessed from outside the package. If you do not specify any access level, it will be the default.
3. **Protected**: The access level of a protected modifier is within the package and outside the package through child class. If you do not make the child class, it cannot be accessed from outside the package.

## Initialization Blocks

There are two initialization blocks

* Instance initialization blocks 
* Static initialization blocks

### Instance initialization blocks

* An instance initializer block declared in a class is executed when an instance of the class is created
* Return keyword cannot be used in Initialization block
* Instance initializers are permitted to refer to the current object via the keyword this and to use the keyword super



### Static initialization blocks

* a static initialization declared in a class is executed when the class is initialized
* Static initializers may be used to initialize the class variables of the class
* return keyword cannot be used in static initialization block
* this or super can not be used in static block

![image](https://user-images.githubusercontent.com/58342922/222062765-a7c7aff5-6862-4327-89fb-88bb0285bcb2.png)


## Arrays

Normally, an array is a collection of similar type of elements which has contiguous memory location.

Java array is an object which contains elements of a similar data type. Additionally, The elements of an array are stored in a contiguous memory location. It is a data structure where we store similar elements. We can store only a fixed set of elements in a Java array.

Array in Java is index-based, the first element of the array is stored at the 0th index, 2nd element is stored on 1st index and so on.

Unlike C/C++, we can get the length of the array using the length member. In C/C++, we need to use the sizeof operator.

In Java, array is an object of a dynamically generated class. Java array inherits the Object class, and implements the Serializable as well as Cloneable interfaces. We can store primitive values or objects in an array in Java. Like C/C++, we can also create single dimentional or multidimentional arrays in Java.


### Advantages

   * Code Optimization: It makes the code optimized, we can retrieve or sort the data efficiently.
   * Random access: We can get any data located at an index position.

### Disadvantages

*  Size Limit: We can store only the fixed size of elements in the array. It doesn't grow its size at runtime. To solve this problem, collection framework is used in Java which grows automatically.



## Enums 

The Enum in Java is a data type which contains a fixed set of constants.The Java enum constants are static and final implicitly.Enums are used to create our own data type like classes. The enum data type (also known as Enumerated Data Type) is used to define an enum in Java. Unlike C/C++, enum in Java is more powerful. Here, we can define an enum either inside the class or outside the class.

   * Enum improves type safety
   * Enum can be easily used in switch
   * Enum can be traversed
   * Enum can have fields, constructors and methods
   * Enum may implement many interfaces but cannot extend any class because it internally extends Enum class Syntax:

![image](https://user-images.githubusercontent.com/58342922/222067715-0a919a14-59b4-4775-8c46-e3fed59b22f9.png)


## Naming Conventions

Java naming convention is a rule to follow as you decide what to name your identifiers such as class, package, variable, constant, method, etc.

But, it is not forced to follow. So, it is known as convention not rule. These conventions are suggested by several Java communities such as Sun Microsystems and Netscape.

All the classes, interfaces, packages, methods and fields of Java programming language are given according to the Java naming convention. If you fail to follow these conventions, it may generate confusion or erroneous code.

* Advantage of Naming Conventions in Java
By using standard Java naming conventions, you make your code easier to read for yourself and other programmers. Readability of Java program is very important. It indicates that less time is spent to figure out what the code does.

Java follows camel-case syntax for naming the class, interface, method, and variable.

If the name is combined with two words, the second word will start with uppercase letter always such as actionPerformed(), firstName, ActionEvent, ActionListener, etc.


# OOPS

## Encapsulation:
Encapsulation in Java is a process of wrapping code and data together into a single unit, for example, a capsule which is mixed of several medicines.
We can create a fully encapsulated class in Java by making all the data members of the class private. Now we can use setter and getter methods to set and get the data in it.
The Java Bean class is the example of a fully encapsulated class.

* Advantage 

By providing only a setter or getter method, you can make the class read-only or write-only. In other words, you can skip the getter or setter methods.  It provides you the control over the data. Suppose you want to set the value of id which should be greater than 100 only, you can write the logic inside the setter method. You can write the logic not to store the negative numbers in the setter methods.  It is a way to achieve data hiding in Java because other class will not be able to access the data through the private data members.  The encapsulate class is easy to test. So, it is better for unit testing.  The standard IDE's are providing the facility to generate the getters and setters. So, it is easy and fast to create an encapsulated class in Java.

## Inheritance

Inheritance in Java is a mechanism in which one object acquires all the properties and behaviors of a parent object. It is an important part of OOPs (Object Oriented programming system).

The idea behind inheritance in Java is that you can create new classes that are built upon existing classes. When you inherit from an existing class, you can reuse methods and fields of the parent class. Moreover, you can add new methods and fields in your current class also.

Inheritance represents the IS-A relationship which is also known as a parent-child relationship.

* Why use inheritance in java
    1. For Method Overriding (so runtime polymorphism can be achieved).
    2. For Code Reusability. 

* Terms used in Inheritance

   1. **Class**: A class is a group of objects which have common properties. It is a template or blueprint from which objects are created.
   2. **Sub Class/Child Class**: Subclass is a class which inherits the other class. It is also called a derived class, extended class, or child class.
   3. **Super Class/Parent Class**: Superclass is the class from where a subclass inherits the features. It is also called a base class or a parent class.
   4. **Reusability**: As the name specifies, reusability is a mechanism which facilitates you to reuse the fields and methods of the existing class when you create a new class. You can use the same fields and methods already defined in the previous class.

* Syntax 
```
    class Subclass-name extends Superclass-name  
    {  
       //methods and fields  
    }  
```

```
    class Employee{  
     float salary=40000;  
    }  
    class Programmer extends Employee{  
     int bonus=10000;  
     public static void main(String args[]){  
       Programmer p=new Programmer();  
       System.out.println("Programmer salary is:"+p.salary);  
       System.out.println("Bonus of Programmer is:"+p.bonus);  
    }  
    }  
```

* Types of Inheritance

![](https://static.javatpoint.com/images/core/typesofinheritance.jpg)
![](https://static.javatpoint.com/images/core/multiple.jpg)


## Polymorphism:

The word polymorphism means having many forms. In simple words, we can define polymorphism as the ability of a message to be displayed in more than one form. 

In Java polymorphism is mainly divided into two types: 

    * Compile-time Polymorphism
    * Runtime Polymorphism

* Type 1: Compile-time polymorphism
It is also known as static polymorphism. This type of polymorphism is achieved by function overloading or operator overloading. 

**Method Overloading:** When there are multiple functions with the same name but different parameters then these functions are said to be overloaded. Functions can be overloaded by changes in the number of arguments or/and a change in the type of arguments.


* Type 2: Runtime polymorphism
It is also known as Dynamic Method Dispatch. It is a process in which a function call to the overridden method is resolved at Runtime. This type of polymorphism is achieved by Method Overriding. Method overriding, on the other hand, occurs when a derived class has a definition for one of the member functions of the base class. That base function is said to be overridden.

* Sub-type of Run-time Polymorphism:

**Virtual functions:** It allows an object of a derived class to behave as if it were an object of the base class. The derived class can override the virtual function of the base class to provide its own implementation. The function call is resolved at runtime, depending on the actual type of the object.

![](https://media.geeksforgeeks.org/wp-content/uploads/20230127192347/Types-of-poymorphism.png)


* **Advantages of Polymorphism in Java:**
   1. Increases code reusability by allowing objects of different classes to be treated as objects of a common class.
   2. Improves readability and maintainability of code by reducing the amount of code that needs to be written and maintained.
   3. Supports dynamic binding, enabling the correct method to be called at runtime, based on the actual class of the object.
   4. Enables objects to be treated as a single type, making it easier to write generic code that can handle objects of different types.

* **Disadvantages of Polymorphism in Java:**
   1. Can make it more difficult to understand the behavior of an object, especially if the code is complex.
   2. May lead to performance issues, as polymorphic behavior may require additional computations at runtime.

### Overloading

If a class has multiple methods having same name but different in parameters, it is known as Method Overloading.  If we have to perform only one operation, having same name of the methods increases the readability of the program.  Suppose you have to perform addition of the given numbers but there can be any number of arguments, if you write the method such as a(int,int) for two parameters, and b(int,int,int) for three parameters then it may be difficult for you as well as other programmers to understand the behavior of the method because its name differs.  So, we perform method overloading to figure out the program quickly.

```
    class Adder{  
    static int add(int a, int b){return a+b;}  
    static double add(double a, double b){return a+b;}  
    }  
    class TestOverloading2{  
    public static void main(String[] args){  
    System.out.println(Adder.add(11,11));  
    System.out.println(Adder.add(12.3,12.6));  
    }}  
```

### Overriding 

In any object-oriented programming language, Overriding is a feature that allows a subclass or child class to provide a specific implementation of a method that is already provided by one of its super-classes or parent classes. When a method in a subclass has the same name, same parameters or signature, and same return type(or sub-type) as a method in its super-class, then the method in the subclass is said to override the method in the super-class.  overriding in java  Method overriding is one of the way by which java achieve Run Time Polymorphism.The version of a method that is executed will be determined by the object that is used to invoke it. If an object of a parent class is used to invoke the method, then the version in the parent class will be executed, but if an object of the subclass is used to invoke the method, then the version in the child class will be executed. In other words, it is the type of the object being referred to (not the type of the reference variable) that determines which version of an overridden method will be executed.

```
// A Simple Java program to demonstrate
// method overriding in java

// Base Class
class Parent {
	void show()
	{
		System.out.println("Parent's show()");
	}
}

// Inherited class
class Child extends Parent {
	// This method overrides show() of Parent
	@Override
	void show()
	{
		System.out.println("Child's show()");
	}
}

// Driver class
class Main {
	public static void main(String[] args)
	{
		// If a Parent type reference refers
		// to a Parent object, then Parent's
		// show is called
		Parent obj1 = new Parent();
		obj1.show();

		// If a Parent type reference refers
		// to a Child object Child's show()
		// is called. This is called RUN TIME
		// POLYMORPHISM.
		Parent obj2 = new Child();
		obj2.show();
	}
}

```

## Operators

### Instanceof Operator

The instanceof operator in Java is used to check if an object belongs to a specific class or its subclass. It returns a boolean value true if the object is an instance of the specified class, or its subclass; otherwise, it returns false.

The general syntax for the instanceof operator is:

```
object instanceof class

```

Here, object is the object to be checked and class is the class name or type.

For example, suppose we have a class Person and a subclass Employee:

```
class Person {
  // class implementation
}

class Employee extends Person {
  // class implementation
}

```

Now, let's create an instance of the Employee class and check if it is an instance of Person:

```
Employee emp = new Employee();
if (emp instanceof Person) {
  System.out.println("Employee is an instance of Person");
}

```

Instanceof Operator

The instanceof operator in Java is used to check if an object belongs to a specific class or its subclass. It returns a boolean value true if the object is an instance of the specified class, or its subclass; otherwise, it returns false.

The general syntax for the instanceof operator is:

java

object instanceof class

Here, object is the object to be checked and class is the class name or type.

For example, suppose we have a class Person and a subclass Employee:

java

class Person {
  // class implementation
}

class Employee extends Person {
  // class implementation
}

Now, let's create an instance of the Employee class and check if it is an instance of Person:

java

Employee emp = new Employee();
if (emp instanceof Person) {
  System.out.println("Employee is an instance of Person");
}

This will print "Employee is an instance of Person" because Employee is a subclass of Person.

### Conditional Operators

In Java, the conditional operators are `&&` (logical AND), `||` (logical OR), and `?:` (ternary operator).

* Logical AND (`&&`)
The logical AND operator (`&&`) returns true if both operands are true; otherwise, it returns false. The general syntax for the logical AND operator is:
```
operand1 && operand2

```

For example:

```
int a = 5;
int b = 10;
if (a > 0 && b < 15) {
  System.out.println("Both conditions are true");
}

```

This will print "Both conditions are true" because both a > 0 and b < 15 are true.

* Logical OR (`||`)

The logical OR operator (`||`) returns true if at least one operand is true; otherwise, it returns false. The general syntax for the logical OR operator is:
```
operand1 || operand2

```

For example:

```
int a = 5;
int b = 10;
if (a < 0 || b > 15) {
  System.out.println("At least one condition is true");
}

```
This will print "At least one condition is true" because `b > 15` is true.

* Ternary Operator (`?:`)

The ternary operator (?:) is a shorthand way of writing an if-else statement. The general syntax for the ternary operator is:

```
condition ? value1 : value2

```

If condition is true, value1 is returned; otherwise, value2 is returned.

For example:

```
int a = 5;
int b = 10;
int max = (a > b) ? a : b;
System.out.println("Maximum value is " + max);

```
This will print "Maximum value is 10" because b is greater than a.


### Logical Operators

In Java, the logical operators are ! (logical NOT), && (logical AND), and || (logical OR).

* Logical NOT (!)
The logical NOT operator (!) negates the value of its operand. If the operand is true, the operator returns false; otherwise, it returns true.

For example:

```
boolean flag = true;
if (!flag) {
  System.out.println("Flag is false");
} else {
  System.out.println("Flag is true");
}

```
This will print "Flag is true" because !flag is false.

* Logical AND (&&)

The logical AND operator (&&) returns true if both operands are true; otherwise, it returns false. The general syntax for the logical AND operator is:
```
operand1 && operand2

```
for example

```
int a = 5;
int b = 10;
if (a > 0 && b < 15) {
  System.out.println("Both conditions are true");
}

```
This will print "Both conditions are true" because both a > 0 and b < 15 are true.


* Logical OR (||)

The logical OR operator (||) returns true if at least one operand is true; otherwise, it returns false. The general syntax for the logical OR operator is:

```
operand1 || operand2

```

For example:

```
int a = 5;
int b = 10;
if (a < 0 || b > 15) {
  System.out.println("At least one condition is true");
}

```

This will print "At least one condition is true" because b > 15 is true.

### Arithmetic Operators

In Java, the arithmetic operators are `+` (addition), `-` (subtraction), `*` (multiplication), `/` (division), and `%` (modulus).

* Addition (+)

The addition operator (+) adds two values together. The general syntax for the addition operator is:
```
operand1 + operand2

```

for example

```
int a = 5;
int b = 10;
int sum = a + b;
System.out.println("Sum is " + sum);

```

This will print "Sum is 15" because a + b is 15.

* Subtraction (-)

The subtraction operator (-) subtracts one value from another. The general syntax for the subtraction operator is:

```
operand1 - operand2
```

for example

```
int a = 5;
int b = 10;
int diff = b - a;
System.out.println("Difference is " + diff);

```

This will print "Difference is 5" because b - a is 5.


* Multiplication (*)

The multiplication operator (*) multiplies two values together. The general syntax for the multiplication operator is:

```
operand1 * operand2
```
for example 

```
int a = 5;
int b = 10;
int product = a * b;
System.out.println("Product is " + product);

```

This will print "Product is 50" because a * b is 50.


* Division (/)

The division operator (/) divides one value by another. The general syntax for the division operator is:

```
operand1 / operand2

```

for example 

```
int a = 10;
int b = 5;
int quotient = a / b;
System.out.println("Quotient is " + quotient);

```

this will print the "Quotient is 2"

* Modulus (%)

The modulus operator (%) find the remainder of number. The general syntax for the modules operator is:

```
operand1 % operand2

```

for example 

```
int a = 10;
int b = 5;
int remainder = a % b;
System.out.println("Modules is " + remainder);

```

this will print the "Modules is 0"



## Control Flow Statements

### For Loop

A for loop is a control flow statement in Java that allows you to execute a block of code repeatedly. The general syntax of a for loop is:


```
for (initialization; condition; update) {
  // Code to be executed
}

```

The initialization statement is executed only once before the loop starts. The condition statement is evaluated before each iteration of the loop. If the condition is true, the loop body is executed; otherwise, the loop terminates. The update statement is executed after each iteration of the loop.

For example:

```
for (int i = 1; i <= 5; i++) {
  System.out.println("The value of i is " + i);
}

```

For Loop

A for loop is a control flow statement in Java that allows you to execute a block of code repeatedly. The general syntax of a for loop is:

java

for (initialization; condition; update) {
  // Code to be executed
}

The initialization statement is executed only once before the loop starts. The condition statement is evaluated before each iteration of the loop. If the condition is true, the loop body is executed; otherwise, the loop terminates. The update statement is executed after each iteration of the loop.

For example:

```
for (int i = 1; i <= 5; i++) {
  System.out.println("The value of i is " + i);
}
```

This will print the numbers from 1 to 5.


### Enhanced For Loop

The enhanced for loop, also known as the for-each loop, is a variant of the for loop that is designed to iterate over arrays and other collections. The general syntax of an enhanced for loop is:

```
for (type variable : array) {
  // Code to be executed
}

```

for example 

```
int[] numbers = {1, 2, 3, 4, 5};
for (int number : numbers) {
  System.out.println("The value of number is " + number);
}

```

This will print the numbers from 1 to 5.

### While Loop

A while loop is a control flow statement in Java that allows you to execute a block of code repeatedly as long as a condition is true. The general syntax of a while loop is:


```
while (condition) {
  // Code to be executed
}

```

for example

```
int i = 1;
while (i <= 5) {
  System.out.println("The value of i is " + i);
  i++;
}

```

This will print the numbers from 1 to 5.

### Switch

The switch statement is a control flow statement in Java that allows you to select one of several code blocks to execute based on the value of an expression. The general syntax of a switch statement is:

```
switch (expression) {
  case value1:
    // Code to be executed if expression == value1
    break;
  case value2:
    // Code to be executed if expression == value2
    break;
  // More cases
  default:
    // Code to be executed if none of the cases match
    break;
}

```

for example 

```
int day = 3;
switch (day) {
  case 1:
    System.out.println("Monday");
    break;
  case 2:
    System.out.println("Tuesday");
    break;
  // More cases
  default:
    System.out.println("Invalid day");
    break;
}

```

This will print "Invalid day" because the value of day is 3 and there is no case for 3.

### Do Loop

A do-while loop is a control flow statement in Java that allows you to execute a block of code repeatedly as long as a condition is true. The difference between a do-while loop and a while loop is that a do-while loop executes the code block at least once, even if the condition is false. The general syntax of a do-while loop is:


```
do {
  // Code to be executed
} while (condition);

```

for example 

```
int i = 6;
do {
  System.out.println("The value of i is " + i);
  i++;
} while (i <= 5);

```

this will print " The value of i is 6"



### Continue/Break

The break and continue statements are control flow statements in Java that allow you to alter the normal flow of execution of loops and switch statements.

* Break

The break statement is used to terminate the execution of a loop or switch statement prematurely. When a break statement is encountered, the control jumps to the statement immediately following the loop or switch statement. The syntax of a break statement is:

```
break;
```

for example 

```
for (int i = 1; i <= 5; i++) {
  if (i == 3) {
    break;
  }
  System.out.println("The value of i is " + i);
}

```
This will print the numbers 1 and 2 because the loop terminates when i equals 3.



* Continue
The continue statement is used to skip the rest of the loop body for the current iteration and move on to the next iteration. The syntax of a continue statement is:

```
continue;

```
for example

```
for (int i = 1; i <= 5; i++) {
  if (i == 3) {
    continue;
  }
  System.out.println("The value of i is " + i);
}

```

This will print the numbers 1, 2, 4, and 5 because the loop skips the iteration when i equals 3.


### Labelled/Unlabelled Statements

In Java, you can label a block of code using an identifier followed by a colon. This allows you to refer to the block of code later in a break or continue statement.


* Unlabelled Statements

An unlabelled statement is a regular statement that is not associated with a label. For example:

```
for (int i = 1; i <= 5; i++) {
  System.out.println("The value of i is " + i);
}

```

* Labelled Statements

A labelled statement is a statement that is associated with a label. For example:

```
outer:
for (int i = 1; i <= 5; i++) {
  inner:
  for (int j = 1; j <= 5; j++) {
    if (i * j == 12) {
      break outer;
    }
    System.out.println(i + " * " + j + " = " + (i*j));
  }
}

```

In this example, the outer and inner labels are associated with the outer and inner loops, respectively. The break outer statement terminates both loops when the product of i and j is 12.

## Exceptions

### Using Try-Catch and Try-with-Resource

In Java, exceptions are used to handle runtime errors that may occur during program execution. Two common ways to handle exceptions are using the try-catch statement and the try-with-resources statement.

* Try-Catch

The try-catch statement is used to catch exceptions that may occur in a block of code. The try block contains the code that may throw an exception, and the catch block contains the code that handles the exception. The syntax of a try-catch statement is:

```
try {
    // code that may throw an exception
} catch (Exception e) {
    // code that handles the exception
}

```

for example 

```
try {
    int x = 10 / 0; // division by zero
} catch (ArithmeticException e) {
    System.out.println("Division by zero not allowed.");
}

```

This will catch the ArithmeticException that is thrown when dividing by zero.
Try-with-Resource

The try-with-resources statement is used to automatically close resources that are used in a try block. The resources must implement the AutoCloseable interface, which includes classes like Scanner, FileWriter, and InputStream. The syntax of a try-with-resources statement is:



```
try (Resource1 r1 = new Resource1(); Resource2 r2 = new Resource2();) {
    // code that uses resources
} catch (Exception e) {
    // code that handles the exception
}

```

for example 

```
try (Scanner sc = new Scanner(new File("data.txt"))) {
    while (sc.hasNextLine()) {
        String line = sc.nextLine();
        System.out.println(line);
    }
} catch (FileNotFoundException e) {
    System.out.println("File not found.");
}

```

This will automatically close the Scanner resource when the try block is exited.



### Finally

The finally block is used to execute code that should always be executed, whether an exception is thrown or not. The finally block is optional, but when used, it is placed after the catch block. The syntax of a try-catch-finally statement is:

```
try {
    // code that may throw an exception
} catch (Exception e) {
    // code that handles the exception
} finally {
    // code that should always be executed
}

```


for example 

```
try {
    int x = 10 / 0; // division by zero
} catch (ArithmeticException e) {
    System.out.println("Division by zero not allowed.");
} finally {
    System.out.println("Program execution complete.");
}

```

This will print "Division by zero not allowed." and "Program execution complete." when the try block is exited.


### Exception Hierarchy

In Java, exceptions are organized into a hierarchy of classes. At the top of the hierarchy is the Throwable class, which has two subclasses: Error and Exception. Error objects represent abnormal situations that are usually not recoverable, while Exception objects represent errors that can be caught and handled. The Exception class has many subclasses, including IOException, RuntimeException, and SQLException.


### Creating a Custom Exception

In Java, you can create your own exception classes by extending the Exception or RuntimeException class. This is useful when you want to throw an exception that is specific to your application.

To create a custom exception class, you need to define a class that extends Exception or RuntimeException and provide a constructor that takes a message as a parameter. You can also provide additional constructors to initialize other fields or to chain exceptions.

For example, let's say we want to create a custom exception called NegativeNumberException that is thrown when a negative number is passed as a parameter. Here's how we can create the custom exception class:

```
public class NegativeNumberException extends Exception {

    public NegativeNumberException() {
        super("Number cannot be negative.");
    }

    public NegativeNumberException(String message) {
        super(message);
    }

    public NegativeNumberException(String message, Throwable cause) {
        super(message, cause);
    }
}


```

In this example, we extend the Exception class to create our custom exception class. We provide three constructors that call the corresponding constructors of the superclass. The first constructor provides a default message that is used when a negative number is detected, and the other constructors allow the user to provide a custom message or to chain another exception.

To use this custom exception in our code, we simply need to throw it when a negative number is detected. For example:


```
public static int square(int num) throws NegativeNumberException {
    if (num < 0) {
        throw new NegativeNumberException();
    }
    return num * num;
}

```

In this example, the square method throws the NegativeNumberException when a negative number is detected. We can catch this exception using a try-catch statement and handle it appropriately.


## Strings

### String, StringBuilder and StringBuffer.

In Java, strings are objects of the String class that represent a sequence of characters. The String class is immutable, meaning once a String object is created, its value cannot be changed. This can be a problem in certain situations where you need to modify a string frequently.

To address this issue, Java provides two mutable classes that can be used to manipulate strings: StringBuilder and StringBuffer. Both of these classes have similar methods for appending, inserting, and deleting characters in a string.

The main difference between StringBuilder and StringBuffer is that StringBuilder is not thread-safe, while StringBuffer is. This means that StringBuffer is slower than StringBuilder in single-threaded environments, but can be used safely in multi-threaded environments.



### String Manipulation

In Java, strings are objects of the String class that represent a sequence of characters. The String class provides several methods for manipulating strings, such as:

    length(): returns the length of the string.
    charAt(int index): returns the character at the specified index.
    substring(int beginIndex, int endIndex): returns a new string that is a substring of the original string.
    indexOf(String str): returns the index of the first occurrence of the specified substring.
    toLowerCase(): returns a new string with all the characters in lowercase.
    toUpperCase(): returns a new string with all the characters in uppercase.
    trim(): returns a new string with leading and trailing white space removed.

There are many more methods available in the String class that can be used for manipulating strings.


### String and Memory

As mentioned earlier, strings are immutable in Java, meaning that once a String object is created, its value cannot be changed. This has implications for memory usage in Java.

When you create a String object, it is stored in the heap memory. When you perform operations on the string, such as concatenation, a new String object is created in memory. This can lead to a lot of unnecessary object creation and can cause performance issues.

To avoid these performance issues, you can use StringBuilder or StringBuffer to manipulate strings. These classes are mutable and can be used to modify strings without creating new objects in memory. Additionally, if you need to concatenate a lot of strings, it is recommended to use StringBuilder instead of the + operator, which creates a lot of temporary String objects in memory.



## Dates

### Working with Dates and TimeZones

In Java, working with dates and timezones can be done using the `java.util.Date` and `java.util.Calendar` classes. These classes allow you to perform various operations on dates, such as getting the current date and time, adding or subtracting days, and formatting dates.

You can also work with timezones using the `java.util.TimeZone` class. This class allows you to set the timezone for a date object, and also provides various methods for getting information about timezones.

### Date Parsing and Conversion

When working with dates in Java, it is common to need to parse a date string into a Date object or format a Date object into a string. This can be done using the SimpleDateFormat class.

To parse a date string into a Date object, you can create a SimpleDateFormat object with the pattern that matches the format of the date string, and then call the parse() method on the SimpleDateFormat object.

To format a Date object into a string, you can create a SimpleDateFormat object with the desired format pattern, and then call the format() method on the SimpleDateFormat object.

In addition to formatting and parsing dates, you can also convert dates to different formats or timezones using the DateFormat and TimeZone classes.

Overall, working with dates and timezones in Java can be done using a combination of the java.util.Date, java.util.Calendar, java.util.TimeZone, and SimpleDateFormat classes. These classes provide a powerful set of tools for working with dates in Java.


## Wrapper Classes

### Using Wrapper Classes

In Java, wrapper classes are used to represent primitive data types as objects. The wrapper classes for each primitive data type are as follows:

    * **Boolean** for boolean
    * **Byte** for byte
    * **Short** for short
    * **Integer** for int
    * **Long **for long
    * **Float** for float
    * **Double** for double
    * **Character** for char

Wrapper classes provide a number of useful methods for working with primitive data types. For example, the Integer class provides methods for converting between **int** and **String ** values.


### Creating Wrapper Objects

You can create a wrapper object using the constructor of the corresponding wrapper class. For example, to create an Integer object, you can use the following code:

```
Integer myInt = new Integer(10);

```

You can also create wrapper objects using static factory methods provided by the wrapper classes. For example, to create an Integer object using a String value, you can use the valueOf() method:

```
Integer myInt = Integer.valueOf("10");

```


### Autoboxing

Autoboxing is the automatic conversion of primitive data types to their corresponding wrapper classes. For example, you can assign an int value to an Integer variable without explicitly creating an Integer object:

```
int myInt = 10;
Integer myInteger = myInt;

```

This code is equivalent to the following:

```
int myInt = 10;
Integer myInteger = Integer.valueOf(myInt);

```


### Wrapper Objects Conversion

Wrapper objects can be converted to other data types using the methods provided by the wrapper classes. For example, you can convert an Integer object to an int value using the intValue() method:

```
Integer myInteger = Integer.valueOf("10");
int myInt = myInteger.intValue();

```






