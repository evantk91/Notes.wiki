* JavaScript Events
  * user interactions and browser manipulations that you can program to trigger functionality
  * assigning a function to respond to a specific event firing
* "Firing" Events
  * event handler function can be created to run as a response
  * specific event causes a specific response
  * events in the browser take place without being noticed with no event handler associated
  * registered events are interpreted as **event objects** with properties and methods
  * event handler function is registered as a property attached to the DOM element or **event target**
    ```
    let eventTarget = document.getElementById('targetElement');
    eventTarget.onclick = function() {

    }
    ``` 