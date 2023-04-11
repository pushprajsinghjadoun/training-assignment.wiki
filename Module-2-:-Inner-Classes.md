
# Inner Classes

## Regular Inner Classes

In Java, a regular inner class is a class that is defined inside another class. The inner class has access to all the members of the outer class, including private members. Regular inner classes are typically used when you need to encapsulate some behavior that is closely related to the outer class.

To define a regular inner class, you simply define a class inside another class:

```
class Outer {
    private int x;

    class Inner {
        public void doSomething() {
            x++;
        }
    }
}

```

In this example, the Inner class has access to the private member variable x of the Outer class. You can create an instance of the Inner class like this:


```
Outer outer = new Outer();
Outer.Inner inner = outer.new Inner();

```

## Method-Local Inner Class

A method-local inner class is a class that is defined inside a method. Unlike regular inner classes, method-local inner classes cannot be accessed from outside the method, and they have access only to final local variables and method parameters of the enclosing method.

Method-local inner classes are useful when you need to encapsulate some behavior that is only used inside a method, and you don't want to create a separate class for it.

To define a method-local inner class, you define a class inside a method:

```
class Outer {
    public void doSomething() {
        final int x = 42;

        class Inner {
            public void printX() {
                System.out.println(x);
            }
        }

        Inner inner = new Inner();
        inner.printX();
    }
}

```

In this example, the Inner class is defined inside the doSomething method and has access to the final local variable x. You can create an instance of the Inner class inside the method and use it to perform some behavior that is closely related to the enclosing method.

## Anonymous Inner Class

An anonymous inner class is a type of inner class that does not have a name. Anonymous inner classes are typically used when you need to create a class that implements an interface or extends a class, but you don't want to create a separate class for it.

To define an anonymous inner class, you use the new keyword to create an instance of a class and then define the class inline:

```
interface MyInterface {
    void doSomething();
}

class MyClass {
    public void doStuff() {
        MyInterface anonymous = new MyInterface() {
            public void doSomething() {
                System.out.println("Doing something...");
            }
        };
        anonymous.doSomething();
    }
}

```

In this example, we define an anonymous inner class that implements the MyInterface interface. We create an instance of the anonymous inner class and then call its doSomething method.


## Static Inner Class

A static inner class is a class that is defined inside another class, but it is marked as static. Static inner classes are not tied to any particular instance of the outer class and can be used without creating an instance of the outer class.

To define a static inner class, you simply define a class inside another class and mark it as static:

```
class Outer {
    private static class Inner {
        public void doSomething() {
            System.out.println("Doing something...");
        }
    }

    public static void main(String[] args) {
        Inner inner = new Inner();
        inner.doSomething();
    }
}

```

In this example, we define a static inner class called Inner. We create an instance of the Inner class and call its doSomething method from the main method of the Outer class.

Static inner classes are typically used when you need to group related functionality together, but the functionality is not tied to any particular instance of the outer class. They are also used when you want to create a helper class that is only used by the outer class.

