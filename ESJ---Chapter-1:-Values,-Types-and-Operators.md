## Introduction
* All data is stored as long sequences of bits
* bits are organized into values. Each value type play different roles.
* the atomic elements of JavaScript are the value types and the operators that act on them
## Numbers
* JavaScript uses a fixed number of bits to store a single number value
* calculations with integers up to a limit (~ 9 quintillion) are guaranteed to be precise
* calculations with fractional numbers are not as precise and it is important to be aware of this
## Special Numbers
* Infinity, -Infinity and NaN
* Do not put too much trust into infinity-based computation
* You will get NaN when a numeric operation doesn't yield a meaningful result
## Strings
* whenever a backslash is found inside quoted text, it indicates the character after it has a special meaning
* This is called **escaping** the character

   ```
   "This is the first line\nAnd this is the second"
   ```
* If two backslashes follow each other, they are interpreted as a backslash that is part of the string

   ```
   "A newline character is written line \"\\n\"."
   ```
* Strings are represented as bits. Each possible character is assigned a number through the **unicode standard**
* Strings can be **concatenated** using the + operator
* Strings have a number of associated methods that can be used to perform other operations on them
## Unary Operators
* operators that only take one value
* a common unary operator is **typeof** which returns the type of the value
## Comparison
* When comparing strings, characters are converted to their unicode values and compared from left to right
   * uppercase characters are always less than lowercase characters
* NaN is the only value in JavaScript that is not equal to itself
## Logical Operators
* $$ (AND), || (OR), and ! (NOT)
* || has the lowest precedence, then &&, then comparison operators, then the rest
* conditional or **ternary** operator
 
   ```
   condition ? run if condition is true : run if condition is false
   ```
## Empty Values
* **null** and **undefined** denotes the absence of a meaningful value
* values that carry no information
* many operations that don't produce a meaningful value yield undefined since they have to yield some value
## Automatic Type Conversion
* **type coercion** - JavaScript will convert value types to allow an operation to take place
* When null or undefined occurs on either side of the == operator, it produces true only if both sides are one of either null or undefined
   * this is useful when you want to test whether a value has a real value
* **strict equality/inequality** can be tested using === and !==
## Short-Circuiting of Logical Operators
* || operator - operands are converted to boolean values and returns either the original left hand side or right hand side

   ```
   console.log(null || "user") => user
   ```
* we can use this functionality to set up a default value. If the initial value can be converted to false, you will get the replacement value.
* && operator - when the value to the left is converted to false, it returns that value and otherwise it returns the value to the right

   ```
   console.log(null || "user") => null
   ```
* **short-circuit evaluation** - the right operand is only evaluated if necessary 