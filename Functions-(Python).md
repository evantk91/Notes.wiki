* Functions
  * function declaration (def) and a return that returns one or more values
  * not required to specify the data type of the return value
  * returns None by default
```
def sum(a, b):
    return a + b

def list_sort(my_list):
   my_list.sort()
   return len(my_list), my_list
```
* Generators
  * pause the process and save state at the yield
  * useful when dealing with large datasets and infinite series
  * call next() to yield the next iteration
```
def all_even():
    n = 0
    while True:
        yield n
        n += 2

my_gen = all_even()
for i in range(5):
    print(next(my_gen())
```
* Example - Sudoku Checker
  * write a function that checks sudoku squares for correctness
  * a valid sudoku square satisfies two properties:
    * Each column of the square contains each of the whole numbers from 1 to n exactly once
    * Each row of the square contains each of the whole numbers from 1 to n exactly once
```
def check_sudoku(square):
    for row in square:
        check_list = list(range(1, len(square[0]) + 1))
        for i in row:
            if i not in check_list:
                return False
            check_list.remove(i)
    for n in range(len(square)):
        check_list = list(range(1, len(square[0]) + 1))
        for row in square:
            if row[n] not in check_list:
                return False
            check_list.remove(row[n])
    return True
```


