# **Control Flow Statements in Java**
In Java, control flow statements are used to control the flow of execution in a program. They allow the program to make decisions and perform actions based on the values of variables and the results of expressions. There are several types of control flow statements in Java, including loops, switches, and conditional statements.

## **For Loop**
The for loop is a control flow statement that allows the program to execute a block of code repeatedly based on a specified condition. The for loop consists of three parts: the initialization statement, the condition, and the increment statement.

Syntax:
> `for (initialization; condition; increment/decrement) {`

> `    // code to be executed`

> `}`

Example:

![for loop](https://user-images.githubusercontent.com/94234354/223055508-00a9c826-20e4-4936-815e-09a851037d44.png)

Output: 

![for loop output](https://user-images.githubusercontent.com/94234354/223055575-28a78017-eae4-485a-96be-49be929095a1.png)

## **For Each Loop**
The enhanced for loop is a simplified version of the for loop, also known as the "for-each" loop. It is used to iterate over arrays and collections.

Syntax:
> `for (datatype variable : array/collection) {`

> `    // code to be executed`

> `}`

Example:

![for each loop](https://user-images.githubusercontent.com/94234354/223056604-21cfcd23-1fec-4461-871d-4b4917ce7595.png)

Output:

![for each loop output](https://user-images.githubusercontent.com/94234354/223056750-e7cc5b61-99f2-488e-9d8b-ec813d6d0698.png)

## **While Loop**
The while loop is a control flow statement that allows the program to execute a block of code repeatedly based on a specified condition. The while loop continues to execute the code as long as the condition is true.

Syntax:

> `while (condition) {`

> `     // code to be executed`

> `}`

Example:

![while loop](https://user-images.githubusercontent.com/94234354/223057729-a236e39b-19ed-4d30-a6a4-a8638de048e8.png)

Output:

![while loop output](https://user-images.githubusercontent.com/94234354/223057751-cda2db53-c917-4091-bdb6-f559383b17cb.png)


## **Switch Statement**
The switch statement in Java is used to select one of many blocks of code to be executed based on the value of an expression. The expression must be of a primitive data type or an enumerated type. The switch statement is similar to a series of if statements, but is often more concise and easier to read.

Here is the syntax of a switch statement:

> `switch(expression) {`

>`    case value1 :`

>`       // code to be executed if expression = value1;`

>`       break;`

>`    case value2 :`

>`       // code to be executed if expression = value2;`

>`       break;`

>`    // ...`

>`    default :`

>`       // code to be executed if expression is different from all values;`

>`}`

Example:

![Switch ](https://user-images.githubusercontent.com/94234354/223059765-b7c01111-8e53-4716-8cea-183cf102a9a8.png)

Output:

![switch output](https://user-images.githubusercontent.com/94234354/223059840-23ba3cb7-35b2-4d65-a150-96c39684f327.png)

## **Do While Loop**
The do loop in Java is used to repeatedly execute a block of code while a particular condition is true. The do loop is similar to a while loop, but with one key difference: the block of code is executed at least once, even if the condition is false.

Here is the syntax of a do loop:

> `do {`

> `   // code to be executed`

> `} while (condition);`

Example:

![do while loop](https://user-images.githubusercontent.com/94234354/223060692-620dae48-ecd1-4577-832f-bb5db99e1461.png)

Output:

![for each loop output](https://user-images.githubusercontent.com/94234354/223060758-273b8e49-9d98-4136-a6e5-cf61cacaf380.png)

## **Continue/Break**
The continue and break statements in Java are used to alter the flow of control in a loop. The continue statement is used to skip the current iteration of a loop and move on to the next iteration. The break statement is used to exit a loop prematurely.

Here is an example of a continue statement in Java:


> `for (int i = 1; i <= 5; i++) {`

> `    if (i == 3) {`

> `        continue;`

> `    }`

> `    System.out.println(i);`

> `}`

Output:

1

2

4

5

Here is an example of a break statement in Java:

> `for (int i = 1; i <= 5; i++) {`

> `    if (i == 3) {`

> `        break;`

> `    }`

> `    System.out.println(i);`

> `}`


Output:

1

2

## **Labelled/Unlabelled Statements**

In Java, a labelled statement is a statement that is preceded by a label. A label is an identifier that is followed by a colon (:). The label allows you to refer to the statement from other parts of the program.

An unlabelled statement is a statement that does not have a label. Unlabelled statements are more commonly used than labelled statements.

### **Labelled Statements:**

The syntax for a labelled statement is as follows:


> ` label: statement`

Here, label is the identifier for the label, and statement is the statement that is being labelled.

An example of a labelled statement is shown below:


> `outerloop:`

>` for (int i = 0; i < 10; i++) {`

>`     for (int j = 0; j < 10; j++) {`

>`         if (i * j > 30) {`

>`             break outerloop;`

>`         }`

>`         System.out.println(i + " " + j);`

>`     }`

>` }`

In this example, the outerloop label is used to break out of both loops when i * j is greater than 30. The break outerloop; statement causes the program to jump to the end of the outer loop.

### **Unlabelled Statements:**

Unlabelled statements are statements that do not have a label. Some examples of unlabelled statements are:

if statements

while statements

for statements

switch statements

An example of an unlabelled while loop is shown below:

>` int i = 0;`

>` while (i < 10) {`

>`     System.out.println(i);`

>`     i++;`

>` }`

In this example, the while loop is an unlabelled statement. The loop executes as long as the condition i < 10 is true. The statement i++; increments the value of i on each iteration.
