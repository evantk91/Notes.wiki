## Introduction
* Many modern browsers follow security policies to mitigate risks
* When you use a web browser, host resources come from different locations
* **same origin** policy:
   * document on server A can only interact with other documents on server A
   * an origin made up of: the protocol, the host and the port number
   * you are allowed to navigate to two matching origins
* same origin policy is a bit too restrictive
## What is CORS?
* **cross origin** requests are for resources outside of the origin
* Allowing cross-origin requests is helpful as many websites are hosted in different places
* Servers must implement ways to handle requests from origins outside of their own
* **CORS (cross-origin resource sharing)** manages cross-origin requests
   * CORS allows servers to specify who can access the assets on the server
   * CORS also specifies how the data is accessed
      * for instance, most servers allow external origins to read their assets but not patch, put or delete assets
* CORS Headers
   * HTTP headers are used to describe requests/responses
   * CORS adds new HTTP headers
      * **Access-Control-Allow-Origin**
         * allows servers to specify how their resources are shared with external domains
         * this can be set to a particular domain or list of domains
      * the other headers have other functions
* Pre-flight Requests
   * servers may block requests from modifying resources on a server
   * a **preflight** request is made before the origin request (PUT, DELETE, CONNECT, OPTIONS, TRACE, PATCH)
      * uses the options headerdetermine whether or not the original request is safe
      * if the servers specifies the request is safe, the original request is allowed
* implementing CORS in JavaScript
   * in Node, you can use setHeader()
      
      ```
      response.setHeader('Content-Type', 'text/html');
      ```
   * in Express we can use the CORS middleware

      ```
      const cors = require('cors');

      app.use(cors());
      ```
