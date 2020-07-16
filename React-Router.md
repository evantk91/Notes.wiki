## Introduction
* making an app with multiple URLs that contain different components
* client side routing uses client side code to handle the routing, fetching, and displaying of the data in the browser
* allows you to swap different components rather than requesting a separate page from a server
* client side routing benefits from making only one request from the server
* limits of client side routing:
   * Loading of CSS and JavaScript
      * loading all files on initial request can take a while
      * important for larger applications
   * analytics
      * harder to use analytical tools that track page views
      * additional scripts are needed
   * harder to design
      * plan out all the possibilities
      * might feel like we are repeating designs we have already completed
## Browser History
* **window.history** - will pass by the browser history
   * **window.history.back()** - will take you to the last page visited
   * **window.history.forward()** - will take you to the next page in the history
* **pushState(state, title, url)** - allows you to push history entries
   * state - object associated with the new history entry
   * title - currently ignored by most browsers, it is safe to pass an empty string
   * url - url for new history entry
## Components As Routes
* React router allows component rendering to be dependent on the URL
* React router is a collection of navigational components that compose declaratively with your application
* Creating the main route:
   * install react router dom

      ```
      npm install react-router-dom
      ```
   * import BrowserRouter and Route from react router dom

      ```
      import { BrowserRouter as Router, Route } from 'react-router-dom'
      ```

   * Router and Route as used as follows in the component:

      ```
      import React from 'react';
      import ReactDOM from 'react-dom';
      import { BrowserRouter as Router, Router } from 'react-router-dom';

      const Home = () => {
         return (
            <div>
               <h1>Home!</h1>
            </div>
         );
      };

      ReactDOM.render((
         <Router>
            <Route path="/" component={Home} />,
         </Router>)
         document.getElementById('root')
      );
      ```
   * Router is the base for the routing
   * Route  component has two props, path and component. When URL matches this path, render this component
* Creating additional routes:
   * Routes can be added to the Router as follows:

      ```
      ReactDOM.render((
         <Router>
            <div>
               <Route exact path="/" component={Home} />
               <Route path="/about" component={About} />
               <Route path="/login" component={Login} />
            </div>
         </Router>),
         document.getElementById('root')
      );
      ```
   * Router can only have one child element so the Routes needed to be wrapped
   * Home component will always be rendered. This is useful for a constant header or footer.
   * Change route to an exact path if the home component is not always rendered
* using **render** - render can be used to write short inline code
* **render** prop works similarly to component where we pass a function that returns JSX 

   ```
   <Route path="/" render={() => <h1>Home!</h1>} />
   ```
* NavLinks allow for updating the browser URL and rendering a Route component with a rendered component as a link. Style can be added to the rendered elements.
* **switch** can be used to render first matching component
## Nested Routes
* Routes can be written inside components that are themselves children of other Routes
* Master/Detail pattern:
   * create two sibling components
   * one for the master list and one for the details of a specific item in the list
   * parent component keeps track of all the list data, which item is currently selected, and pass down props to both
   * changing state will not change the URL
   * no way of directly linking to a particular item
* websites like YouTube assigns a unique value to the URL for convenient sharing and bookmarking
* Using React-Router, we can make the Item component the child of the List component
   * the List component renders using a Route that matches path /videos
   * within List, we add a second Route that renders Item when the path matches /videos/:videoId

   ```
   class App extends Component {

     state = {
       movies: {
         1: { id: 1, title: 'A River Runs Through It' },
         2: { id: 2, title: 'Se7en' },
         3: { id: 3, title: 'Inception' }
       }
     }

     render() {
       return (
         <Router>
           <div>
             <NavBar />
             <Route exact path="/" render={() => <div>Home</div>} />
             <Route path='/movies' render={routerProps => <MoviesPage {...routerProps} movies={this.state.movies}/>} />
           </div>
         </Router>
       );
     }
   }
   ```
* **routerProps** is passed down containing information on the Route component
* in addition, we also pass information about the movies

* MoviesPage component is purely presentational. The MoviesList component renders each link for each movie as follows:

   ```
   import React from 'react';
   import { Link } from 'react-router-dom';

   const MoviesList = ({ movies }) => {
      const renderMovies = Object.keys(movies).map(movieID => 
         <Link key={movieID} to={`/movies/${movieID}`}>{movies[movieID].title}</Link>
      );

      return(
         <div>
            {renderMovies}
         </div>
      );
   };

   export default MoviesList;
   ```
* props are destructured to reference movies directly
* movies is iterated over by key. The key is used directly and to access information for each movie.
* the key is used to create a dynamic path for each movie using the Link component

* Next step is to display details about a given movie using a component when navigated to '/movies/:movieId'
* MovieShow component will show information on a movie

   ```
   import React from 'react';

   const MovieShow = props => {
      return(
         <div>
            <h3>Movies Show Component!</h3>
         </div>
      );
   }

   export default MovieShow;
   ```
* add a nested route into the MoviesPage component to display the MovieShow container if route matches

   ```
   import React from 'react';
   import { Route } from 'react-router-dom';
   import MoviesList from '../components/MoviesList';
   import MovieShow from '../components/MovieShow';

   const MoviesPage = ({ match, movies }) => (
      <div>
         <MoviesList movies={movies} />
         <Route path={`${match.url}/:movieId`} component={MovieShow} />
      </div>
   )

   export default MoviesPage
   ```
* match is inherited from this.props from the routerProps
* match is the exact URL that caused MoviesPage to render

* to get MovieShow to show individual movie information, we need to pass down the movies as a prop
* the information for which movie to display is only available from the URL
* using a render prop, we can pass a function that has access to information about the route itself

   ```
   import React from 'react';
   import { Route } from 'react-router-dom';
   import MoviesList from '../components/MoviesList';
   import MovieShow from '../components/MovieShow';

   const MoviesPage = ({ match, movies }) => (
      <div>
         <MoviesList movies={movies} />
         <Route path={`${match.url}/:movieId`} render={routerProps => <MovieShow {...routerProps} movies={movies} />} />
      </div>
   )

   export default MoviesPage
   ```
* from the router props, the match contains all the parameters from the URL stored in match.params
* parameters are defined in a route's page by prepending a colon, so in this case the only parameter is movieId
* In this case, we only have one paramenter, movieId, which we defined in MoviesPage
* Combining information from the router props and the movies prop, we can access a specific movies whose key matches the MovieId from the path

   ```
   import React from 'react';

   const MovieShow = ({match, movies}) => {
      return(
         <div>
            <h3>{movies[match.params.movieId].title}</h3>
         </div>
      );
   }

   export default MovieShow;
   ```
* with this setup, users of this site could bookmark or share the URL for a specific movie
* Default route - a default route can be set up when no movie is specified using the match prop:

   ```
   import React from 'react';
   import { Route } from 'react-router-dom';
   import MoviesList from '../components/MoviesList';
   import MovieShow from '../components/MovieShow';

   const MoviesPage = ({ match, movies }) => (
      <div>
         <MoviesList movies={movies} />
         <Route exact path={match.url} render={() => <h3>Choose a movie from the list above</h3>} />
         <Route path={`${match.url}/:movieId`} render={routerProps => <MovieShow {...routerProps} movies={movies} />} />
      </div>
   )

   export default MoviesPage
   ```
* this is the nested version of the default route since these routes will render inside the /movies route  
