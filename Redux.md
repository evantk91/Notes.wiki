## Introduction
* Benefits:
   * Single Source of Truth
      * As our React applications become larger, our state becomes more spread out between different components
      * Redux encourages storing all of the necessary data in a JavaScript object separate from our components
      * Redux state is separate from the component tree
   * Accessing Our State
      * we provide access by wrapping the component tree
      * components can then read these props like normal as if receiving them from a parent
      * every component can then access state without being a direct descendent
   * Updating
      * state is updated using an **action**, which is a set of instructions we create for Redux

         ```
         action = {
            type: 'ADD_INTEREST',
            newInterest: {
               name: 'hockey',
               type: 'sport'
            }
         }
         ```
      * action is just a JavaScript object
      * actions are also available to components
## Redux Flow


