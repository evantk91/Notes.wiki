## Introduction
* methods that get called at certain moments in a component's life
* three categories of lifecycle methods:
   * mounting
   * updating
   * unmounting
## Mounting Lifecycle Methods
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

* Example:

   ```
   export class Flashy extends React.Component {
      componentWillMount() {
         alert('AND NOW, FOR THE FIRST TIME EVER...  FLASHY!!!!');
      }

      componentDidMount() {
         alert('YOU JUST WITNESSED THE DEBUT OF...  FLASHY!!!!!!!');
      }

      render() {
         alert('Flashy is rendering!');
         return (
            <h1 style={{ color: this.props.color }}>
               OOH LA LA LOOK AT ME I AM THE FLASHIEST
            </h1>
         );
      }
   }

   ReactDOM.render(
      <Flashy color='red' />,
      document.getElementById('app')
   );

   setTimeout(() => {
      ReactDOM.render(
         <Flashy color='green' />,
         document.getElementById('app')
      );
   }, 2000);
   ```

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
* **componentWillReceiveProps**
   * when a component updates, called before rendering
   * only called if a component will receive props
   * automatically passed a preview of the upcoming props object that the component is about to receive

   ```
   export class TopNumber extends React.Component {
      constructor(props) {
         super(props);
         this.state = { 
            'highest': 0 
         };
      }

      componentWillReceiveProps(nextProps) {
         if(nextProps.number > this.state.highest) {
            this.setState({
               highest: nextProps.number
            });  
         }
      }

      render() {
         return (
            <h1>
               Top Number: {this.state.highest}
            </h1>
         );
      }
   }
   ```
* **shouldComponentUpdate**
   * when a component updates, called after componentWillReceiveProps but before rendering
   * if shouldComponentUpdate returns false, component will not update
   * best used if there are conditions where component should not update
   * receives two arguments: **nextProps** and **nextState**
   * compares nextProps and nextState to current this.props and this.state

   ```
   export class Example extends React.Component {
      constructor(props) {
         super(props);
         this.state = { subtext: 'Put me in an <h2> please.' };
      }

      shouldComponentUpdate(nextProps, nextState) {
         if ((this.props.text == nextProps.text) && 
            (this.state.subtext == nextState.subtext)) {
            alert("Props and state haven't changed, so I'm not gonna update!");
            return false;
         } else {
            alert("Okay fine I will update.")
            return true;
         }
      }

      render() {
         return (
            <div>
               <h1>{this.props.text}</h1>
               <h2>{this.state.subtext}</h2>
            </div>
         );
      }
   }
   ```
* **componentWillUpdate**
   * called between shouldComponentUpdate and render
   * receives nextProps and nextState
   * interacts with things outside of the React architecture
   * non-React setup before a component renders such as checking window size or interacting with an API

   ```
   export class TopNumber extends React.Component {
      constructor(props) {
         super(props);
         this.state = { 'highest': 0 };
      }

      componentWillReceiveProps(nextProps) {
         if (nextProps.number > this.state.highest) {
            this.setState({
               highest: nextProps.number
            });
         }
      }

      componentWillUpdate(nextProps, nextState) {
         if (document.body.style.background != yellow &&
             this.state.highest >= 950*1000) {
            document.body.style.background = yellow;
         } else if(!this.props.game && nextProps.game) {
            document.body.style.background = 'white';
         }
      }

      render() {
         return (
            <h1>
               Top Number: {this.state.highest}
            </h1>
         );
      }
   }
   ```
* **componentDidUpdate**
   * called after any rendered HTML has finished loading
   * passed prevProps and prevState - props and state before current updating period
   * used to interact with non-React environment after rendering
   * similar to componentWillUpdate

* **componentWillUnmount**
   * unmounting period occurs when the component is removed from the DOM
   * occurs when user navigates to a different website or closes their web browser
   * componentWillUnmount is called right before component is removed from the DOM
   * any cleanup should be performed in componentWillUnmount

![React Component Lifecycle](https://miro.medium.com/max/1718/1*u8hTumGAPQMYZIvfgQMfPA.jpeg)  