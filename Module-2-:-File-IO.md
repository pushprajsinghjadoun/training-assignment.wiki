
# File IO

## Understanding of various File related classes

In Java, the java.io package provides several classes for working with files and directories. The most commonly used classes are File, FileReader, FileWriter, BufferedReader, BufferedWriter, InputStream, OutputStream, DataInputStream, and DataOutputStream.

The File class represents a file or directory on the file system. It provides methods to create, delete, and manipulate files and directories. The FileReader and FileWriter classes are used to read and write character data from and to files. The BufferedReader and BufferedWriter classes provide buffered reading and writing of character data for better performance. The InputStream and OutputStream classes are used for reading and writing binary data from and to files. The DataInputStream and DataOutputStream classes provide methods for reading and writing primitive data types.


## Read/Write Files

Reading and writing files in Java involves creating input and output streams and reading or writing data from or to them. The FileInputStream and FileOutputStream classes are used to create input and output streams for binary data. The FileReader and FileWriter classes are used to create input and output streams for character data. The BufferedReader and BufferedWriter classes provide buffered reading and writing of character data.


## Various IO Stream Classes and their usages

In addition to the file-related classes, Java provides a wide range of IO stream classes to read and write data. These classes are used to read and write data from various sources such as files, network connections, and in-memory buffers. The most commonly used IO stream classes are InputStream, OutputStream, Reader, and Writer.

The InputStream and OutputStream classes are used for reading and writing binary data. The Reader and Writer classes are used for reading and writing character data. Java also provides several decorator classes such as BufferedInputStream, BufferedOutputStream, InputStreamReader, and OutputStreamWriter to add buffering and character encoding capabilities to streams.



## Class Hierarchy of various File IO classes

The class hierarchy of various File IO classes in Java is as follows:

   * InputStream and OutputStream are the base classes for all input and output streams in Java.
   * Reader and Writer are the base classes for all character-based IO classes in Java.
   * FileInputStream and FileOutputStream are used for reading and writing binary data to and from files.
   * FileReader and FileWriter are used for reading and writing character data to and from files.
   * BufferedInputStream and BufferedOutputStream provide buffering capabilities to binary input and output streams.
   * BufferedReader and BufferedWriter provide buffering capabilities to character input and output streams.
   * DataInputStream and DataOutputStream are used for reading and writing primitive data types.
   * ObjectInputStream and ObjectOutputStream are used for reading and writing Java objects.

```
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;

public class StreamDemo {
    public static void main(String[] args) {
        try {
            // create an input stream to read from a file
            InputStream input = new FileInputStream("input.txt");

            // create an output stream to write to a file
            OutputStream output = new FileOutputStream("output.txt");

            // read bytes from the input stream and write them to the output stream
            byte[] buffer = new byte[1024];
            int length;
            while ((length = input.read(buffer)) > 0) {
                output.write(buffer, 0, length);
            }

            // close the streams
            input.close();
            output.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

```

In conclusion, understanding the various file-related classes, IO stream classes, and their class hierarchy is essential for working with files and performing IO operations in Java. These classes provide a powerful set of tools to read and write data from various sources such as files, network connections, and in-memory buffers.
