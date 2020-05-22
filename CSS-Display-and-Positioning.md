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
* fixed