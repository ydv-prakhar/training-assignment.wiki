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

`  "isIntern": true,`

  `"address": null`

`}`

**4. Nested Structures:** JSON allows nesting objects and arrays within each other to represent complex data structures.

Example:

`{`

  `"name": "Prakhar",`

  `"age": 21,`

  `"address": {`

`    "street": "123, Tilak Nagar",`

`    "city": "Indore"`

  `},`

  `"hobbies": ["reading", "running", "painting"]`

`}`

## Operations in Jolt
There are the following operations in Jolt

1. shift
2. default
3. remove
4. sort
5. cardinality
6. modify-default-beta
7. modify-overwrite-beta

**1. Shift:** The shift operation is a fundamental and powerful operation in Jolt for transforming JSON data. It enables you to move and transform data from the input JSON to the output JSON, using JSON Path expressions to define source and destination fields. The shift operation allows you to rename fields, extract values, create new fields, and perform various other data manipulations during the transformation process.

The basic syntax for the shift operation in Jolt is as follows:

`{`

  `"operation": "shift",`

  `"spec": {`

    `"sourceField": "destinationField"`

  `}`

`}`

**2. Default:** The default operator in Jolt is a powerful feature that allows you to set default values for fields in the output JSON. It ensures that if a field is missing in the input JSON, a default value is assigned to it in the output JSON during the transformation process. The default operator is useful for handling cases where you want to provide fallback values or ensure consistent structure and values in the output JSON.

The syntax for using the default operator in Jolt is as follows: 

`{`

  `"operation": "default",`

  `"spec": {`

`    "field": "defaultValue"`

  `}`

`}`

**3. Remove:** The remove operation in Jolt allows you to selectively remove specific fields or elements from the input JSON during the transformation process. It is a useful operation when you want to exclude certain parts of the JSON data from the output JSON structure. The remove operation enables you to shape the output JSON by eliminating unwanted fields or elements.

The syntax for using the remove operation in Jolt is as follows:

`{`

  `"operation": "remove",`

  `"spec": {`

`    "field": ""`

  `}`

`}`

**4. Sort:** The sort operation in Jolt allows you to reorder elements within JSON arrays based on specific criteria. It is a useful operation when you want to sort array elements alphabetically, numerically, or using custom rules. The sort operation enables you to organize array data in a desired order within the output JSON structure.

The syntax for using the sort operation in Jolt is as follows:

`{`

`  "operation": "sort",`

  `"spec": {`

`    "field": "asc"`

  `}`

`}`


**5. Cardinality** The cardinality operation in Jolt allows you to derive insights into the size and structure of JSON data. It provides information about the occurrence and frequency of fields, arrays, and objects within the input JSON. The cardinality operation is useful for data analysis, validation, and understanding the composition of JSON data.

The syntax for using the cardinality operation in Jolt is as follows:

`{`

  `"operation": "cardinality",`

  `"spec": {`

`    "field": "resultField"`

`  }`

`}`


**6. modify-default-beta:** The modify-default-beta operation in Jolt is a powerful feature that allows you to modify specific fields in the input JSON based on certain conditions. It provides flexibility in transforming data by modifying existing values or setting default values for fields. This operation is particularly useful when you want to apply custom logic to modify field values in the output JSON during the transformation process.

The syntax for using the modify-default-beta operation in Jolt is as follows:

`{`

  `"operation": "modify-default-beta",`

  `"spec": {`

`    "field": {`

`      "default": "defaultValue",`

`      "operation": "operationValue"`

`    }`

  `}`

`}`

**7. modify-overwrite-beta:** The modify-default-beta operation in Jolt is a powerful feature that allows you to modify specific fields in the input JSON based on certain conditions. It provides flexibility in transforming data by modifying existing values or setting default values for fields. This operation is particularly useful when you want to apply custom logic to modify field values in the output JSON during the transformation process.

The syntax for using the modify-default-beta operation in Jolt is as follows:

`{`

  `"operation": "modify-overwrite-beta",`

  `"spec": {`

`    "field": "newValue"`

  `}`

`}`

## Wildcards in Jolt
There are the following wildcards in Jolt
* & (ampersand):RHS
* \* (asterisk): LHS
* @: LHS and RHS
* $: LHS
* #: LHS and RHS
* |: LHS

### & 
It uses the content of what is declared in the LHS to compose the structure of the output JSON, without the need to make this content explicit in the transformation. This wildcard is based on the navigation made during the transformation.

We have a JSON that contains Student's data:

{
  "name": "Prakhar",
  "email": "Prakhar@gmail.com"
}

And we need this data in an object called "student":

> {

>   "student": {

>     "name": "Prakhar",

>     "email": "Prakhar@gmail.com"

>   }

> }

Our transformation will be:

> [

>   {

>     "operation": "shift",

>     "spec": {

>       "name": "student.&",

>       "email": "student.&"

>     }

>   }

> ]

### *