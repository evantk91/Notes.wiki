## Introduction
* objects allow us to group values to build more complex structures
## Data Sets
* JavaScript provides a data type specifically for storing sequences of values
* An **array** is written as a list of values, separated by commas, between square brackets

   ```
   let listOfNumbers = [2, 3, 5, 7, 11];
   ```
* first index of array is zero and the element of the array is accessed with the index
## Properties
* property can be accessed with the property name using **dot notation**

   ```
   value.x
   ```
* dot notation only works with names that are valid binding names
* property can be accessed using **bracket notation** where the expression between the brackets is evaluated to get the property name

   ```
   value[x]
   ```
* elements in an array are stored as the array's properties accessed using the index
## Methods
* **methods** - properties that contain functions
* the function has access to the value whose property we called

   ```
   let doh = "Doh";
   console.log(doh.toUpperCase());
   ```
## Objects
* arbitrary collection of properties
* each property has a name followed by a colon and a value

   ```
   let day1 = {
      squirrel: false,
      events: ["work", "touched tree", "pizza", "running"]
   };
   ```
* reading a property that does not exist will give a value of undefined
* assigning a value to a property will replace the property's value if it already exists or create a new property on the object

   ```
   day1.wolf = false;
   ```
* deleting a property is done using a unary operator

   ```
   delete day1.wolf;
   ```
* the binary operator **in** tells whether that object has a property with that name
* To find out what properties an object has, you can use **Object.keys**
* Object.assign is used to copy all properties from one object into another

   ```
   let objectA = {a: 1, b: 2};
   Object.assign(objectA, {b: 3, c:4});
   console.log(objectA);
   // {a: 1, b:3, c: 4}
   ```
* Arrays are just specialized objects for storing sequences of things
## Mutability
