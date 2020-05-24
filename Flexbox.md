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

