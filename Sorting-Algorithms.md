## Introduction
* **Naive approach** - compare every element to every other element
* Most sorting problems involve one of the classic algorithms
   * Important to understand how sorting work
   * have runtimes memorized
   * Consider if sorting occurs in place or not
      * in-place rearranges elements in existing data structure (lower space complexity)
## Bubble Sort (Naive Approach)
* go through elements in an array and switch them based on comparison
* the largest values "bubble" up to the end of the array
* Notes on efficiency:
   * the runtime for one pass is N-1
   * the number of passes is N-1
   * **overall runtime** for bubble sort is **O(N^2)**
   * the best case runtime is **O(N)**
   * In-place sorting algorithm
      * no additional data structure is needed
      * the space complexity is **O(1)**
## Merge Sort
* split array down and sort each part (divide and conquer)
* implementation:
   * combine elements into pairs - we compare each pair 
   * combine the pairs into 3 and 4 element arrays
      * compare the first element of each pair then store the lower element
      * compare the next element of the first pair with next element of the second pair
   * continue until array is completely combined  
* time efficiency:
   * at each step we did one less comparison than the size of the array
   * we can approximate an upper bound on the comparisons for each iteration to be the size of the array O(N)
   * we can calculated the number iteration to be of the order O(log N)
   * the worst case runtime for merge sort is **O(N log N)**
* space efficiency:
   * merge sort is not in place
   * we needed to copy values into new arrays
   * when we were done with each iteration, we got rid of the old arrays
   * the auxillary space required was **O(N)**
## Quick Sort
* implementation:
   * pick one of the values as a **pivot**
      * pivot is selected at the end by convention
      * move all values larger than it above it, move all values smaller than it behind it
      * sorting is done **in-place**
         * if an element is moved, the element where the pivot is moved replaces it
      * once this is done, we know the pivot is in the right location in the array
   * we continue **recursively**
      * selecting a pivot in the upper and lower sections
      * then moving accordingly
* efficiency:
   * **worst case:** O(N^2) - arrays that are **near sorted**
   * quick sort is useful due to:
      * the average and best case is **O(N log N)** - pivot final location divides the array evenly on each iteration
      * optimizations can be performed to improve the efficiency
   * space complexity is **O(1)** - sorting occurs in place

  