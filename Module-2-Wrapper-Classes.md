# **Wrapper Classes**

In Java, the primitive data types (int, double, boolean, etc.) are not objects, which can be inconvenient when working with certain APIs or data structures that require objects. To solve this issue, Java provides a set of wrapper classes that allow us to treat primitive types as objects. The wrapper classes are:

* **Byte**
* **Short**
* **Integer**
* **Long**
* **Float**
* **Double**
* **Boolean**
* **Character**

## **Using Wrapper Classes**
Wrapper classes can be used to convert primitive types to objects. For example, to convert an int to an Integer object, we can use the following code:

>` int i = 42;`

>` Integer integerObject = Integer.valueOf(i);`

Wrapper classes also provide useful methods to manipulate their corresponding primitive types. For example, the Integer class has methods to convert an integer to a binary, octal, or hexadecimal string:


>` int i = 42;`

>` String binaryString = Integer.toBinaryString(i);`

>` String octalString = Integer.toOctalString(i);`

>` String hexString = Integer.toHexString(i);`

## **Creating Wrapper Objects**
Wrapper objects can be created using the constructors of the corresponding wrapper classes. For example, to create an Integer object, we can use the following code:

>` Integer integerObject = new Integer(42);`
However, starting from Java 9, the use of the constructor to create a wrapper object is deprecated. We should use the factory methods instead, such as valueOf():


> `Integer integerObject = Integer.valueOf(42);`

##  **Autoboxing**
Autoboxing is a feature introduced in Java 5 that allows automatic conversion between primitive types and their corresponding wrapper classes. This means that we can assign a primitive value to a wrapper object and vice versa, without explicitly calling the constructor or valueOf() method. For example:


> `int i = 42;`

> `Integer integerObject = i; // autoboxing`

> `int j = integerObject; // unboxing`

## **Wrapper Objects Conversion**
Wrapper objects can be converted to other primitive types or wrapper objects using the appropriate methods provided by the wrapper classes. For example, to convert an Integer object to a double, we can use the doubleValue() method:

> `Integer integerObject = Integer.valueOf(42);`
> `double doubleValue = integerObject.doubleValue();`

Similarly, we can convert a double to an Integer using the valueOf() method:


> `double doubleValue = 3.14;`

> `Integer integerObject = Integer.valueOf((int) doubleValue);`

