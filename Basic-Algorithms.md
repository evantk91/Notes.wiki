## Binary Search
* Linear Search - search each element one by one, O(n)
* Binary Search
   * finding the position of the target value by comparing the middle value of sorted values with the target
   * if the middle value is equal to the target, then we have the solution
   * eliminates half of the search space during each iteration
* Efficiency of Binary Search
   * the efficiency of binary search is O(log(n))
   * this is based on looking at a results table
   * we can solve for the efficiency algebraically
   
   ```
   n * (1/2) ^ s = 1, where n is the input size and s is the number of algorithm steps

   n = 2 ^ s

   s = log(n)
   ```
   
* Efficiency for algorithms
   * memorize the efficiencies for common algorithms
   * if an algorithm is not familiar
      * writing a mathematical proof
      * making a results table allows you to see patterns