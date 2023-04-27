
# Collections and Generics

## Collection

In Java, a collection is an object that groups multiple elements into a single unit. Java collections provide a set of interfaces and classes that allow developers to efficiently manage and manipulate groups of objects.

The Java Collections Framework is a set of interfaces and classes that provide a standard way to represent and manipulate collections of objects. The framework includes interfaces such as List, Set, and Map, as well as classes like ArrayList, HashSet, and HashMap.

## Collections classes and Interface

Some commonly used Java collection interfaces and classes are:

1. List - An ordered collection of elements that allows duplicates. Example: ArrayList, LinkedList, Vector

2. Set - An unordered collection of unique elements. Example: HashSet, TreeSet, LinkedHashSet

3. Map - A collection of key-value pairs, where each key is unique. Example: HashMap, TreeMap, LinkedHashMap

4. Queue - A collection that orders elements in a specific way for processing. Example: LinkedList, PriorityQueue

5. Stack - A collection that uses a last-in, first-out (LIFO) approach to add and remove elements. Example: Stack

Java collections are widely used in various applications, including data processing, data storage, and software development. By using the right collection type, developers can improve the performance and efficiency of their programs.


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
