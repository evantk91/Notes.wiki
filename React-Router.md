## Introduction
* making an app with multiple URLs that contain different components
* client side routing uses client side code to handle the routing, fetching, and displaying of the data in the browser
* allows you to swap different components rather than requesting a separate page from a server
* client side routing benefits from making only one request from the server
* limits of client side routing:
   * Loading of CSS and JavaScript
      * loading all files on initial request can take a while
      * important for larger applications
   * analytics
      * harder to use analytical tools that track page views
      * additional scripts are needed
   * harder to design
      * plan out all the possibilities
      * might feel like we are repeating designs we have already completed
* window.history - will pass by the browser history
   * window.history.back() - will take you to the last page visited