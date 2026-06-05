* Objects
   * encapsulate data and associated behavior
   * inherently communicates intent
   * ability to track and manage their own state across contexts
* Classes
   * blueprints for object creation
   * they hold the property and method definitions
* Structures

   ```
   struct Car {
      var make: String
      var model: String
   }

   var myCar = Car(make: "Honda", model: "Civic")
   ```
* property observers
   * property observers allow you to monitor changes in a property 

      ```
      struct Car {
         var make: String
         var model: String
         var mileage: Int {
            willSet(newMileage) {
               print("Will set mileage to \(newMileage). Current mileage is \(mileage).")
            }
            didSet(previousMileage) {
               print("Did set mileage to \(mileage). Previous mileage was \(previousMileage).")
            }
         }
      }
      ```
* computed properties
   * geters and setters

      ```
      struct Circle {
         var radius: Double

         // Computed property with both a getter and a setter
         var diameter: Double {
            get {
               return radius * 2
            }
            set(newDiameter) {
               radius = newDiameter / 2
            }
         }
      }
      ```
* Initializer
   * special method that gets called to create a new instance
   * a default initializer is provided matching the structure's properties
   * custom initializers are useful when you want to provide additional functionality

      ```
      struct Circle {
         var radius: Double
         var color: String

         // Initializer with a default parameter value
         init(radius: Double, color: String = "Red") {
            self.radius = radius
            self.color = color
         }

         func describe() {
            print("Circle with radius: \(radius) and color: \(color)")
         }
      }
      ```