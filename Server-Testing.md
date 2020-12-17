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
