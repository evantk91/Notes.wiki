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
* Depth-First Search:
   * **pre-order traversals** - check off a node as soon as it is seen before traversing further
      * starting at root, go to each child to the left
      * once we reach the left, go to back to the parent then down to the child on the right
      * return to the root and repeat for the child on the right
   * **in-order traversal** - check off node only when we have visited  its left child
      * nodes are accounted for from left to right
   * **post-order traversal** - check off node only when all of its descendents are checked
## Binary Trees
* Tree where every parent node has at most two child nodes
* Search and Delete
   * **Search** - every element is gone through if the value im looking for doesn't exist - O(N)
   * **Delete** - starts with a search to find the node to delete
      * if the node is a leaf, simply delete it
      * if the node is an internal node, child needs to be promoted up to replace the node
      * runtime of a delete is linear, O(N)
* Insert
   * keep moving down the tree until an open spot is found
   * at each level, we are inserting double the amount of nodes from the previous level
   * the number of levels is log(N)
## Binary Search Trees (BST)
* we can add rules about the ordering of elements to our trees to accomplish certain tasks fast
* BST are sorted 
   * every value on the left is smaller than the parent node
   * every value on the right is larger than the parent node
* operations such as search, insert and delete become much faster
* runtime of a BST is the **height of the tree **, log(N)
* complications:
   * unbalanced search tree - worst case for a binary tree, linear time
## Implementing a binary tree
* We can implement a binary tree by setting up a node class and a tree class

   ```
   class Tree {
      constructor(value) {
         this.root = new Node(value);
      }

      getRoot = function() {
         return this.root;
      }
   }

   class Root {
      constructor(value = null) {
         this.value = value;
         this.left = null;
         this.right = null;
      }

      getValue = function() {
         return this.value;
      }

      setValue = function(value) {
         this.value = value;
      }

      setLeftChild = function(node) {
         this.left = node;
      }

      setRightChild = function(node) {
         this.right = node;
      }

      getLeftChild = function() {
         this.left = node;
      }

      getRightChild = function() {
         this.right = node;
      }

      hasLeftChild = function() {
         return this.left !== null;
      }

      hasRightChild = function() {
         return this.right !== null;
      }
   }
   ```

## Implementing Depth First Search
* We will use a stack to store nodes that are visited

   ```
   class Stack {
      constructor() {
         this.list = [];
      }

      push = function(value) {
         this.list.push(value);
      }

      pop = function() {
         return this.list.pop();
      }

      top = function() {
         if(this.list.length > 0) {
            return this.list[-1];
         } else {
            return null;
         }
      }

      isEmpty = function() {
         return this.list.length === 0;
      }
   }
   ```

* We can implement a pre-order Depth First Search as follows:

   ```
   function preOrderDFS(tree) {
      let visitOrder = [];
      let stack = new Stack();
      let node = tree.getRoot();

      stack.push(node);
      node = stack.top();
      visitOrder.push(node.getValue());

      let count = 0;
      while(node) {
         count += 1;
         if(node.hasLeftChild()) {
            node = node.hasLeftChild();
            stack.push(node);
            node = stack.top();
            visitOrder.push(node.getValue());
         } else if(node.hasRightChild()) {
            node = node.hasRightChild();
            stack.push(node);
            node = stack.top();
            visitOrder.push(node.getValue());  
         } else {
            stack.pop();
            if(!stack.isEmpty()) {
               node = stack.top();
            } else {
               node = null;
            }
         }
      }
   }
   ```
*  The current algorithm is stuck in an infinite loop since the node is not marked as visited. We need to make a class to hold the state of the node, so that we can keep track of if the node is visited.

   ```
   class State {
      constructor() {
         this.node = node;
         this.visitedLeft = False;
         this.visitedRight = False;
      }

      getNode = function() {
          return this.visitedLeft;
      }

      getVisitedRight = function() {
          return this.visitedRight;
      }

      setVisitedRight = function() {
          this.visitedLeft === true;
      }

      setVisitedLeft = function() {
          this.visitedRight === true;
      }
   }
   ```
* We can rewrite the algorithm to use state as follows:

   ```
   function preOrderDFS(tree) {
      let visitOrder = [];
      let stack = new Stack();
      let node = tree.getRoot();

      visitOrder.push(node.getValue());
      let state = new State(node);
      stack.push(state);

      let count = 0;
      while(node) {
         count += 1;
         if(node.hasLeftChild() && !state.getVisitedLeft()) {
            state.setVisitedLeft();
            node = node.getLeftChild();
            state = new State(node);
            stack.push(state);
         } else if(node.hasRightChild() && !state.getVisitedRight()) {
            state.setVisitedRight();
            node = node.getRightChild();
            state = new State(node);
            stack.push(state);
         } else {
            stack.pop();
            if(!stack.isEmpty()) {
               state = stack.pop();
               node = state.getNode();
            } else {
               node = null;
            }
         }
      }

      return visitOrder;
   }
   ```
