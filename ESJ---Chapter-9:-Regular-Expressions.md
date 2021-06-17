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