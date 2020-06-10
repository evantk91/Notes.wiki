## Introduction
* syntax extension for JavaScript
* JSX is not valid JavaScript and needs to be complied into JavaScript
* Basic unit of JSX is a JSX element

  ```
  <h1>Hello world</h1>
  ```
* JSX elements are treated as JS expressions
* JSX elements can have attributes
* JSX elements can be nested, multi-line JSX expressions are wrapped in parentheses

  ```
  const theExample = (
     <a href="https://www.example.com">
        <h1>
           Click me!
        </h1>
     </a>
  );
  ```
* JSX expression must have _exactly one outermost element_
## Rendering JSX elements
* **ReactDOM** is a library containing several React specific methods
* **ReactDOM.render()** creates a corresponding tree of DOM nodes and adds that tree to the DOM
   * the first argument is a JSX expression
   * the second argument is where the first argument is appended

   ```
   ReactDOM.render(
      <h1>Render me!</h1>, 
      document.getElementById('container')
   );
   ```

* variables can also be passed to ReactDOM.render() if the variable evaluates to a JSX expression
* ReactDOM.render() _only updates DOM elements that have changed_
## JSX Properties
* In JSX, since class is a JS keyword, **className** is used instead of class as an attribute
   
   ```
   <h1 className="big">Hey</h1>
   ```
* self-closing tag in JSX requires a slash
* code wrapped in curly braces are treated as a JavaScript expression
* variables can be accessed inside of JSX expression

  ```
  const name = 'Gerdo';
  const greeting = <p>Hello, {name}!</p>;
  ```
* commonly use variables to set attributes

  ```
  const sideLength = "200px";

  const panda = (
    <img 
      src="images/panda.jpg" 
      alt="panda" 
      height={sideLength} 
      width={sideLength} />
  );
  ```
* event listener is created by giving a JSX element a special attribute with a value of a callback

  ```
  <img onClick={myFunc} />
  ```

* JSX Conditionals:
   * **if...else** statement can be used to determine which JSX element is rendered
 
     ```
     if (user.age >= drinkingAge) {
        message = (
           <h1>
              Hey, check out this alcoholic beverage!
           </h1>
        );
     } else {
        message = (
           <h1>
              Hey, check out these earrings I got at Claire's!
           </h1>
        );
     }
     ```
  * **ternary operator** can be used within a JSX element

     ```
     const headline = (
        <h1>
           { age >= drinkingAge ? 'Buy Drink' : 'Do Teen Stuff' }
        </h1>
     );
     ```

  * **&&** - used when there is an instance when nothing is done

     ```
     const tasty = (
        <ul>
           <li>Applesauce</li>
              { !baby && <li>Pizza</li> }
              { age > 15 && <li>Brussels Sprouts</li> }
              { age > 20 && <li>Oysters</li> }
              { age > 25 && <li>Grappa</li> }
        </ul>
     );
     ```
* **.map** in JSX - used to create a list of JSX elements

   ```
   const strings = ['Home', 'Shop', 'About Me'];
   const listItems = strings.map(string => <li>{string}</li>);
   <ul>{listItems}</ul>
   ```

* **keys** are used to internally track lists. If you don't use keys when you're supposed to, React might accidentally scramble list items. list needs keys if:
   * list items have memory from one render to the next
   * list order might be shuffled

   ```
   const peopleLis = people.map((person, i) =>
      // expression goes here:
      <li key={'person_' + i}>{person}</li>
   );
   ```
* When a JSX element is compiled, the complier transforms the JSX elements using React.createElement()

  ```
  const h1 = React.createElement(
     "h1",
     null,
     "Hello, world"
  )
  ```
