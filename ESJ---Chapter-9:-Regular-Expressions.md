## Introduction
* regular expressions are a way to describe patterns in string data
* form a small, separate language that is part of JavaScript and many other languages and systems
* both terribly awkward and extremely useful
* properly understanding regular expressions will make you a more effective programmer
## Creating a Regular Expression
* regular expression is a type of object either constructed with the **RegExp** constructor or written as a literal value by enclosing a pattern in forward slash characters

   ```
   let re1 = new RegExp("abc");
   let re2 = /abc/;
   ```
* backslashes
   * we need to put a backslash before any forward slash that we want to be part of the pattern
   * backslashes that are not part of special character codes will be **preserved** and change the meaning of the pattern
   * characters that have special meaning in regular expressions must be preceded by a backslash **if they are meant to represent the character itself**

      ```
      let eighteenPlus = /eighteen\+/
      ```
## Testing for Matches
* regular expression objects have a number of methods
* if you pass it a string, it will return a boolean telling you whether the string contains a match of the pattern in the expression

   ```
   console.log(/abc/.test("abcde")); //=> true
   ```
* a regular expression consisting of only nonspecial characters simply represents that sequence of characters
## Sets of Characters
* putting a set of characters between square brackets makes that part of the expression match any of the characters between the brackets
   
   ```
   console.log(/[0123456789]/).test("in 1992");
   ```
* within square brackets, a hyphen between two characters can be used to indicate a range of characters, where ordering is determined by the unicode number

   ```
   console.log(/[0-9]/).test("in 1992");
   ```
* Common character groups have their own built-in shortcuts

   ```
   \d - any digit character
   \w - alphanumeric character
   \s - any whitespace character
   \D - character that is not a digit
   \W - non-alphanumeric character
   \S - non-whitespace character
   . - ant character except for newline
   ```
* a caret character after the opening bracket **inverts** a set of character, match any character except the ones in the set

   ```
   let notBinary = /[^01]/;
   ```
## Repeating Parts of a Pattern
* When you put a **plus sign (+)** after something, it indicates that the element may be repeated more than once
* Using a **star (*)** allows the pattern to match zero times

   ```
   console.log(/'\d+'/.test("'123'"));  \\=> true
   ```
* a **question mark** makes part of a pattern optional

   ```
   let neighbor = /neighbou?r/;
   console.log(neighbor.test("neighbour"));
   ```

* use braces to indicate a pattern should occur a precise number of times
* we can specify a range of times {1,4} or open-ended ranges such as {5,}

   ```
   let dateTime = /\d{1,2}-\d{1,2}-\d{4} \d{1,2}:\d{2}/;
   ```
## Grouping Subexpressions
* use **parentheses** to enclose a part of a regular expression to be **counted as a single element**
* the i at the end of the expression makes the expression case insensitive

   ```
   let cartoonCrying = /boo+(hoo+)+/i;
   console.log(cartoonCrying.test("Boohoooohoohooo")); \\=> true
   ```

## Matches and Groups
* **exec** method will return null if no match was found and return an object with information about the match otherwise
   * exec has an index property that tells us where in the string the successful match begins
   * the object looks like an array of strings

      ```
      let match = /\d+/.exec("one two 100")
      console.log(match);
      // => ["100"]
      console.log(match.index);
      // => 8
      ```

* 