* describes the user interface
* separates concerns from Kotlin
* View is a single UI element
* ViewGroup
   * LinearLayout - arrange in row/column
   * FrameLayout - stacks view on top of each other
   * ConstraintLayout - controls alignment and positioning using constraints
* attributes  - describe how view should behave
* dp - density independent pixels and scale automatically for different devices
* weight
   * splits screen proportionally
   * avoid mixing dp with weight by assigning 0 dp
* resources
   * values - reusable data (colors, dimensions, etc.)
   * drawables - visual elements
   * mipmap - launcher app icons
* styles - groups reusable attributes
* theme - applies to entire app