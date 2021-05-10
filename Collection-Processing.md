## Introduction
* processing of real world data often involves doing "work" on each member of a collection
* Collection processing method:
   * visit each element in a collection
   * test those elements with "work"
   * returns a new collection or resulting value
## Enumeration Versus Collection Processing Methods
* code can get confusing when we need to abstract out the "work" that we should apply to each element
* we need to understand:
   * capturing work using anonymous functions
   * passing arguments based on each visited element in the collection
   * gather a new collection or combine into an aggregate result
## Review of Map and Reduce
* **map** - produces a new array after "transforming" each element
   
   ```
   const mapToNegativize = function(arr) {
      let result = [];
      for(let i = 0; i < arr.length; i++) {
         result.push(arr[i] * -1);
      }
      return result;
   }
   ```

* **reduce**
   * starts with an initial value
   * we do some "work" involving each element and aggregate that work to the initial value

      ```
      const reduceToTotal = function(arr, start=0) {
         let result = start;
         for(let i = 0; i < arr.length; i++) {
            result += arr[i];
         }
         return result;
      }
      ```
* JavaScript has built in map and reduce functions, refer to documentation
## Using function callbacks
* function callbacks can be used to reduce duplication
* function callbacks are when a function expression or pointer is passed to a function

   ```
   function sayHello(name="") {
      console.log(`Hello${name}`)
   }

   let sayHola = function(name="") {
      console.log(`Hola${name}`)
   }

   functionUsingCallback(sayHello, sayHola, function(name="") {
      console.log(`Ni Hao${name}`)
   }, " Gary")

   function functionUsingCallback(en, es, zh, name) {
      en()
      es()
      zh()
   }
   ```
* In JavaScript, the correspondence to the number of parameters specified is not enforced
* The number of arguments expected is called _arity_
## Array Element Finding
* JavaScript has two methods used to locate data in an array
* **IndexOf()**
   * takes in two arguments the value searched for and the optional start position
   * returns index of the first matching element
   * returns -1 if the value is not found after the starting position
* **find()**
   * allows for passing in a callback
   * automatically iterates through array, calls callback on each value, and returns the first element that satisfies the condition
   * automatically passes three arguments to the callback: the current element of the array, the index of the current element and the array itself
   * returns the first element that satisfies the callback

      ```
      function isOdd(element, index, array) {
         return (element % 2 === 1);
      }

      [4, 6, 8, 10].find(isOdd);
      ```
   * Note: the callback does not have to use all three arguments passed to it
## forEach method
* map and reduce are the child of the forEach processing method
* We want to avoid forEach since it communicates the least to other programmers
* forEach is best used when we need to cause some sort of "side effect" such as printing information to the screen
* forEach can also be useful when you are directly mutating the input
## 