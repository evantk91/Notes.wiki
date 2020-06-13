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
* if the components are declared in different files, we must import the component from one file into the other file

  