## Scope
* where values and functions can be accessed
* block scoped variables:
  * only accessible in their block or nested blocks
  * const and let are block scoped variables
* global variables:
  * declared outside of blocks or functions
  * accessible throughout the program
  * accessible in smaller scopes
  * best practice to keep global variables to a minimum
## Arrays
* arrays are accessed by index values
* length property indicates the number of elements in array
* **.push()** adds elements to end of array
* **.pop()** removes the last element from an array and returns the element
* arrays are mutable and contents can be manipulated even if declared with const
## Loops
* **for** loop - set initialization, stopping condition, and iteration statement
* **while** loop - executed as long as specified condition evaluates to true
* **do...while** loop - executes a block of code once, checks if a condition is true, and then repeats the loop as long as the condition is true
* **break** keyword is used to exit the loop immediately
## Iterators
* functions can be assigned as values to variables
* functions can be passed into other functions as parameters or returned from them as well
  ```
  const isEven = (n) => {
     return n % 2 == 0;
  }

  let printMsg = (evenFunc, num) => {
     const isNumEven = evenFunc(num);
     console.log(`The number ${num} is an even number: ${isNumEven}.`)
  }

  // Pass in isEven as the callback function
  printMsg(isEven, 4); 
  // Prints: The number 4 is an even number: True.
  ```
* **.forEach()** - executes a callback on each of the elements in an array
  ```
  const numbers = [28, 77, 45, 99, 27];

  numbers.forEach(number => {  
    console.log(number);
  }); 
  ```
* **.map()** - executes callback on each element in an array. returns new array made up of the return values. original array does not get altered.
  ```
  const finalParticipants = ['Taylor', 'Donald', 'Don', 'Natasha', 'Bobby'];

  const announcements = finalParticipants.map(member => {
    return member + ' joined the contest.';
  })

  console.log(announcements);
  ```
* **.filter()** - executes a callback function on each element, returns only elements for each elements where callback returns true. Returned array is a new array with elements for which callback returns true.
  ```
  const randomNumbers = [4, 11, 42, 14, 39];
  const filteredArray = randomNumbers.filter(n => {  
     return n > 5;
  });
  ```
* **.reduce()** - iterates through an array and returns a single value. callback takes in two parameters: an accumulator and current element.
  ```
  const arrayOfNumbers = [1, 2, 3, 4];

  const sum = arrayOfNumbers.reduce((accumulator, currentValue) => {  
    return accumulator + currentValue;
  });

  console.log(sum); // 10
  ```
## Objects
* stores unordered key-value pairs
* keys are unique, but values are not
* key-value pairs are also referred to as _properties_
* **dot notation** is used to access values. chaining key names can be used to access nested values
* **delete** operator can be used to delete properties
* objects are **mutable**
* objects may have property values that are functions known as **object methods**
* objects are passed _by reference_ and therefore accessible and mutable
  ```
  const origNum = 8;
  const origObj = {color: 'blue'};

  const changeItUp = (num, obj) => {
    num = 7;
    obj.color = 'red';
  };

  changeItUp(origNum, origObj);

  // Will output 8 since integers are passed by value.
  console.log(origNum);

  // Will output 'red' since objects are passed 
  // by reference and are therefore mutable.
  console.log(origObj.color);
  ```
* **for...in** loop can be used to iterate over the keys of an object
  ```
  let mobile = {
    brand: 'Samsung',
    model: 'Galaxy Note 9'
  };

  for (let key in mobile) {
    console.log(`${key}: ${mobile[key]}`);
  }
  ```
* **this** keyword is used to access properties of the object
* when a function is defined outside of an object, this refers to the global object
* arrow functions do not have their own this context. Thus, using this with arrow functions is generally a poor choice.
* **getter and setter methods**:
  * offer a way to intercept property access and assignment
  * allow for additional actions to be performed before changes go into effect
    ```
    const myCat = {
       _name: 'Snickers',
       get name(){
          return this._name
       },
       set name(newName){
          //Verify that newName is a non-empty string before setting as name property
          if (typeof newName === 'string' && newName.length > 0){
             this._name = newName; 
          } else {
             console.log("ERROR: name must be a non-empty string"); 
          }
       }
    }
    ```
* **factory functions** accept parameters in order to customize the returned object
    ```
    const dogFactory = (name, age, breed) => {
       return {
          name: name,
          age: age,
          breed: breed,
          bark() {
             console.log('Woof!');  
          }
       };
    };
   ```
* **destructuring assignment** allows object properties to be extracted into specific variables
   ```
   const rubiksCubeFacts = {
      possiblePermutations: '43,252,003,274,489,856,000',
      invented: '1974',
      largestCube: '17x17x17'
   };

   const {possiblePermutations, invented, largestCube} = rubiksCubeFacts;
   ```
* **shorthand property name syntax** - object is created with properties that match variables which already exist
   ```
   const activity = 'Surfing';
   const beach = { activity };
   console.log(beach); // { activity: 'Surfing' }
   ``` 