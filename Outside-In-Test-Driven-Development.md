## Introduction
* approach to development using a full test suite
* avoids decision paralysis that can slow development, lead to extended deadlines, and incomplete implementation
## Red, Green, Refactor
* Test Driven Development - process of writing test before implementation
* Red, Green, Refactor
   * write test before implementation exists you start in "red"
   * write the minimum implementation code to get your test to pass
   * once in green, consider whether implementation is best or most efficient, refactor code with confidence that code works
## Outside-in TDD
* a failing test does not always inform you to write new implementation code
* you may need to implement new functionality at a different level
* start at view and work your way toward the database
   * you restart RGR if test pushes you to a lower level
   * if you have addressed the reason for dropping to the layer, you can start working your way back up
## Refactoring the test suite
* refactoring will vary based on the size and types of test in your suite
* optimize the suite for confidence and speed
* consider the following questions:
   * How much longer does it take to run my test suite with these new tests?
   * Is the additional amount of time that your test suite takes to run acceptable?
   * Is there overlap between any of my new tests?
   * Is there overlap between new tests and existing tests?