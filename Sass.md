## Introduction
* Syntactically Awesome StyleSheets
* extension language for CSS, CSS preprocessor
* addresses common repetition and maintenance challenges
* SCSS must be compiled to CSS to be interpreted by the browser

   ```
   sass main.scss main.css
   ```
* to have sass watch for changes

   ```
   sass --watch .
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
* **mixins** allow for groups of CSS declarations to be reused

   ```
   @mixin backface-visibility {
      backface-visibility: hidden;
      -webkit-backface-visibility: hidden;
      -moz-backface-visibility: hidden;
      -ms-backface-visibility: hidden;
      -o-backface-visibility: hidden;
   }
   ```
   ```
   .notecard {
      .front, .back {
         width: 100%;
         height: 100%;
         position: absolute;

         @include backface-visibility;
      }
   }  
   ```
* an argument can be passed into the mixin
* a default value can be assigned to the argument

   ```
   @mixin backface-visibility($visibility: hidden) {
      backface-visibility: $visibility;
      -webkit-backface-visibility: $visibility;
      -moz-backface-visibility: $visibility;
      -ms-backface-visibility: $visibility;
      -o-backface-visibility: $visibility;
   }
   ```
* mixin facts:
   * mixins can take multiple arguments
   * each argument is explicitly defined in the @include statement
   * when values are explicitly specified you can send them out of order  
   * if a mixin definition has a combination of arguments with and without a default value, you should define the ones with no default value first
   * mixins can be nested

   ```
   @mixin dashed-border($width, $color: #FFF) {
      border: {
         color: $color;
         width: $width;
         style: dashed;
      }
   }

   span {
      @include dashed-border(3px);
   }

   p {
      @include dashed-border(3px, green);
   }

   div {
      @include dashed-border(color: purple, width: 5px); 
   }
   ```
* we can pass in multiple arguments in a list or map format

   ```
   $college-ruled-style: ( 
      direction: to bottom,
      width-percent: 15%,
      stripe-color: blue,
      stripe-background: white
   );

   .definition {
      width: 100%;
      height: 100%;
      @include stripes($college-ruled-style...);
   }
   ```
* string interpolation is used when variables are used in selector or file names

   ```
   @mixin photo-content($file) {
      content: url(#{$file}.jpg);
      object-fit: cover;
   }
   ```

* **& character** is used to specify exactly where a parent selector should be inserted
* helps write pseudo classes in a much less repetitive way
* for example,

   ```
   .notecard {
      &:hover {
          @include transform (rotatey(-180deg));
      }
   }
   ```
  will compile to the following CSS,

   ```
   .notecard:hover {
      transform: rotatey(-180deg);
   }
   ```

* & selector can be used in mixins and gets assigned to the value of the parent

   ```
   @mixin text-hover($color){
      &:hover {
         color: $color; 
      }
   }

   .word { 
      display: block; 
      text-align: center;
      position: relative;
      top: 40%;
      @include text-hover(red);
   }
   ```
## Functions and Operations
* built in color functions 
   * **fade-out**($color, $amount) and f**ade-in**($color, $amount) that adjust opacity
   * **adjust-hue**($color, $degrees) changes the hue of a color by a number of degrees

* Sass allows addition of two colors by red, green, and blue colors

   ```
   color: #010203 + #040506
   ```
* Sass allows for arithmetic operation on properties
* **each** loops - allows sass to iterate on each of the values in a list

   ```
   @each $item in $list {
      //some rules and or conditions
   }
   ```
* **for** loops - used to style numerous elements or assign properties all at once

   ```
   @for $i from $begin through $end {
      //some rules and or conditions
   }
   ```
* **if** - used inline to assign the value of a property based on a condition

   ```
   if($condition, $value-if-true, $value-if-false)
   ```
* @else-if, @else can be used to allow for more than two outcomes
## Sustainable SCSS
* organize SCSS into files based on functionality
* split logic into separate manageable files and import using @import
* all scss is imported into a main file and compiled to CSS
* **partial** - indicated by a prefixed underscore, imported into a file before compiling
* **@extends** - styles of one class to be applied to another in addition to its own individual styles

   ```
   .lemonade {
      border: 1px yellow;
      background-color: #fdd;
   }
   .strawberry {
      @extend .lemonade;
      border-color: pink;
   }
   ```
* lemonade acts as extendee and strawberry as extender
* **placeholders** - prevent rules from being rendered to CSS on their own and only become active once they are extended anywhere an id or class could be extended

  ```
  a%drink {
     font-size: 2em;
     background-color: $lemon-yellow;
  }

  .lemonade {
     @extend %drink;
     //more rules
  }
  ```
* As a rule of thumb, only create mixins that take in an argument, otherwise extend
* Always look at CSS output to make sure SCSS behaves as expected 



 