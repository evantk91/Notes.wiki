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
* We can add a transform to the hover and specify the transform's transition
  
  ```
  .box {
    width: 200px;
    height: 200px;
    background-color: hsl(0, 50%, 50%);
    transition: background-color 2s, transform 3s;
  }

  .box:hover {
    background-color: hsl(240, 50%, 50%);
    transform: scale(2);
  }
  ```
* **easing function** - specifies the rate of change over time
* easing functions make it more natural

  ```
  .box {
    width: 200px;
    height: 200px;
    background-color: hsl(0, 50%, 50%);
    transition: all 2s ease-in-out;
  }

  .box:hover {
    background-color: hsl(240, 50%, 50%);
    transform: scale(2);
  }
  ```
## Animations
* define keyframes and give them a name
* animation can then be called in the CSS selector

  ```
  p {
     animation-duration: 3s;
     animation-name: slidein;
  }

  @keyframes slidein {
     from {
        margin-left: 100%;
        width: 300%; 
     }

     to {
        margin-left: 0%;
        width: 100%;
     }
  }
  ```
* we can specify intermediate frames using percentages
* we can also apply easing functions, repetition, and alternating