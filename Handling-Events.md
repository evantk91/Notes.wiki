* **TextInput** is a core component that allows users to enter text
   * **onChange** prop that takes a function to be called every time text changes
   * **onSubmitEditing** prop that takes a function to be called when the text is submitted

      ```
      import React, {useState} from 'react';
      import {Text, TextInput, View} from 'react-native';

      const PizzaTranslator = () => {
         const [text, setText] = useState('');
         return (
            <View style={{padding: 10}}>
               <TextInput
                  style={{height: 40}}
                  placeholder="Type here to translate!"
                  onChangeText={text => setText(text)}
                  defaultValue={text}
               />
               <Text style={{padding: 10, fontSize: 42}}>
                  {text
                     .split(' ')
                     .map(word => word && '🍕')
                     .join(' ')}
               </Text>
            </View>
         );
      };

      export default PizzaTranslator;
      ```
## Handling Touches
* provides components to handle all sorts of common gestures
* displaying the **basic** button
   * pressing the button will call the **onPress** function
   * in this case, an alert will pop up

      ```
      <Button
         onPress={() => {
            alert('You tapped the button!');
         }}
         title="Press Me"
      />
      ```
* React native provides "touchable" components - provides the capability to capture tapping gestures and can display feedback when a gesture is recognized
* detecting long presses can be handled by passing a function to the **onLongPress** prop of any touchable component

   


