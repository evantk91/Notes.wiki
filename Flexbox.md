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