## Introduction
* graphs are data structures that represent relationships between objects
* trees are a more specific type of graph
* anatomy:
   * elements are called **nodes**
   * connections are called **edges**
* nodes and edges **both can contain information**
* **directed graph**
   * edges have a direction property
* cycles
   * cycles can occur where nodes are connected in a loop (cycles can result in infinite loops)
   * you often need to make sure graph is **acyclic**
   * a common type of graph is a **directed acyclic graph (DAG)**  
* **connectivity**
   * minimum number of edges that need to be removed for a graph to be disconnected
   * depending on the information represented, connectivity can be used to determine which graph is stronger
## Graph Representation
* you could create vertex and edge objects
   * give the vertex the list of edges it is connected to
   * operations that traverse graphs can be more inconvenient using objects
* several list based representations that are easier to traverse:
   * **edge list**
      * list of edges
      * the edges are represented by list of node IDs

         ``` 
         [[0, 1], [1, 2], [1, 3], [2, 3]]
         ```

   * **adjacency list**
      * the vertices corresponds to index in array
      * the elements represent the list of nodes adjacent to the node represented by the array index
   
         ```      
         [[1], [0, 2, 3], [1, 3], [1, 2]]
         ```

   * **adjacency matrix**
      * similar to adjacency list
      * indices represent nodes on graph
      * inner lists have one slot for each node in the graph, 
         * 1 if the node is **adjacent**
         * 0 if the node is **not adjacent**
      * diagonal is **always zero**, it would only be 1 if there was edge that started and ended on the same node

         ``` 
         [[0, 1, 0, 0], [1, 0, 1, 1], [0, 1, 0, 1], [0, 1, 1, 0]]
         ```
      * note: a single edge is represented twice
* representation chosen based on situation
## Graph Traversal
* graphs are easily traversed based on connections
* operates under the same principle as trees
* graph search vs. traversal
   * search ends when element is found
   * traversal goes through all elements
## DFS (Depth-First Search)
* algorithm:
   * pick a node and mark as seen
   * store node on a **stack**
   * pick an edge, traverse it, mark next node as seen and add to stack
   * as long as there are more edges, repeat
      * when you do hit a node you have seen before, return to previous node and try another edge
      * if you run out of edges with new nodes, pop the current node off the stack and go back to the one before it
* DFS can be written recursively
   * repeat process of picking an edge and marking node as seen until there is nothing to explore (base case)
   * move back to last level of recursion or the previous node in the search
* runtime for DFS is **O(E + V)**, the number of edges and vertices
## BFS (Breadth-First Search)
* Algorithm:
   * start with a random node and mark it as visited
   * visit every neighboring node before continuing on
      * we add the visited neighbor element to a **queue**
      * **remember:** a queue is **First In, First Out** vs. a stack that is **Last In, First Out**
   * when we run out of neighbors
      * dequeue the first element
      * mark it as visited
      * visit its unvisited neighbors
* when we dequeue, we are getting a node adjacent to the one we started with
* we can envision a BFS as creating a tree out of a graph
* efficiency: runtime for BFS is O(E + V), the number of edges and vertices
## Shortest Path Problem and Dijkstra's Algorithm
* Shortest Path Problem without weighted edges
   * solved using **Breath-First Search**
   * start at one node and visit closest nodes first until the target is found
   * keeping track of the path with the least number of edges
* Shortest Path Problem with weighted edges is solved using **Dijkstra's Algorithm**
   * begin with distance value for each node
   * uses a minimum priority queue
      * element with a minimum priority is removed efficiently
   * store neighbors into queue
      * pick node with smallest distance (greedy technique)
   * repeat the process, visiting all adjacent elements in the queue
   * we keep going until the destination node is extracted from the queue
* The runtime for Dijkstra's Algorithm is **O(N^2)**
* If the priority queue is efficient, the runtime is **O(E + V log V)**.   

 
 