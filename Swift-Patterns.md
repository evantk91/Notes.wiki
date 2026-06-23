* Swift types
   * statically typed language - type of a variable is known at compile time
   * statically typed languages have the advantage of
      * type safety
      * performance
      * readability
   * typealias
      * you can define a typealias for better readability
     
         ```
         typealias RGBColor = (Int, Int, Int)
         ```

      * you can add names to typealias
      
         ```
         typealias Point2D = (x: Double, y: Double)
         ```
      * you can also create alias for generic types

         ```
         typealias IntegerArray = Array<Int>
         ```
* optionals
   * allows variables to have a "no-value" state
   * prevents use of magic numbers - arbitrary value to represent a particular state
   * optionals must be unwrapped before being combined with non-optional types
      * forced unwrapping - only use when a variable is known to be non-nil
         
         ```
         var name: String? = "John"
         let unwrappedName = name!
         ```
      * optional binding

         ```
         if let unwrappedFirstName = firstName, let unwrappedLastName = lastName {
            print("Full name is \(unwrappedFirstName) \(unwrappedLastName)")
         }
         ```
      * guard - allows you to use unwrapped value in the outer scope

         ```
         func printUppercased(_ name: String?) {
            guard let unwrappedName = name else {
               print("Name is nil, cannot uppercase.")
               return
            }
            print(unwrappedName.uppercased())
         }
         ```
   * nil-coalescing
      * provides default value if the optional is nil
         
         ```
         let unwrappedName = name ?? "Unknown"
         ```
   * optional chaining
      * chaining multiple optionals together
      * chain fails gracefully if any link is nil

         ```
         if let headName = org?.department?.head?.name {
            print("Department head name is \(headName)")
         } else {
            print("Unable to retrieve department head name")
         }
         ```
* Nested types
   * enhances code organization and readability
   * namespace management - allowing for simple, generic naming
  
      ```
      struct Garden {
         struct Soil {
            var pHLevel: Double
            var moisture: Double
         }

         var currentSoil: Soil
      }
      ```
* enumerations
   * enforce type safety by restricting the values to a predefined set
   * add semantic meaning

      ```
      enum CompassDirection {
         case north
         case south
         case east
         case west
      }

      var currentDirection: CompassDirection
      currentDirection = .north
      ```
   * associated values - allows you to store additional information along with each case

      ```
      enum TaskStatus {
         case completed(String)
         case pending(Int)
      }
      ```
   * raw values - default values associated with each enum case

      ```
      enum Planet: Int {
         case mercury = 1
         case venus = 2
         case earth = 3
         // ...
      }

      let earthOrder = Planet.earth.rawValue  // Output will be 3
      ```

* Generics
   * allow you to perform the same operation on different types of data
   * function

      ```
      func functionName<T>(parameter: T) -> ReturnType {
         // function body
      }
      ```
   * the type parameter can be given a descriptive name
   * generic types
   
      ```
      struct GenericType<T> {
         var property: T
      }
      ```
   * generic enumerations
      
      ```
      enum GenericEnum<T> {
         case value(T)
      }
      ```
   *  adding constraints

      ```
      func functionName<T: SomeClassOrType>(parameter: T) {
         // function body
      }
      ```
   * **where** clause - specifies additional requirements on type parameters

      ```
      func genericFunction<T, U>(param1: T, param2: U) where T == U {
         // function body
      }
      ```

* Extensions
   * allows you to add new functionality to existing classes, structures, enumerations or protocol types
   * allows you to enhance capabilities without modifying the original source code

      ```
      extension SomeType {
         // new functionalities added here
      }
      ```

   * several reasons
      * code segmentation and organization
      * enhancing third-party libraries and SDKs
      * incremental development and testing
      * code reusability
      * improved readability
      * easier code reviews
   * type constraints
   
      ```
      extension SomeType where SomeCondition {
         // extension content
      }
      ```
   * computed properties can be added using an extension
   * note: extensions cannot add stored properties or property observers

      ```
      extension Double {
         var squared: Double {
            return self * self
         }
      }
      ```
* Protocols
   * defines a set of rules that a type must implement if it conforms to that protocol
   * protocols do not provide the implementations they merely lay out the expectations
   * example
      
      ```
      protocol Identifiable {
         var id: String { get }
         func displayID()
      }
      ```

      ```
      class Admin: Identifiable {
         var id: String

         init(id: String) {
            self.id = id
         }

         func displayID() {
            print("Admin ID: \(self.id)")
         }
      }
      ```
   * protocol inheritance
      * allows you to create a new protocol that incorporates the requirements of one or more existing protocols

         ```
         protocol Drawable {
            func draw()
         }

         protocol Colored: Drawable {
            var color: String { get set }
         }
         ```
   
