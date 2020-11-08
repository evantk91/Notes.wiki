## Introduction
* the idea of breaking the problem down into sub-problems that can more easily be solve
* solutions to the sub-problems are combined to yield the overall solution
## The median problem
* **the problem:** find the median of an unsorted array of n numbers
* median is defined as (n/2)th smallest element
* lets solve a similar problem:
   * given unsorted array and integer k where 1 <= k <= n, find the kth smallest of the array
   * we can sort the array using merge sort and output the kth element (O(n log n))
   * we will look at an algorithm with O(N) based on divide and conquer
      * we will implement the Quick Sort algorithm
      * choosing the right pivot is important to get a proper runtime
      * We are going to design an algorithm with runtime T(3/4N) + O(N) => O(N)