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
