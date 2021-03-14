## Binary Search
* Linear Search - search each element one by one, **O(n)**
* Binary Search
   * finding the position of the target value by comparing the middle value of **sorted** values with the target
   * if the middle value is equal to the target, then we have the solution
   * eliminates half of the search space during each iteration
* Efficiency of Binary Search
   * the efficiency of binary search is **O(log(n))**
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
* Heap properties:
   * root is either the **maximum** or **minimum** value
   * elements are arranged in **increasing** or **decreasing** order
   * two types: **max** heaps and **min** heaps
      * in max heaps, parents have a **higher** value than children
      * in min heaps, parents have a **lower** value than children
   * heaps do not have to be binary and can have more than two children
   * it does not matter the order of the children as long as each child is smaller or larger than the parent
* **Max binary heap**:
   * **complete** tree (CBT)
      * all levels must be filled except for the last level
      * elements must be filled from left to right on the last level
      * this is an important consideration for selecting heaps for algorithms (priority queues)
   * **max peek** - function to get max value happens in constant time, O(1)
   * operations: 
      * searching the tree is done in linear time, O(N)
      * we can use heap properties to reduce search time
      * inserting nodes:
          * insert new node in the next open spot
          * **Heapify** - reorder the tree based on the heap property
          * runtime of **heapify** is O(log N) or the height of the tree   
* Implementation of a heap
   * often stored as arrays
   * since we know how many children are at level, we can traverse the tree from an array programmatically
   * storing a heap in an array **saves space** by avoiding the implementation of pointers
   * array needs to be a **sorted** array
## Self-Balancing Tree
* **self balancing** tree minimizes the number of levels during insertion and deletion
* **Red-Black Tree** - extension of binary search tree
   * Rule 1 - nodes are assigned a color property
   * Rule 2 - null leaf nodes that are colored black
   * Rule 3 - if a node is red, both children must be black
   * Rule 4 - root node must be black
   * Rule 5 - every path from root to leaf must have the same number of black nodes
* insertion into a Red-Black tree
   * resulting tree needs to follow R-B rules as well as BST rules
   * you should insert red nodes only and change colors as needed
   * **Case 1**: inserting root node as a red node 
       * change node to black
   * **Case 2**: insert when parent is black
   * **Case 3**: insert when parent is red 
       * if parent and its siblings are red, they should be changed to black
       * grandparent becomes red
* **Tree Rotation**
   * shift a group of nodes around in a way that changes the structure of the tree but not the order of the nodes
   * **Case 4**: the inserted node's parent is red and its sibling is black. Parent and inserted node are not on the same side as their parents.
       * perform a left rotation on the inserted node's parent
   * **Case 5**: Parent and inserted node are on the same side as their parents
       * perform a rotation at the grandparent
* Insert is has a complexity of O(log N)
* This is in contrast to the O(N) of unbalanced BSTs