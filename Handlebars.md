## Introduction
  * templating engine which allows you to generate reusable HTML with JavaScript
  * keeps a clear separation between HTML and JavaScript
## Implementation
  1. Add the handlebars library

     ```
     <script src="https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/4.0.11/handlebars.js"></script>
     ```

  2. create a handlebars script in HTML file

     ```
     <script id="ice-cream" type="text/x-handlebars-template"></script>
     ```

  3. in JavaScript file, grab the HTML stored in the handlebars scripts

     ```
     const source = document.getElementById('ice-cream').innerHTML
     ```

  4. use **handlebars.compile()** to return templating function

     ```
     const template = Handlebars.compile(source)
     ```
  5. pass in a **context** object into the templating function to get a complied temperate

     ```
     const context = {
         flavor: 'vanilla'
     }
     const compliedHTML = template(context)
     ```
  6. render on the web page

     ```
     const iceCreamText = document.getElementById('scream')
     iceCreamText.innerHTML = compliedHTML
     ```
## Handlebar expressions
  * expressions are wrapped in double braces, {{...}}
  * the expressions are replaced with the corresponding value defined in the context object
  * **if/else expression**: the code block between those expressions will be added to the final HTML template if the argument provided is truthy, else the other code block will be executed 

     ```
     {{#if argument}}
        // Code to include if the provided argument is truthy
     {{else}}
        // Code to include if the provided argument is falsy  
     {{/if}}
     ```

  * **each expression**: allows you to iterate through an array
    
     ```
     {{#each someArray}}
        <p>{{this}} is the current element!</p>
     {{/each}}
     ```
    someArray is passed in by the context object, this expression is replaced by elements of the array

  * this expression is also used to access properties of the object
    
    ```
    {{#each someArray}}
       <p>The current shape is: {{this.shape}}!</p>
    {{/each}}
    ```
  