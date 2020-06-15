## Introduction
* ensure that correct content is shown to users
* ensure that incorrect content is secured and unavailable to unauthorized users
## password authentication:
  * requires a user to input their username or email and a password
  * server checks if user exists and if supplied password is correct
  * upon a successful login, the application will respond with an **authentication token** for client to use
  for additional HTTP requests
  * **token** is stored to prevent the need for continuously logging in
## API Keys
* applications expose interfaces to their information in the form of an API (Application Program Interface)
* external requests could overwhelm a service
* API's are secured using API keys
* Public APIs typically provide a developer portal where you can register and generate an API key
* The API key is sent along with the request
* API verifies access and provides the appropriate response
## OAuth
* used to grant permission for applications to access user information without forcing users to give away their
credentials
* open standard meaning publicly available definition of how some functionality should work
* each API implements their own version of OAuth
## Generic OAuth Flow
* user selects a service
* user will be redirected to the service to login
* this login confirms the user's identity and typically provides the user with a list of permissions the originating application is attempting to gain on the user's account
* If the user confirms that they want to allow access, they are redirected back to the original site along with an access token
* access token will be included on all requests and they will not have to reauthenticate
## OAuth 2
* new version of OAuth
* allows for different authentication flows
   * Client Credentials Grant
      * access application-level data and the end user does not participate in the flow
      * **client ID** and **secret** are exchanged for an access token
      * essential that secret does not become public information (committed to a public repo, exposed on client side, all requests should be sent server-side)
      * **refresh tokens** encourage the user of short-lived access tokens
   * Authorization Code Grant
      * user redirected to authenticating site, verifies the application requesting access and permissions, and
is redirected back to referring site with **authorization code**
      * requesting application takes code and submits it to the authenticating API along with ID and secret server side
      * great deal of control over limiting access
   * Implicit Grant
      * does not involve the exchange of the client secret
      * access token to make additional requests to the service
      * not sent to the server side of requesting application
      * allows use of OAuth APIS without fear of potentially exposing long-term access to user or application's information


