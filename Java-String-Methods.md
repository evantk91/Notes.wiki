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
* **equals()** - checks the equality between two strings

   ```
   String flavor1 = "Mango";
   String flavor2 = "Peach";

   flavor.equals("Mango");
   ```
* **indexOf()**
   * returns the index of the first occurence of a character or substring in a string
   * returns -1 if the character or substring is not found

   ```
   String letters = "ABCDEFGHIJKLMN";
   letters.indexOf("C");
   ```
* **charAt()** - returns the character located at a specified index

   ```
   String str = "qwer";
   str.charAt(2);
   ```
