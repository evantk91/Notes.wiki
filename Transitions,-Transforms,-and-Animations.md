## Introduction
* by in large, most utility kinds of animations with CSS
* limitations:
   * not every CSS property is continuously variable (display, position, visibility)
* differences:
   * transition
      * continuously variable and gradually change
      * adding/removing classes
   * transform
      * rotate
      * scale
      * translate
   * animation
      * pick frames
      * fine control
      * repeat
      * reusable
## Transition
* transform from red to blue

  ```
  .box {
    width: 200px;
    height: 200px;
    background-color: hsl(0, 50%, 50%);
    transition: background-color 2s;
  }

  .box:hover {
    background-color: hsl(240, 50%, 50%);
  }
  ```

* On hover, color transitions from red to blue over 2 seconds. Sick! 
