* [Binary Search](https://github.com/evantk91/Notes/wiki/Binary-Search)
* [Tries](https://github.com/evantk91/Notes/wiki/Tries)
* [Heaps](https://github.com/evantk91/Notes/wiki/Heaps)

## Heaps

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