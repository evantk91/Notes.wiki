## Expressions and Statements
* **expression** - fragment of code that produces a value
* **statement** - a combination of expressions that stands on its own
* statements can affect their environment such as changing variable values and printing to the console. These are called **side effects**.
* Statements end in semicolons
## Bindings
* **binding** or variable is used to catch and hold values

   ```
   let caught = 5 * 5;
   ```
* variables can be reassigned to another value
* if a variable is not assigned a value, its value is _undefined_
* variable naming
   * name must not start with a digit
   * name must not have any special characters or punctuation other than dollar signs or underscores
   * name must be a keyword used by JavaScript
## The Environment
* collection of variables and their values that exist at a given time
* When a program starts up, the environment is not empty
   * there are always variables that are part of the language standard
   * there are usually variables that provide ways to interact with the surrounding system
## Functions
* a piece of program wrapped in a value
