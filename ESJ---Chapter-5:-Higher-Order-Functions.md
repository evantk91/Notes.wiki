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
