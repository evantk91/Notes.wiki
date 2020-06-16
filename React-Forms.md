## Introduction
* Forms in a non-React environment
   * user types some data into a form's input
   * server does not know until user submits
   * all data is sent to server simultaneously
* this causes issues if the user input differs from what the server thinks the user input
* what if a feature needs to know what the user has typed?
* In a React form, you want the server to know about every change as soon as it happens
## Handling Changes
* the **onChange** attribute triggers at every change in a input field
* the **handleEvent** event handler will then listen for change events and update state
* the initial state of the form should be blank
* the value can then be updated by the updated state for submission
* Below is an example of a form input:

   ```
   export class Input extends React.Component {
      constructor(props) {
         super(props);
         this.state = { userInput: '' };
         this.handleUserInput = this.handleUserInput.bind(this);
      }
  
      handleUserInput(e) {
         this.setState({userInput: e.target.value});
      }

      render() {
         return (
            <div>
               <input type="text" onChange={this.handleUserInput} value={this.state.userInput}/>
               <h1>{this.state.userInput}</h1>
            </div>
         );
      }
   }
   ```
* notice that a form element and submit were not needed
* a form element and submit can be used to differentiate between a finished form and an in-progress form
## Controlled vs Uncontrolled
* uncontrolled component maintains its own internal state
* controlled component does not maintain internal state and must be controlled by another component
* controlled components have no memory
* most React components are controlled and have to get information through props
* for example, when you have an input with a value attribute, it is controlled and stops using its default internal storage  