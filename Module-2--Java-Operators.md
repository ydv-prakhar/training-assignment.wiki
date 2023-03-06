# **Java Operators**
Java operators are symbols that are used to perform specific operations on operands. Java has a wide range of operators, including arithmetic, conditional, logical, and relational operators. This page will focus on the four types of operators: Instanceof, Conditional, Logical, and Arithmetic.

## **Instanceof Operator**
The instanceof operator is used to determine whether an object is an instance of a specific class or interface. It returns a boolean value indicating whether the object is an instance of the specified type. The syntax of the instanceof operator is as follows:
>`object instanceof type
`

where object is the name of the object being tested, and type is the class or interface being tested against. The instanceof operator returns true if object is an instance of type, and false otherwise.

Here's an example:
> `String str = "Hello World";`

> `boolean result = str instanceof String;
`

In this example, result will be true because str is an instance of the String class.

## **Conditional Operator**
The conditional operator, also known as the ternary operator, is used to evaluate a boolean expression and return one of two values based on the result. The syntax of the conditional operator is as follows:


> `condition ? value1 : value2`

where condition is the boolean expression being evaluated, value1 is the value returned if condition is true, and value2 is the value returned if condition is false.

Here's an example:

> `int x = 10;`

> `int y = 20;`

> `int result = (x < y) ? x : y;`

In this example, result will be 10 because x is less than y.

## **Logical Operators**
Java provides several logical operators that can be used to combine boolean expressions. The logical operators are && (and), || (or), and ! (not). The && and || operators are short-circuit operators, which means that the second operand is only evaluated if the result can be determined from the first operand.

Here's a table showing the truth tables for the logical operators:

![Screenshot 2023-03-06 130038](https://user-images.githubusercontent.com/94234354/223045842-a46b44c8-2aab-4685-89f4-55ff04025c8f.png)

Here's an example:


> `int x = 10;`

> `int y = 20;`

> `if (x > 0 && y > 0) {`

> `    System.out.println("Both x and y are positive");`

> `}`

In this example, the && operator is used to combine two boolean expressions. The code inside the if block will only be executed if both x and y are positive.

##** Arithmetic Operators**
The following table lists the arithmetic operators in Java:

![2](https://user-images.githubusercontent.com/94234354/223052651-aad66b11-ce1c-4c7e-853e-f82225fc1d14.png)

**Note:** The operands for arithmetic operators can be of any numeric data type such as int, float, double, etc.

### **Addition**
The addition operator (+) is used to add two operands. If both operands are integers, the result is an integer. If one or both operands are floating-point numbers, the result is a floating-point number. If one or both operands are strings, the operator performs concatenation.

Example:


> `int a = 4;`

> `int b = 5;`

> `int c = a + b; // c is 9`

### **Subtraction**
The subtraction operator (-) is used to subtract the second operand from the first operand. The result is the difference between the two operands. If both operands are integers, the result is an integer. If one or both operands are floating-point numbers, the result is a floating-point number.

Example:

> `int a = 10;`
> `int b = 5;`
> `int c = a - b; // c is 5`

### **Multiplication**

The multiplication operator (*) is used to multiply two operands. The result is the product of the two operands. If both operands are integers, the result is an integer. If one or both operands are floating-point numbers, the result is a floating-point number.

Example:

> `int a = 4;`

> `int b = 5;`

> `int c = a * b; // c is 20`

### **Division**
The division operator (/) is used to divide the first operand by the second operand. The result is the quotient of the two operands. If both operands are integers, the result is an integer. If one or both operands are floating-point numbers, the result is a floating-point number.

Example:

> `int a = 10;`

> `int b = 4;`

> `double c = (double) a / b; // c is 2.5`

**Note:** The cast to double is required to ensure that the result is a floating-point number.

### **Modulus**
The modulus operator (%) is used to find the remainder when the first operand is divided by the second operand. The result is the remainder of the two operands. If both operands are integers, the result is an integer.

Example:

> `int a = 10;`

> `int b = 4;`

> `int c = a % b; // c is 2`

**Note:** The modulus operator is useful when you want to check if a number is even or odd. If a number is even, the result of the modulus operation with 2 is 0. If a number is odd, the result of the modulus operation with 2 is 1.

