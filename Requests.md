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

