# **Inner Class**

In Java, a class can be defined inside another class, known as an Inner class. An Inner class has access to the members of its outer class and can be used to encapsulate and group functionality that is closely related to the outer class. There are four types of inner classes: Regular Inner Classes, Method-Local Inner Class, Anonymous Inner Class, and Static Inner Class.

## **Regular Inner Classes**
A regular inner class is a class defined inside another class that is not declared as static. This means that the inner class has access to all the members (fields, methods, etc.) of the outer class, even those declared as private. To create an instance of an inner class, you need to first create an instance of the outer class and then use it to create an instance of the inner class. Here's an example:


>` public class OuterClass {`

>`     private int x = 10;`

>`     
>`     public class InnerClass {`

>`         public void printX() {`

>`             System.out.println("x = " + x);`

>`         }`

>`     }`

>` }`

>` // Usage:`

>` OuterClass outer = new OuterClass();`

>` OuterClass.InnerClass inner = outer.new InnerClass();`

>` inner.printX(); // Output: x = 10`


## **Method-Local Inner Class**
A method-local inner class is a class defined inside a method. This class can only be used within the method in which it is defined and has access to the final variables and parameters of the method. Here's an example:


>` public class OuterClass {`

>`     public void printMessage(final String message) {`

>`         class InnerClass {`

>`             public void print() {`

>`                 System.out.println(message);`

>`             }`

>`         }`

>`         InnerClass inner = new InnerClass();`

>`         inner.print();`

>`     }`

>` }`


>` // Usage:`

>` OuterClass outer = new OuterClass();`

>` outer.printMessage("Hello, world!"); // Output: Hello, world!`

## **Anonymous Inner Class**
An anonymous inner class is a class without a name that is defined and instantiated in a single expression. This type of class is often used to provide an implementation for an interface or an abstract class. Here's an example:


>` public interface Greeting {`

>`     public void greet();`

>` }`

>` // Usage:`

>` Greeting greeting = new Greeting() {`

>`     public void greet() {`

>`         System.out.println("Hello, world!");`

>`     }`

>` };`

>` greeting.greet(); // Output: Hello, world!`

## **Static Inner Class**
A static inner class is a class defined inside another class that is declared as static. This means that the inner class can be instantiated without an instance of the outer class and has no access to the instance variables of the outer class. Here's an example:


>` public class OuterClass {`

>`     private static int x = 10;` 

>`     public static class InnerClass {`

>`         public void printX() {`

>`             System.out.println("x = " + x);`

>`         }`

>`     }`

>` }`


>` // Usage:`

>` OuterClass.InnerClass inner = new OuterClass.InnerClass();`

>` inner.printX(); // Output: x = 10`

Inner classes are a powerful tool in Java that can be used to encapsulate and group functionality that is closely related to the outer class. Regular inner classes, method-local inner classes, anonymous inner classes, and static inner classes provide different ways of defining inner classes with different levels of access to the members of the outer class.



