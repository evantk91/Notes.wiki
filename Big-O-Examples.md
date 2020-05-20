1. Suppose we have an algorithm that took an array of strings, sorted each string, and then sorted the full array. What would the runtime be?
```
Let s be the length of the longest string
Let a be the length of the array

sorting each string in O(s log s)
we have to sort a strings, so O(a*s log s)

Now, we have to sort the array, 
each comparison between strings takes O(s), 
Thus, sorting the elements in the array takes O(s*a log a)

Thus, the total runtime is O(a*s(log a + log s))
```