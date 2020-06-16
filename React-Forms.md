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