## Time Efficiency
* how long does a procedure take to run
* count how many lines of code are run
* time cost can vary with the size of the input
## Space Efficiency
* amount of space the program will require in the computer's memory
* often a trade off between time and space efficiency
## Algorithms
* series of steps for solving a problem
* to be an effective problem solver, you need to be able to look at a problem, identify algorithms that could be used, and contrast those algorithms to consider efficiency
* different lines of code may demand different numbers of operations
## Big O notation
* asymptotic time complexity - as n approaches infinity
* _worst case_ efficiency is often the most important (best case, average case, worst case should be specified during an interview)
* nested loops - multiply the time complexity by n for each nested loop
* Academic Considerations:
  * O - describes an upper bound on time
  * omega - describes the lower bound on time
  * theta - means both O and omega
* Multi-Part Algorithms
  * When do we multiply runtimes? If algorithm is in the form "do this each time you do that"
  * When do we add runtimes? If algorithm is in the form "do this, then after you are done, do that"
* Amortized Time Cost
  * when worst case happens once in a while
  * Once the worst case does happen it wont happen again for a long time
  * Time cost is "amortized" and does not have to be accounted for
* Common Runtimes
  * O(log N) - when the number of elements considered get halved each time (binary search)
  * recursive functions - with B branches and N depth, O(B^N)
* time complexity is in terms of the leading exponent of our formula
* also referred to as the _order_ of the algorithm
* Deep comprehension is important. You can't rely on memorizing common runtimes.
