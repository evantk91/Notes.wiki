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
## Trie
* 

## Heaps
* root is either the **maximum** or **minimum** value
* elements are arranged in **increasing** or **decreasing** order
* two types: **max** heaps and **min** heaps
   * in max heaps, parents have a higher value than children
   * in min heaps, parents have a lower value than children
* heaps do not have to be binary and can have more than two children
* **Max binary heap**:
   * complete tree - all levels except last level are completely full
   * function to get max value happens in constant time, O(1)
   * searching the tree is done in linear time, O(N)
* **Heapify**
   * insert the new node in the next open spot in the tree
   * reorder the tree based on the heap property (parent is bigger than child or child is bigger than parent)
   * runtime of heapify is O(log(N)) or the height of the tree
* Implementation
   * often stored as arrays
   * storing a heap in an array saves space by avoiding the implementation of pointers
   * not every array can be represented as a heap