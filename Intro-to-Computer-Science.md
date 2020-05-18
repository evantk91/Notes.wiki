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

## Big O notation
* asymptotic time complexity - as n approaches infinity
* binary search divides the dataset with each attempt to find a match
* time complexity is in terms of the leading exponent of our formula
* upper asymptotic bound
* multiply the big O of the function by n for each nested loop
* take the runtime of built-in functions into account
* amortized time - the worst case happens every once in a while, but once it happens, it won't happen again for a long time
* deep comprehension and derivation is important rather than memorizing common runtimes

## Recursion
* functions that call themselves
* function has a stopping point called the base case
* choose an example, solve the example and reword our solution using our function. Then find the base case.

## Sorting Algorithms
* certain problems become easier when collection is sorted (binary search)
* Insertion Sort - find the minimum of an array, remove the minimum, then find the minimum of the remaining (big O - O(N^2))
* Note: Good developers don't lean on their intelligence, they lean on their process
* Merge Sort (sorted arrays):
  * producing one sorted array from two sorted arrays
  * compare first elements of both arrays, remove smaller of the two and store in sorted array
  * once one of the arrays is empty, concatenate the remaining from the other array
  * big O is the sum of the lengths of the two arrays

## Data Structures
* arrays
  * space is allocated in memory for the array, variable points to the address in memory, fixed amount is allocated for each element
  * to retrieve elements, the address is accessed and the element is accessed based on bits allocated to each element
  * adding or removing elements to the end of the array is of time complexity O(1), adding or removing elements from the beginning of the array is O(N) since it involves reallocating memory
  * arrays rely on using contiguous locations in memory, which can result in space running out and copying the array to a new memory location
* linked lists
  * stores data associated with each element and a point to an address in memory (node)
  * each node can be anywhere in memory and the previous node knows the address
  * nodes can be represented in javascript as an array and the linked list as a collection
  * adding an element to a linked list involves finding the node at the location where the new element is inserted. Determining where this node points to, changing the new node to this location and having the node point to the new node (The time cost is the index where the node is added rather than the length of the linked list/array)
  * linked lists are less costly for frequently changing data
* Trees
  * connects parent-child node relationship
  * root node is the only node without a parent
  * recursive data structure
  * binary search tree:
    * nodes can have no more than two children
    * each left child node is than than its parent and each right node is more than the parent node
    * trees hold data in one direction, each parent knows about its children (directed tree)
    * each node has its own data, its right child, and its left child
    * Add node to a tree:
      1. Take the number we are looking to insert and starting at the root node, compare against current node
      2. We look at the left or right depending on whether the new node is smaller or larger
      3. If there is no existing node, we insert the node. Otherwise, we go through the process of comparing again
 * Graphs
   * pairwise connections between items
   * points(vertices) and edges(lines)
   * edges can be directed or undirected
   * a graph can also be cyclic
   * graph is recursive - consisting of components
   * Breath First Approach:
     * Queue - data structure where we add and remove elements. elements only get added to the back of the queue and only gets removed if it was the first element added to the queue
     * start at a given vertex and mark it as visited
     * visit adjacent vertices and add it to the queue. A vertex is marked as explored if all of its adjacent vertices have been visited.
   * Depth First Search:
     * push on until a dead end is reached
     * start at a given vertex, every time we visit a vertex we place it on a stack (last in first out)
     * explore every line fully then backtrack to explore other lines
## Hashes
 * supports key based lookup
 * cost is O(1) once we know where to look
 * a hash function is used to determine where to place an element and associated data. The information in the key also determines where to retrieve data.
 * if a slot is already filled, we run into a collision. Using separate chaining, the data is stored in a linked list.
 * choose a hash function that minimizes the chance of collision



 