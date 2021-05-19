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
