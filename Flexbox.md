* Flexible Box Layout or flexbox is a new tool for positioning elements
* flex container is element on page that contains flex items
* flex items are all direct children of a flex container
## display: flex
* children of flex containers will change size and location in response to the size and position of their parent
container
```
div.container {
    display: flex;
}
```
* the container will remain block level
* container will dictate the positioning of child elements
* inline-flex allows for flex containers to be inline elements
## justify-content
* specifies how flex items spread out along main axis
* values for justify-content:
  * **flex-start**: all items positioned in order from the left with no space between them or before them
  * **flex-end**: all items positioned in order from the right with no space between them or before them
  * **center**: all items positioned in order in the center with no space between them or before them
  * **space-around**: all items positioned with equal space before and after each item
  * **space-between**: all items positioned with equal space between each item, but no space before the first or after the last elements
## align-items
* spaces flex items vertically
* values for align-items:
  * **flex-start** - all elements will be positioned at the top of the parent container
  * **flex-end** - all elements will be positioned at the bottom of the parent container
  * **center** - all elements will be positioned at the center between top and bottom
  * **baseline** - bottom of the content of all items will be aligned with each other
  * **stretch** - items will stretch from top to bottom of container
## flex-grow
* allows items to grow to fill the container and also which items should grow proportionally
* flex grow is set to a numerical value to determine how much each elements will grow
* if a max-width is set for an element, it will not grow larger
## flex-shrink
* allows items to shrink with the container and which items should shrink proportionally
* default value of flex-shrink is 1, while the default for flex-grow is 0
* margins are unaffected by flex-grow and flex-shrink
## flex-basis
* allows us to specify the width of an item before it stretches or shrinks
* flex grow, flex shrink, flex basis can be specified on one line:
```
.big {
   flex: 1 2 100px;
}
```
## flex-wrap
* allows flex items to move to the next line when necessary
* values for flex-wrap:
  * **wrap** - child elements will move down to next line
  * **wrap-reverse** - order of rows within a flex container is reversed
  * **nowrap** - default value, prevents wrapping, only necessary as an override
## align-content
* if container has multiple rows, used to space rows from top to bottom
* values for align-content:
  * **flex-start** - positioned at top with no extra space
  * **flex-end** - positioned at bottom with no extra space
  * **center** - positioned at center with no extra space
  * **space-between** - spaced evenly from top to bottom with no space above first or below last
  * **space-around** - spaced evenly from top to bottom with same space around each element
* if a minimum height or no height is specified, the elements will stretch to fill the container
## flex-direction
* by default, major axis is horizontal and cross axis is vertical
* The following apply to the major axis:
  * justify-content
  * flex-wrap
  * flex-grow
  * flex-shrink
* The following apply to the minor axis:
  * align-items
  * align-content
* if flex-direction is set to **column**, flex items will be ordered vertically
* flex-direction has four possible values:
  * **row** - elements will be positioned from left to right from top left corner (default)
  * **row-reverse** - elements will be positioned from right to left from top right corner 
  * **column** - elements will be positioned from top to bottom from top left corner
  * **row-reverse** - elements will be positioned from bottom to top from bottom left corner
## flex-flow
* combines flex-wrap and flex-direction in one line
```
.container {
    display: flex;
    flex-flow: column wrap;
}
```
* first value is the flex direction and the second is the flex wrap
## Nested Flexboxes
* flex containers can be nest into other flex containers
