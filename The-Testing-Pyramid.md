## Introduction
* purpose of a test suite is to catch errors before you deploy changes to your web application
* a test suite can become bloated or ineffective
* testing pyramid - framework for designing a test suite that optimizes for speed and confidence
## Integration and Unit Tests
* **unit tests** - isolated and fast test that check one small behavior within your web application
   * only gives confidence that a small slice of your system is working
* **system tests** - group of fully integrated tests that exercise your entire web application
   * slow and less descriptive
   * provides confidence that a large slice of your system is working
* **integration tests** include everything in the spectrum between _unit_ and _system_ tests
## Testing Pyramid
* the goal of a testing suite is to provide you with confidence that your application works as intended and in a timely fashion
* structure:
   * **browser level** integration tests sit on top
      * fewest number of test
      * slower in nature and more expensive
   * **server level** integration tests sit in the middle
      * moderate level of confidence
      * interact with model or database
      * more expensive and provide less specific error messages than model tests
   * **model** tests sit at the bottom
      * exercise a smaller portion of the stack
      * most specific feedback
      * lowest level of confidence
* it is important to think critically about the tests you write at each layer