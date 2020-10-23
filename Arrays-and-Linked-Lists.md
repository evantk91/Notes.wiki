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
       return head;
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
    
    
    ```

