* Constraint-Driven Design
   * user interactions are measured in seconds not minutes
   * core limitations:
      * battery power
      * circular screen
      * extremely short attention spans
* glanceability
   * high contrast, large fonts, low information density, clear icons
   * layouts must respect the circle
   * tiles - large typography, progress rings
* defending the battery
   * dark theme
   * purposeful animation and assets
      * utilize lightweight vector graphics
   * layout trade-offs
      * use static grids to show information at once and save power
* Wearable Data Layer API
   * **Message client**
      * used for fire and forget calls
      * no delivery guarantees or persistance
      * immediate, one-way commands
   * **Data client**
      * synchronizing shared state
      * guarantees eventual delivery
      * persists data if devices disconnect
   * **Capability client**
      * used for feature discovery
* Avoid constant communication
   * batch data and send in efficient bursts