* Introduction
   * **declarative model** - you describe what the UI should look like for a given state and framework handles the rest
   * **interoperable** - compose views and XML views can be used along side each other
   * **compose function** - atomic unit
   * UI is a function of **state** - when state changes, compose re-executes the function and produces a new UI
   * Three phases
      * composition
      * layout
      * drawing
* Implementation:
   * annotate with `@Compose`
   * capitalize the name

      ```
      @Composable
      fun GreetingCard(name: String) {
         Column(
            modifier = Modifier.padding(24.dp)
         ) {
            Text(
               text = "Hello,",
               color = MaterialTheme.colorScheme.primary
            )
            Text(
               text = name,
               style = MaterialTheme.typography.headlineMedium
            )
         }
      }
      ```
   * **modifier** is used to change how a composable looks or behaves
* [Compose Layout System](https://github.com/evantk91/Notes/wiki/Compose-Layout-System)
* [Compose State Management](https://github.com/evantk91/Notes/wiki/Compose-State-Management)
* Material 3
* [Compose Navigation](https://github.com/evantk91/Notes/wiki/Compose-Navigation)
* [Custom Layouts](https://github.com/evantk91/Notes/wiki/Custom-layouts)
* [View Models and Compose](https://github.com/evantk91/Notes/wiki/View-Models-and-Compose)
* [Lazy Layouts](https://github.com/evantk91/Notes/wiki/Lazy-Layouts)
* [Background Work](https://github.com/evantk91/Notes/wiki/Background-Work)
* [Notifications](https://github.com/evantk91/Notes/wiki/Android-Notifications)
* [Dependency Injection](https://github.com/evantk91/Notes/wiki/Dependency-Injection)