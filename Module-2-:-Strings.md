# Strings

## String, StringBuilder and StringBuffer.

In Java, strings are objects of the String class that represent a sequence of characters. The String class is immutable, meaning once a String object is created, its value cannot be changed. This can be a problem in certain situations where you need to modify a string frequently.

To address this issue, Java provides two mutable classes that can be used to manipulate strings: StringBuilder and StringBuffer. Both of these classes have similar methods for appending, inserting, and deleting characters in a string.

The main difference between StringBuilder and StringBuffer is that StringBuilder is not thread-safe, while StringBuffer is. This means that StringBuffer is slower than StringBuilder in single-threaded environments, but can be used safely in multi-threaded environments.

```
public class StringDemo {
    public static void main(String[] args) {
        // String example
        String str1 = "Hello";
        String str2 = " World";
        String str3 = str1 + str2;
        System.out.println(str3); // prints "Hello World"

        // StringBuilder example
        StringBuilder sb1 = new StringBuilder("Hello");
        StringBuilder sb2 = new StringBuilder(" World");
        sb1.append(sb2);
        System.out.println(sb1); // prints "Hello World"

        // StringBuffer example
        StringBuffer sbf1 = new StringBuffer("Hello");
        StringBuffer sbf2 = new StringBuffer(" World");
        sbf1.append(sbf2);
        System.out.println(sbf1); // prints "Hello World"
    }
}

```

## String Manipulation

In Java, strings are objects of the String class that represent a sequence of characters. The String class provides several methods for manipulating strings, such as:

    length(): returns the length of the string.
    charAt(int index): returns the character at the specified index.
    substring(int beginIndex, int endIndex): returns a new string that is a substring of the original string.
    indexOf(String str): returns the index of the first occurrence of the specified substring.
    toLowerCase(): returns a new string with all the characters in lowercase.
    toUpperCase(): returns a new string with all the characters in uppercase.
    trim(): returns a new string with leading and trailing white space removed.

There are many more methods available in the String class that can be used for manipulating strings.


## String and Memory

As mentioned earlier, strings are immutable in Java, meaning that once a String object is created, its value cannot be changed. This has implications for memory usage in Java.

When you create a String object, it is stored in the heap memory. When you perform operations on the string, such as concatenation, a new String object is created in memory. This can lead to a lot of unnecessary object creation and can cause performance issues.

To avoid these performance issues, you can use StringBuilder or StringBuffer to manipulate strings. These classes are mutable and can be used to modify strings without creating new objects in memory. Additionally, if you need to concatenate a lot of strings, it is recommended to use StringBuilder instead of the + operator, which creates a lot of temporary String objects in memory.

