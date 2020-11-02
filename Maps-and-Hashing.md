## Introduction
* look up something by its name, then go to its location
* key - value data structure
* set
   * comparable to a list
   * collection of elements without an order
   * does not allow for repeated elements (unique)
   * **maps** are set based, keys of a map are a **set**
## Hashing
* using a hash function allows for look ups in **constant time**
   * stacks and queues allows for oldest and newest elements immediately
   * list or set look up in linear time
   * this makes algorithms instantly faster
* purpose of a hash function is transform some value into one that is stored and retrieved easily (index of an array)
* we input our information into a hash function that spits out a location to store the information
## Collisions
* there are times when the hash function will output the same value for two different inputs
* two main ways to fix:
   * change the value in hash function or change hash function
      * limitations: using a bigger number in has function requires larger space, updates reactively requires increased complexity
         
   * change structure of array to store lists of hashed values (buckets)
      * limitations: storing data in buckets requires iterating through a list
* Designing a hash function requires tradeoffs and is adapted for each data set
* An additional hash function could be used to spread out data in a larger bucket 
* you can be expected to discuss the upsides and downsides
## Hash Maps
* maps have keys and values
* keys can be used as inputs to a hashing function
* the key value pair can be stored in the bucket of the hash value produced
* hash functions can be designed to allow collisions
* it is important to be ready to discuss
   1. create a hash table to show understanding hashing
   2. upsides and downsides of designing a has function
   3. integration into algorithms
## Implementing a hash map
* different hash functions for different types of keys
* Common hash function for strings:
   * replace each character with corresponding ASCII value
   * we treat the string as a number of base p (where p is 31 or 37)
   * for example, 'abcde' is a * p ^ 4 + b * p ^ 3 + c * p ^ 2 + d * p + e
   * prime numbers give a good distribution
   * We can get a corresponding integer value for each string key and use it as an index of an array


   ```
   class Hash {
      constructor(initialSize = 10) {
         this.bucketArray = new Array(initialSize).fill(null);
         this.p = 31;
         this.numEntries = 0;
      }

      ...

      getHashCode(key) {
         let key = key.toString();

         let currentCoefficient = 1;
         let hashCode = 0;

         for(let i = 0; i < key.length; i++) {
            let char = key[i];
            hashCode += char.charCodeAt(0) * currentCoefficient;
            currentCoefficient *= this.p
         }

         return hashCode;
      }
   }
   ```

* The hash function above will return unique values for unique objects
   * the output from the hash function are huge
   * we need a compression function to reduce the indices
   * the modulo operator can be used to reduce the number to a number less than the number of buckets 

   ```
   class Hash {
      constructor(initialSize = 10) {
         this.bucketArray = new Array(initialSize).fill(null);
         this.p = 31;
         this.numEntries = 0;
      }

      ...

      getBucketIndex(key) {
         let bucketIndex = this.getHashCode(key);
         return bucketIndex;
      }

      getHashCode(key) {
         let key = key.toString();
         let numBuckets = this.bucketArray.length;

         let currentCoefficient = 1;
         let hashCode = 0;

         for(let i = 0; i < key.length; i++) {
            let char = key[i];
            hashCode += char.charCodeAt(0) * currentCoefficient;
            //compress hash code
            hashCode = hashCode % numBuckets;
            currentCoefficient *= this.p;
            //compress coefficient as well
            currentCoefficient = currentCoefficient % numBuckets;
         }
         //compress before returning
         return hashCode % numBuckets;
      }
   }
   ```

