# Jolt

## Defining Jolt
Jolt is a Java-based library used for data transformation and manipulation of JSON (JavaScript Object Notation) data. It provides a simple and flexible way to transform JSON structures from one form to another using a declarative transformation language. The main purpose of Jolt is to facilitate the transformation of JSON data by defining a set of rules or specifications.

## JSON Basics
### Definition:
JSON (JavaScript Object Notation) is a lightweight data interchange format that is widely used for representing and transmitting structured data. It is a text-based format that is easy for humans to read and write, and it is also easy for machines to parse and generate.

The syntax of JSON is inspired by JavaScript object and array literals. It consists of the following key elements:

**1. Objects:** Objects are enclosed in curly braces {} and represent an unordered collection of key-value pairs. Each key is a string, followed by a colon :, and then the corresponding value. Multiple key-value pairs are separated by commas.

Example:

`{`

  `"name": "Prakhar",`

  `"age": 21,`

  `"city": "Indore"`

`}`

**2. Arrays:** Arrays are enclosed in square brackets [] and represent an ordered collection of values. Values within an array can be of any JSON data type, and they are separated by commas.

Example:

`[1, 2, 3, 4, 5]`

**3. Values:** Values in JSON can be of various types:

* Strings: Enclosed in double quotes " ".
* Numbers: Integer or floating-point numbers.
* Booleans: true or false.
* Null: null.

Example:

`{`

  `"name": "Prakhar",`

  `"age": 21,`

  `"isIntern": true,`

  `"address": null`

`}`

**4. Nested Structures:** JSON allows nesting objects and arrays within each other to represent complex data structures.

Example:

`{`

  `"name": "Prakhar",`

  `"age": 21,`

  `"address": {`

    `"street": "123, Tilak Nagar",`

    `"city": "Indore"`

  `},`

  `"hobbies": ["reading", "running", "painting"]`

`}`

