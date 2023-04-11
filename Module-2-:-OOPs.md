# OOPS

## Encapsulation:
Encapsulation in Java is a process of wrapping code and data together into a single unit, for example, a capsule which is mixed of several medicines.
We can create a fully encapsulated class in Java by making all the data members of the class private. Now we can use setter and getter methods to set and get the data in it.
The Java Bean class is the example of a fully encapsulated class.

```
  class Student {
  int studentId;
  String studentName;
  Student(int id, String name) { // parameterized constructor
    studentId = id;
    studentName = name;
  }
  
//  getters and setters
  String getName(){ // getter for studentName
    return studentName;
  }
  int getId(){ // getter for studentId
      return studentId;
  }
  void setName(String name){ // setter for studentName
        studentName = name;
  }
  void setId(int id){ // setter for studentId
        studentId = id;
    }
}
```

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
   1. Increases code re-usability by allowing objects of different classes to be treated as objects of a common class.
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
