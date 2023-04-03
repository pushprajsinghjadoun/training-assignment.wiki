# Functional Programming in JavaScript 

## Functional Programming

Functional programming is a programming paradigm that emphasizes the use of pure functions, avoiding shared state, mutable data, and side-effects. JavaScript, being a multi-paradigm language, allows developers to apply functional programming concepts to write better code.

In this markdown file, we will explore some of the key concepts of functional programming in JavaScript.


## Pure Functions

A pure function is a function that always returns the same output for the same input and does not have any side effects. In other words, pure functions have no external dependencies and do not modify any data outside of their scope.

```
function add(a, b) {
  return a + b;
}
```

The above function is a pure function as it takes two arguments and returns the sum of those arguments without modifying any external data.

```
let counter = 0;
function increment() {
  counter++;
  return counter;
}
```

The above function is not a pure function as it modifies an external variable (counter) and has side effects.


## Immutability

In functional programming, data is treated as immutable, meaning it cannot be changed once it is created. To create a new version of the data, a new object is created rather than modifying the existing object.

```
const array1 = [1, 2, 3];
const array2 = array1.concat(4);

console.log(array1); // [1, 2, 3]
console.log(array2); // [1, 2, 3, 4]
```

In the above example, we create a new array (array2) by concatenating a new element to array1, instead of modifying array1 directly.


## Higher-Order Functions

A higher-order function is a function that takes one or more functions as arguments or returns a function as its result. Higher-order functions are used to compose functions and enable function reuse.

```
function map(fn, array) {
  const result = [];
  for (let i = 0; i < array.length; i++) {
    result.push(fn(array[i]));
  }
  return result;
}

const numbers = [1, 2, 3];
const doubledNumbers = map((number) => number * 2, numbers);

console.log(doubledNumbers); // [2, 4, 6]
```

In the above example, map is a higher-order function that takes a function (fn) and an array as arguments. It then applies the function to each element of the array and returns a new array with the results.


## Recursion

Recursion is a technique in which a function calls itself to solve a problem. Recursion is a powerful tool for solving complex problems, but it can also be tricky to get right.

```
function factorial(n) {
  if (n === 0) {
    return 1;
  } else {
    return n * factorial(n - 1);
  }
}

console.log(factorial(5)); // 120
```

In the above example, factorial is a recursive function that calculates the factorial of a given number. The base case is when n is 0, at which point the function returns 1. Otherwise, it calls itself with n - 1 as the argument and multiplies the result by n.


## Function Composition

Function composition is a technique where multiple functions are combined to create a new function. This technique can be used to create complex functions by chaining together simpler functions.


```
function add(a, b) {
  return a + b;
}

function double(number) {
  return number * 2;
}

const addAndDouble = (a, b)
```
## Currying

Currying is a technique where a function with multiple arguments is transformed into a series of functions that take one argument each. This technique can be used to create more reusable and composable functions.

```
function add(a, b) {
  return a + b;
}

const curriedAdd = (a) => (b) => add(a, b);

console.log(curriedAdd(2)(3)); // 5
```

In the above example, we have created a curried version of the add function. The curriedAdd function takes the first argument (a) and returns a new function that takes the second argument (b) and calls the original add function with both arguments.

Currying can be particularly useful when using higher-order functions like map and filter, where we often need to pass a function with a single argument.


## Function Binding

In JavaScript, functions have a this context that refers to the object on which the function was called. However, this context can be changed by using the bind, call, or apply methods.

```
const person = {
  name: "John",
  sayHi() {
    console.log(`Hi, my name is ${this.name}`);
  },
};

const person2 = {
  name: "Jane",
};

const sayHi = person.sayHi.bind(person2);
sayHi(); // Hi, my name is Jane
```

In the above example, we have created a sayHi function that is bound to the person2 object, even though it was defined on the person object. This allows us to reuse functions with different this contexts.


## Functional Libraries

There are many functional libraries available in JavaScript that provide additional tools and abstractions for functional programming. Some popular libraries include:

    `lodash`: a utility library that provides many useful functions for working with arrays, objects, and functions.
    `Ramda`: a functional programming library that provides many useful functions for composing functions and working with immutable data.
    `immutable.js`: a library for working with immutable data structures that provides persistent data structures and efficient update operations.

These libraries can help simplify and improve the code by providing more powerful tools and abstractions.