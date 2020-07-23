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
* we write a function to update state that takes in the action and previous state
* we use a switch statement
   * action.type is used to determine how to change the state
   * it is important to have a default statement so that null or undefined is never returned

   ```
   function changeState(state, action) {
      switch (action.type) {
         case 'INCREASE_COUNT':
            return {count: state.count + 1}
         default:
            return state;
      }
   }
   ```
* This function can be called a reducer
* Redux flow: **action** => **reducer** => **updated state**
* Reducers are **pure functions**
   * only determined by their input values
   * no side effects outside of the function
   * only return a value
* Reducer is constructing a new object each time
## Redux Dispatch
* state is not persisted using the Redux reducer function
* we need to write a **dispatch** function that updates the state

   ```
   function dispatch(action) {
      state = changeState(state, action)
      return state
   }
   ```
* we write a **render** function to display our changes to the page

   ```
   function render() {
      document.body.textContent = state.count
   }
   ```
* we can call our render function every time our state changes

   ```
   function dispatch(action) {
      state = changeState(state, action)
      render()
   }
   ```
* sending an action to the dispatch function results in the default state being rendered

   ```
   dispatch({type: '@@INIT'})
   ```
* we can declare our state as initially undefined
* dispatching the above action will result in an undefined state
* we can set a default argument for state in changeState

   ```
   let state;

   function changeState(state = {count: 0}, action) {
      switch(action.type) {
         case 'INCREASE_COUNT':
            return {count: state.count + 1}
         case default:
            return state;
      }
   }

   function render() {
      document.body.textContent = state.count
   }
   ```
* This allows for an initial rendering of state and the ability to set state in our reducer
## Redux Store
* we need the code to be turned into a library that can be used across applications
* state can first be wrapped into a function to remove it from global scope

   ```
   function() {
       let state;
   }

* we ultimately want this function to become available to all of our applications. we can add dispatch to the function.

   ```
   function createStore() {
      let state;
      function dispatch(action) {
         state = reducer(state, action);
         render();
      }

      return { dispatch };
   }
   ```
* we need some way to retrieve data from the store

   ```
    function createStore() {
      let state;

      function dispatch(action) {
         state = reducer(state, action);
         render();
      }

      function getState() {
         return state;
      }

      return { 
         dispatch,
         getState
      };
   };
   ```
* the render method and the event listener can be updated to reference the store

   ```
   function render() {
      let container = document.getElementById('container');
      container.textContent = store.getState().count;
   };

   let store = createStore();
   store.dispatch({type: '@@INIT'});
   let button = document.getElementById('button');
   button.addEventListener('click', () => {
      store.dispatch({ type: 'INCREASE_COUNT' });
   })
   ```
* the reducer is called everytime an action is dispatched. Reducer is an application specific function that should be passed to the createStore function.
* Every piece of code common to any JavaScript application is wrapped in the createStore function. Any code particular to our application is outside of the function.
## Redux Library
* install two packages: redux and react-redux
* import **createStore** from redux library 
   * createStore returns an instance of the Redux store for us
   * the store could be passed down through the App
   * pass in imported reducer to create the store
* import **Provider** from react-redux library
   * Provider wraps the top level component, App, and is passed the Redux store
   * Provider allows access to the store from any component

   ```
   import React from 'react';
   import ReactDOM from 'react-dom';
   import { createStore } from 'redux';
   import { Provider } from 'react-redux';
   import shoppingListItemReducer from './reducers/shoppingListItemReducer.js';
   import App from './App';
   import './index.css';

   const store = createStore(shoppingListItemReducer);

   ReactDOM.render(
      <Provider store={store}>
         <App />
      </Provider>, 
      document.getElementById('root')
   );
   ``` 
* to gain access to the store, we import **connect** from react-redux
   * we are able to take data from the store and map them to a component's props
   * connect modifies a component's export statement

   ```
   import React, { Component } from 'react';
   import { connect } from 'react-redux';
   import './App.css';

   class App extends Component {
      handleOnClick = event => {
         this.props.increaseCount();
      }

      render() {
         return (
            <div>
               <button onClick={this.handleOnClick}>Click</button>
               <p>{this.props.items.length}</p>
            </div>
         );
      }
   }

   const mapStateToProps = state => {
      return {
         items: state.items
      };
   };

   const mapDispatchToProps = dispatch => {
      return {
         increaseCount: () => dispatch({ type: 'INCREASE_COUNT' })
      };
   };

   export default connect(
      mapStateToProps,
      mapDispatchToProps
   )(App);
   ```
   * increaseCount is being provided by the function mapDispatchToProps
   * this.props.items.length is a prop created from our Redux store
* Every button click dispatches an action to the store, causing change to items
* **Redux DevTools**:
   * after downloading, we need to tell our application to communicate with this extension
   
       ```
       import React from 'react';
       import ReactDOM from 'react-dom';
       import { createStore } from 'redux';
       import { Provider } from 'react-redux';
       import shoppingListItemReducer from './reducers/shoppingListItemReducer';
       import App from './App';
       import './index.css';

       const store = createStore(
          shoppingListItemReducer,
          window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()
       );

       ReactDOM.render(
          <Provider store={store}>
             <App/>
          </Provider>
          document.getElementById('root')
       );
       ```
   * createStore is accessing our browser to find a method and executes it
   * state change can be tracked in the **Redux Dev Tools**
## Mapping State to Props
* **Provider** component provided by React-Redux gives our components the ability to be connected to the store
* we need to specify which changes to the store's state should prompt a re-render
   * we can do that by applying the connect function App and mapStateToProps
   * so we need
       (1) a function that listens to every change in the store
       (2) filters out the changes relevant to a particular component
       (3) to provide to that component
   * in **mapStateToProps**, we specify exactly which slice we want to provide to our component
   * connect(mapStateToProps)(App) specifies to connect this state to the App component
   * this connect method returns a new component with the correct data

      ```
      const mapStateToProps = (state) => {
         return { items: state.items };
      }

      export default connect(mapStateToProps)(App);
      ```
   * for connect, if missing a second argument, **dispatch** is used as the default. The second argument is typically reserved for **mapDispatchToProps** which allows us to customize how we send actions to our reducer.
* mapStateToProps is called each time there is a change in state
* mapStateToProps receives state as its first argument
* connect takes the return value of mapStateToProps and passes it to the component in the last set of parentheses
* redux allows for separation of concerns:
   * component has no knowledge of our store accept for the dispatch method
   * the view and the state management are properly separated
   * only connected by the connect function


