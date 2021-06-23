* Use **class** followed by the class's name to create a class

   ```
   class Shape {
      var numberOfSides = 0
      func simpleDescription() -> String {
         return "A shape with \(numberOfSides) sides."
      }

      func incrementSides(number: Int) -> Int {
         numberOfSides += number
         return numberOfSides
      }
   }

   var shape = Shape()
   shape.numberOfSides = 7
   shape.incrementSides(number: 3)
   ```

* use **init** to create an initializer to set up the class when an instance is created
   * every property needs a value assigned either in its declaration or in the initializer
   * **deinit** can be used to create a deinitializer if you need to perform cleanup before the object is deallocated

   ```
   class NamedShape {
      var numberOfSides: Int = 0
      var name: String

      init(name: String) {
         self.name = name
      }
   }
   ```

* **subclasses** include their superclass name after their class name, separated by a colon
   * no requirement for classes to subclass any standard root class
   * methods that override the superclass's implementation are marked with **override** (overriding without an override is detected as an error)
   * the complier also detects methods with override that don't actually override any methods

      ```
      class Square: NamedShape {
         var sideLength: Double

         init(sideLength: Double, name: String) {
            self.sideLength = sideLength
            super.init(name: name)
            numberOfSides = 4
         }

         func area() -> Double {
            return sideLength * sideLength
         }

         override func simpleDescription() -> String {
            return "A square with sides of length \(sideLength)."
         }
      }
      ``` 
* properties can have getters and setters

   ```
   class EquilateralTriangle: NamedShape {
      var sideLength: Double = 0.0

      init(sideLength: Double, name: String) {
         self.sideLength = sideLength
         super.init(name: name)
         numberOfSides = 3
      }

      var perimeter: Double {
         get {
            return 3.0 * sideLength
         }
        
         set {
            sideLength = newValue / 3.0
         }
      }

      override func simpleDescription() -> String {
         return "An equilateral triangle with sides of length \(sideLength)."
      }
   }
   ```
* we can set up code that is run before (**willSet**) or after (**didSet**) setting the new value

   ```
   class TriangleAndSquare {
      var triange: EquilateralTriangle {
         willSet {
            square.sideLength = newValue.sideLength
         }
      }

      var square: Square {
         willSet {
            triangle.sideLength = newValue.sideLength
         }
      }

      init(size: Double, name: String) {
         square = Square(sideLength: size, name: name)
         triangle = EquilateralTriangle(sideLength: size, name: name)
      }
   }
   ```
* you can indicate optional methods, properties and subscripting using ? before the optional value  