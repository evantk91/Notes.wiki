* System Design
  * testing communication
  * testing broad picture thinking
  * interfaces between systems
* There is often a cool down period if you do well where they tell you to apply again
* Key Topics:
  * BFS/DFS
  * most of the problems are single relatively common algorithm + a twist
  * binary search
  * self balancing trees, heapify
  * dynamic programming
* strongly suggest using their platform
* know all the common APIs of the language you will use off the top of your head

## Data Structures Primer

| Data Structure      | Operations                                                        | 
|---------------------|-------------------------------------------------------------------|
| Array               | push(1), pop(1), index(1), length(1)                              | 
| Map/Dictionary/Hash | lookup(1), insert key-value pair(1), entries(1)                   |
| Queue               | dequeue(1), enqueue(1), (FIFO like waiting in a line)             |
| Stack               | push(1), pop(1), (LIFO like taking a chip off the top of a stack) |
| Linked List         | head(1), node.next(1), node.prev(1) (doubly-linked)               |
| Tree                | node.left(1), node.right(1), node.children(1), node.parent(1)     |
| Heap                | insert(log N), remove(log N), heapify                             |

* self balanced tree is implemented with a red-black tree

## Algorithms Primer

| Basic Algorithm               | Time Complexity  | Space Complexity |
|-------------------------------|------------------|------------------|
| Binary Search                 | O(log N)         | O(1)             |
| Priority Queue (with Heapify) | O(log N)         | O(N)             |

Linear Search: O(n)

| Sorting Algorithm   | Time Complexity  | Space Complexity |
|---------------------|------------------|------------------|
| Bubble Sort         | O(N)             | O(1)             |
| Merge Sort          | O(N log N)       | O(N)             |
| Quick Sort          | O(N log N)       | O(1)             |

* the efficiency of quick sort is dependent on the selection of the pivot point

* Greedy Algorithms
   * picks the best possible solution to a sub-problem available at the moment
   * tend to have the worse efficiency compared to other steps

* **Dijkstra's algorithm** is used to find the shortest path to all the nodes starting from a given source node
   * the time complexity of Dijkstra's algorithm is O(N^2)

| Graph Algorithms      | Time Complexity    |
|-----------------------|--------------------|
| Dijkstra's Algorithm  | O(N^2)             |
| Depth-First Search    | O(N + E)           |
| Breath-First Search   | O(N + E)           |

* N is the number of nodes in the graph and E is the number of edges in the graph

* Shortest Path Problems w/o weights are solved best using **Breadth-First Search**
* Shortest Path Problems w weighted edges are solved using **Dijkstra's Algorithm**
 
