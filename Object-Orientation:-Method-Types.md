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
## Using get and set with Private Properties
* private properties should not be accessed directly  
* With get and set, we can define the 'public' facing methods for updating a 'private' property:

   ```
   class Square {
      constructor(sideLength) {
         if (sideLength > 0) {
            this.sideLength = sideLength;
         } else {
            throw new Error('A square cannot have negative side length');
         }
      }

      get sideLength() {
         this._sideLength;
      }

      set sideLength(sideLength) {
         if(sideLength > 0) {
            this._sideLength = sideLength;
         } else {
            throw new Error('A Square cannot have negative side length');
         }
      } 
   }
   ```
* we can design our class to be more resistant to unwanted changes
## When to Use get or set
* get or set does not introduce extra functionality
* we use get and set to create the public interface for interacting with the class
* In JavaScript, all class methods and properties are exposed 'publicly'. Using get and set is purely a design choice.