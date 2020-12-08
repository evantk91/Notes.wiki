* automated test suite can give developers confidence that their products are free of errors and work as expected
* workflow:
  * write code and corresponding test
  * enter a command into a terminal to run tests
  * if app behaves as intended, all test should pass. Development is complete.
  * If it does not behave as intended, at least one test should fail. fix code and return to running tests.
* tests can provide both human-readable text and machine-executable code to serve as documentation
* tests indicate quickly if old features **regressed** after every change
## Introduction to Unit Testing
* tests document the core functionality of the code and makes sure new features do not introduce breaking changes
* comprehensive tests enable engineers to confidently change or add to existing code while knowing that their changes have not broken other features
* **unit testing** - testing small, independent units of code
* **test suite** - collection of tests all relating to a single functionality or behavior
* **unit test** - a single description about a desired behavior of code that either passes or fails
* independence of test cases is a key principle in unit testing as it allows errors to be pinpointed more specifically
* **Assertion**
   * every assertion must be met in order for a test case to pass
   * **Chai** is an assertion library often used with Mocha
      * provides functions and methods that help you compare the output of a certain test with its expected value
## Reading Tests
* Test suites are grouped together under **describe** blocks
   * describe takes a string and a callback
   * string describes the main functionality being tested
   * callback contains all the tests
* **afterEach** function is called right after all tests are run to reset between tests
   * it is important for tests to generally start from a clean slate
* Each **it** block describes a more particular behavior to test
* Each it block includes multiple assertions to test
## Introduction to Mocha
* developers use test frameworks to organize and automate tests that provide useful feedback when errors occur
* install mocha:
  * set up a javaScript project:
  * change to the directory and create a package.json
     ```
     npm init
     ```
  * install mocha packages
     ```
     npm install mocha -D
     ```
  * you can then find the packages and all their dependencies in the node_modules folder
* running mocha:
  * to call it directly from **node_modules**:
     ```
     ./node_modules/mocha/bin/mocha
     ```
  * the recommended alternative is to add a script to package.json as follows:
     ```
     "scripts": {
        "test": "mocha"
     }
     ```
  * mocha can then be run using:
     ```
     npm test
     ```
* describe and it blocks
  * group tests using the **describe** function and define test using the **it** function
  * make your test suite complete, maintainable, and expressive:
    * structure your test suite: nested groups that reflect the structure of your implementation
    * provide informative messages
  * both describe and it accept a descriptive string and a callback
    * use **describe** to resemble the structure of the implementation
    * use **it** for individual tests
    ```
    describe('Math', () => {
      describe('.min', () => {
        it('returns the argument with the lowest value', () => {
      
        });
      });
    });
    ```
* writing tests:
  * compares an expected outcome with an actual outcome
  * assert.ok() allows you to compare values and throw errors as needed
  * import assert as a Node module at the top of the file:
    ```
    const assert = require('assert');
    ```
  * call assert function as follows:
    ```
    assert.ok(a === 3);
    ```
  * tests should be separated into setup, exercise, and verify
    * setup - create objects, variables, and set conditions that your test depends on
    * exercise - execute the functionality you are testing
    * verify - check your expectations against the result of the exercise phase
    ```
    describe('.pop', () => {
       it('returns the last element in the array', () => {
          // setup
         const knightString = 'knight';
         const jediPath = ['padawan', knightString];

         // exercise
         const popped = jediPath.pop();

         // verify
         assert.ok(popped === knightString);
      })
    });
    ```
  * some tests require **teardown** - resetting any conditions that were changed
  * **hooks** are pieces of code that are executed when a certain event happens
  * hooks can be used to execute teardown even when an error occurs
## Write Expressive Tests
* an expressive test is easy to read and descriptive, useful as a form of documentation
* one way is to cLarify the verify phase
* the assert library provides methods that help you write more expressive verification code
* the functions in the assert library compare values and throw errors as needed
## assert functions
* **assert.ok**
  * if an argument passed evaluates to false, an error is thrown
  * if an argument passed evaluates to true, no error is thrown
* **assert.equal** can be used to make this more expressive
  ```
  assert.equal(landAnimals[2] == waterAnimals[2])   
  ```
* **assert.strictEqual** can be used for evaluating a strict equality
* **assert.deepEqual** can be used to compare the values within two objects
## Red-Green-Refactor
* Red
  * write tests that describe the intended behavior of implementation code
  * tests should always fail at first
  * implementation code is always written in response to a failing test
* Green
  * write enough code to make the test pass
  * executes intended behavior
* Refactor
  * clean up and optimize the code following the characteristics of a good test
  * the tests are passing and should continue to pass through this phase
## Characteristics of a Good Test
* Any changes to your test suite should increase its value in at least one of these characteristics:
  * Fast
  * Complete
  * Reliable
  * Isolated
  * Maintainable
  * Expressive
* Fast
  * unit tests are fast, while integration tests may end up taking longer
  * even a small improvement in speed can have a significant impact
* Complete
  * provides confidence that your software is working as expected
  * often in conflict with building a fast test suite
  * strategies to optimize your test suite for speed and completeness
* Reliable
  * consistent and accurate feedback
  * while addressing a bug in their codebase, the test suite is run several times
* Isolated
  * tests that run without impacting other tests in the suite
  * cleanup persisting data after you run a test
* maintainable
  * ability to add, change or remove tests with ease
  * frameworks, like Mocha, built to help you with maintainability
* expressive
  * build a test suite that is descriptive enough for another developer to read and better understand the purpose of the web application
  * it is more likely to stay up-to-date than a README or other documentation

 