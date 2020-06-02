* JavaScript Events
  * user interactions and browser manipulations that you can program to trigger functionality
  * assigning a function to respond to a specific event firing
* "Firing" Events
  * event handler function can be created to run as a response
  * specific event causes a specific response
  * events in the browser take place without being noticed with no event handler associated
  * registered events are interpreted as **event objects** with properties and methods
  * event handler:
    * **event target** is first accessed
    * event handler property is created which consists of the **event target** followed by the **event name**
    * event handler function is assigned to the property

       ```
       let eventTarget = document.getElementById('targetElement');
       eventTarget.onclick = function() {

       }
       ```
    * event handlers can be named to allow code to remain organized and reuseable

       ```
       let eventHandlerFunction = function() {

       }

       eventTarget.onclick = eventHandlerFunction;
       ```
    * **addEventListener** is another common syntax, it waits for a specific event to occur

       ```
       eventTarget.addEventListener('click', eventHandlerFunction);
       ``` 
    * addEventListener must be used if multiple event handlers are registered
    * **removeEventListener** stops the code from listening for an event to fire when it no longer needs to

       ```
       eventTarget.removeEventListener('click', eventHandlerFunction);
       ```
* event object properties
  * events are stored in objects with their related data and functionality as properties and methods
  * **target** property - access the element that triggered the event
  * **type** property - access the name of the event
  * **timeStamp** property - access the number of milliseconds that passed since the document loaded and the event was triggered
* event types
  * most events in the DOM take place without being noticed because there are no event handlers connected to them
  * some registered events don’t depend on user interactions to fire
  * mouse events:
    * **mousedown** - fires when mouse is pressed down
    * **mouseup** - fires when mouse is released
    * **mouseover** - fires when mouse enters the content of an element
    * **mouseout** - fires when mouse leaves the content of an element
  * keyboard events:
    * **keydown** - fires when key is pressed down
    * **keyup** - fires when user releases key
    * **keypress** - fires when key is pressed then released
    * key property stores the value of the key pressed by the user 