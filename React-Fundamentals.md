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
## JSX
* JSX is syntax that lets you write elements inside JavaScript

   ```
   <Text>Hello, I am your cat!</Text>
   ```

* we can embed an expression within JSX

   ```
   const getFullName = (firstName, secondName, thirdName) => {
     return firstName + " " + secondName + " " + thirdName;
   }

   const Cat = () => {
      return (
         <Text>
            Hello, I am {getFullName("Rum", "Tum", "Tugger")}!
         </Text>
      );
   }

   export default Cat;
   ```
## Custom Components
* We can nest core components to create custom components
* We can render custom components inside other custom components

   ```
   import React from 'react';
   import { Text, TextInput, View } from 'react-native';

   const Cat = () => {
      return (
         <View>
            <Text>I am also a cat!</Text>
         </View>
      );
   }

   const Cafe = () => {
      return (
         <View>
            <Text>Welcome!</Text>
            <Cat />
            <Cat />
            <Cat />
         </View>
      );
   }

   export default Cafe;
   ```
* **Parent** component - any component that renders other components
* each child component can be customized with props
## Props
* properties passed to react components

   ```
   const Cat = (props) => {
      return (
         <View>
            <Text>Hello, I am {props.name}!</Text>
         </View>
      );
   }

   const Cafe = () => {
      return (
         <View>
            <Cat name="Maru" />
            <Cat name="Jellylorum" />
            <Cat name="Spot" />
         </View>
      );
   }

   export default Cafe;
   ```
* React native core components can be passed props
* To build in interactivity, we also need state
## State
* a component's personal storage
* useful for handling data that changes over time or that comes from user interaction
* we can add state to a component by calling the **useState** hook
   * a hook is a special function that allows you to _"hook into"_ React features
   * allows you to build stateful components without using classes
 * **useState** declares a state variable which persists between function calls
   * we pass to useState the initial state
   * useState returns the _current state_ and _a function to update state_

      ```
      import React, { useState } from "react";
      import { Button, Text, View } from "react-native";

      const Cat = (props) => {
         const [isHungry, setIsHungry] = useState(true);

         return (
            <View>
               <Text>
                  I am {props.name}, and I am {isHungry ? "hungry" : "full"}!  
               </Text>
               <Button
                  onPress={() => {
                     setIsHungry(false);  
                  }}
                  disabled={!isHungry}
                  title={isHungry ? "Pour me some milk, please!" : "Thank you!"}
               />
            </View>
         );
      }

      const Cafe = () => {
         return (
            <>
               <Cat name="Munkustrap"/>
               <Cat name="Spot"/>
            </>
         );  
      }

      export default Cafe
      ```
* When a state setting function is called, the component is re-rendered and the state value is set with the new value. Thus, constant values such as isHungry is not reassigned.