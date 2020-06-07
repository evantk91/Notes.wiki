## Error Stack Traces
* a printed message containing information about where the error occurred, what type of error was thrown, and a description of the error
  ```
  /home/ccuser/workspace/learn-javascript-debugging-code/app.js:1
  myVariable;
  ^

  ReferenceError: myVariable is not defined
  ```
* three questions:
  * In what line did the error occur?
  * What type of error was thrown?
  * What is the error message?
* A large part of debugging errors is recognizing which pieces of information are useful and which ones aren’t 
* Error Types:
  * Syntax Error
  * Reference Error
  * Type Error
* Error Handling Process:
  1. Run your code. Using the first error’s stack trace, identify the error’s type, description, and location.
  2. Go to the file name and line number indicated by the error stack trace. Using the error type and description, identify the bug in your code.
  3. Fix the bug and re-run your code.
  4. Repeat steps 1-3 until your code no longer throws any errors.
* Locating silent bugs caused by improper logic are determined by printing out results
  * Print out all starting variables, existing values, and arguments
  * Add console.log() statements to ensure updated variables have the values that you now expect and that the block of code is being executed
  * Fix the identified bug and run your code again
* Use google, documentation, or stack overflow for reference
## Error Handling
* the process of programmatically anticipating and addressing errors
* runtime error
  * error that occurs during the execution of the code
  * runtime errors stop the execution of the code
* JavaScript errors are objects with a name and a message property
* **Error** function - creates a custom error object
  
  ```
  Error(message string)
  ```
* an error must be thrown to halt the program
* To throw an error, use the throw keyword,

  ```
  throw Error(message)
  ```
* try...catch statement is used to anticipate and handle errors
  * try block - code that we anticipate might throw an error
  * catch block - accepts the thrown error, contains code to handle the error

    ```
    try {
       throw Error('This error will get caught');
    } catch(e) {
       console.log('The thrown error that was caught');
    }
    ```
  * handles thrown error and allows program to continue running
  * beneficial when we need to use data from an external source
