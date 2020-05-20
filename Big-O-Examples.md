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
2. The following code sums the values of all the nodes in a balanced binary search tree:
```
int sum(Node node) {
    if (node == null) {
        return 0;
    }
    return sum(node.left) + node.value + sum(node.right)
}
```
What is its runtime?
```
This code touches each node in the tree once and does a constant amount of work 
with each touch. Thus, the runtime is O(N)

This is a recursive function. The runtime of a recursive function is O(2^D) 
where D is depth.

What is the depth? The depth of a binary search tree is log N. 
Thus, the runtime is O(N).
```
3. What is the time complexity of the following:
```
function isPrime(int n) {
    for(int x = 2; x * x <= n; x++) {
        if(n % x == 0) {
            return false;
        }
    }
    return true;
}
```
Solution:
```
The work inside the loop is constant. Therefore, we just need to know how many iterations the loop runs.

It is not N. The loop only needs to go up to the square root of N since if it is divisible by a number greater than the square root then it is divisible by a number less than the square root.

Therefore, the runtime is O(sqrt(N))
```
4. The following code prints all Fibonacci numbers from 0 to n. What is its time complexity?
```
void allFib(int n) {
    for (int i = 0; i < n; i++) {
        System.out.println(i + ":" + fib(i));
    }
}

int fib(int n) {
    if (n <= 0) return 0;
    else if (n == 1) return 1;
    return fib(n - 1) + fib(n - 2);
}
```
Solution:
```
many will rush to conclude that its O(n * 2^n)

The error is n is changing.

Lets walk through each call,
    fib(1) => 2 ^ 1
    fib(2) => 2 ^ 2
    fib(3) => 2 ^ 3
    fib(4) => 2 ^ 4
    ...
    fib(n) => 2 ^ n

2 + 2 ^ 2 + 2 ^ 3 + 2 ^ 4 + ... + 2 ^ n = 2 ^ (n + 1) - 2

Thus, the runtime is O(2 ^ n)
```