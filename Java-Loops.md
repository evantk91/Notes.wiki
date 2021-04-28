## Introduction
* we often need to do the same task more than once
* a loop allows the same block of code to be repeated until some condition is met
* employing loops allows programs to easily scale
## While Loop
* useful when you want some code to run until a specific change happens

   ```
   while(passcode != 0524 && attempts < 4) {
      System.out.println("Try again.");
      passcode = getNewPasscode();
      attempts += 1;
   }
   ```
* a counter can be used to keep track of the exit condition
## For Loop
* alternative syntax to while loop
* initialization statement, a boolean expression and an updating statement

   ```
   for(int i = 0; i < 5; i++) {
      ...
   }
   ```
* the loop will continue to run until boolean is false
## break and continue
* **break** is used to exit a loop before it finishes all its iterations
* **continue** is used to skip the current iteration
## For Each Loop
* allows us to directly loop through each item in a list of items

   ```
   for(String inventoryItem : inventoryItems) {
      System.out.println(inventoryItem);
   }
   ```
* we cannot assign a new value to the loop variable
## Removing an element during traversal
* when an element is removed, index value will shift by negative one
* we should not increment a loops counter whenever we remove an element
* when using a for loop, the counter increases automatically. So, we must decrement the counter when removing an item.
* Note: avoid manipulating the size of an ArrayList when using a for-each loop 