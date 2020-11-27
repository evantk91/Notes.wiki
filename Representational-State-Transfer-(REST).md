## Introduction
* architectural style for providing standards between computer systems on the web
* RESTful systems are **stateless** and **separate concerns of client and server**
## Separation of Client and Server
* implementation of the client and the implementation of the server can be done independently
* each side knows what format of messages to send the other
* advantages:
   * improves flexibility of the interface across platforms
   * improves scalability by simplifying server components
   * allows each component to evolve independently
## Statelessness
* the server does not need to know anything about what the client is in and vice versa
* uses resources rather than commands (**resource** is any object that you may need to store or send to other services)
* components can be managed, updated, and reused without affecting the system as a whole
## Communication between Client and Server
* requests generally consists of:
   * an HTTP verb - defines what kind of operation to perform
   * a header - information passed along about the request
   * path to a resource
   * optional message body containing data
* HTTP verbs:
   * **GET** - retrieve a specific resource (by id) or a collection of resources
   * **POST** - create a new resource
   * **PUT** - update a specific resource (by id)
   * **DELETE** - remove a specific resource (by id)