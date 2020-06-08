## Introduction
* asynchronous operation - allows the computer to “move on” to other tasks while waiting for the asynchronous operation to complete
* time-consuming operations don’t have to bring everything else in our programs to a halt
* JavaScript allows us to execute other tasks while awaiting their compile
* **Promise** - object representing the eventual outcome of an asynchronous operation
* Promise can have three states: pending, fulfilled, rejected
* Construct a new promise with the following,
   
   ```
   const executorFunction = (resolve, reject) => { };
   const myFirstPromise = new Promise(executorFunction);
   ```
   * **executor** function generally starts an asynchronous operation and dictates how the promise should be settled
   * executor is passed two functions as arguments resolve and reject
   * **resolve()** will change the promise’s status from pending to fulfilled, and the promise’s resolved value will be set to the argument passed into resolve()
   * **reject()** will change the promise’s status from pending to rejected, and the promise’s rejection reason will be set to the argument passed into reject()
## Handling Promise Objects
* setTimeout() - node API that uses callback functions to schedule tasks to be performed after a delay in milliseconds)

   ```
   const delayedHello = () => {
      console.log('Hi! This is an asynchronous greeting!');
   };

   setTimeout(delayedHello, 2000);
   ```

* Asynchronous JavaScript runs on an event loop
  * After the delay, the callback is added to the queue
  * Before it can run, synchronous code in front in the queue will run
  * Then, the callback is executed when it is reached in the queue
* **.then()** - executes after promise settles
  * takes two callback functions
    * success handler - contains logic for promise resolving
    * failure handler - contains logic for promise rejecting
  * always returns a promise
  * returns a promise with the same settled value if no appropriate handler was provided
  
     ```
     let prom = new Promise((resolve, reject) => {
        let num = Math.random();
        if (num < .5 ){
           resolve('Yay!');
        } else {
           reject('Ohhh noooo!');
        }
     });

     const handleSuccess = (resolvedValue) => {
        console.log(resolvedValue);
     };

     const handleFailure = (rejectionReason) => {
        console.log(rejectionReason);
     };

     prom.then(handleSuccess, handleFailure);
     ```
* **.catch()** - used as a failure handler after the then

     ```
     prom
        .then((resolvedValue) => {
           console.log(resolvedValue);
        })
        .catch((rejectionReason) => {
           console.log(rejectionReason);
        });
     ```
* **composition** - process of chaining promises together

     ```
     firstPromiseFunction()
        .then((firstResolveVal) => {
           return secondPromiseFunction(firstResolveVal);
        })
        .then((secondResolveVal) => {
           console.log(secondResolveVal);
        });
     ```
* **common pitfalls:**
  * avoid nesting promises instead of chaining
  * forgetting to return a promise (since this wont cause an error it can be difficult to debug)
* promise composition is a great way to handle situations where asynchronous operations depend on each other or execution order matters
* **Promise.all()** is used to run promises concurrently when order of execution does not matter
  * accepts an array of promises and returns a single promise
  * if every promise resolves, an array containing the resolve value from each promise is returned
  * if any promise is rejected, single promise is returned with reason promise was rejected


   ```
   let myPromises = Promise.all([returnsPromOne(), returnsPromTwo(), returnsPromThree()]);

   myPromises
   .then((arrayOfValues) => {
      console.log(arrayOfValues);
   })
   .catch((rejectionReason) => {
      console.log(rejectionReason);
   });
   ```