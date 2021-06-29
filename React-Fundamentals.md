## Functional Components
* we need to import the react library and the react native text core component
* the component is a function that renders as a React element
* we can then export the functional component

   ```
   import React from 'react';
   import { Text } from 'react-native';

   const Cat = () => {
      return (
         <Text>Hello, I am your cat!</Text>
      )
   }

   export default Cat;
   ```