kadane's algorithm is used to find the contiguous subarray that has maximum sum. `\n`
i will explain everything intuitively. 
kadane's algorithm is very efficient because it has O(N) time complexity and O(1) space complexity.
So, what makes its time complexity O(N)?
It is because it traverses the arrray only once(N is the size of the array)!

Let's jump into the explanation part.

let's say we have 5 numbers.
-1 2 3 -3 4
in this case, we have a maximum contiguous subarray of 4 integers(2, 3, -3, 4).
Let's say that we have an integer i, which represents index of current number.
At the same time, we need to keep track of our sum, otherwise how can we solve the problem ? :)
let's add -1 to our sum.
and then 2, 3, -3, 4. this will find the sum of our whole array.
What makes this problem difficult is negative numbers! They can [**decrease**] the value of our sum. 
So, we need to do some calculations when we see negative numbers.
Before that, let's observe the value of sum as we traverse through the array
(maybe you might come up with the algorithm by your self!)
* i = 0 array[0] = -1 sum = -1 max_sum = -1
* i = 1 array[1] =  2 sum = 2 max_sum = 2
* i = 2 array[2] =  3 sum = 5 max_sum = 5
* i = 3 array[3] = -3 sum = 2 max_sum = 5
* i = 4 array[4] =  4 sum = 6 max_sum = 6

