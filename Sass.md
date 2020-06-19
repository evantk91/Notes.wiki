## Introduction
* Syntactically Awesome StyleSheets
* extension language for CSS, CSS preprocessor
* addresses common repetition and maintenance challenges
* SCSS must be compiled to CSS to be interpreted by the browser

   ```
   sass main.scss main.css
   ```
## Nesting Selectors
* process of placing selectors inside the scope of another selector
* written in scss as

   ```
   .parent {
      color: blue;
      .child {
         font-size: 12px;
      }    
   }
   ```
* this compiles to the following:
  
   ```
   .parent {
      color: blue;
   }

   .parent .child {
      font-size: 12px;
   }
   ```