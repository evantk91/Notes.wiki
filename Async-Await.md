## Introduction
* event loop allows other tasks to be executed while awaiting the completion of asynchronous actions
* callbacks encourage complexly nested code
* ES8 introduced the new syntax **async...await**
* does not introduce new functionality, it rather improves readability and scalability
## Async keyword
* indicates the function that handle asynchronous actions

  ```
  async function myFunc() {
     // Function body here
  };

  const myFunc = async () => {
    // Function body here
  };
  ```
* async functions always return a promise
* .then and .catch can be used with async functions
## Await operator
* returns the resolved value of a promise
* await pauses the execution of the async function until a given promise is resolved

  ```
  async function asyncFuncExample(){
  let resolvedValue = await myPromise();
     console.log(resolvedValue);
  }

  asyncFuncExample();
  ```
* Note: function will run without desired results if await is excluded
* multiple dependent promises can be chained as follows:

  ```
  async function asyncAwaitVersion() {
     let firstValue = await returnsFirstPromise();
     console.log(firstValue);
     let secondValue = await returnsSecondPromise(firstValue);
     console.log(secondValue);
  }
  ```
* this handles the logic for a promise in a way that reads like synchronous code
* easier to maintain and debug code
* easier to store and refer to promises further back in the chain
## Error Handling
* using along with **try...catch**, we are able to handle errors similar to synchronous code
* we can use async-await in combination with **catch** to catch asynchronous and synchronous errors
## Handling independent promises
* promises can be executed concurrently
* await is applied at output

   ```
   async function concurrent() {
      const firstPromise = firstAsyncThing();
      const secondPromise = secondAsyncThing();
      console.log(await firstPromise, await secondPromise);
   }
   ```
* alternatively, we can apply await to Promises.all(). This promise will resolve when all of the promises in the argument array have resolved.
* Promises.all allows us to take advantage of asynchronicity and has the benefit of failing fast when any one has been rejected