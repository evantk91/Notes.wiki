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
