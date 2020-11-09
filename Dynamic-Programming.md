## Introduction
* Knapsack Problem
   * theoretical knapsack with a limited weight capacity
   * more items with a weight and value that can fit
   * how can I optimize the total value of the items given the weight constraint?
* Why dont we just put in the highest values?
* But, what if putting more lighter elements have a higher total value?
* Brute Force? Try every combination? The runtime is O(2^N)!
## Smarter Approach
* what if we maximized value for smallest weights?
* create an array keeping track of maximum weight and maximum value
* if we find a combination of small objects that is more valuable, we replace the max value
* the point: **we are taking advantage of the table to store precomputed maximum values**
* the runtime of this approach is **O(N * W)**, W is the weight limit and N is the number of elements
## Dynamic Programming
* you can make a complicated problem run much faster by breaking into a sub-problem
* you begin with a base case - smallest sub-problem, such as computing values for one object
* the solutions to sub-problems are stored in a lookup table (memoization)
* we use these solutions to add complexity at each step
* this is the hidden power - **store solutions for lookup, preventing them being calculated again**
* **One of the most useful skills going into a technical interview is the ability to spot a problem that has a dynamic programming solution**
* **Can I break this problem into sub-problems?**
 
