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
* you can call a function by putting a parentheses after an expression that produces a function value
* the values between the parentheses are arguments that are passed into the program inside the function
## console.log Function
* console.log is used to output values
* console.log is an expression that retrieves the log property held by the console object
## Control Flow
* **conditional execution** is created using the **if** keyword
   * executes or skips a statement based on the value of a boolean expression
* **else** is used together with if to create two separate, alternative execution paths
* we can chain multiple if/else statements together
## While and Do Loops
* allows us to go back to some point in the program where we were before and repeat it with our current program state
* **while** loop
   * keeps entering statement as long as the expression produces a value that gives true when converted to a Boolean
* **do** loop
   * always executes its body at least once and it starts testing whether it should stop only after the first execution
* **for** loop
   * shorter and more comprehensive form of a while loop
   * condition for a for loop initializes the counter, checks the counter condition and updates the counter
## Breaking Out of the Loop
* **break** statement immediately cues the program to jump out of the enclosing loop
* it is sometimes needed in the absence of an end condition to prevent an infinite loop
* **continue** statement jumps control out of the body and continues with the next iteration
## Dispatching on a Value With Switch
* allows for expressing multiple cases for a condition 
* program will execute at the label that corresponds to the value given to the switch statement or at default if no matching value is found
* it will continue executing across other labels until a break statement is reached

   ```
   switch(prompt("What is the weather like?")) {
      case "rainy":
         console.log("Remember to bring an umbrella.");
         break;
      case "sunny":
         console.log("Dress lightly.");
      case "cloudy":
         console.log("Go outside.");
         break;
      default:
         console.log("Unknown weather type!");
         break;
   }
   ```
* the above switch statement will print out "go outside" for both "sunny" and "cloudy" cases  