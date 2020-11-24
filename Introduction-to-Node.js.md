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
