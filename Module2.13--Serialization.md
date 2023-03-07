# **Serialization**

Serialization is the process of converting an object into a format that can be stored or transmitted. Java provides built-in support for serialization through the java.io.Serializable interface. Objects that implement this interface can be written to a stream using an ObjectOutputStream and read from a stream using an ObjectInputStream.

## **ObjectOutputStream and ObjectInputStream**
The ObjectOutputStream and ObjectInputStream classes are used to serialize and deserialize objects in Java. Here's an example of writing an object to a file using ObjectOutputStream:

>` try (ObjectOutputStream outputStream = new ObjectOutputStream(new FileOutputStream("data.ser"))) {`

>`     MyObject obj = new MyObject();`

>`     outputStream.writeObject(obj);`

>` } catch (IOException e) {`

>`     e.printStackTrace();`

>` }`


In this example, we create a new ObjectOutputStream and pass it a FileOutputStream to the file we want to write to. We then write an instance of MyObject to the stream using the writeObject method.

Here's an example of reading an object from a file using ObjectInputStream:


>` try (ObjectInputStream inputStream = new ObjectInputStream(new FileInputStream("data.ser"))) {`

>`     MyObject obj = (MyObject) inputStream.readObject();`

>` } catch (IOException | ClassNotFoundException e) {`

>`     e.printStackTrace();`

>` }`

In this example, we create a new ObjectInputStream and pass it a FileInputStream to the file we want to read from. We then read an object from the stream using the readObject method and cast it to an instance of MyObject.

## **Object Graphs**
An object graph is a set of objects that are related to each other through references. When we serialize an object graph, all the objects in the graph are serialized, not just the root object. When we deserialize an object graph, all the objects in the graph are deserialized, not just the root object.

### **Using writeObject and readObject**
The writeObject and readObject methods can be used to customize the serialization and deserialization process. These methods are called by the serialization and deserialization process and can be used to perform any custom serialization or deserialization that is required.

Here's an example of using writeObject and readObject to customize the serialization and deserialization of an object:


>` public class MyObject implements Serializable {`

>`     private String data;`


>`     private void writeObject(ObjectOutputStream out) throws IOException {`

>`         out.writeUTF("Custom serialization: " + data);`

>`     }`


>`     private void readObject(ObjectInputStream in) throws IOException, ClassNotFoundException {`

>`         data = in.readUTF().replace("Custom serialization: ", "");`

>`     }`

>` }`

In this example, we override the writeObject and readObject methods to perform custom serialization and deserialization of the data field. When we serialize the object, the writeObject method is called and writes a custom string to the stream. When we deserialize the object, the readObject method is called and reads the custom string from the stream and sets the data field.

## **Conclusion**
Serialization is a powerful feature in Java that allows objects to be stored and transmitted in a standardized format. The ObjectOutputStream and ObjectInputStream classes are used to serialize and deserialize objects in Java. Object graphs are serialized as a set of related objects, not just the root object. The writeObject and readObject methods can be used to customize the serialization and deserialization process. Understanding these features is essential for developing efficient and maintainable Java applications.