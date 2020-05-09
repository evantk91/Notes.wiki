## Time Complexity
* how long does a procedure take to run
* count how many lines of code are run
* time cost varies with the size of the input

`function stringIncludes(word, letter) {`
    `let matches;`
    `for(let i = 0; i < word.length; i++){`
      `if(word[i] === letter){`
        `matches = true`
      `}`
    `}`
    `return !!matches`
  `}`
 