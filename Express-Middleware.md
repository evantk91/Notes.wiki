## Introduction
* developers have cultural notions of _code quality_
* maintaining and updating code takes much more of a developer's time than production
   * naming variables consistently to improve the readability of a codebase
   * avoid duplication of code within a codebase
      * code duplication is an invitation for bugs since flaws are repeated
* In express, we compose functionality using **middleware functions**
## DRY (Dont Repeat Yourself
* If a program performs a similar function, we can refactor the code into a function
* We can set up **middleware** to perform logic between the server receiving a request and sending a response
* app.use() takes a callback function that is called for every received request

   ```
   app.use((req, res, next) => {
      console.log('Request received');
   });
   ```
* we can use app.use() to log the HTTP request is received. req.method is always equal to the HTTP verb.

   ```
   app.use(() => {
      console.log(`${req.method} Request Received`);
   })
   ```
* Express is composed primarily of these middleware functions
* middleware performs routing for each separate endpoint and application logic
## Next
* express middleware is given three parameter: req, res, next
* calling next() passes control to the next middleware
* without calling next(), the first route matching the path is called and execution stops

   ```
   app.use((req, res, next) => {
      console.log("A sorcerer approaches!");
      next();
   });

   app.get('/magic/:spellname', (req, res, next) => {
      console.log('The sorcerer is casting a spell!');
      next();
   });

   app.get('/magic/:spellname', () => {
      console.log(`The sorcerer has cast ${req.params.spellname}`);
      res.status(200).send();
   });
   ```
* Note: next() is useful as a way to control flow. This is why it needs to be selectively included. We dont always necessarily want to pass control to the next middleware.
## Express Routes as Middleware
* Express routes are middleware
* routes are middleware functions that handle requests and response objects
* routes also have the option of sending a response and status code and closing the connection
## Usage of app.use()
* The app.use() function signature is

   ```
   app.use([path,] callback [, callback...])
   ```
* It can be given an optional path parameter as its first argument
* Middleware can now be written for a _specific path_

  ```
  app.use('/sorcerer', (req, res, next) => {
     console.log('User has hit endpoint /sorcerer');
     next();
  });
  ```
* Note: app.use() can be given an _array_ of paths
## Middleware Stacks
* middleware is just a function with a specific signature, (req, res, next)
* functions can be defined and used as middleware such as follows:

   ```
   const logging = (req, res, next) => {
      console.log(req);
      next();
   };

   app.use(logging);
   ```
* we can introduce logging to all paths or specific routes
* middleware can also take multiple callbacks as parameters

   ```
   app.get('/spells/:id', authenticate, validateData, updateSpell)
   ```
## Open-Source Middleware
* If we find a solution we don't need to write, it allows us to work faster and more intelligently
* Express, for example, allows us to build a server quickly using carefully documented code
* importing packages allows us to perform tasks that would take a lot of research to implement
## Error Handling
* When an error is thrown, we want to be able to communicate that there was a problem to the user
* Error handling needs to be the last in the file

   ```
   app.use((err, req, res, next) => {
      console.error(err.stack);
      res.send(500).send('Something broke!');
   })
   ```
* We can invoke the error handler by passing an error object as an argument to **next()**
* When called with an error as the first argument, it will call any applicable error handler
  
   ```
   app.use('/beans/:beanName', (req, res, next) => {
      const beanName = req.params.beanName;
      if (!jellybeanBag[beanName]) {
         const error = new Error('Bean with that name does not exist')
         error.status = 404;
         return next(error);
      }
      ...
   });
   ```
## Route Parameters
* In route parameters, we end up duplicating code that appears in multiple routes
* **route.param()** can be used to perform the necessary lookup and attach it to the **req** object for subsequent middleware

   ```
   app.param('spellId', () => {
      let spellId = Number(id);
      try {
         const found = spellBook.find((spell) => {
            return spellId === spell.id;
         })
         if (found) {
            req.spell = found;
            next();
         } else {
            next(new Error('Your magic spell was not found in any of our tomes'))
         };
      } catch (err) {
         next(err);
      }
   });
   ```
* The code above intercepts any request to a route handler with the :spellId parameter
* id is passed in as an argument to the callback
* if the spell exists, it is attached to the request object. If it is not found, we pass the error to the following middleware.
* identify multiple pieces of code that accomplish the same goal, put it into a single component using **router.params**
## Merge Parameters
* when we are building web endpoints, we might access some property of a complex object
* we can invoke a router within another router
* we pass a _special configuration object_ when defining the router

   ```
   const sorcererRouter = express.Router();
   const familiarRouter = express.Router({mergeParams: true});

   sorcererRouter.use('/:sorcererId/familiars', familiarRouter);

   sorcererRouter.get('/', (req, res, next) => {
      res.status(200).send(Sorcerers);
      next();
   });

   sorcererRouter.param('sorcererId', (req, res, next, id) => {
      const sorcerer = getSorcererById(id);
      req.sorcerer = sorcerer;
      next(); 
   });

   familiarRouter.get('/', (req, res, next) => {
      res.status(200).send(`Sorcerer ${req.sorcerer} has familiars ${getFamiliars(sorcerer)}`);
   })

   app.use('/sorcerer', sorcererRouter);
   ```
* two endpoints: **/sorcerer** and **/sorcerer/:sorcererId/familiars**
* familiars are nested into the sorcerer endpoint - indicating sorcerer has many familiars
* the object passed when creating the familiarRouter tells Express that the familiarRouter should have access to parents passed into parent router
* we then tell express that the path for familiarRouter is the same as sorcererRouter with the additional path