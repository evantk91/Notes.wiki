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