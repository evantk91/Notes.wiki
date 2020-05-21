## Overview
* All elements on a web page live inside a box
* Box Model:
  * width and height of content
  * padding - space between content and border
  * border - thickness and style of the border
  * margin - space between border and outside edge of element
* properties set in pixels will be the same on all devices
* borders can be specified with a width, style, and color (default is medium none color)
* padding is used to expand the background color and make content look less cramped
* margin is used to set the distance between border and neighboring elements
## Box Model Properties
* auto value instructs the browser to adjust the margins until the element is centered 
in its containing element. The width of the containing element must be set.
* margin collapse - vertical margins do not add, the larger of the two elements is used.
* minimums and maximums can be set to set limits on element size for window sizing
* margin and padding is often reset:
```
* {
    margin: 0;
    padding: 0;
}
```
* visibility allows contents of the element to be hidden from view
* overflow property
  * controls what happens to content when it breaks the bounds of its container
  * visible - allows us to see the container spill over
  * hidden - hides part of the child element
  * scroll - allows overflow hidden with a scroll bar
## Box Sizing Property
* box sizing controls the type of box model the browser should use when interpreting 
a web page
* **content-box** is the default which sets a box model affected by border thickness and padding. Border and padding are added to the specified width and height.
* setting box sizing to **border-box** - the border thickness and padding will be included inside the box. The overall dimensions of the box do not change
## Development Tools
* Box model can be viewed in the elements tab
* Box model dimensions can be tested in the computed tab