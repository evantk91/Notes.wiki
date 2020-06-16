## Class Components
* fully featured, holds state, accesses lifecycle methods
* all components can be written as class components
* If you are not sure how complex a component will be, start with a class component
* **Pure component** - does not have access to shouldComponentUpdate, performs an automatic, shallow comparison of old and new props and state

```
import React, { PureComponent } from 'react'

class App extends PureComponent {
   render() {
      return <div></div>
   }
}

export default App
```

## Container Components and Presentational Components
* Separating container components from presentational components is a popular pattern
* if a component has to have state, make calculations based on props or manage any other complex logic,
component shouldn't also have to render JSX
* container component manages logic of figuring out what to display and presentational component renders JSX
* if a component does a significant amount of work in both area, this pattern should be used
* Example container component:

   ```
   import React from 'react';
   import ReactDOM from 'react-dom';
   import { GuineaPigs } from '../components/GuineaPigs'

   const GUINEAPATHS = [
      'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-guineapig-1.jpg',
      'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-guineapig-2.jpg',
      'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-guineapig-3.jpg',
      'https://s3.amazonaws.com/codecademy-content/courses/React/react_photo-guineapig-4.jpg'
   ];

   class GuineaPigsContainer extends React.Component {
      constructor(props) {
         super(props);
         this.state = { currentGP: 0 };
         this.interval = null;
         this.nextGP = this.nextGP.bind(this);
      }

      nextGP() {
         let current = this.state.currentGP;
         let next = ++current % GUINEAPATHS.length;
         this.setState({ currentGP: next });
      }

      componentDidMount() {
         this.interval = setInterval(this.nextGP, 5000);
      }

      componentWillUnmount() {
         clearInterval(this.interval);
      }

      render() {
         let src = GUINEAPATHS[this.state.currentGP];
         return <GuineaPigs src={src} />;
      }
   }

   ReactDOM.render(
      <GuineaPigsContainer />,
      document.getElementById('app')
   );
   ```
* Example presentational component:

   ```
   import React from 'react';

   export class GuineaPigs extends React.Component {
      render() {
         const src= this.props.src;
         return (
            <div>
               <h1>Cute Guinea Pigs</h1>
               <img src={src} />
            </div>
         );
      }
   }
   ```

## Functional Components
* A component class without state can be rewritten as a JavaScript function
* A stateless component such as follows:

   ```
   export class MyComponentClass extends React.Component {
      render() {
         return <h1>{this.props.title}</h1>;
      }
   }
   ```
  can be rewritten as a **functional component**:

   ```
   export const MyComponentClass = (props) => {
      return <h1>{props.title}</h1>;
   }
   ```
* props are accessed as a parameter to the function
* this emphasizes that components are basically functions
## More on Presentational Components
* primarily concerned with how things look
* they do not know how to alter the data that they render
* rarely have any internally changeable state properties
* stateless functional components
* presentational components can have a degree of interactivity through the use of call backs
* below is an example of a text field component that provides a consistent styling, limits the amount of characters of input, and establishes a straightforward API:

```
const defaultLimit = 100
 
const TextField = (props) => 
   <input
      className="field field-light"
      onChange={this.props.onChange}
      maxLength={this.props.limit || defaultLimit}
   />;
```  
## More on Container Components
* primary concerned with how things work
* rarely have any HTML markup of their own
* stateful components
* responsible for providing data and behavior to their children
* separation of concerns:
   * isolate the UI layer in the presentational component
   * wrap the presentational component in a container component that handles state and logic

* Example Presentational Components **Book** and **BookList** renders information for each book
```
import React from 'react';
 
const Book = ({ title, img_url }) => (
   <div className="book">
      <img src={ img_url } alt={title}/>
      <h3>{ title }</h3>
   </div>
)
 
export default Book;
```
```
import React from 'react';
import Book from './Book';
 
const BookList = ({ books }) => (
   <div className="book-list">
      { books.map(book => <Book title={book.title} img_url={book.img_url} />) }
   </div>
)
 
export default BookList;
```
* Example container component **BookListContainer**
   * maintains and passes down state
   * handles request for data from a remote API

```
import React from 'react';
import BookList from './BookList';
 
class BookListContainer extends React.Component {
   constructor() {
      super()
 
      this.state = {
         books: []
      };
   }
 
   componentDidMount() {
      fetch('https://learn-co-curriculum.github.io/books-json-example-api/books.json')
         .then(response => response.json())
         .then(bookData => this.setState({ books: bookData.books }))
   }
 
   render() {
      return <BookList books={this.state.books} />
   }
}
 
export default BookListContainer;
```
* container-presentation pattern enhances separation of concerns, decouples presentation and data layers and enables reuse
* Note: it is entirely possible to write React applications as a single functional component using hooks
## Fragments
* allows for a component to return multiple elements without adding a wrapper to the DOM
* <React.Fragment></React.Fragment> or <></> shorthand
* reduces alot of unnecessary DOM elements
* Fragments can take a key attribute

```
const Bookshelf = props => {
   return (
      <section>
         {props.books.map(book => (
            <React.Fragment key={item.id}>
               <h1>{book.title}</h1>
               <h2>{book.author}</h2>
            </React.Fragment>
         ))}
      </section>
   );
}
```