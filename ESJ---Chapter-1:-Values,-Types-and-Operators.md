## Introduction
* All data is stored as long sequences of bits
* bits are organized into values. Each value type play different roles.
* the atomic elements of JavaScript are the value types and the operators that act on them
## Numbers
* JavaScript uses a fixed number of bits to store a single number value
* calculations with integers up to a limit (~ 9 quintillion) are guaranteed to be precise
* calculations with fractional numbers are not as precise and it is important to be aware of this
## Special Numbers
* Infinity, -Infinity and NaN
* Do not put too much trust into infinity-based computation
* You will get NaN when a numeric operation doesn't yield a meaningful result
## Strings
* whenever a backslash is found inside quoted text, it indicates the character after it has a special meaning
* This is called **escaping** the character

   ```
   "This is the first line\nAnd this is the second"
   ```
* If two backslashes follow each other, they are interpreted as a backslash that is part of the string

   ```
   "A newline character is written line \"\\n\"."
   ```