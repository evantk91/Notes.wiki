## Introduction
* the front-end is the client-side development - the client is the browser when visiting a website
* the back-end consists of all the behind-the-scenes processes and data that make a website function and send resources to clients
## The Web Server
* process running on a computer that listens for incoming requests for information over the internet and sends back responses
* every website has at least one associated server
* **protocol** - specific format of a request and the resulting response (such as HTTP)
* **static website** - client makes a single request and the web server sends the client a response everything needed to view the website
* modern websites are often dynamic in that requests are made at different times
## Back-end
* holds the logic to determine which assets to send
* **application server** - collection of programming logic required to deliver dynamic content to a client and other tasks
* back-ends include some sort of database to store data
* two types:
   * **relational** databases - store information in tables with columns and rows
   * **non-relational** databases - store information in other systems such as key-value pairs or document storage model
* in addition to storage, the backend needs a way to access, change, and analyze the data stored
## What is an API?
* **Application Program Interface (API)** - collection of predefined ways of, or rules for, interacting with web application data
* request to the API indicates how to interact with a web application's data
* APIs can be public or private to be used internally
## Authorization and Authentication
* **Authentication** - the process of validating the identity of a user
   * credentials are securely stored in the back-end on a database and checked upon each visit
   * web applications can also use external resources
* **Authorization** - controls which users have access to which resources and actions
* we need to incorporate both into server-side logic 
## Introduction to Node
* **Node.js** - JavaScript runtime environment that allows us to execute JavaScript outside of the browser
* When Node is installed, it comes with a **REPL (Read-Evaluate-Print Loop)**
* the Node environment contains a number of node-specific global elements in a **global** object
* we can access and edit the **global** object in the Node.js environment
* we can run a JavaScript program by executing **node <filename>**
## The Process Object
* **process** object - contains useful methods and information about the current process
   * **process.env** - stores and controls information about the environment in which the process is currently running
      * process.env.PWD - holds the string of the directory in which the current process is located
   * **process.memoryUsage()** - returns information on the CPU demand of the current process
      * process.memoryUsage().heapUsed - returns a number representing how many bytes of memory the current process is using
   * process.argv - array of command line values provided when the current process was initiated
* there are many useful properties of the process object found in the documentation
## Core Modules
* Instead of having an entire program located in a single file, code is separated into files and combined by requiring them
* **core modules** - included within environment to efficiently perform common tasks
   * defined within node's sources and are located in lib/ folder
   * core modules are included using require() by passing a **string with name of the module**
* **module.exports** - holds everything in that file thats available to be required in a different file
* for local modules, we pass in the **path** to the module
## Node Package Manager
* online registry of software developed by other developers
* npm command allows us to interact with the registry
## Event Driven Arcitecture
* often need to write logic to handle situations without knowing exactly when they will occur
* EventEmitter class

   ```
   let events = require('events');
   let myEmitter = new events.EventEmitter();
   ```
* **.on()** method - takes the name or the event and a listener callback
* **.emit** mehtod - takes the name of the event and the data that should be passed to the listener callback 

   ```
   let newUserListener = (data) => {
      console.log(`We have a new user: ${data}.`);
   };

   myEmitter.on('new user', newUserListener);
   myEmitter.emit('new user', 'Lily Pad');
   ```
## Asynchronous JavaScript
* Node uses an **event loop** to enable asynchronous actions to be handled without blocking execution
* Node provides a number of APIs expecting **callbacks** to be passed in as arguments
* APIs trigger the subscription to and emitting of events to signal the completion of the operation
* when the operation completes, the callback is added to a **queue**. When the current task or list of synchronous tasks finish executing, the operations on the queue will be performed.
* if synchronous tasks never end, operations in the queue will never be performed

   ```
   let keepGoing = true;

   let callback = () => {
      keepGoing = false;
   }

   setTimeout(callback, 1000);

   while(keepGoing === true) {
      console.log('This is the song that never ends.')
   };
   ```
