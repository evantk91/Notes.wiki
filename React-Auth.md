## Introduction
* private routes - cant access component unless logged in
* check to see if there is a token in local storage
* install react-router-dom

   ```
   npm i react-router-dom
   ```
## Private Routes
* if we are not logged in, we should be kicked to the login page
* Lets put the router at the top level

  ```
  import React from 'react';
  import ReactDOM from 'react-dom';
  import './index.css';
  import App from './App';
  import { BrowserRouter as Router } from 'react-router-dom';

  ReactDOM.render(
     <React.StrictMode>
        <Router>
           <App/>
        </Router>
     </React.StrictMode>
     document.getElementById('root')
  );
  ```
* Now, on every child of App has access the router methods
* import Route from react-router-dom. Create a route for Home and Login.

  ```
  <Route exact path='/' component={Home}/>
  <Route path='/login' component={Login}/>
  ```  