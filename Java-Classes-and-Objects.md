## Introduction
* allows creation of custom data type
* **class** is a specification of the new data type (defines attributes and functionality)
* **object** is an instance of the class
* programs are built around objects and their interactions
## Classes in Java
* Java has predefined classes such as System
* Example custom class:

   ```
   public Class Car {
   //scope of Car starts after curly brace
      public static void main(String[] args) {
         //scope of main() starts after curly brace

         //program tasks   
      }
      //scope of main() ends after curly brace    
   }
   ///scope of Car class ends after curly brace
   ```
* _public_ is an access level modifier that allows other classes to interact with this class