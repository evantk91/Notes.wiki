# Stacks
* Stacks are list based data structures
* useful when you care about the most recent elements
* order which elements are saved matters
* stacks are abstract and are implemented with other data types
* **Last In, First Out** - the last element you **push** onto a stack is the first element you **pop** from a stack
## Implementing a stack using an array
* Stack can only be accessed from the top (Last In, First Out)
* Lets implement a Stack with the following behaviors:
   * push - adds an item to the top of the stack
   * pop - removes an item from the top of the stack
   * size - returns the size of the stack
   * top - returns the value of the item at the top
   * is_empty - returns true if stack is empty

```
class Stack {
   constructor(initial_size = 10) {
      this.arr = new Array(initial_size).fill(0);
      this.next_index = 0;
      this.num_elements = 0;
   }
}

Stack.prototype.push = function(value) {
   this.arr[this.next_index] = value;
   this.next_index += 1;
   this.num_elements += 1;
}

Stack.prototype.size = function() {
   return this.num_elements;
}

Stack.prototype.isEmpty = function() {
   return this.num_elements === 0;
}

Stack.prototype.pop = function() {
   if(this.isEmpty()) {
      this.next_index = 0;
      return null;
   }
   this.next_index -= 1;
   this.num_elements -= 1;
   let popped = this.arr[this.next_index];
   this.arr[this.next_index] = 0;
   return popped;
}
```
## Implement a stack using a linked list
* We can implement a stack as a linked list as follows

```
class Stack {
   constructor() {
      this.head = null;
      this.num_elements = 0;
   }
}

class Node {
   constructor(value, next = null) {
      this.value = value
      this.next = next
   }
}
```
* the push method is implemented by adding the new node as the head of the list (the top of stack)
* adding the new node as a tail by contrast would require iterating through the list every time

```
Stack.prototype.push = function(value) {
   let newNode = new Node(value)

   if(!this.head) {
      this.head = newNode;
   } else {
      newNode.next = this.head;
      this.head = newNode;
   }

   this.num_elements += 1
}
```
* the pop method is implemented as follows:

```
Stack.prototype.pop = function() {
   if(this.isEmpty()) {
      return null;
   }
   let value = this.head.value;
   this.head = this.head.next;
   this.num_elements -= 1;
   return value;
}
```
* the time complexity of the pop and push methods is O(1)
* using the linked list, avoids the space allocation issues arising from an array
## Application of Stack: Equation Checker
* We can apply stacks to make a function that checks if parentheses in a math equation is balanced
```
def equationChecker(equation) {
   let stack = new Stack();

   for(var i = 0; i < equation.length; i++) {
      let char = equation[i]
      if (char === '(') {
         stack.push(char);
      } else if (char === ')') {
         if(!stack.pop()) {
            return false;
         }
      }
   }

   if(stack.size === 0) {
      return false;
   } else {
      return true;
   }
}
```
# Queues
* Similar to a stack
* key characteristic - we can only add data from the back and take data from the front
* **First In, First Out** structure - oldest element comes out first
* Queue terminology:
  * **Head** - First element in the queue
  * **Tail** - Last element in the queue
  * **enqueue** - adding an element to the tail
  * **dequeue** - removing an element from the head
  * **peek** - look at the head element without removing
* Types of Queues:
  * **Deque** - double-ended queue, you can enqueue and dequeue from both ends
  * **Priority queue** - assign each element a priority, remove element with highest priority 
## Implementing a Queue with an Array
* considerations:
   * when we dequeue, the index of the head changes
   * we need to consider space since we are dealing with an array
   * slots where elements were dequeued can be used by new enqueued elements


   ```
   class Queue {
      constructor(initialSize = 10) {
         this.arr = new Array(initialSize).fill(0);
         this.nextIndex = 0;
         this.frontIndex = -1;
         this.queueSize = 0;
      }
   }

   Queue.prototype.enqueue = function(value) {
      if(this.queueSize === this.arr.length) {
         this.handleQueueCapacity();
      }

      this.arr[this.nextIndex] = value;
      this.queueSize += 1;
      this.nextIndex = (this.nextIndex + 1) % this.arr.length;
      if(this.frontIndex === -1) {
         this.frontIndex = 0;
      }
   }

   Queue.prototype.size = function() {
      return this.queueSize;
   }

   Queue.prototype.isEmpty = function() {
      return this.queueSize === 0;
   }

   Queue.prototype.front = function() {
      if(this.isEmpty()) {
         return null;
      }
      return this.arr[this.frontIndex];
   }

   Queue.prototype.dequeue = function() {
      if(this.isEmpty()) {
         this.frontIndex = -1;
         this.nextIndex = 0;
         return null; 
      }

      let value = this.arr[this.frontIndex];
      this.frontIndex = (this.frontIndex + 1) % this.arr.length;
      this.queueSize -= 1;
      return value;
   }

   Queue.prototype.handleQueueCapacity = function() {
      let oldArr = this.arr;
      this.arr = new Array(oldArr.length * 2).fill(0);

      let idx = 0;

      // copy all elements from front of queue until end
      for(let i = this.frontIndex; i < oldArr.length; i++) {
         this.arr[idx] = oldArr[i];
         idx += 1;
      } 

      // copy all elements when front index is ahead of next index
      for(let j = 0; j < this.frontIndex; j++) {
         this.arr[idx] = oldArr[j];
         idx += 1;
      }

      // reset pointers
      this.frontIndex = 0;
      this.nextIndex = idx;
   }
   ```
## Implementing a Queue using a Linked List
* implementing data structures in multiple ways helps develop the habit of comparing pros and cons of different implementations
* implementing a queue using a linked list addresses the time complexity issue of using an array

   ```
   class Queue {
      constructor() {
         this.head = null;
         this.tail = null;
         this.numElements = 0;
      }
   }

   Class Node {
      constructor(value) {
         this.value = value;
         this.next = null; 
      }
   }

   Queue.prototype.enqueue = function(value) {
      let newNode = new Node(value);

      if(!this.head) {
         this.head = newNode;
         this.tail = this.head;
      } else {
         this.tail.next = newNode;
         this.tail = this.tail.next;   
      }

      this.numElements += 1;
   }

   Queue.prototype.size = function() {
      return this.numElements;
   }

   Queue.prototype.isEmpty = function() {
      return this.numElements === 0;
   }

   Queue.prototype.dequeue = function() {
      if(!this.head) {
         return null;
      }
      let value = this.head.value;
      this.head = this.head.next;
      this.numElements -= 1;
      return value;
   }
   ```
* enqueue and dequeue occur at constant time, O(1)

## Building Queues from Stacks
* Here is an interesting problem: how do we build queues from stacks?
* Lets say we define our stack class as follows:
  
   ```
   class Stack {
      constructor() {
          this.items = [];
      }
   }

   Stack.prototype.size = function() {
      return this.items.length;
   }

   Stack.prototype.push = function() {
      this.items.append(item);
   }

   Stack.prototype.pop = function() {
      if(!this.size()) {
         return null;
      } else {
         return this.items.pop();
      }
   }
   ```

* the Queue class can be defined by the Stack class as follows:

   ```
   class Queue {
      constructor() {
         //we make a separate stack for input and output of the queue
         this.in = Stack();
         this.out = Stack();
      }
   }

   Queue.prototype.size = function() {
      return this.in.size() + this.out.size();
   }

   Queue.prototype.enqueue = function(item) {
      this.in.push(item);
   }

   Queue.prototype.dequeue = function() {
      if(!this.out.items) {
         while(this.in.items) {
            this.out.push(this.in.pop())
         }
      }
      return this.out.pop()
   }
   ```

