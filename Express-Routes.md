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
