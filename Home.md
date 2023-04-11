Welcome to the CS312_Project5 wiki!

# For All
Similar to HW 17 or 18. At a state, check nodes for the next one etc...
You don't have to do an actual adjacency list.


***

# Provided code
* PATH is constructed using number from 0 to n - 1.
* Leave off the first 0. Include the last 0. (automatically builds lines from 0 to first given number. But will not automatically return to 0 in the end.)


***

# Default
* Just picks a random number

# Greedy
Interesting point: you can tell if it is not optimal if there are any lines crossing.
## Testing Greedy
* Set the problem size really small like 5. The solution should generally be the same, so it's easily verifiable.


***

# Branch and Bound
* Systematically choose paths that will probably be fast in the future.
* Save each current best or BSSF as you find it.
* After 60 seconds kill the loop

(TA) Biggest difference is that Branch and Bound should have a heap for all the states
* Usually a matrix or something for the state
* Usually people create a node class with current lower bound and current node
* Keep list of nodes you've already visited too. There may be more this than just these 3