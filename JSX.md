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