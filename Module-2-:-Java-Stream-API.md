# Java Stream API

## Lambda Expressions

Lambda expressions are a new feature introduced in Java 8. They are used to represent anonymous functions, which can be passed as arguments to methods or stored in variables. A lambda expression consists of a list of parameters, an arrow token, and a body. The body can be a single expression or a block of statements.

Lambda expressions make it easier to write concise and expressive code, especially when working with functional interfaces.

Lambda Expressions were added in Java 8.

A lambda expression is a short block of code which takes in parameters and returns a value. Lambda expressions are similar to methods, but they do not need a name and they can be implemented right in the body of a method.

```
(parameter1, parameter2) -> expression
```

Expressions are limited. They have to immediately return a value, and they cannot contain variables, assignments or statements such as if or for. In order to do more complex operations, a code block can be used with curly braces. If the lambda expression needs to return a value, then the code block should have a return statement.

```

(parameter1, parameter2) -> { code block }

```

Use a lambda expression in the ArrayList's forEach() method to print every item in the list:


```
import java.util.ArrayList;

public class Main {
  public static void main(String[] args) {
    ArrayList<Integer> numbers = new ArrayList<Integer>();
    numbers.add(5);
    numbers.add(9);
    numbers.add(8);
    numbers.add(1);
    numbers.forEach( (n) -> { System.out.println(n); } );
  }
}
```

## Functional Interfaces

A functional interface is an interface that has exactly one abstract method. Functional interfaces are used to represent functions as objects, and are the foundation of lambda expressions.

Java 8 includes several built-in functional interfaces, such as Predicate, Function, and Consumer.

Functional Interface is also known as Single Abstract Method Interfaces or SAM Interfaces. It is a new feature in Java, which helps to achieve functional programming approach.


```
    @FunctionalInterface  
    interface sayable{  
        void say(String msg);  
    }  
    public class FunctionalInterfaceExample implements sayable{  
        public void say(String msg){  
            System.out.println(msg);  
        }  
        public static void main(String[] args) {  
            FunctionalInterfaceExample fie = new FunctionalInterfaceExample();  
            fie.say("Hello there");  
        }  
    }  

```


## Supplier/Consumer and Predicate/BiPredicate

Supplier and Consumer are functional interfaces that are used to represent functions that take no arguments and return a value, and functions that take an argument and return no value, respectively.

Predicate and BiPredicate are functional interfaces that are used to represent functions that take an argument and return a boolean value, and functions that take two arguments and return a boolean value, respectively.

For example, the Predicate interface has a single abstract method test(T t), which takes an argument of type T and returns a boolean value. Here is an example of using Predicate:


```
Predicate<String> isShort = s -> s.length() < 5;
boolean result = isShort.test("Hello"); // result is false

```

In this example, isShort is a Predicate that checks if a String is less than 5 characters long.

BiPredicate works similarly, but with two arguments:

```
BiPredicate<String, Integer> isLongEnough = (s, len) -> s.length() >= len;
boolean result = isLongEnough.test("Hello", 3); // result is true

```

In this example, isLongEnough is a BiPredicate that checks if a String is at least as long as a given length.

* Conclusion 

Lambda expressions and functional interfaces are powerful features of Java that make it easier to write expressive and concise code. The Supplier, Consumer, Predicate, and BiPredicate interfaces are just a few examples of the many built-in functional interfaces in Java. By using these interfaces, you can write more flexible and reusable code that takes advantage of the power of functional programming.

## Function and BiFunction

Function and BiFunction are functional interfaces that represent functions that take an argument and return a value. Function takes a single argument, while BiFunction takes two arguments.

For example, here is an implementation of Function that takes a String and returns its length:

```
Function<String, Integer> stringLength = str -> str.length();

```

And here is an implementation of BiFunction that takes two Strings and concatenates them:

```
BiFunction<String, String, String> concat = (str1, str2) -> str1 + str2;

```

## UnaryOperator and BinaryOperator

UnaryOperator and BinaryOperator are special cases of Function and BiFunction, respectively. They represent functions that take a single argument and return a value of the same type. UnaryOperator takes a single argument, while BinaryOperator takes two arguments.

For example, here is an implementation of UnaryOperator that takes an Integer and doubles it:

```
UnaryOperator<Integer> doubleNum = num -> num * 2;

```

And here is an implementation of BinaryOperator that takes two Integers and adds them:

```
BinaryOperator<Integer> addNums = (num1, num2) -> num1 + num2;

```

## Using Java Streams with Collections

Java Streams provide a powerful way to work with collections. A Stream is a sequence of elements that can be processed in parallel or in a pipeline of operations.

Here is an example of using a Stream to filter and collect elements from a List:

```
List<String> words = Arrays.asList("apple", "banana", "cat", "dog", "elephant");

List<String> result = words.stream()
    .filter(word -> word.length() > 3)
    .collect(Collectors.toList());

System.out.println(result); // prints [apple, banana, elephant]

```

In this example, the words List is converted to a Stream using the stream() method. The filter() method is used to select only the elements that have a length greater than 3. Finally, the collect() method is used to convert the filtered Stream back to a List.

Java Streams also provide many other operations, such as map(), flatMap(), reduce(), and distinct(). By using these operations in combination, you can perform complex data transformations on collections with ease.


* Conclusion

In conclusion, Function, BiFunction, UnaryOperator, and BinaryOperator are useful functional interfaces that represent functions that take one or two arguments and return a value. Java Streams provide a powerful way to work with collections by allowing you to process elements in parallel or in a pipeline of operations. By using these features in combination, you can write more expressive and concise code that takes advantage of the power of functional programming.

