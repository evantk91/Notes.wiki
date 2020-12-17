## Introduction
* Use outside-in development process
* we start by writing tests that inform implementation of the code that a user's browser renders
## Feature Test Toolbelt
* Chai
   * assertion library that extends the type of assertions we can make
* PhantomJS
   * headless browser scriptable with a JavaScript API
   * allows us to write tests that mimic user interaction and evaluate the results
   * does not require us to render the application in the browser
* Webdriver I/O
   * provides methods that allow us to programmatically interact with the user-facing elements of our app in the headless browser
## Feature Test - User Visiting Home Page
* first feature we want to test is to check our application's empty state
   * When a user visits the homepage, the database is empty and home page starts blank
   * **browser** is provided by Webdriver I/O - we can simulate a user interacting with our website
   * **browser.url** navigates to the URL passed in as an argument 

   ```
   describe('Poetry web app', () => {
      describe('user visits root', () => {
         it('page starts blank', () => {
            browser.url('/');
         })
      });
   });
   ```
   * we need to verify behavior which in this case is that our app is in an empty state
   * we assert that the element containing poems is empty

   ```
   assert.equal(browser.getText('#poems'), '')
   ```
   * **getText** from Webdriver I/O gets the text content from the DOM element
   * the feature test becomes:

   ```
   describe('Poetry web app', () => {
      describe('user visits root', () => {
         it('page starts blank', () => {
            browser.url('/');
            assert.equal(browser.getText('#poems'), '');
         })
      });
   });
   ```