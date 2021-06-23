## Introduction
* code is written in **global scope** as the entry point to the program
* you do not need to import a separate library for functionality like input/output or string handling
## Simple Values
* **let** keyword is used for constant values
* **var** keyword is used for variable values
* value does not need to be known at compile time
* value type is **inferred** when providing a value
* type can be specified by writing it after the variable separated by a colon

   ```
   let explicitFloat: Float
   ```
* values are never converted to another type implicitly

   ```
   let label = "The width is "
   let width = 94
   let widthLabel = label + String(width)
   ```
* values can be included in strings using the following syntax

   ```
   let apples = 3
   let appleSummary = "I have \(apples) apples."
   ```
* use triple quotes for multi-line strings

   ```
   let apples = 3
   let oranges = 5
   let quotation = """
   I said "I have \(apples) apples."
   And then I said "I have \(apples + oranges) pieces of fruit."
   """
   ```
* create arrays and dictionaries using brackets
* create empty array or dictionary using initializer syntax

   ```
   let emptyArray: [String] = []
   let emptyDictionary: [String: Float] = [:] 
   ```
* you can also infer value type when you set a new value 