## How to Prepare
1. Try to solve the problem on your own
   * develop a solution with as little help as possible
   * think about space and time efficiency
2. Write the code on paper - get used to how slow it is to write and edit code on paper
3. Test your code on paper
   * test general cases, base cases, error cases on paper
   * you need to do this in interview setting, so best to practice in advance
4. Type your code as is into the computer
   * list all errors you make so you can keep them in mind during the interview
## What You Need To Know
* Core Data Structures, Algorithms, and Concepts
  * most interviewers will not ask about specific algorithms
  * Know the basics:
    * Data Structures
      * Linked Lists
      * Trees, Tries & Graphs
      * Stacks & Queues
      * Heaps
      * Vectors/ArrayLists
      * Hash Tables (particularly important)
    * Algorithms
      * Breadth-First Search
      * Depth-First Search
      * Binary Search
      * Merge Sort
      * Quick Sort
    * Concepts
      * Bit Manipulation
      * Memory (Stack vs. Heap)
      * Recursion
      * Dynamic Programming
      * Big O Time & Space
  * make sure to understand how to use and implement
  * space and time complexity where applicable
* Powers of 2 Table - useful to know for scalability or any sort of memory limitation
## Problem Solving Process
1. Listen Carefully
   * mentally record any **unique** information in the problem
   * reasonable to assume information is given for a reason
   * write out pertinent information on a whiteboard
2. Draw an example
   * dramatically improves ability to solve an interview question
   * create an example that is:
     * specific, should use real numbers or strings
     * sufficiently large to show patterns
     * not a special case
3. State Brute Force Algorithm
   * state even if it is obvious and terrible
   * dont want to give off the impression that you dont see an easy solution
   * explain what the space and time complexity is and then dive into improvements
   * starting point for optimization and helps wrap your head around the problem
4. Optimize
   * few techniques that work well are:
     * look for any unused information
     * use a fresh example
     * solve it "incorrectly"
     * make time vs. space tradeoff
     * precompute information
     * use a hash table (widely used in interviews)
     * best conceivable runtime
5. Walk Through
   * take a moment to solidify understanding of the algorithm
   * walk through your algorithm and get a feel for the structure of the code
   * know what the variables are and when they change
   * pseudocode with basic steps (for example, (1) search array, (2) find biggest, (3) insert in heap)
6. Implement
   * write beautiful code meaning:
     * modularized code
     * error checks
     * use other classes/structs where appropriate
     * good variable names
   * if you see something you can refactor later on, then explain this to your interviewer
7. Testing
   * try this approach:
     * start with a "conceptual" test
     * weird looking code
     * hot spots (base cases in recursive code, integer division, null nodes in binary trees, start and end of iteration through a linked list) 
     * small test cases
     * special cases
  * when a bug is discovered, carefully analyze why the bug occurred and ensure that your fix is the best one

      

