## Introduction
* React components will often need dynamic information in order to render
* components get dynamic information using state and props
* unlike props, a component's state is not passed from other components. Rather, it decides its own state.
* set state for a component class as follows:
  
   ```
   class Example extends React.Component {
      constructor(props) {
         super(props);
         this.state = { mood: 'decent' };
      }

      render() {
         return <div></div>;
      }
   }
   ```
* state can also be set without the constructor and super methods as follows

   ```
   class Example extends React.Component {
      state = {
         mood: 'decent'
      }

      render() {
         return <div></div>;
      }
   }
   ```
## Setting State
* Just like with props, a component's state can be accessed by any property defined inside a component class using **this.state**

   ```
   class TodayImFeeling extends React.Component {
      constructor(props) {
         super(props);
         this.state = { mood: 'decent' };
      }

      render() {
         return (
            <h1>
               I'm feeling {this.state.mood}!
            </h1>
         );
      }
   }
   ```
* **this.setState()** takes an object and merges the object with the component's current state
* if there are properties in the current state that are not part of the object, these properties are unaffected
* this.setState is commonly called in a function that wraps the call

  ```
  class Example extends React.Component {
     constructor(props) {
        super(props);
        this.state = { weather: 'sunny' };
        this.makeSomeFog = this.makeSomeFog.bind(this);
     }

     makeSomeFog() {
        this.setState({
           weather: 'foggy'
        });
     }
  }
  ```
* the event handler loses its this when called due to the way the event handler is bound in JavaScript
* we must bind the event handler to this keyword 

  ```
  this.makeSomeFog = this.makeSomeFog.bind(this)
  ```
* you cant call **this.setState()** inside of a render function
   * any time this.setState is called, render() is automatically called as soon as the state has changed
   * calling this.setState within render() would result in an infinite loop
## Stateful Components vs. Stateless Components
* Stateful components store state

   ```   
   class Parent extends React.Component {
      constructor(props) {
         super(props)
         this.state = { name: 'Frarthur' }
      }

      render() {
         return <div></div>;
      }
   }
   ```
* Stateless components receive state from the parent

   ```
   export class Child extends React.Component {
      render() {
         return <h1>{`Hey, my name is ${this.props.name}!`}</h1>;  
      }
   }
   ``` 

* To pass state from parent to child, import child component and pass state as a prop to child

   ```
   import { Child } from './Child';

   class Parent extends React.Component {
      constructor(props) {
         super(props)
         this.state = { name: 'Frarthur' }
      }

      render() {
         return <Child name={this.state.name} />;
      }
   }
   ```

* We can pass the entire object using the **spread operator** 
   ```
   state = {
      key1: 'val1',
      key2: 'val2'
   }

   <Child {...this.state} /> is equivalent to <Child key1={this.state.key1} key2={this.state.key2} />
   ```
* a component should only update its state _never_ its props sent from other components
## Updating State of Parent through Child
* event handler is defined in Parent that updates state using this.setState()
* the parent component binds the newly-defined method to the current instance of the component 
in its constructor (this can be avoided using arrow functions for event handler)
* parent passes event handler down to child
* child receives passed down function and uses it as an event handler. The event handler updates
Parent's state.

  ```
  import { ChildClass } from './ChildClass';

  class ParentClass extends React.Component {
     constructor(props) {
        super(props);
        this.state = { totalClicks: 0 };
        this.handleClick = this.handleClick.bind(this);
     }

     handleClick() {
        const total = this.state.totalClicks;
        this.setState(
           { totalClicks: total + 1 }
        );
     }

     render() {
        return (
           <ChildClass onClick={this.handleClick} />
        );
     }
  }

  export class ChildClass extends React.Component {
     render() {
        return (
           <button onClick={this.props.onClick}>
              Click Me!
           </button>
        );
     }
  }
  ```
* when an event handler needs a value passed in as an argument to change state, a handleEvent function needs to be defined in the child component
* This function will take in the event object, extract the information, and call the event handler

  ```
  export class Child extends React.Component {
     constructor(props) {
        super(props);
        this.handleChange = this.handleChange.bind(this)
     }

     handleChange(e) {
        const name = e.target.value
        this.props.onChange(name);
     }

     render() {
        return (
           <div>
              <h1>Hey my name is {this.props.name}!</h1>
              <select id="great-names" onChange={this.handleChange}>
                 <option value="Frarthur">Frarthur</option>
                 <option value="Gromulus">Gromulus</option>
                 <option value="Thinkpiece">Thinkpiece</option>
              </select>
           </div>
        );
     }
  }
  ```
* Remember: **Information down, Actions up**
## Updating Sibling Components
* components should only have one job
* one stateless component should display information and a different stateless component should
change the information
* The Child component will handle changing the name and the Sibling component will display the name

   ```
   import { Child } from './Child';
   import { Sibling } from './Sibling';

   class Parent extends React.Component {
      constructor(props) {
         super(props);
         this.state = { name: 'Frarthur' };
         this.changeName = this.changeName.bind(this);
      }

      changeName(newName) {
         this.setState({
            name: newName
         });
      }

      render() {
         return (
            <div>
               <Child onChange={this.changeName} />
               <Sibling name={this.state.name}/>
            </div>
         );
      }
   }

   export class Child extends React.Component {
      constructor(props) {
         super(props);
         this.handleChange = this.handleChange.bind(this);
      }

      handleChange(e) {
         const name = e.target.value;
         this.props.onChange(name);
      }

      render() {
         return (
            <div>
               <select
                  id="great-names"
                  onChange={this.handleChange}>
                  <option value="Frarthur">Frarthur</option>
                  <option value="Gromulus">Gromulus</option>
                  <option value="Thinkpiece">Thinkpiece</option>
               </select>
            </div>
         );
      }
   }

   export class Sibling extends React.Component {
      render() {
         const name = this.props.name

         return (
            <div>
               <h1>Hey, my name is {name}!</h1>
               <h2>Don't you think {name} is the prettiest name ever?</h2>
               <h2>Sure am glad that my parents picked {name}!</h2>
            </div>
         );
      }
   }
   ```
