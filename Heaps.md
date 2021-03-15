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