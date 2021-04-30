## Introduction
* Java has a built-in class for Strings
* the String class contains a lot of useful methods
* **str()** - returns the length of the string
* **concat()** - concatenates one string to the end of another string
   * Strings are immutable objects
   * we change the value by referencing a _new_ object
  
      ```
      String name = new String("Code");
      name = name.concat("cademy");
      ```