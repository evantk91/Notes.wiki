## Standard Methods
* available to any instance of the class
* can be called from inside other methods just like properties

   ```
   class Square {
      constructor(sideLength) {
         this.sideLength = sideLength;
      }

      area() {
         return this.sideLength * this.sideLength;
      }

      areaMessage() {
         return `The area of this square is ${this.area()}`;
      }
   }
   ```
* these methods provide the "behaviors" fo a class instance
## Static Methods
* class level methods that are called on the class itself
* often used in utility classes that encapsulate a set of related methods

   ```
   class CommonMath {
      static triple(number) {
         return number * number * number;
      }

      static findHypotenuse(a, b) {
         return Math.sqrt(a * a + b * b);
      }
   } 
   ```
## get keyword
* used in classes for methods which serve the specific purpose of retrieving data from an instance
* turns method into a 'pseudo-property'

   ```
   class Square {
      constructor(sideLength) {
         this.sideLength = sideLength;
      }

      get area() {
         return this.sideLength * this.sideLength;
      }
   }
   ```
* area can now be accessed as a _property_. Although, area can no longer be called as a function.
* using get is useful since it calculates data from the current property values
## set keyword
* allows us to write a method that interacts like a property being assigned a value
* adding it in conjunction with get creates a 'reassignable' pseudo-property

   ```
   class Square {
      constructor(sideLength) {
         this.sideLength = sideLength; 
      }

      get area() {
         return this.sideLength * this.sideLength; 
      }

      set area(newArea) {
         this.sideLength = Math.sqrt(newArea);
      }
   }
   ```
* We can now set the area and modify the side length based on setting the area
* using the get and set keywords, we care designing the interface for our class 
 
