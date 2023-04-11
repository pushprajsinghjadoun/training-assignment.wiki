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

```
 public Rectangle(int width, int height) {
        this.width = width;
        this.height = height;
    }
```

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

```
public class MyClass {
    public int myPublicVariable = 10;
    protected int myProtectedVariable = 20;
    private int myPrivateVariable = 5;

    public void myPublicMethod() {
        System.out.println("This is a public method.");
    }
}

```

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

```
int[] numbers = new int[5];

numbers[0] = 1;
numbers[1] = 2;
numbers[2] = 3;
numbers[3] = 4;
numbers[4] = 5;

for (int i = 0; i < numbers.length; i++) {
    System.out.println(numbers[i]);
}


```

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
