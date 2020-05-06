* it keeps track of sum and max_sum at the same time(O(1) space complexity).
* traverses the array only once(O(N) time complexity).

kadane's algorithm is very simple. You have to ask only one question from yourself. 
* Does the current sum matter if it is smaller than the current number?
* And the answer is NO!
* This is it! go check out code implementation and figure out the rest by yourself!