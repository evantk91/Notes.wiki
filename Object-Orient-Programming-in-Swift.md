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
      * default values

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
      * perform calculations

         ```
         struct Temperature {
            var celsius: Double
            var fahrenheit: Double

            // Custom initializer that takes only Celsius and calculates Fahrenheit
            init(celsius: Double) {
               self.celsius = celsius
               self.fahrenheit = celsius * 9 / 5 + 32
            }

            // Custom initializer that takes only Fahrenheit and calculates Celsius
            init(fahrenheit: Double) {
               self.fahrenheit = fahrenheit
               self.celsius = (fahrenheit - 32) * 5 / 9
            }
         }
         ```
* Value types vs reference types
   * structures are value types, classes are reference types
   * value is copied for value types
   * reference types use a reference to the same existing instance

      ```
      struct Car {
         var make: String
         var model: String
      }

      var myCar = Car(make: "Honda", model: "Civic")
      var anotherCar = myCar
      anotherCar.make = "Ford"

      print(myCar.make)      // Prints "Honda"
      print(anotherCar.make) // Prints "Ford"
      ```

      ```
      class Car {
         var make: String
         var model: String

         init(make: String, model: String) {
            self.make = make
            self.model = model
         }
      }

      var myCar = Car(make: "Honda", model: "Civic")
      var anotherCar = myCar // anotherCar is now a reference to the same Car object as myCar
      anotherCar.make = "Ford"

      print(myCar.make)      // Prints "Ford"
      print(anotherCar.make) // Prints "Ford"
      ```
   * when you assign a reference type to another variable, both variables point to the same memory location
* Class inheritance
   * classes support inheritance and structs do not
   * subclass inherits all the properties and methods of the superclass

      ```
      class MusicalInstrument {
         var name: String
         var family: String

         init(name: String, family: String) {
            self.name = name
            self.family = family
         }

         func play() {
            print("Playing the \(name).")
         }
      }

      class StringInstrument: MusicalInstrument {
         var numberOfStrings: Int

         init(name: String, family: String, numberOfStrings: Int) {
            self.numberOfStrings = numberOfStrings
            super.init(name: name, family: family)
         }

         func tune() {
            print("Tuning the \(name).")
         }
      }
      ```
   * overriding methods and properties

      ```
      class StringInstrument: MusicalInstrument {
         // properties and initializers...

         override func play() {
            print("Plucking the strings of the \(name).")
         }
      }
      ```
      * we can also extend methods
 
          ```
          override func clean() {
             print("Loosening the strings before cleaning the \(name).")
             super.clean()
          }
          ```

* interface and implementation
   * **interface** is how you interact with an object, serves as a data contract
   * **implementation** is how each method works and how each property is stored
   * separation is important for encapsulation, ease of use, and collaboration
* Access control
   * **private** keyword - restricts use of an entity to the scope in which its defined
   * **final** keyword - cannot be overridden by any subclass
* Type properties and methods
   * shared across all instances of the type
   * use **static** for final type properties, and use **class** for overridable computed properties
   * useful when there is
      * shared state
      * utility functions
      * constants
* container types
   * data structures that hold a collection of items
   * subscript keyword - define custom accessors

      ```
      class Playlist {
         private var songs: [String]

         init(songs: [String]) {
            self.songs = songs
         }

         subscript(index: Int) -> String {
            get {
               return songs[index]
            }
            set {
               songs[index] = newValue
            }
         }
      }
      ```
* Deinitialization
   * process that occurs just before an instance is deallocated from memory
   * property of class instances and not structures
   * Automatic reference counting
      * when you create an instance, ARC allocates memory to store info about that instance
      * ARC keeps track of the number of instances
      * when references drop to zero, ARC frees up memory used by the object
      * ****deinit**** serves as a hook to clean up any resources the object was managing

         ```
         class LogFile {
            var fileHandle: FileHandle? // hypothetical FileHandle class

            init?() {
               // Open the file for writing; return nil if it fails
               if let handle = FileHandle(forWritingAtPath: "logfile.txt") {
                  self.fileHandle = handle
               } else {
                  return nil
               }
            }

            func writeLog(_ message: String) {
               // Convert string to data and write to file
               if let data = message.data(using: .utf8) {
                  fileHandle?.write(data)
               }
            }

            deinit {
               // Close the file
               print("LogFile is being deinitialized. Closing file.")
               fileHandle?.closeFile()
            }
         }
         ```