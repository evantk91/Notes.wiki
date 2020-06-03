## Introduction
  * templating engine which allows you to generate reusable HTML with JavaScript
  * keeps a clear separation between HTML and JavaScript
## Implementation
  1. Add the handlebars library

     ```
     <script src="https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/4.0.11/handlebars.js"></script>
     ```

  2. create a handlebars script in HTML file
  3. in JavaScript file, grab the HTML stored in the handlebars scripts
  4. use **handlebars.compile()** to return templating function
  5. pass in a **context** object into the templating function to get a complied temperate
  6. render on the web page
## Handlebar expressions
  * expressions are wrapped in double braces, {{...}}
  * the expressions are replaced with the corresponding value defined in the context object