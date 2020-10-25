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
  
  * we can print out all values of the linked list as follows:

    ```
    print(head.value)
    print(head.next.value)
    print(head.next.next.value)
    print(head.next.next.next.value)
    print(head.next.next.next.next.value)
    ```

  * we can write a function that prints out all the values of the linked list:

    ```
    def print_linked_list(head):
       current_node = head
      
       while current_node is not None:
          print(current_node.value)
          current_node = current_node.next

    print_linked_list(head)
    ```

  * we can write a function that creates the linked list from a list of values:

    ```
    def create_linked_list(list):
       head = None
       for value in input_list:
          if head is None:
             head = Node(value)
          else:
              current_node = head
              while current_node.next:
                 current_node = current_node.next
              current_node.next = Node(next)
        return head
    ```
  * We can write a function that creates the list without a nested loop:

    ```
    def create_linked_list(input_list):
       head = None
       tail = None
       for value in input_list:
          if head is None:
             head = Node(value)
             tail = head
          else:
             tail.next = Node(value)
             tail = tail.next
       return head
    ```
  
* JavaScript:
  * To initialize a linked list:

    ```
    class LinkedList {
      constructor() {
        this.head = null;
      }
    }
   
    class listNode {
      constructor(data, next = null) {
        this.data = data
        this.next = next
      }
    }
    ```

  * Linked list can then be created as follows:

    ```
    let list = new LinkedList()
    ```
  * Inserting a node at the beginning:
    
    ```
    LinkedList.prototype.insertAtBeginning = function(data) {
       let newNode = new Node(data);

       //pointer next is assigned to head node
       newNode.next = this.head;

       //the head pointer is now pointer to the new node
       this.head = newNode;
       return this.head;
    }
    ```
  * Inserting a node at the end:
    
    ```
    LinkedList.prototype.insertAtEnd = function(data) {
       let newNode = new Node(data)

       //when the list is empty, then the head itself will point to the new node
       if(!this.head) {
          this.head = newNode;
          return this.head;
       }

       //traverse the list to find the tail
       let tail = this.head
       while(tail.next !== null) {
          tail = tail.next;
       }
       //update the tail's pointer
       tail.next = newNode;

       return this.head;
    }
    ```

  * Inserting a node at a given random position:

    ```
    //gets node at the desired position
    LinkedList.prototype.getAt = function(index) {
       let counter = 0;
       let node = this.head;
       while (node) {
          if(counter === index) {
             return node;
          }
          counter++;
          node = node.next;   
       }
       return null;
    }

    // inserts a node at the given index
    LinkedList.prototype.insertAt = function(data, index) {
        //if the list is empty
        if(!this.head) {
           this.head = new Node(data);
           return;
        }

        //if new node needs to be inserted before the head
        if(index === 0) {
           this.head = new Node(data, this.head);
           return;
        }

        //use getAt() to find the previous node
        const previous = this.getAt(index - 1);
        let newNode = new Node(data);
        newNode.next = previous.next;
        previous.next = newNode;

        return this.head;
    }
    ```
  * Delete node at the beginning:

    ```
    LinkedList.prototype.deleteFirstNode = function() {
       if(!this.head) {
          return;
       }
       this.head = this.head.next;
       return this.head;
    }
    ```
  * Delete the last node:
  
    ```
    LinkedList.prototype.deleteLastNode = function() {
       if(!this.head) {
          return null;
       }

       ///if only one node in the list
       if(!this.head.next) {
          this.head = null;
          return;
       }

       let previous = this.head;
       let tail = this.head.next;

       while(tail.next !== null) {
          previous = tail;
          tail = tail.next;
       }

       previous.next = null;
       return this.head;
    }
    ```

  * Delete node from a given random position:

    ```
    LinkedList.prototype.deleteAt = function(index) {
       //when list is empty
       if(!this.head) {
          this.head = new Node(data);
          return;
       }

       //node needs to be deleted from the front of list 
       if(index === 0) {
          this.head = this.head.next;
          return;
       }

       //use getAt() to find the previous node
       const previous = this.getAt(index - 1)

       if(!previous || !previous.next) {
          return;
       }
       previous.next = previous.next.next;
       return this.head;
    }
    ```
  * to delete the entire linked list,

    ```
    LinkedList.prototype.deleteList = function() {
       this.head = null;
    }
    ```
## Types of Linked Lists
  * Singly Linked Lists
    * we can create a LinkedList class as a wrapper for the nodes themselves
    * common methods that operate on the list can be provided
      * the append method adds a value to the end of the list
      * we need to iterate through the list to the tail node

    ```
    class Node:
        def __init__(self, value):
           self.value = value
           self.next = None
    ```   

    ```
    class LinkedList:
       def __init__(self):
          self.head = None

       def append(self, value):
          if self.head is None:
             self.head = Node(value)
             return

          node = self.head
          while node.next:
             node = node.next

          node.next = Node(value)
          return
       
       def to_list(self):
          out_list = []
          node = self.head
          while node:
              out_list.append(node.value)
              node = node.next
          
          return out_list
    ```
  * Doubly Linked Lists
    * connections backwards and forewards
    
    ```
    class DoublyNode:
        def __init__(self, value):
            self.value = value
            self.next = None
            self.previous = None
    ```

    ```
    class DoublyLinkedList:
       def __init__(self):
          self.head = None
          self.tail = None

       def append(self, value):
          if self.head is None:
             self.head = DoubleNode(value)
             self.tail = self.head
             return
 
          self.tail.next = DoubleNode(value)
          self.tail.next.previous = self.tail
          self.tail = self.tail.next
          return
    ```
  * Circular Linked List
     * chain of nodes links back on itself somewhere
     * usually want to be detected and avoided
## Loop Detection
  * we can define two pointers called "runners"
  * the runners move at different rates
  * if a loop exists in the list, the fast runner will eventually catch the slow runner

   ```
   LinkedList.prototype.iscircular = function() {
      if(!this.head) {
         return false;
      }

      let slow = this.head;
      let fast = this.head;

      while (fast && fast.next) {
         slow = slow.next;
         fast = fast.next.next;
         if(slow === fast) {
            return true;
         }
      }

      return false;
   }
   ```