* the while loop executed synchronously never exits. The callback is added to the queue but never executes.
* the modern way of handling asynchronous tasks is **promises** or **async...await**
## User Input/Output
* We can receive input from a user through the terminal using the following:

   ```
   process.stdin.on('data', (userInput) => {
      let input = userInput.toString();
      console.log(input);
   });
   ```
   * **process.stdin** is an instance of EventEmitter
   * When a user enters text into the terminal and hits enter, 'data' event is fired and callback is evoked
   * we convert **userInput** into a string
* console.log() is a **process.stdout.write()** in a "thin wrapper"
## Errors
* we can handle errors in synchronous code using techniques like **try...catch**
* asynchronous APIs use **error first callbacks**. If the task results in an error, it will be passed in as an argument.

   ```
   const errorFirstCallback = (err, data) => {
      if(err) {
         console.log(`There WAS an error: ${err}`);
      } else {
         console.log(`There was NO error. Event data: ${data}`);
      }
   }
   ```
## Filesystem
* **sandboxing** - limiting access to a user's filesystem to protect from malicious programs and invasions of privacy
* **fs** is an API provided for interactions with the file system
* each fs method has a synchronous and asynchronous version
* the following reads data from a provided file:

   ```
   const fs = require('fs');

   let readDataCallback = (err, data) => {
      if(err) {
         console.log(`Something went wrong: ${err}`);
      } else {
         console.log(`Provided file contained: ${data}`);
      }
   };

   fs.readFile('./file.txt', 'utf-8', readDataCallback);
   ```
* we invoke **fs.readFile()** using three arguments:
   * path to the file
   * string specifying the file's character encoding
   * callback function to be invoked when asynchronous task of reading from the file system is complete
## Readable Streams
* data is often processed sequentially, by **stream**
* reading and writing streams to files line-by-line
   
   ```
   const readline = require('readline');
   const fs = require('fs');

   const myInterface = readline.createInterface({
      input: fs.createReadStream('text.txt')
   });

   myInterface.on('line', (fileLine) => {
      console.log(`The line read: ${fileLine}`);
   });
   ```
   * we require the **readline** module
   * we assign myInterface to the returned value from invoking readline.createInterface()
   * we set our **input** to fs.createReadStream('text.txt')
   * we assign a listener callback to execute when **line** events are emitted
   * the listener callback will log to the console the line read
## Writable Streams
* we can also write data to streams

   ```
   const fs = require('fs')

   const fileStream = fs.createWriteStream('output.txt');

   fileStream.write('This is the first line!');
   fileStream.write('This is the second line!');
   fileStream.end();
   ```
   * we set the output file as **output.txt**
   * we write lines to the file using **.write()**
   * a writable stream could remain open indefinitely
   * we indicate the end of a writable stream with **.end()**
* we can combine reading from one file and writing to another

   ```
   const readline = require('readline');
   const fs = require('fs');

   const myInterface = readline.createInterface({
      input: fs.createReadStream('shoppingList.txt')
   });

   const fileStream = fs.createWriteStream('shoppingResults.txt');

   const transformData = (line) => {
      fileStream.write(`They were out of: ${line}\n`);
   }

   myInterface.on('line', transformData);
   ```
## HTTP Server
* **http** module - core module designed to create web servers to listen for requests from clients and return responses
   * **http.createServer()** - returns an instance of an http server
   * **http.server.listen()** - causes server to listen for incoming connections
   * when we run **http.createServer()** we pass in a custom callback triggered once the server is listening and receives a request

   ```
   let requestListener = (request, response) => {
      response.writeHead(200, {'Content-Type': 'text/plain'});
      response.write('Hello World!\n');
      response.end();
   };
   ```
   * Each time a request is made, the above function will be invoked
   * the request and response objects of the incoming request will be passed in
   * responsible for setting the response header and body, we must signal that the interaction is complete by calling the **response.end()** method

   ```
   const http = require('http');

   let requestListener = (request, response) => {
      response.writeHead(200, {'Content-Type': 'text/plain'});
      response.write('Hello World!\n');
      response.end();
   };

   const server = http.createServer(requestListener);
   server.listen(3000);
   ```
   * create server variable set to **http.createServer()** invoked with **callback**
   * **callback** will be executed whenever an HTTP request is sent to the server on the correct port
   * we make changes to **response** object so that it can send the appropriate information to the client
   * last line starts the server on port 3000