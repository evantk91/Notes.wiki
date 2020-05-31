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