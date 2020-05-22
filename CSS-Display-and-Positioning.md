## The Flow of HTML
* without CSS, browser will render elements from left to right, top to bottom
* CSS includes properties for changing the browser positioning
* block-level elements - block is the full width of their parent element
## Position
* default - left side of the browser (static)
* relative - allows positioning relative to the default static position (valid offset properties are top, bottom, left, right)
```
.box-bottom {
    position: relative;
    top: 20px;
    left: 50px;
}
``` 
* absolute
  * all elements on the page will ignore the element
  * element will be positioned relative to its closest positioned parent element
  * element will scroll with the rest of the document when a user scrolls
* fixed
  * fixes element to a specific position
  * often used for navigation bars
## Z-Index
  * controls how far "back" or how far forward an element should appear when elements overlap
  * relative values instruct the order in which elements should be displayed
  * z-index does not work on static elements
## Display
  * Inline 
    * box wraps tightly around content
    * does not require a new line after each element
    * cannot be altered in size with height or width properties
  * Block
    * fill entire width of page by default
    * width can be set by width property
    * h1 through h6, p, div and footer are block display by default
  * Inline-Block
    * allows elements to appear next to each other
    * height and width can be specified
    * commonly used with images
## Float
   * moves element to the far left or far right
   * works for static and relative positioned elements
   * width needs to be specified to see a noticeable difference
   * clear property sets how elements behave when they bump into each other
   * setting clear to left or right will allow elements to clear neighboring elements

