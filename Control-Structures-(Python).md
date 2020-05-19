## Iteration
* for loop is used to iterate through a list or dictionary
* use enumerate when the index values from the list are needed
* while loop is used to repeat while some conditional statement is true

```
my_list = [0, 1, 2, 3, 4, 5]

for item in my_list:
  print('The value of item is: ' + str(item))

for i, value in enumerate(my_list):
  print('The index value is: ' + str(i) + '. The value at i is: ' + str(value))

i = 0
while(i < 10):
  print(i)
  i += 1

my_dict = {'a': 'jill', 'b': 'tom', 'c': 'tim'}
for key in my_dict:
  print(key + ', ' + my_dict[key])
```

## Conditional Statements

* keywords: if, else, elif
* comparison operators: >, <, ==
```
num = 5
if num < 5:
    print('The number is smaller than 5.')
elif num == 5:
    print('The number equals 5.')
else:
    print('The number is greater than 5.')
```
* conditional statements can be also used to check if an element exists in an array

```
def when_offered(courses, course):
    semesters = []
    for semester in courses:
        if course in courses[semester]:
            semesters.append(semester)

    return semesters 
```
