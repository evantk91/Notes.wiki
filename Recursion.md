## Introduction
* solving a larger problem by solving smaller instances of the same problem
* often involving calling a function within itself
* involves an **exit condition** or a **base case**

```
function recursive(input):
   if input <= 0
      return input
   else
      output = recursive(input - 1)
      return output
```
