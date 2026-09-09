* Custom layouts are useful when
   * standard layouts cannot do what you need
   * you want to build a unique visual pattern
   * you need precise control over measurement and placement

      ```
      @Composable
      fun CustomVerticalLayout(
         modifier: Modifier = Modifier,
         content: @Composable () -> Unit
      ) {
         Layout(
            content = content,
            modifier = modifier
         ) { measurables, constraints ->
            val placeables = measurables.map { measurable ->
               measurable.measure(constraints)
            }

            val totalHeight = placeables.sumOf { it.height }
            val maxWidth = placeables.maxOfOrNull { it.width } ?: 0

            layout(width = maxWidth, height = totalHeight) {
               var yPosition = 0

               placeables.forEach { placeable ->
                  placeable.placeRelative(x = 0, y = yPosition)
                  yPosition += placeable.height
               }
            }
         }
      }
      ```

* `Layout` composable
   * takes two parameter: **measurable** and **constraints** and a lambda
   * **measurables** - a list of children to be measured
   * **constraints** - an object that tells use minimum and maximum size allowed by parent
* each child is measured and constrained to the constraints of the parent
* **placeRelative** places child on the screen at a given coordinate
