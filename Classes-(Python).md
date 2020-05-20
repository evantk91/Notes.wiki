* allows functions and related data to be grouped together
* self is used to reference a class's own variables and functions within the class definition
```
class Person:
    def __init__(self, name, age):
        self.person_name = name
        self.person_age = age
 
    def birthday(self):
        self.person_age += 1

    def getName(self):
        return self.person_name
```
To create an instance,
```
bob = Person('Bob', 32)
```
Public class variables can be accessed. To make class variables private, we could put double underscores in front of the variable: __person_age