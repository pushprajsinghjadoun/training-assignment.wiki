# Wrapper Classes

## Using Wrapper Classes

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


## Creating Wrapper Objects

You can create a wrapper object using the constructor of the corresponding wrapper class. For example, to create an Integer object, you can use the following code:

```
Integer myInt = new Integer(10);

```

You can also create wrapper objects using static factory methods provided by the wrapper classes. For example, to create an Integer object using a String value, you can use the valueOf() method:

```
Integer myInt = Integer.valueOf("10");

```


## Autoboxing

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


## Wrapper Objects Conversion

Wrapper objects can be converted to other data types using the methods provided by the wrapper classes. For example, you can convert an Integer object to an int value using the intValue() method:

```
Integer myInteger = Integer.valueOf("10");
int myInt = myInteger.intValue();

```

You can also convert a wrapper object to a String using the toString() method:


```
Integer myInteger = Integer.valueOf("10");
String myString = myInteger.toString();

```

Overall, wrapper classes provide a convenient way to work with primitive data types as objects in Java. They can be used to perform various operations on primitive values, and can be easily converted to other data types as needed.


