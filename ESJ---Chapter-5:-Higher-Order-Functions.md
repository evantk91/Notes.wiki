## Introduction
* a large program is costly due to complexity
* a large program provides a lot of space for bugs to hide
* we can abstract away details into external functions
## Abstraction
* abstractions hide details and give us the ability to talk about programs at a higher level
* it is a useful skill to notice when we are working at too low a level of abstraction
## Abstracting Repetition
* we can write a program for repeating console logs

   ```
   function repeatLog(n) {
      for(let i = 0; i < n; i++) {
         console.log(i);
      }
   }
   ```
* we can generalize this for any action

   ```
   function repeat(n, action) {
      for(let i = 0; i < n; i++) {
         action(i);
      } 
   }
   ```
* we can pass the repeat function a function value

   ```
   repeat(5, i => labels.push(`Unit ${i + 1}`));
   ```
## Higher-Order Functions
* functions that operate on other functions either by taking them as arguments or by returning them
* allows us to abstract over _actions_ not just values
* we can have functions that create new functions

   ```
   function greaterThan(n) {
      return m => m > n;
   }
   let greaterThan10 = greaterThan(10);
   console.log(greaterThan10(11)); //=> true
   ```
* we can have functions that change other functions

   ```
   function noisy(f) {
      return (...args) => {
         console.log("calling with", args);
         let result = f(...args);
         console.log("called with", args, ", returned", result);
         return result;
      }
   }

   noisy(Math.min)(3, 2, 1);
   // => calling with [3, 2, 1]
   // => calling with [3, 2, 1], returned 1
   ```

* we can write functions that provide new types of control flow

   ```
   function unless(test, then) {
      if(!test) then();
   }

   repeat(3, n => {
      unless(n % 2 == 1, () => {
         console.log(n, "is even");
      });
   });
   ```
## Filtering Function
* One area where higher-order functions shine is data processing
* to filter out elements that don't pass a test, we can use the following

   ```
   function filter(array, test) {
      let passed = [];
      for(let element of array) {
         if(test(element)) {
            passed.push(element);
         }
      }
      return passed;
   }

   filter(SCRIPTS, script => script.living);
   ```
* this function is a pure function and does not modify the array it is passed in
## Transforming with Map
* the **map** method transforms an array by applying a function to all its elements and building a new array from the returned values
* the new array will have the same length as the input array

   ```
   function map(array, transform) {
      let mapped = [];
      for(let element of array) {
         mapped.push(transform(element));
      }
      return mapped;
   }

   map(rtlScripts, s => s.name);
   ```
## Summarizing with Reduce
* another common operation is computing a single value from the array
* summing a collection, finding the script with the most characters can be done with **reduce**
* it builds a value by repeatedly taking a single element from the array and combining it with the current value

   ```
   function reduce(array, combine, start) {
      let current = start;
      for(let element of array) {
         current = combine(current, element);
      }
      return current;
   }

   reduce([1, 2, 3, 4], (a, b) => a + b, 0);
   ```
* we can use reduct to repeatedly compare elements

   ```
   SCRIPTS.reduce((a, b) => {
      return characterCount(a) < characterCount(b) ? b : a;
   });
   ```
## Composability
* Higher order functions allow you to compose operations
* lets write code to find the average year of origin for living and dead scripts in the data set

   ```
   function average(array) {
      return array.reduce((a, b) => a + b) / array.length;
   }

   Math.round(average(SCRIPTS.filter(s => s.living).map(s => s.year)));
   Math.round(average(SCRIPTS.filter(s => !s.living).map(s => s.year)));
   ```
* writing the computation in this way makes the code a lot more organized and readable
* intermediate results can be picked out coherently
* **readability** comes at the cost of **efficiency**

   
