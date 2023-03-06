# **File I/O in Java**

File I/O (Input/Output) refers to reading from and writing to files in Java. Java provides a rich set of classes and interfaces to perform file I/O operations. In this article, we'll discuss the various file-related classes in Java and how to read and write files using different I/O stream classes.

## **Understanding of various File related classes**

The java.io package provides various classes for file-related operations. Some of the commonly used classes are:

* **File**: Represents a file or directory path.
* **FileReader** and **FileWriter**: Used to read and write characters from/to a file.
* **BufferedReader** and **BufferedWriter**: Used to read and write characters from/to a file in a buffered manner for improved performance.
* **FileInputStream** and **FileOutputStream**: Used to read and write binary data from/to a file.
* **DataInputStream** and **DataOutputStream**: Used to read and write primitive data types from/to a file.
## **Read/Write Files**

Here's an example of how to read a file in Java using FileReader and BufferedReader:


>` try {`

>`     File file = new File("example.txt");`

>`     FileReader fr = new FileReader(file);`

>`     BufferedReader br = new BufferedReader(fr);`

>`     String line;`

>`     while ((line = br.readLine()) != null) {`

>`         System.out.println(line);`

>`     }`

>`     br.close();`

>`     fr.close();`

>` } catch (IOException e) {`

>`     e.printStackTrace();`

>` }`

The above code reads a file named "example.txt" using a FileReader and a BufferedReader, and prints each line to the console.

Here's an example of how to write to a file using FileWriter and BufferedWriter:


>` try {`

>`     File file = new File("example.txt");`

>`     FileWriter fw = new FileWriter(file);`

>`     BufferedWriter bw = new BufferedWriter(fw);`

>`     bw.write("Hello, World!");`

>`     bw.newLine();`

>`     bw.write("This is a test.");`

>`     bw.close();`

>`     fw.close();`

>` } catch (IOException e) {`

>`     e.printStackTrace();`

>` }`

The above code writes two lines of text to a file named "example.txt" using a FileWriter and a BufferedWriter.

## **Various IO Stream Classes and their usages**

Java provides several stream classes to read and write data to files. Some of the commonly used stream classes are:

* **InputStream** and **OutputStream**: Used to read and write binary data to a file.
* **FileInputStream** and Fi**leOutputStream**: Used to read and write binary data from/to a file.
* **ObjectInputStream** and **ObjectOutputStream**: Used to read and write Java objects to/from a file.
* **BufferedInputStream** and **BufferedOutputStream**: Used to read and write binary data to/from a file in a buffered manner for improved performance.
* **DataInputStream** and **DataOutputStream**: Used to read and write primitive data types to/from a file.

Class Hierarchy of various File IO classes
The following is the class hierarchy of various File IO classes:

![image](https://user-images.githubusercontent.com/94234354/223095065-c691e422-756a-4362-82b6-e0f525c33026.png)

The InputStream and OutputStream classes are the abstract classes that provide a basic set of methods to read and write data. The Reader and Writer classes are used to read and write character data. The FileInputStream, FileOutputStream, FileReader, and FileWriter classes are used to read and write data to files on the disk.

### **Reading Data from a File**
To read data from a file, we use the FileInputStream class. Here's an example of reading data from a file:


> `try (FileInputStream fileInputStream = new FileInputStream("input.txt")) {`

> `    int data;`

> `    while ((data = fileInputStream.read()) != -1) {`

> `        System.out.print((char) data);`

> `    }`

> `} catch (IOException e) {`

> `    e.printStackTrace();`

> `}`

In the above example, we create an instance of the FileInputStream class to read data from a file named input.txt. We read data from the file byte by byte and display it on the console.

###  **Writing Data to a File**
To write data to a file, we use the FileOutputStream class. Here's an example of writing data to a file:


>` try (FileOutputStream fileOutputStream = new FileOutputStream("output.txt")) {`

>`     String data = "Hello, World!";`

>`     fileOutputStream.write(data.getBytes());`

>` } catch (IOException e) {`

>`     e.printStackTrace();`

>` }`

In the above example, we create an instance of the FileOutputStream class to write data to a file named output.txt. We write the string "Hello, World!" to the file.