## Introduction
* reusable pieces of code that can be exported from one program and imported for use in another program
* By separating code into modules, we can:
   * find, fix, and debug code more easily
   * reuse and recycle defined logic in different parts of our application
   * keep information private and protected from other modules
   * prevent pollution of the global namespace and potential naming collisions, by cautiously selecting variables and behavior we load into a program
## Module exports
* making modules available for use in another file
* Every JavaScript file run in Node has a local **module** object with an **exports** property used to define what should be exported from the file

  ```
  let Menu = {};
  Menu.specialty = "Roasted Beet Burger with Mint Sauce";

  module.exports = Menu; 
  ```
* any collection of data and functions can be exported as an object using **module.exports**

  ```
  module.exports = {
     specialty: "Roasted Beet Burger with Mint Sauce",
     getSpecialty: function() {
        return this.specialty;
     } 
  }; 
  ```

* use require to import exported modules,

  ```
  const Menu = require('./menu.js');

  function placeOrder() {
     console.log('My order is: ' + Menu.specialty);
  }

  placeOrder(); 
  ```

* Import the module using require() and assign it to a local variable
* Use the module and its properties within a program
## Export Default
* As of ES6, JavaScript supports a new more readable and flexible syntax
* **default export** - allows for one export per file

  ```
  let Menu = {};
  export default Menu;
  ```
* ES6 syntax is typically used for front-end development while module.exports is used for Node.js development
* **import** keyword is used for importing objects:
  
  ```
  import Menu from './menu';
  ```

* **named exports** - each export is stored in its own variable

  ```
  let specialty = '';
  function isVegetarian() {
  }; 
  function isLowSodium() {
  }; 

  export { specialty, isVegetarian };
  ```

* **named imports** - each import is stored in its own variable

  ```
  import { specialty, isVegetarian } from './menu';
  console.log(specialty);
  ```

* variables and functions can be exported upon declaration
* exports and imports can be aliased using **as** keyword
* if an export is aliased, import using aliased name
* imports can be aliased at import if not at export 