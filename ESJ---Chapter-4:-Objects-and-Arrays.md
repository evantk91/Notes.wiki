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
* numbers, strings, and booleans are **immutable** as in the values themselves cannot be changed
   * you can combine them and derive values from them
* objects are **mutable**
   * object values have different references in the same object
   * two different object can contain the _same reference_

   ```
   let object1 = {value: 10};
   let object2 = object1;
   let object3 = {value: 10};

   console.log(object1 == object2);  // => true
   console.log(object1 == object3);  // => false

   object1.value = 15;
   console.log(object2.value); // => 15
   console.log(object3.value); // => 10
   ```
* object1 and object2 reference the same object (changing object1 also changes object2)
* objects are compared by identity not by contents
* if an object is defined with a const binding, its reference _cannot change_ but its contents _can_

   ```
   const score = {visitors: 0, home: 0};
   //allowed
   score.visitors = 1;
   //not allowed
   score = {visitors: 1, home: 1}
   ```
## Arrays Loops
* Array for loops can be simplified if the counter is not explicitly used
* the loop will loop over every element of the value after the keyword **of**

   ```
   for(let entry of JOURNAL) {
      console.log(`${entry.events.length} events.`);
   }
   ```
## Other Object Related Concepts
* we can use shorthand notation to represent a key value pair such as {events: events}
* if a property name in brace notation is not followed by a value, its value is taken from the binding with the same name

   ```
   let journal = [];
   function addEntry(events, squirrel) {
      journal.push({events, squirrel});
   }
   ```
* Arrays have several built-in useful methods
   * unshift()
   * shift()
   * indexOf() - looks for a single array element
   * lastIndexOf()
   * slice()
   * concat()
* Strings have several built-in useful methods
   * slice()
   * indexOf() - can search for a string containing more than one character
   * trim()
   * padStart()
   * split()
   * join()
   * repeat()
## Rest Parameters
* useful for a function to accept any number of arguments
* the rest parameter is bound to an array containing all further arguments
  
   ```
   function max(...numbers) {
      let result = -Infinity;
      for (let number of numbers) {
         if (number > result) result = number;
      }
      return result;
   }
   ```
* you can similarly call the function using the **spread** operator
* this "spreads" out the array to be included in the function call as arguments

   ```
   let numbers = [5, 1, 7];
   max(9, ...numbers, 2);
   ```
## Math Object
* used as a container to group a bunch of related functionality
* this prevents the function from being defined globally. Having too many global bindings pollutes the namespace and can lead to accidentally overwriting binding values.
* almost never useful as a value alone
* Some useful math methods and properties:
   * Math.sin(), Math.cos(), Math.tan(), Math.acos(), Math.asin(), Math.atan()
   * Math.PI
   * Math.random()
   * Math.floor()
   * Math.ceil()
   * Math.round()
   * Math.abs()
## Destructuring
* If you know the values you are binding in an array, you can use square brackets to "look inside" of the value, binding its contents

   ```
   function phi([n00, n01, n10, n11]) {
      return (n11 * n00 - n10 * n01) / 
         Math.sqrt((n10 + n11) * (n00 + n01) * (n01 + n11) * (n00 + n10));
   }
   ```
## JSON
* objects and arrays are stored in memory as sequences of bits holding addresses of their contents
* to send data over the network we can serialize the data as **JSON**
* JSON is widely used as a data storage and communications format
* JSON is similar to JavaScript objects
   * all property names are surrounded by double quotes
   * only simple data expressions are allowed
   * no function calls or bindings

   ```
   {
      "squirrel": false,
      "events": ["work", "touched tree", "pizza", "running"]
   }
   ```
* Two useful functions:
   * **JSON.stringify()** takes a JavaScript value and returns a JSON-encoded string
   * **JSON.parse()** takes a string an converts it to the value it encodes

   ```
   let string = JSON.stringify({
      squirrel: false,
      events: ["weekend"]
   });

   console.log(string);
   // => {"squirrel":false, "events":["weekend"]}
   console.log(JSON.parse(string).events);
   // => ["weekend"]
   ``` 
