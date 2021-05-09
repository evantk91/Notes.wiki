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