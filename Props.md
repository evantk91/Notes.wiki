## Import/Export
* React applications are made up of components
* components interact with each other
* components can also render other components

   ```
   class OMG extends React.Component {
      render() {
         return <h1>Whoaa!</h1>;
      }
   }

   class Crazy extends React.Component {
      render() {
         return <OMG />;
      }
   }
   ```
* if the components are declared in different files, we must import the component from one file into the other file
* for a component to be imported, it must be exported from another file
* named exports - export each variable individually, always wrap imported names in curly braces
## Props
* components can pass information to another component
* information can be passed along with a component as attributes

   ```
   <Greeting name="Frarthur" town="Flundon" age={2} haunted={false} />
   ``` 
* props is an object that holds information about the component
* to see a component's props object, use expression **this.props**
* to display props passed down:
   * find the component class that is receiving the information
   * include this.props.information in that component class's render method
   
   ```
   class Greeting extends React.Component {
      render() {
         return <h1>Hi there, {this.props.firstName}!</h1>;
      }
   }

   ReactDOM.render(
      <Greeting firstName='Evan' />, 
      document.getElementById('app')
   );
   ```
* props can be used as a information to perform logic

   ```
   export class Greeting extends React.Component {
      render() {
         if (this.props.signedIn == false) {
            return <h1>GO AWAY</h1>;
         } else {
            return <h1>Hi there, {this.props.name}!</h1>;
         }
      }
   }
   ```
## Event Handling
* event handlers can be passed as a prop
* event handler can be defined as a method on the component class

   ```
   class Talker extends React.Component {
      talk() {
         let speech = '';
         for (let i = 0; i < 10000; i++) {
            speech += 'blah ';
         }
         alert(speech);
      }
  
      render() {
         return <Button talk={this.talk} />;
      }
   }
   ```
* if a user clicks on the element, you want your passed in function to get called
* function needs to be attached to the element as an event handler

   ```
   export class Button extends React.Component {
      render() {
         return (
            <button onClick={this.props.talk}>
               Click me!
            </button>
         );
      }
   }
   ```
* naming convention:
  * think about the type of event you are listening for
  * the name of the event handler should be **handleEvent** - if you are listening for a "click" => handleClick
  * the name of the prop should be **onEvent** - if you are listening for a "click" => onClick
     
   ```
   class Talker extends React.Component {
      handleClick() {
         let speech = '';
         for (let i = 0; i < 10000; i++) {
            speech += 'blah ';
         }
         alert(speech);
      }
  
      render() {
         return <Button onClick={this.handleClick} />;
      }
   }

   export class Button extends React.Component {
      render() {
         return (
            <button onClick={this.props.onClick}>
               Click me!
            </button>
         );
      }
   }
   ```
* Note: onClick has special meaning, only for HTML like elements where it creates an event listener
* in the instance of a component instance, onClick is just an arbitray attribute name with no special meaning
## Component Children
* every component's props object has a children property
* **this.props.children** will return everything between the components opening and closing JSX tags (the children elements in an array)

   ```
   class App extends React.Component {
      render() {
         return (
            <div>
               <List type='Living Musician'>
                  <li>Sachiko M</li>
                  <li>Harvey Sid Fisher</li>
               </List>
               <List type='Living Cat Musician'>
                  <li>Nora the Piano Cat</li>
               </List>
            </div>
         );
      }
   }

   export class List extends React.Component {
      render() {
         let titleText = `Favorite ${this.props.type}`;
         if (this.props.children instanceof Array) {
    	    titleText += 's';
         }
         return (
            <div>
               <h1>{titleText}</h1>
               <ul>{this.props.children}</ul>
            </div>
         );
      }
   }
   ```
## Default Props
* a prop value is expected to be sent to the component
* if the prop is not passed to the component, a default prop can be given to the component
* the **defaultProps** object sets any default props necessary

  ```
  class Example extends React.Component {
     render() {
        return <h1>{this.props.text}</h1>;
     }
  }

  Example.defaultProps = { text: 'yo' }; 
  ```
## propTypes
* propTypes are useful for two reasons:
   * prop validation - ensures props are doing what they are supposed to and prints a warning if props are missing
   * documentation - easier to glance at a file and quickly understand the component class inside
* propTypes are declared as an object after the component declaration
* For each prop, add a property to the object

   ```
   import React from 'react';

   export class MessageDisplayer extends React.Component {
      render() {
         return <h1>{this.props.message}</h1>;
      }
   }

   MessageDisplayer.propTypes = {
      message: React.PropTypes.string
   };
   ```
* propType is set to the expected data type
* **bool** and **func** are used for boolean and functions
* adding **isRequired** will result in a console warning if that prop is not sent
