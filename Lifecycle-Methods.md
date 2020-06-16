## Introduction
* methods that get called at certain moments in a component's life
* three categories of lifecycle methods:
   * mounting
   * updating
   * unmounting
# Mounting Lifecycle Methods
* three mounting lifecycle methods:
   * componentWillMount
   * render
   * componentDidMount
* when a component mounts, it automatically calls these methods in order
* **componentWillMount**:
   * when a component renders for the first time, gets called right before render
   * componentWillMount will only get called once
   * render method will execute when the componentWillMount method is done
* **componentDidMount**:
   * when a component renders for the first time, gets call right after render
   * good place to connect app to external applications such as fetching data from an API
   * good place to set timers using setTimeout or setInterval
## Updating Lifecycle Methods
* component does not update the first time it renders
* component updates everytime it renders after the first time
* updating lifecycle methods:
   * componentWillReceiveProps
   * shouldComponentUpdate
   * componentWillUpdate
   * render
   * componentDidUpdate
* whenever a component updates, it automatically calls these methods in order





