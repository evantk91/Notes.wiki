## Introduction
* In Java, we specify the type of information 
* primitive datatypes: int, double, boolean
## int data type
* holds positive numbers, negative numbers, and zero
* allows values between -2,147,483,648 and 2,147,483,647 inclusive

   ```
   int numComments = 5;
   ```
## double data type
* stores decimal numbers as well as very large or small numbers
   
   ```
   double price = 8.99;
   ```
## boolean data type
* declare a boolean type as follows:

   ```
   boolean javaIsACupOfCoffee = false;
   ```
## char data type
* declare a char type as follows:

   ```
   char grade = 'A';
   ```
## Strings
* strings are objects rather than primitive data types and have built in behavior
* strings can be declared with a literal or by creating a new object

   ```
   String greeting = "Hello World";
   Srting salutation = new String("Hello World");
   ```
## Static checking
* Java programs will not compile variable is assigned value of incorrect type
* static typing helps prevent runtime errors resulting in safer code
## Variable Naming
* naming is used to make code clear, readable, and maintainable
* case sensitive
* names start with a letter, $, or _
* variables of more than one word are camel-cased
## Operations
* data type of an expression is determined by the resulting value
* Addition and subtraction:
   * we can add and subtract double and int data type
   * we can increment and decrement using ++ and --
* Multiplication and Division:
   * division with integers - any remainder is lost
   * result is floored to remove the decimal
* Compound assignment operators (+=, -=, *=, /=, %=)
* Order of operations (parentheses => multiplication => division => modulo => addition => subtraction)
* relational operators evaluate to boolean values (>, <, ==, !=)
* Strings 
   * comparison uses built in method **.equals()**
   * concatenation using +
* using final keyword, declares a variable that cannot be manipulated
   

  
