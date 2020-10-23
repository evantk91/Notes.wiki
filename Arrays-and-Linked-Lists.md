## Arrays
* General **lists** have an order and no fixed length
* Arrays have locations called an **index** associated with the data point
* Arrays are stored in memory as some initial size as one continuous block
* **Lists** in contrast do not have to be next to each other in memory
* all elements are the same size
* insertion and deletion can be time consuming in arrays (linear time) while data look up is simple
## Linked Lists
* characterized by links between elements
* each element has a notion of what the element is without knowing location
* arrays lack this notion of what the next element is
* insertion and deletion is much less time consuming compared to an array (constant time)
* A **double linked list** contains pointer to next elements as well as previous elements
* Arrays vs. Linked Lists
  * Arrays store an index
  * Linked Lists store a **reference** to the next element
## Implementing a Linked List
* Python:
  * all nodes are defined with respect to the head node:
    ```
    class Node:
       def __init__(self, value):
          self.value = value
          self.next = None

    head = Node(2)
    head.next = Node(1)
    head.next.next = Node(4)
    head.next.next.next = Node(3)
    head.next.next.next.next = Node(5)
    ```



* Linked list contains a value and the pointer to the next element

   ```
   class LinkedList {
      constructor(head = null) {
         this.head = head
      }
   }
   
   class listNode {
      constructor(data) {
         this.data = data
         this.next = null
      }
   }
   ```
* Linked list can then be created as follows:

   ```
   let list = new LinkedList(node1)

   let node1 = new ListNode(2)
   let node2 = new ListNode(5)
   node1.next = node2
   ```

