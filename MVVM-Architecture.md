* breaking down the app into a separated architecture makes projects predictable, easy to read and highly resistant to bugs
* **Unidirectional Data Flow** - state flows down and events flow up
* **God activity** - single massive class that is responsible for everything
* **MVC** (model, view, controller) vs **MVP** (model, view, presenter) vs. **MVVM** (model, view, view model)
* **MVVM**
   * model - data layer
   * view - observes UI state, user actions
   * [View Model](https://github.com/evantk91/Notes/wiki/View-Model) - connects model and views
* State management 
* Remote vs Local state
   * **Remote state** - data originating outside application
      * asynchronous
      * shared
      * cached
      * remote data ages
   * **Local state** - completely lives in application
      * synchronous
      * predictable
      * fast