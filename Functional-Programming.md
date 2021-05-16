## Introduction
* process of building software by composing pure functions, avoiding shared state, mutable data, and side-effects
* declarative rather than imperative, application state flows through pure functions
* tends to be more concise, more predictable and easier to test
## Pure Function
* function where given the _same_ inputs always returns the _same_ output
* no associated side effects
* **referential transparency**
   * you can replace a function call with its resulting value without changing the meaning of the program
   * if the function has side effects such as logging to the console, it does not have **referential transparency** 
* pure functions must not rely on or alter any external mutable state
## Function Composition
* the process of combining two or more functions in order to produce a new function
* important step towards understanding how software is constructed using functional programming
## Shared State
* any variable, object or memory space that exists in a shared scope or as the property of an object being passed between scopes
* functional programming avoids shared state
* functional programming relies on immutable data structures and pure calculations to derive _new data_ from _existing data_
* the problem with shared state is that in order to understand the effects of a function, you need to know the entire history of every shared variable that the function uses or affects
* another common problem is changing the order in which functions are called can cause failures 
* **removing function call timing dependency can eliminate an entire class of bugs**
## Immutability
* **immutable** object is an object that cannot be modified after creation
* without immutability, data flow can be lossy
* immutable objects can be created by freezing the object

   ```
   const a = Object.freeze({
      foo: 'Hello',
      bar: 'world',
      baz: '!'
   });
   ```
* **trie** data structures are special immutable data structures
   * **structural sharing** is used to share reference memory locations for all the parts of the object which are unchanged after an object has been copied by an operator
   * several libraries take advantage of tries
## Side Effects
* any application state change that is observable outside the function other than its return value
* side effects are mostly avoided in functional programming
* side effect actions need to be _isolated_
## Reusability Through Higher Order Functions
* first class functions allow us to treat functions as data
* higher order function is any function which takes a function as an argument, returns a function or both
* higher offer functions are used to:
   * abstract or isolate actions, effects, or sync flow control
   * create utilities which can act on a wide variety of data types
   * partially apply a function to its arguments or create a curried function for the purpose of reuse or function composition
   * take a list of functions and return some composition of those input functions
## Containers, Functors, Lists, and Streams
* **functor** - a container which has an interface which can be used to apply a function to the values inside it
* in the case of Array.prototype.map(), the functor is an array
* we can abstract the data type from the mapping utility to make map() usable with any data type
## Declarative vs. Imperative
* functional programming is a **declarative** paradigm meaning that the program logic is expressed without explicitly describing the flow control
* **imperative** programming spend lines of code describing the specific steps used to achieve the desired results
* imperative:

   ```
   const doubleMap = numbers => {
      const doubled = [];
      for(let i = 0; i < numbers.length; i++) {
         doubled.push(numbers[i] * 2);
      }
      return doubled;
   };

   console.log(doubleMap([2, 3, 4]));
   ```
* declarative:
 
   ```
   const doubleMsp = numbers => numbers.map(n => n * 2);

   console.log(doubleMap([2, 3, 4]));
   ```
* declarative code relies on expressions which are evaluated to some value and the resulting value is used

