## Introduction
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