## Introduction
* small, reuseable chunk of code that is responsible for one job
* we need to import the react object that contains the methods needed to use React
  
  ```
  import React from 'react';
  ```

* methods imported from 'react-dom' are for interacting with the DOM

  ```
  import ReactDOM from 'react-dom';
  ```
* methods imported from 'react' are for purely react purposes
## Component Class
* every component comes from a component class
* a component class creates components
* to make a component class, use a base class: **React.Component**
* your component class is a _subclass_ of React.Component

   ```
   class ComponentName extends React.Component {

   }
   ```
* when you declare a new component class, class names must begin with **capital letters**
## Render Function
* component class needs a set of instructions to build the components
* render function is included in the component class that returns a JSX element:
  
   ```
   class MyComponentClass extends React.Component {
      render() {
         return <h1>Hello world</h1>;
      }
   }
   ```
* whenever a component is made, that component _inherits_ all the methods of the class
* To render a component, the component is passed to ReactDOM.render():

   ```
   ReactDOM.render(
      <MyComponentClass />, 
      document.getElementById('app')
   );
   ```
* the component will call its _inherited render_ method which will return the JSX element
* ReactDOM.render() will then take the JSX element and add it to the virtual DOM
## JSX Syntax with Components
* multi-line JSX expression should be wrapped in parentheses as shown below
* JavaScript is often injected into JSX inside of a render function

  ```
  const redPanda = {
     src: 'https://upload.wikimedia.org/wikipedia/commons/b/b2/Endangered_Red_Panda.jpg',
     alt: 'Red Panda',
     width:  '200px'
  };

  class RedPanda extends React.Component {
     render() {
        return (
           <div>
              <h1>Cute Red Panda</h1>
              <img 
                 src={redPanda.src}
                 alt={redPanda.alt}
                 width={redPanda.width} />
           </div>
        );
     }
  }

  ```

* any logic calculations must be performed inside the render function

  ```
  class Random extends React.Component {
     render() {
        const n = Math.floor(Math.random() * 10 + 1);
        return <h1>The number is {n}!</h1>;
     }
  }
  ```
## this keyword
* refers to an instance of the class
* more generally, this refers to the object on which the enclosing method is called

  ```
  class IceCreamGuy extends React.Component {
     get food() {
        return 'ice cream';
     }

     render() {
        return <h1>I like {this.food}.</h1>;
     }
  }
  ```
## Event Listeners in Components
* event listener are defined on the render function
* event handler is defined in the class definition outside of the render()

  ```
  class MyClass extends React.Component {
     myFunc() {
        alert('Stop it.  Stop hovering.');
     }

     render() {
        return (
           <div onHover={this.myFunc}>
           </div>
        );
     }
  }
  ```