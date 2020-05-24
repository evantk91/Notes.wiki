## Relative Measurements
* Pixels are used to size content to exact dimensions
* Pixels are hard coded values
* em - represents the size of the base font being used
  * if a base font size for a section is defined, it is relative to the base font
  * otherwise, it is relative to the browser default
* rem - root em, checks the root element (16px for most browsers)
* if you are interested in sizing elements consistently across entire website, use **rem**
* if you are interested in sizing elements in comparison to elements nearby, use **em**

## Percentages
* size non-text HTML elements relative to their parent elements
* be careful to avoid erroneous sizing if the dimensions of the parent element aren't set first
* setting width to 100% may cause overflow. 100% should only be used when content will not have padding, border, or width
* padding and margin percentages - calculated based on the **width** of the parent element
  * vertical padding and margins are based on parent width
  * the parents height changes based on the child, so padding and margins are not based on height
* when using relative sizing, ems and rems or percentage should be used throughout the page to create a consistent layout

## Minimum and Maximum
* ensure content is legible by limiting the minimum and maximum
* in units of pixels to ensure hard limits
* applies to width and height

## Scaling Images and Videos
* common design pattern used to scale images and videos proportionally
```
.container {
    width: 50%;
    height: 200px;
    overflow: hidden;
}

.container img {
    max-width: 100%;
    height: auto;
    display: block;
}
```
* setting overflow to hidden ensures any content with dimensions larger than the container will be hidden from view
* height of image is auto scaled proportionally with width
* display is set to block, this prevents images from attempting to align with other content on the page
## Scaling Background Images
* common design pattern:
```
body {
    background-image: url('#');
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
}
```
* instructs not to repeat image, centers image, and scales the image to cover the element
* keeps the image in proportion. If dimensions of the image exceed the dimensions of the container, only a portion
is displayed
## Media Queries
* detect the size of current screen and applies different CSS styles depending on the width of the screen
```
@media only screen and (max-width: 480px) {
    body {
        font-size: 12px;
    }
}
``` 
* defines rule for screens smaller than 480px (approximately the width of many smartphones)
* components of the media query:
  * @media is the keyword the media query begins with
  * only screen 
    * indicates what types of devices should use this rule
    * only screen indicates that this rule only applies to one media type
  * and (max-width: 480px)
    * media feature - conditions that must be met in order to render CSS within media query
    * instructs compiler to only apply to devices of width 480px or smaller
* media queries can be set for a range of screen sizes
* media queries can also target screen resolution ranges to determine if high resolution images and other media
should be used
* and - links media queries if multiple media queries must be satisfied
* if only one of multiple media queries is required, media features can be separated by a comma
* Breakpoints:
  * screen sizes at which the web page does not appear properly
  * best practice is to resize browser to view where website naturally breaks
  * in this way you can set media query breakpoints on a project by project basis

