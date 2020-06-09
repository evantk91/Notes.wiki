## Introduction
* HTTP (Hypertext Transfer Protocol) - the command language that the devices on both sides of the connection must follow in order to communicate
* TCP (transmission Control Protocol) - manages the channels between your browser and the server

* When you type an address into your browser, you are commanding it to open a TCP channel to the server that responds to the URL
* client asks the internet Domain Name Server to return the IP address
* Once the TCP connection is established, the client sends a HTTP GET request to the serve to retrieve the webpage
* After the server has sent the response, it closes the TCP connection
* GET request:

  ```
  GET / HTTP/1.1
  Host: www.codecademy.com
  ```
* The server's response may be:

  ```
  HTTP/1.1 200 OK
  Content-Type: text/html
  ```

* HTTP status code signifies that the resource was found
## Representational State Transfer
* characterized by how they are stateless and separate the concerns of client and server
* As long as each side knows what format of messages to send to the other, client and server can be kept modular and separate. 
* Advantages from separation:
  * improved flexibility across platforms
  * improved scalability by simplifying server components
  * allows each component to evolve independently
  * different clients hit the same REST endpoints, perform the same actions, and receive the same responses
* **statelessness** means server does not need to know anything about what state the client is in
* statelessness is enforced through the use of **resources**, which are the nouns of the web
## HTTP requests
* consists of:
  * HTTP verb
  * header, information about the request
  * path to a resource
  * optional message with data
* HTTP verbs:
  * GET - retrieves a specific resource or collection of resources
  * POST - create a new resource
  * PUT - updates a specific resource
  * DELETE - remove a specific resource by id
* In the header, the client sends the type of content that it is able to receive from the server
* paths should be designed to help the client know what is going on
* the server must include a content type in the header of the response
## XHR requests
* XMLHttpRequest API
* Boilerplate GET Request:

   ```
   const xhr = new XMLHttpRequest();
   const url = 'https://api-to-call.com/endpoint';
   xhr.responseType = 'json';

   xhr.onreadystatechange = () => {
      if (xhr.readyState === XMLHttpRequest.DONE) {
         return xhr.response;
      }
   };

   xhr.open('GET', url);
   xhr.send()
   ```
* **open()** is used to set the request time and the specified URL to send the request to
* **send()** is used to send the XMLHttpRequest to the specified URL
* URL may contain additional data in the query string
* query string contains a ket value pair and is separated by a question mark

  ```
  https://api.datamuse.com/words?key=value
  ```
* a POST request requires additional information to be included in the body of the request

  ```
  const xhr = new XMLHttpRequest();
  const url = 'https://api-to-call.com/endpoint';
  const data = JSON.stringify({id: '200'});

  xhr.responseType = 'json';
  xhr.onreadystatechange = () => {
    if(xhr.readyState === XMLHttpRequest.DONE) {
      return xhr.response;
    }
  }

  xhr.open('POST', url)
  xhr.send(data)
  ```
## Fetch API
* fetch() uses promises to handle requests
* fetch() function:
   * creates a request object that contains relevant information that an API needs
   * sends that request object to the API endpoint provided
   * returns promise that resolves into a response object
   * the response contains the status of the promise and the information the API sends back
* boilerplate fetch GET request:

  ```
  fetch('https://api-to-call.com/endpoint')
     .then(response => {
        if(response.ok) {
           return response.json()
        }
        throw new Error('Request failed!');
     }, 
     networkError => {
        console.log(networkError.message)
     })
     .then(jsonResponse => {
        return jsonResponse
     })
  ```
* json() resolves the returned promise to a JSON object
* boilerplate fetch POST request:

  ```
  fetch('https://api-to-call.com/endpoint', {
     method: 'POST',
     body: JSON.stringify({id: '200'})
  })
  .then(response => {
     if(response.ok) {
        return response.json()
     }
     throw new Error('Request failed!')  
  }, networkError => {
     console.log(networkError.message)
  })
  .then(jsonResponse => {})
  ```
* fetch call takes in endpoint and an object that contains the method, headers, and data
* with async-await syntax, the fetch call can be made simpler
* boilerplate async-await GET request:

   ```
   const getData = async () => {
      try {
         const response = await fetch('https://api-to-call.com/endpoint');
         if (response.ok) {
            const jsonResponse = await response.json();
            return jsonResponse;
         }
         throw new Error('Request failed!');
      } catch(error) {
         console.log(error)
      }
   };
   ```
* boilerplate async-await POST request:

  ```
  const getData = async () => {
     try {
        const response = await fetch('https://api-to-call.com/endpoint', {
           method: 'POST',
           body: JSON.stringify({id: 200})
        })
        if (response.ok) {
        const jsonResponse = await response.json()
           return jsonResponse
        }
        throw new Error('Request failed!')
     } catch(error) {
        console.log(error)
     }
  }
  ```