## Introduction
* extension of a linked list
* first element is called the root, branches out to several nodes
* constraints:
   * nodes must be completely connected
   * there cannot exist any cycles
* terminology:
   * **levels** - how many connections it takes to reach the root plus one
   * **parent** - node connected at higher level
   * **child** - node connected at lower level
   * **leaves** or **external node** - node that have no children
   * **edges** - connections between nodes
   * **depth** - number of edges to the root
## Tree Traversal
* no clear way to traverse a tree
* we need to have methods to make sure all elements are explored
* two broad approaches: 
   * **Depth-First Search (DFS)** - if there are children to explore, exploring them is the priority
   * **Breadth-First Search (BFS)** - priority is visiting every node on the same level
 