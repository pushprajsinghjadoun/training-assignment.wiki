# Control Flow Statements

## For Loop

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

This will print the numbers from 1 to 5.


## Enhanced For Loop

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

## While Loop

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

## Switch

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

## Do Loop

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



## Continue/Break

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