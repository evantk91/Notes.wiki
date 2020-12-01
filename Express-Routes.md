## Introduction
* Express is a powerful framework written in JavaScript for creating web servers and APIs
* Express is a Node module that we must import
* To create a server, the imported express function must be invoked

   ```
   const express = require('express');
   const app = express();
   ```
* the purpose of a server is to listen to requests, perform the action to satisfy the request, and return a response
* We need to tell the server where to listen by providing a port number to app.listen()

   ```
   const PORT = 4001;
   app.listen(PORT, () => {
      console.log(`Server is listening on port ${PORT}`);
   });
   ```
## Registering Routes
* routes define the control flow for requests based on the request path and HTTP verb
* HTTP verb is always included in the request
* Express uses **app.get()** to register routes to match GET requests
* Express routes usually take in a path and a callback to handle the request and send a response

   ```
   const moods = [
      { mood: 'excited about express!'},
      { mood: 'route-tastic!' }
   ];

   app.get('/moods', (req, res, next) => {
      //Here we would send back the moods array in response
   });
   ```
## Sending a Response
* Express servers send responses using **.send()** on the response object
* **.send()** takes any input and includes it in the response body

   ```
   const monsters = [
      {type: 'werewolf'},
      {type: 'hydra'},
      {type: 'chupacabra'}
   ];

   app.get('/monsters', (req, res, next) => {
      res.send(monsters);
   });
   ```
* Express will call the callback and send back an array of monsters
* **.json()** can be used to explicitly send JSON-formatted responses
## Matching Route Paths
* Express will search through any registered routes in order and try to match the API endpoint
* the first match is used and its callback will be executed
* if there are no matching routes or the server does not send a response from any matched routes, a 404 response is sent back
## Route Parameters
* **route parameters** allow routes to be dynamic
* **route parameters** act as wildcards matching any text at that path segment
* Express parses any parameters, extracts their actual values, and attaches them as an object to the request object, **req.params**
   
   ```
   const monsters = {
      hydra: { height: 3, age: 4 },
      dragon: { height: 200, age: 350 },
   }

   app.get('/monsters/:name', (req, res, next) => {
      console.log(req.params); 
      res.send(monsters[req.params.name]);
   });
   ```
* route is defined with a **route parameter**, :name 
* when a GET request arrives, the callback is executed and the value is saved in **req.params**
* the appropriate monster is retrieved and sent back to the client using **req.params.name**
## Setting Status Codes
* **.status()** allows us to set the status code and other methods like **.send()** can be chained

   ```
   const monsterStoreInventory = {
      fenrir: 4,
      banshees: 1,
      jerseyDevils: 4,
      krakens: 3
   };

   app.get('/monsters-inventory/:name', (req, res, next) => {
      const monsterInventory = monsterStoreInventory[req.params.name];
      if(monsterInventory) {
         res.send(monsterInventory);
      } else {
         res.status(404).send('Monster not found');
      }
   });
   ```
* if the **req.params.name** does not match anything in the inventory, the status code is set and the response is sent
## Using Queries
* more information can be passed in the request path
* **Query strings** appear at the end of the path
* **Query strings** are parsed into a JavaScript object and attached to the request body as the value of **req.query**
* key-value pairs are separated by &

   ```
   /monsters/1?name=chimera&age=1
   ```
* The following PUT requests updates the monster when the above request arrives

   ```
   const monsters = {
      '1': {
         name: 'cerberus',
         age: '4'
      }
   };

   app.put('/monsters/:id', (req, res, next) => {
      const monsterUpdates = req.query;
      monsters[req.params.id] = monsterUpdates;
      res.send(monsters[req.params.id];
   });
   ```
## Creating and Deleting
* for creating, paths do not end in a route parameter, but rather the type of resource
* HTTP status code for newly created resource is typically 201

   ```
   app.post('/expressions', (req, res, next) => {
      const receivedExpression = createElement('expression', req.query);
      if(receivedExpression) {
         expressions.push(receivedExpression);
         res.status(201).send(receivedExpression);
      } else {
         res.status(400).send();
      }
   });
   ```
* for deleting, the path usually ends with the route parameter
* HTTP status code is typically 204 to indicate deletion occurs without error

   ```
    app.delete('/expressions/:id', (req, res, next) => {
      const expressionIdx = getIndexById(req.params.id, expressions);
      if(expressionIdx) {
         expressions.splice(expressionIdx, 1);
         res.status(204).send();
      } else {
         res.status(404).send();
      }
   });
   ```
## Express Router
* Files become long and cumbersome
* Express **Routers** are mini versions of Express applications - providing functionality for handling route matching, requests, and sending responses
* To create an instance, we invoke .Router() on the top level import

   ```
   const monstersRouter = express.Router();
   ```
* To use, we mount it at a certain path and pass in the router as the second argument

   ```
   app.use('/monsters', monstersRouter);

   monstersRouter.get('/:id', (req, res, next) => {
      ...
   });
   ```
* generally, we keep each router in its own file and import them into the main application

   ```
   const express = const require('express');
   const monstersRouter = express.Router();

   monstersRouter.get('/:id', (req, res, next) => {
      ...
   });

   module.exports = monstersRouter;
   ```
   ```
   const express = require('express');
   const app = express();
   const monstersRouter = require('./monsters.js');

   app.use('/monsters', monstersRouter);
   ```



