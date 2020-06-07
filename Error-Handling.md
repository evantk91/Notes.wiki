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