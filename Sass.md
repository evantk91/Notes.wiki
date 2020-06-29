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

* you can also nest common CSS properties by appending a colon

   ```
   .parent {
      font : {
         family: Roboto, sans-serif;
         size: 12px;
         decoration: none;
      }
   }
   ```
   ```
   .parent {
      font-family: Roboto, sans-serif;
      font-size: 12px;
      font-decoration: none;
   }
   ```
## Variables
* assign an identifier of your choice to a specific value
* to tweak a value you only have to update it in one place
* $ is used to define a variable in SCSS

   ```
   $translucent-white: rgba(255,255,255,0.3);
   background-color: $translucent-white;
   ```
* variables can be colors, numbers, strings, booleans, or null
* variables can also be **lists** separated by either spaces or commas

   ```
   $standard-border: 4px solid black;
   ```
* variables can also be **maps** which is a list of key-value pairs
## Mixins
* & character is used to specify exactly where a parent selector should be inserted
* for example,

   ```
   .notecard {
      &:hover {
          @include transform (rotatey(-180deg));
      }
   }
   ```