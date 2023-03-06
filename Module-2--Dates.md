# **Dates in Java**
Dates are an important aspect of software development as they are used in many applications. Java provides several classes to work with dates, including the Date, Calendar, and SimpleDateFormat classes. In this wiki, we will discuss working with dates, timezones, date parsing, and conversion in Java.

## **Working with Dates**
The Date class is a built-in class in Java that represents a specific instant in time, with millisecond precision. To create a Date object, we can use the following syntax:

> `Date date = new Date();
`

This will create a Date object with the current date and time. We can also specify a specific date and time using the constructor that takes a long value representing the number of milliseconds since January 1, 1970, 00:00:00 GMT:

>` Date date = new Date(1614998400000L); // March 6, 2021 00:00:00 GMT`

To format a Date object as a string, we can use the SimpleDateFormat class, as discussed in the next section.

## **TimeZone**
In Java, the TimeZone class is used to represent a timezone. A timezone is a region of the earth where the same standard time is used. To get the default timezone for the system, we can use the following code:

> `TimeZone timeZone = TimeZone.getDefault();
`

To set a specific timezone, we can use the setTimeZone() method on a Date object:


>` Date date = new Date();`

>` TimeZone timeZone = TimeZone.getTimeZone("America/New_York");`

>` SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss z");`

>` sdf.setTimeZone(timeZone);`

>` System.out.println(sdf.format(date)); // 2023-03-06 12:00:00 EDT`


In this example, we have created a Date object with the current date and time and set the timezone to "America/New_York". We have then used the SimpleDateFormat class to format the date as a string, including the timezone information.


## **Date Parsing and Conversion**
In Java, we can parse a string representation of a date into a Date object using the parse() method of the SimpleDateFormat class:

>` String dateString = "2021-03-06 00:00:00";`
>` SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");`
>` Date date = sdf.parse(dateString);`

In this example, we have parsed a string representation of a date into a Date object using the SimpleDateFormat class. We have also specified the format of the string using the pattern "yyyy-MM-dd HH:mm:ss".

To convert a Date object to a string representation, we can use the format() method of the SimpleDateFormat class:

>` Date date = new Date();`
>` SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");`
>` String dateString = sdf.format(date);`
In this example, we have formatted a Date object as a string representation using the SimpleDateFormat class. We have also specified the format of the string using the pattern "yyyy-MM-dd HH:mm:ss".

