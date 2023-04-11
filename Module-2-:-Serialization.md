# Serialization

## ObjectOutputStream and ObjectInputStream

Java provides two classes, ObjectOutputStream and ObjectInputStream, that allow you to write and read objects to and from a stream. The ObjectOutputStream class writes objects to a stream in a serialized form, which means that the object's state is written to the stream as a sequence of bytes. The ObjectInputStream class reads these bytes and reconstructs the object's state.

Both ObjectOutputStream and ObjectInputStream implement the DataOutput and DataInput interfaces, respectively. This means that in addition to writing and reading objects, they can also write and read primitive data types and arrays of primitive data types.

![image](https://user-images.githubusercontent.com/58342922/222112728-caa72729-5c75-46bf-ae63-c41060573181.png)
![image](https://user-images.githubusercontent.com/58342922/222112828-540ba6d1-513d-4b48-b3cc-4dfdb8bc1114.png)
![image](https://user-images.githubusercontent.com/58342922/222112890-8d34f280-6efc-4819-ade5-77ef67bd3ba9.png)
![image](https://user-images.githubusercontent.com/58342922/222112940-17c8db3f-089f-4950-aa95-dc03bc9dd85b.png)

## Object Graphs

An object graph is a collection of objects that are connected to each other through references. When an object is serialized, its entire object graph is also serialized, which means that all the objects that the object references, directly or indirectly, are also serialized.

For example, consider the following object graph:

```
class A {
    B b;
}

class B {
    C c;
}

class C {
    int x;
}

```

If an object of class A is serialized, the entire object graph (i.e., objects of classes B and C) will also be serialized.



## Using writeObject and readObject

To write an object to a stream using ObjectOutputStream, you need to call the writeObject method and pass in the object you want to write. For example:

```
A a = new A();
ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("data.bin"));
oos.writeObject(a);
oos.close();

```

To read an object from a stream using ObjectInputStream, you need to call the readObject method. For example:


```
ObjectInputStream ois = new ObjectInputStream(new FileInputStream("data.bin"));
A a = (A) ois.readObject();
ois.close();

```
Note that when you read an object from a stream, you need to cast it to the appropriate type. Also, both writeObject and readObject can throw IOException and ClassNotFoundException, so you need to handle these exceptions appropriately. Additionally, if you need to customize the serialization process, you can override the writeObject and readObject methods in your classes.