* we can use recursion to perform pre-order traversal

   ```
   function preOrder(tree) {
      let visitOrder = [];
      let root = tree.getRoot();

      function traverse(node) {
         if(node) {
            visitOrder.push(node.getValue());
            traverse(node.getLeftChild());
            traverse(node.getRightChild());
         }
      }

      traverse(root);
      return visitOrder;
   }
   ```
* similarly, we can perform in-order and post-order traversals recursively

   ```
   function inOrder(tree) {
      let visitOrder = [];
      let root = tree.getRoot();

      function traverse(node) {
         if(node) {
            traverse(node.getLeftChild());
            visitOrder.push(node.getValue());
            traverse(node.getRightChild());
         }
      }

      traverse(root);
      return visitOrder;
   }

   function postOrder(tree) {
      let visitOrder = [];
      let root = tree.getRoot();

      function traverse(node) {
         if(node) {
            traverse(node.getLeftChild());
            traverse(node.getRightChild());
            visitOrder.push(node.getValue());
         }
      }
   }
   ```
## Implementing Breadth First Search
* visiting the tree one level at a time
* useful in traversing graph data structures
* BFS uses queues for saving nodes vs. DFS using stacks for saving nodes
* we need to set up a Deque class as follows:

   ```
   class Deque {
      constructor() {
         this.items = [];
      }

      isEmpty() {
         return !Boolean(this.items.length);
      }

      addFront(item) {
         this.items.unshift(item);
      } 

      addRear(item) {
         this.items.push(item);
      }

      removeFront() {
         return this.items.shift();
      }

      removeRear() {
         return this.items.pop();
      }

      size() {
         return this.items.length;
      }
   }
   ```
* The Breath First Search can then be implemented as follows:

   ```
   def BFS(tree) {
      //initialize visit order and queue
      let visitOrder = [];
      let queue = new Deque();

      //start at the root of the tree
      let node = tree.getRoot();

      //add note to queue
      queue.addRear(node);

      //while queue is not empty
      while(queue.size()) {
         //remove node from front of queue and add to visit order
         node = queue.removeFront();
         visitOrder.push(node.value);

         //add left child to queue
         if(node.hasLeftChild()) {
            queue.addRear(node.getLeftChild())
         }

         //add right child to queue
         if(node.hasRightChild()) {
            queue.addRear(node.getRightChild())
         }
      }
      return visitOrder;
   }
   ```
## Implementing the Binary Search Tree
* nodes have an order - child nodes are less to the right and more to the right
* inserting a node or searching for a node is time complexity **log(N)**
* algorithm:
   * first node in queue is set to the node
   * compare node to root - insert based on comparison
   * compare next node to root and child to find insertion point
   * if there are duplicates:
      * we can override duplicates
      * keep counter or keep list of duplicates
* we can make a comparison function to compare nodes

   ```
   function compare(node, newNode) {
      if(newNode.getValue() === node.getValue()) {
         return 0;   
      } else if(newNode.getValue() < node.getValue()) {
         return -1;
      } else {
         return 1;
      }
   }
   ```
* we can use this comparison function to set up the binary search tree as follows:

   ```
   class Tree {
      constructor(value) {
         this.root = new Node(value);
      }

      getRoot = function() {
         return this.root;
      }
   
      setRoot = function(value) {
         this.root = new Node(value);
      }

      compare = function(node, newNode) {
         if(newNode.getValue() === node.getValue()) {
            return 0;
         } else if() {
            return -1;
         } else {
            return 1;
         }
      }

      insertBSTree = function(value) {
         let node = new Node(value);

         if(this.getRoot() === null) {
            this.setRoot(value);
            return;
         }

         this.recursiveInsert(this.getRoot(), node);
      }

      recursiveInsert = function(node, newNode) {
         let comparison = this.compare(node, newNode);
         
         if(comparison === 0) {
            node.setValue(newNode.getValue());
         } else if(comparison === -1) {
            if(node.hasLeftChild()) {
               this.recursiveInsert(node.getLeftChild(), newNode);
            } else {
               node.setLeftChild(newNode);
            }
         } else {
            if(node.hasRightChild()) {
               this.recursiveInsert(node.getRightChild(), newNode);
            } else {
               node.setRightChild(newNode);
            }
         }
      }
 
      ...
   }
   ```
* we can implement a search function of the binary search tree as follows:

   ```
   class Tree {
      ...
      searchBST = function(value) {
          let node = this.getRoot();
          let searchNode = new Node(value);

          while(true) {
             let comparison = this.compare(node, searchNode);
             if(comparison === 0) {
                return true;
             } else if(comparison === -1) {
                if(node.hasLeftChild()) {
                   node = node.getLeftChild();
                } else {
                   return false;
                }
             } else {
                if(node.hasRightChild()) {
                   node = node.hasRightChild();
                } else {
                   return false;
                }
             }
          }
      }
   }
   ```
