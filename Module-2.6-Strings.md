# **Strings in Java**
In Java, a string is a sequence of characters. It is a commonly used data type that is used to represent text-based information such as names, addresses, and messages. Java provides several classes for working with strings, including the String, StringBuilder, and StringBuffer classes. In this wiki, we will discuss these classes and their differences, as well as string manipulation and various methods available in the String class.
## **String:**
The String class is a built-in class in Java that represents a sequence of characters. It is an immutable class, meaning that once a string object is created, its value cannot be changed. To create a string object, we can use the following syntax:
> `String str = "Hello World";
`


In this example, we have created a string object with the value "Hello World". We can access individual characters in a string using the charAt() method:
> `char c = str.charAt(0);
`

This will return the first character in the string, which is 'H'. The String class also provides several other methods for manipulating strings, such as length(), substring(), and concat():


>` int length = str.length();`

>` String substring = str.substring(0, 5);`

>` String concatenated = str.concat("!");`

In this example, we have used the length() method to get the length of the string, the substring() method to get a substring of the string from index 0 to index 4 (inclusive), and the concat() method to concatenate the string with an exclamation mark.

## **StringBuilder and StringBuffer**

The StringBuilder and StringBuffer classes are similar to the String class, but they are mutable, meaning that we can modify the value of the object after it has been created. The StringBuilder class is not thread-safe, while the StringBuffer class is thread-safe.

To create a StringBuilder object, we can use the following syntax:

>` StringBuilder sb = new StringBuilder("Hello World");`

We can append, insert, or delete characters from the StringBuilder object using the following methods:

>` sb.append("!");`

>` sb.insert(5, ",");`

>` sb.deleteCharAt(11);`

In this example, we have appended an exclamation mark to the string, inserted a comma at index 5, and deleted the character at index 11.

## **String and Memory**

In Java, strings are stored in the string pool, which is a part of the heap memory. When a string is created, if it already exists in the string pool, a reference to the existing string is returned. This can save memory and improve performance in some cases.

However, when using the String class's concatenation operator (+), a new string object is created each time. To avoid this, we can use the StringBuilder or StringBuffer classes instead.
