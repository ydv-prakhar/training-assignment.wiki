# **Exceptions in Java**
In Java, an exception is an event that occurs during the execution of a program that disrupts the normal flow of the program's instructions. When an exception occurs, the program terminates abnormally unless it is handled properly. In this article, we will discuss how to handle exceptions in Java.

## **Using Try-Catch**
The most common way to handle exceptions in Java is by using a try-catch block. The try block contains the code that may throw an exception, and the catch block contains the code that handles the exception.

 Here is an example:

>` try {`

>`     // code that may throw an exception`

>` } catch (Exception e) {`

>`     // code that handles the exception`

>` }`

In this example, if an exception occurs in the try block, control is transferred to the catch block. The catch block catches the exception and handles it according to the code written in the block.

## **Try-with-Resource**
In Java, it is important to release resources such as files, sockets, and database connections when they are no longer needed. Try-with-resource is a mechanism introduced in Java 7 that automatically closes resources when they are no longer needed. Here is an example:


>` try (FileInputStream fileInputStream = new FileInputStream("file.txt")) {`

>`     // code that uses the file input stream`

>` } catch (IOException e) {`

>`     // code that handles the exception`

>` }`

In this example, the FileInputStream is automatically closed after the try block has finished executing. If an exception occurs in the try block, the catch block catches the exception and handles it according to the code written in the block.

## **Finally**
The finally block is a block of code that is executed after the try block and the catch block, regardless of whether an exception has occurred or not. It is used to release resources that were opened in the try block. Here is an example:


>` try {`

>`     // code that may throw an exception`

>` } catch (Exception e) {`

>`     // code that handles the exception`

>` } finally {`

>`     // code that is executed after the try block and the catch block`

>` }`

In this example, the finally block contains code that is executed after the try block and the catch block. It is used to release resources that were opened in the try block.

## **Exception Hierarchy**
In Java, exceptions are organized into a hierarchy of classes. The hierarchy is rooted at the Throwable class, which is the superclass of all exceptions and errors in Java. The two main subclasses of Throwable are Exception and Error. The Exception class is used to represent exceptional conditions that can be handled by a program, while the Error class is used to represent exceptional conditions that are not recoverable by a program. Here is an example:


>` try {`

>`     // code that may throw an exception`

>` } catch (ArithmeticException e) {`

>`     // code that handles arithmetic exceptions`

>` } catch (NullPointerException e) {`

>`     // code that handles null pointer exceptions`

>` } catch (Exception e) {`

>`     // code that handles all other exceptions`

>` }`

In this example, the catch blocks are organized in order of the exception hierarchy. If an arithmetic exception is thrown, control is transferred to the first catch block. If a null pointer exception is thrown, control is transferred to the second catch block. If any other exception is thrown, control is transferred to the third catch block.

## **Creating a custom exception:**

Java provides a wide range of built-in exceptions such as NullPointerException, ArrayIndexOutOfBoundsException, and ArithmeticException, among others. However, in some cases, we may need to create our own exceptions to handle specific errors or situations. To create a custom exception in Java, we need to extend the Exception class or one of its subclasses such as RuntimeException or IOException.

Here's an example of how to create a custom exception in Java:

>` public class CustomException extends Exception {`

>`     public CustomException(String message) {`

>`         super(message);`

>`     }`

>` }`

In this example, we have created a custom exception called CustomException that extends the base class Exception. We have also provided a constructor that takes a String argument representing the message to be associated with the exception.

Now, let's see how we can use this custom exception in our code:

>` public class CustomExceptionExample {`

>`     public static void main(String[] args) {`

>`         try {`

>`             throw new CustomException("This is a custom exception.");`

>`         } catch (CustomException e) {`

>`             System.out.println(e.getMessage());`

>`         }`

>`     }`

>` }`

In this example, we have created an instance of our custom exception and thrown it using the throw statement. We have then caught the exception using a try-catch block and printed the associated message using the getMessage() method.