* Script Element
  * <script> tag - allows JavaScript to be added inside an HTML file
  * JavaScript is typically written in a separate file and referenced using the **src** attribute
  * HTML parsers parse elements in the order they appear in the HTML file
    * HTML parsers do not process the next element until it loads and executes the script element
    * scripts are loaded sequentially
    * scripts should be placed in the order they are dependent on each other
  * **defer** attribute - loads the script file, but executes after parsing the rest of the HTML elements
  * **async** attribute - HTML parser will continue parsing the rest of the HTML as the script is downloaded in the background (async should be used for scripts that are independent of other scripts)
  * if it doesnt matter when the script file is executed, **async** optimizes web page loading
* Document Object Model
  * language agnostic structure implemented by browsers to allow scripting languages to access, modify, and update the structure of an HTML web page in an organized way
  * link between HTML and scripting language
  * DOM tree:
    * top most node is the **root node**
    * descendants of the root nod are the HTML elements
    * **parent node** - closest connected node to another node in the direction towards the root
    * **child node** - closest connected node to another node in the direction away from the root
    * script will mostly interact with DOM nodes of type elements
  * **document** object allows access to the root node
  * specific elements are accessed through the document object
  * **innerHTML** property - accesses the contents of an element. Contents can then be changed.
* DOM selectors
  * **querySelector()** - allows specification of a CSS selector and then returns the first element that matches that selector
  * **getElementByID()** - accesses elements directly by ID
  * **style** property - provides access to the the inline style of that HTML tag
* Create and Insert Elements
  * **createElement(tagName)** - creates a new empty element based on the specified tag name passed in
  * In order to add it to the webpage, it must be assigned to be a child of a DOM element
  * **appendChild()** - adds a child element as the last child node
  * **removeChild()** - removes a specified child from a parent
  * **hidden** property - allows you to hide an element (this is not the same as setting the visibility to hidden)
  * **parentNode** - returns the parent node, **children** - returns a list of element's children 
  