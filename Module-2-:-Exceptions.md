# Exceptions

## Using Try-Catch and Try-with-Resource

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



## Finally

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


## Exception Hierarchy

In Java, exceptions are organized into a hierarchy of classes. At the top of the hierarchy is the Throwable class, which has two subclasses: Error and Exception. Error objects represent abnormal situations that are usually not recoverable, while Exception objects represent errors that can be caught and handled. The Exception class has many subclasses, including IOException, RuntimeException, and SQLException.


## Creating a Custom Exception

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
