## Introduction
* In Java, arrays are considered objects
* we can therefore have an array of arrays
* Note: the length of arrays are immutable. We cannot add new rows or columns after initialization.
## Declaration, Initialization and Assignment
* We declare a 2D array similar to a one-dimensional array

   ```
   int[][] intTwoDArray;
   ```
* When initializing arrays, we define the size. We must also indicate how many elements are in the sub array.

   ```
   intArray1 = new int[row][column];
   ```
* we can initialize the array of arrays using an list of initializer lists

   ```
   double[][] doubleValues = {{1.5, 2.6, 3.7}, {7.5, 6.4, 5.3}, {9.8, 8.7, 7.6}, {3.6, 5.7, 7.8}};
   ```
* we do this without defining the size initially
## Accessing data
* data is accessed using two indices
   * the first index represents the sub array
   * the second index represents the element in the sub array
