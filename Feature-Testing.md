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
   * the implementation of the feature is then driven by the failing test
   * we write just enough code to make the test pass
## Feature Test II - Title and Text of Poem
* We want to write a test to check if the application saves the title and text of a user's poem on submit
* Functionality we want to test:
   1. User enters text into a text input, the poem
   2. User enters text into a second input, the title
   3. User presses the submit button
* We start off with the **describe** and **it** blocks as follows:

   ```
   describe('demo poetry web app', () => {
      it('saves the user poem and title', () => {
         const title = 'Words Birth Worlds';
         const poem = 'Our words are marvelous weapons with which we could behead the sun';
      });
   });
   ```
* we use **.setValue** method to send a sequence of keystrokes to an element based on an argument
   * the first argument is the CSS selector that references an HTML element
   * the second argument is the value you want to assign

   ```
   browser.setValue('input[id=title]', title);
   browser.setValue('textarea[id=poem]', poem);
   ```
* we use .click method to mimic a user clicking on a submit button

   ```
   browser.click('input[type=submit]');
   ```
* the feature test becomes:

   ```
   describe('demo poetry web app', () => {
      it('saves the user poem and title', () => {
         const title = 'Words Birth Worlds';
         const poem = 'Our words are marvelous weapons with which we could behead the sun';
         browser.url('/');
         browser.setValue('input[id=title]', title);
         browser.setValue('textarea[id=poem]', poem);
         browser.click('input[type=submit]');
      });
   });
   ```
* we add assert statements to verify that the string includes substrings of the title and poem

   ```
   describe('demo poetry web app', () => {
      it('saves the user poem and title', () => {
         const title = 'Words Birth Worlds';
         const poem = 'Our words are marvelous weapons with which we could behead the sun';
         browser.url('/');
         browser.setValue('input[id=title]', title);
         browser.setValue('textarea[id=poem]', poem);
         browser.click('input[type=submit]');

         assert.include(browser.getText('#poems'), title);
         assert.include(browser.getText('#poems'), author);
      });
   });
   ```
## Stepping down the TDD Pyramid
* we implement changes to the HTML to include elements indicated
* But, once the failure comes from the _verification_ phase, it usually means we are dealing with behavior not just the existence of elements
## Conclusion
* when developing a new feature, feature tests are where to start
* often incorporate every layer of the application
* using **webdriver I/O** and **mocha** we can exercise features the same way a user would
* feedback is often in the terms of HTML
* feature tests are slower and errors are difficult to interpret. The value is confidence that the software functions as expected.
