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
## Making Requests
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
* Headers and Accept parameters:
   * header of the request sends the type of content a client is able to receive from the server
   * the **Accept** field ensures the server does not send data that cannot be understood or processed by the client
   * options are known as **MIME types** (Multipurpose Internet Mail Extensions)
   * MIME types have a **type** and a **subtype**, text/html for example
* Paths
   * requests must contain a path to a resource that the operation is performed on
   * paths should be designed to help the client know what is going on
   * should contain the information necessary to locate a resource

   ```
   POST fashionboutique.com/customers
   GET fashionboutique.com/customers/:id
   ```
## Sending Responses
* Content Type
   * alerts the client to the type of data being sent in the response body
   * content types are MIME types
   * should be one of the options the client specified in the accept field of the request
* Response Codes
   * alerts the client to information about the success of the operation
   * be aware of the common ones:
      * 200 - successful request
      * 201 - request that resulted in an item being successfully created
      * 204 - successful request, no content sent back
      * 400 - bad request
      * 403 - forbidden
      * 404 - resource not found
      * 500 - unexpected generic failure
   * For each HTTP verb, expected successful status codes:
      * GET - 200 (OK)
      * POST - 201 (CREATED)
      * PUT - 200 (OK)
      * DELETE - 204 (NO CONTENT)
 