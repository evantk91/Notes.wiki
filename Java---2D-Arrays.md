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
## Traversing 2D Arrays
* Given the following 2D array of character data:

   ```
   char[][] charData = {{'a', 'b', 'c', 'd', 'e', 'f'}, {'g', 'h', 'i', 'j', 'k', 'l'}};
   ```
* we can use a nested for loop as follows:

   ```
   for (int i = 0; i < charData.length; i++) {
      for (int j = 0; j < charData[i].length; j++) {
         System.out.println(charData[i][j] + " ");
      }
      System.out.println();
   }
   ```
* we can similarly use a nested while loop as follows:

   ```
   int i = 0, j = 0;
   while(i < charData.length) {
      j = 0;
      while(j < charData[i].length) {
         System.out.println(charData[i)[j] + " ");
         j++;
      }
      i++;
   }
   ```

* we can use enhanced for loops without keeping track of indices

   ```
   for(char[] charRow : charData) {
      for(char c: charRow) {
         System.out.println(c + " ");
      }
      System.out.println();
   }
   ```
* **Row-Major Order**
   * traversal path which moves horizontally through each row starting at the first row and ending with the last
   * used to process data by row (row average or sum for example)
   * enhanced for loops are always in row-major order
* **Column-Major Order**
   * traversal path moves vertically through each column
   * use to process data by column (average daily temperature for example)

   ```
   double colSum = 0.0;
   for(int o = 0; o < data[0].length; o++) {
      colSum = 0.0;
      for(int i = 0; i < data.length; i++) {
         colSum += data[i][o];
      }
      System.out.println("Column: " + o +", Sum: " + colSum);
   }
   ```
