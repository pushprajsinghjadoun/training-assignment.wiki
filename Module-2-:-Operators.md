
# Operators

## Instanceof Operator

The instanceof operator in Java is used to check if an object belongs to a specific class or its subclass. It returns a boolean value true if the object is an instance of the specified class, or its subclass; otherwise, it returns false.

The general syntax for the instanceof operator is:

java

object instanceof class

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

This will print "Employee is an instance of Person" because Employee is a subclass of Person.

## Conditional Operators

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


## Logical Operators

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

## Arithmetic Operators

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
