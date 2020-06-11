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