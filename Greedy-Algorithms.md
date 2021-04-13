## Introduction
* Greedy Technique
   * picks up the "best" possible solution to a sub-problem **available at the moment**
   * greedy algorithms use the greedy technique
* for example, lets say you have to points A, B, C, D
   * reaching B from A takes 1 min
   * reaching D from B takes 10 min
   * reaching C from A takes 5 min
   * reaching D from C takes 10 min
   * following the greedy technique, we choose to go via B from the standpoint of A
* Greedy algorithms might not be the most effective at all times (greedy algorithms tend to have worse efficiency compared to other techniques such as divide and conquer, dynamic programming)
* famous greedy algorithms:
   * Dijkstra's Shortest Path Algorithm
   * A* search Algorithm
   * Prim's algorithm for minimal spanning tree
   * Kruskal's algorithm for minimal spanning tree
   * knapsack problem
   * travelling salesman problem
* key takeaways:
   * greedy solution uses best possible choice at each step of the algorithm
   * as we are not considering future scenarios, a greedy solution might not be the most effective solution
   * consider whether or not the greedy technique will work for all future steps
## Dijkstra's Shortest Path Algorithm
* Given a graph containing nodes
   * each node is connected with a connecting edge with a distance
* We can use **Dijkstra's algorithm** to find the shortest path to all nodes starting from a given source node
* Algorithm:
   1. Create a dictionary to store the shortest distance for each node

      ```
      {'A': 0, 'B': 5, 'C': 3, 'D': 2, 'F': 6, 'E': 4}
      ```

   2. Start with the source node (Distance from source to source is 0)
   3. Set initial distance for the other nodes to infinity (Distance to all other nodes is unknown initially)
   4. Create a set named unvisited containing all node that have yet to be visited
   5. Create a **path** dictionary to keep track of the previous node that can lead to current node
      
      ```
      {'B': 'A', 'C': 'D', 'D': 'A', 'F': 'C', 'E': 'C'}
      ```

   6. As long as **unvisited** is not empty, repeat the following procedure:
       * find the unvisited node having smallest known distance from the source node
       * From the current node, find all the **unvisited** neighbors. For this, you have to calculate the distance of each unvisited neighbor
       * if the calculated distance of the unvisited neighbor is less than the known distance in the result dictionary, update the shortest distance in **result**
       * if there is an update in the result, you need to update the **path** dictionary for the same key
       * remove the node from the **unvisited** set
* efficiency:** O(N^2)**

 
