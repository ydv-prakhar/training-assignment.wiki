# **Java Stream API**

The Java Stream API is a powerful tool for processing data in Java. It provides a set of functional interfaces, such as Predicate, Function, and Consumer, that can be used to manipulate data. Java streams allow us to perform operations on data in a declarative way, which makes it easier to write clean and concise code.

## **Lambda Expressions**
Lambda expressions are a concise way of defining a method without a name. They are used extensively in the Java Stream API to create functions that can be passed around as arguments. Here's an example of a lambda expression:


>` Function<Integer, Integer> square = x -> x * x;`

In this example, square is a function that takes an integer as an argument and returns its square.

## **Functional Interfaces**
Functional interfaces are interfaces that contain exactly one abstract method. They are used extensively in the Java Stream API to create lambda expressions. Some commonly used functional interfaces in the Java Stream API are:

* **Supplier**: Represents a supplier of results.
* **Consumer**: Represents an operation that takes an argument and returns no result.
* **BiConsumer**: Represents an operation that takes two arguments and returns no result.
* **Predicate**: Represents a predicate (boolean-valued function) of one argument.
* **BiPredicate**: Represents a predicate (boolean-valued function) of two arguments.
* **Function**: Represents a function that takes one argument and returns a result.
* **BiFunction**: Represents a function that takes two arguments and returns a result.
* **UnaryOperator**: Represents an operation on a single operand that produces a result of the same type as its operand.
* **BinaryOperator**: Represents an operation upon two operands of the same type, producing a result of the same type as the operands.
## **Using Java Streams with Collections**
Java streams can be used with collections to perform a variety of operations on the data. Here's an example of using a Java stream to filter a list of strings:

>` List<String> names = Arrays.asList("Alice", "Bob", "Charlie", "David", "Eva");`

>` List<String> longNames = names.stream()`

>`                              .filter(name -> name.length() > 4)`

>`                              .collect(Collectors.toList());`


In this example, we create a stream from the list of names and then use the filter operation to create a new stream that contains only the names with more than 4 characters. Finally, we use the collect operation to convert the stream back to a list.

Conclusion
The Java Stream API is a powerful tool for processing data in Java. It provides a set of functional interfaces that can be used to manipulate data in a declarative way. Lambda expressions are used extensively in the Java Stream API to create functions that can be passed around as arguments. Java streams can be used with collections to perform a variety of operations on the data. Understanding these features is essential for developing efficient and maintainable Java applications.