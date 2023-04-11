
# Collections and Generics

## HashCode and Equals methods

In Java, the hashCode() and equals() methods are used to compare objects for equality.

The hashCode() method returns an integer value that represents the object's memory address. It is used by some collections and algorithms to improve performance. The equals() method is used to compare two objects for equality. By default, it checks if the two objects are the same instance, but it can be overridden to provide custom comparison logic.

## Collections classes

Java provides a set of classes in the java.util package to manipulate collections of objects. The most commonly used classes are ArrayList, LinkedList, HashSet, TreeSet, HashMap, and TreeMap. These classes provide a wide range of methods to add, remove, and retrieve elements from collections.

## Comparator and Comparable interfaces

The Comparator and Comparable interfaces are used to define custom comparison logic for objects. The Comparable interface is used to define a natural ordering for objects. It provides a compareTo() method that returns a negative integer, zero, or a positive integer, depending on whether the current object is less than, equal to, or greater than the specified object. The Comparator interface is used to define a custom ordering for objects that do not implement the Comparable interface. It provides a compare() method that takes two objects and returns a negative integer, zero, or a positive integer, depending on whether the first object is less than, equal to, or greater than the second object.


## Collections Sorting

Java provides a Collections class that provides a sort() method to sort collections of objects. The sort() method can be used to sort objects that implement the Comparable interface or to sort objects using a custom Comparator.

## Generics

Generics allow classes and methods to be parameterized by type. This enables type-safe programming and reduces the need for type casting. Generics were introduced in Java 5, and they are widely used in modern Java applications. The most commonly used generic classes are ArrayList<T>, LinkedList<T>, HashMap<K,V>, and TreeMap<K,V>.

```
import java.util.ArrayList;
import java.util.List;

public class GenericsDemo {
    public static void main(String[] args) {
        // create a list of strings
        List<String> stringList = new ArrayList<>();
        stringList.add("apple");
        stringList.add("banana");
        stringList.add("cherry");
        System.out.println("String list: " + stringList);

        // create a list of integers
        List<Integer> intList = new ArrayList<>();
        intList.add(1);
        intList.add(2);
        intList.add(3);
        System.out.println("Integer list: " + intList);
    }
}
```

In conclusion, understanding these concepts is essential for writing efficient and reliable Java applications. The hashCode() and equals() methods are used to compare objects for equality, and the collections classes, Comparator, and Comparable interfaces provide a powerful set of tools to manipulate and sort collections of objects. Generics enable type-safe programming and are widely used in modern Java applications.
