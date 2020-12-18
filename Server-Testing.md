## Introduction
* used to test the server response only
* "disconnect" the browser and interact directly with the server using requests
* commonly used to test API responses including checking status codes and error messages
## Testing HTML Responses
* it is possible to use .include() to verify that the HTML response contains certain strings
* this gets cumbersome to verify hierarchical relationships between elements
* We can use the jsdom library to improve this type of assertion
   * it allows us to select elements of the DOM and check relationships and content
   * we can abstract the jsdom functionality as follows:

      ```
      const parseTextFromHTML = (htmlAsString, selector) => {
         const selectedElement = jsdom(htmlAsString).querySelector(selector);
         if(selectedElement !== null) {
            return selectedElement.textContent;
         } else {
            throw new Error(`No element with selector ${selector} found in HTML string`);
         }
      }
      ```
   * takes in HTML response as a string and the desired selector and returns the text content of the element
* An example of using the parseTextFromHTML is below:

   ```
   describe('HTML Tests', () => {
      describe('#bar', () => {
         it('should include the string "Hello"', () => {
            const foo = '<html><div id="bar">Hello</div><div id="buzz">Hello</div></html>';
            assert.include(parseTextFromHTML(foo, '#bar'), 'Hello');
         })
      });
   });
   ```
* We need a way to receive asynchronous responses from the server and then act on them
* we can use the async/await construct
* we can import the library **supertest**
   * this library is specifically designed for testing server responses
   * integrates with mocha and chai

   ```
   await request(app)
      .get('/')
      .send()
   ```
   * we chain any desired properties or inputs to the HTTP call
   * use .send() to make the request
* the following is an example server side test:

   ```
   describe('the homepage', () => {
      it('returns the correct content', async () => {
         const response = await request(app)
            .get('/')
            .send();
      })
   })
   ```
## Server Testing Patterns
* every test adds time to the testing cycle and can require maintenance if changes are made to the server behavior
* As you develop an application, you may realize that you can replace feature tests or reduce them with equal coverage at a lower level
* you should aim to pick a set of tests that give you the best combination of reliable, complete and fast tests
* Server tests often provide feedback in terms of HTTP domain concepts
* Status codes:
   * ensure that the HTTP status codes are returned as expected
   * we verify status codes using an assertion like follows:
   
      ```
      assert.equal(response.status, 200);
      ```
   * using TDD, we expect the assertion to fail, we implement the behavior to pass, then refactor
* Response Content:
   * we are looking at HTML responses that are rendered by the front-end
   * it is important to consider both the intended and unintended user behavior
   * two categories:
      * expected use cases of our application
      * unexpected or invalid use of our application
   * for example, you may receive the following response:

      ```
      response.text = '<div><div id="my-name">My Name</div></div>'
      ```

   * we can retrieve the content of #my-name and check it:

      ```
      assert.include(parseTextFromHTML(response.text, '#my-name'), "My Name");
      ```
* An example server level test is as follows:

   ```
   const parseTextFromHTML = (htmlAsString, selector) => {
      const selectedElement = jsdom(htmlAsString).querySelector(selector);
      if (selectedElement !== null) {
         return selectedElement.textContent;
      } else {
         throw new Error(`No element with selector ${selector} found in HTML string`);
      }
   }

   describe('root page', () => {
      describe('GET request', () => {
         it('returns a 200 status', async () => {
            const response = await request(app).get('/');
            assert.equal(response.status, 200);
         });

         it('contains the correct title', async () => {
            const response = await request(app).get('/');
            assert.equal(parseTextFromHTML(response.text, '#page-title'), "Messaging App");
         });
      });
   });
   ```   
## Refactoring
* Once we have a set of passing assertions, we look for opportunities to refactor
* What if we want to create a profile page
   * We can hard code routes for each profile as follows:
      
      ```
      router.get('/alice', (req, res) => {
         res.send('<h1 id="welcome-message">Welcome alice!</h1>')
      });

      router.get('/bob', (req, res) => {
         res.send('<h1 id="welcome-message">Welcome bob!</h1>')
      });
      ```
   * we can rewrite these routes as

      ```
      router.get('/:username', (req, res) => {
         res.send('<h1 id="welcome-message">Welcome ' + req.params.username + '!</h1>')
      });
      ```
   * for larger projects, responding with inline HTML strings could be difficult to organize and maintain
   * refactoring with a templating library like Handlebars separates the HTML from the JavaScript
   * .render is used to create the view using the .handlebars file
   * in profile.handlebars, we have
   
      ```
      <h1 id="welcome-message">Welcome {{ username }}!</h1>
      ```
   * we can refactor the route as,

      ```
      router.get('/:username', (req, res) => {
         const username = req.params.username;
         res.render('profile', {username});
      });
      ```
## API Errors
* users interact with the server in unexpected or disallowed ways
* ensuring the app is designed to withstand these issues and that the error interactions are well bounded is important
* often many "sad paths" to consider
* testing these at the server level saves us from testing at a more intensive level

