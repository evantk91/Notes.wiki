## Testing Pyramid
* As the size of a codebase and number of users grow, the cost of bugs compounds
* a test suite can be added to the codebase to mitigate the frequency of costly bugs
* testing pyramid is a framework for designing a test suite for speed and confidence
* Most full stack applications include:
  * the view that appears in a user's web browser
  * a server that handles HTTP requests
  * a database that stores information about user interactions
* Different types of tests:
  * **unit tests** - isolated and fast tests that check one small behavior
  * **system tests**
    * a group of fully integrated tests that exercise your entire web application
    * slow and less descriptive but provides you with confidence that part of your system is working
  * **integration tests**
    * between unit tests and system tests
    * exercise multiple parts of the web application in different layers
    * faster than system test, slower than unit tests
* number and types of unit and integration tests form the **testing pyramid**
## Outside-In Test-Driven Development
* a failing test does not always inform you to write new implementation code
* it may require you to implement new functionality at a different level
* start at the top of the stack and work your way down
* restart TDD cycle until you need to drop to another layer or address the reason for dropping to the current layer



