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