* Collision Handling:
   * compression causes collisions to occur
   * keys will always be unique, but the bucket index generated does not have to be
   * two ways to handle collisions:
      * **Separate Chaining**
         * same bucket to store multiple objects
         * linked list of key-value pairs
         * every bucket stores a separate linked list
      * **Open Addressing**
         * if the bucket is empty, we store the object in the particular bucket
         * if the bucket is not empty, find an alternate bucket index using another function to modify the current hash code to give a new code (probing)
   * the following implements the put and get functions with **separate chaining**

      ```
      class HashMap {
         constructor(initialSize = 10) {
            this.bucketArray = new Array(initialSize).fill(null);
            this.p = 31;
            this.numEntries = 0;
         }

         //the put() function uses the same bucket to store a linked list of pairs
         //every bucket will have its own separate chain of linked list nodes
         put = function(key, value) {
            let bucketIndex = this.getBucketIndex(key);
            let newNode = new LinkedListNode(key, node);
            let head = this.bucketArray[bucketIndex];

            //check if key is already present, update its value
            //key should always be unique
            while(head) {
               if(head.key === key) {
                  head.value = value;
                  return
               }
               head = head.next;
            } 

            //prepend the new node at the beginning of the chain
            //this occurs for both cases: key generates a new bucket index, key generates an existing bucket index
            head = this.bucketArray[bucketIndex];
            newNode.next = head;
            //store head in the bucket
            this.bucketArray[bucketIndex] = newNode;
            this.numEntries += 1;
         }

         get(key) {
            let bucketIndex = this.getBucketIndex(key);
            let head = this.bucketArray[bucketIndex];

            while(head) {
               if(head.key === key) {
                  return head.value;
               }
               head = head.next;
            }

            return null;
         }
      }
      ```
 * Time Complexity
    * always determined in terms of input size and not the actual amount of work being done independent of input size
    * put operation
       * dependent on the linked list traversal
       * On average, the each bucket does not have more than n/b entries where n is the total entries and b is the number of buckets
       * we generally try to keep the **load factor** (n/b) less than 0.7
       * we would increase the size of the bucket array and **rehash** - recalculate the bucket index for each entry
     * for practical purposes, the time complexity of put and get is **O(1)**
## Caching
* process of storing data into temporary data storage to avoid recomputation
* serves as a fast "look-up" storage
* Lets look at the following problem: a child is running up a staircase and can hop either 1, 2 or 3 steps. Given a total of n steps, write a function to count the number of possible ways the child can run up the stairs.

   ```
   staircase = function(n) {
      if(n === 1) {
         return 1;
      } else if(n === 2) {
         return 2;
      } else if(n === 3) {
         return 3;
      } 
      return staircase(n - 1) + staircase(n - 2) + staircase(n - 3);
   }
   ```
* instead of calculating particular values again and again
* we can calculate it once and store the result

   ```
   function staircase(n) {
      let numDict = {};
      return staircaseRecursive(n, numDict);
   }

   function staircaseRecursive(n, numDict) {
      let output;
      if(n === 1) {
         output = 1;
      } else if(n === 2) {
         output = 2;
      } else if(n === 3) {
         output = 4;
      } else {
         let firstOutput;
         let secondOutput;
         let thirdOutput;

         //look up value in dictionary or set value in dictionary
         numDict[n - 1] ? firstOutput = numDict[n - 1] : firstOutput = staircaseRecursive(n - 1, numDict); 
         numDict[n - 2] ? firstOutput = numDict[n - 2] : firstOutput = staircaseRecursive(n - 2, numDict); 
         numDict[n - 3] ? firstOutput = numDict[n - 3] : firstOutput = staircaseRecursive(n - 3, numDict); 
         
         output = firstOutput + secondOutput + thirdOutput;
      }

      numDict[n] = output;
      return output;
   }
   ```
## Pair to Sum Problem
* Given an input list and target, return the pair of indices that holds the values which sum to the target
* The best solution takes linear time. What data structure can you use to accomplish this?

   ```
   pairSumToTarget(inputList, target) {
      //create an object to store each element of the list for look up
      let indexDict = {}

      //traverse the input list
      for(const [index, element] of inputList.entries()) {
         //if the "key" is in the object
         if((target - element) in indexDict) {
            //return the corresponding indices
            return [indexDict[target - element], index];
         }
         //store the index as a value 
         indexDict[element] = index;
      }
      //return [-1, -1] if target is not found
      return [-1, -1]
   }
   ```
