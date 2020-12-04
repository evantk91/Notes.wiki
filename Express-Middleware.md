## Introduction
* developers have cultural notions of _code quality_
* maintaining and updating code takes much more of a developer's time than production
   * naming variables consistently to improve the readability of a codebase
   * avoid duplication of code within a codebase
      * code duplication is an invitation for bugs since flaws are repeated
* In express, we compose functionality using **middleware functions**
## DRY (Dont Repeat Yourself
* If a program performs a similar function, we can refactor the code into a function
* We can set up **middleware** to perform logic between the server receiving a request and sending a response
* app.use() takes a callback function that is called for every received request

   ```
   app.use((req, res, next) => {
      console.log('Request received');
   });
   ``` 
* Express is composed primarily of these middleware functions
* middleware performs routing for each separate endpoint and application logic
