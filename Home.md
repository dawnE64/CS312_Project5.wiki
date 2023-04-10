Welcome to the CS312_Project5 wiki!

# Provided code
* PATH is constructed using number from 0 to n - 1.
* (I CAN'T VERIFY THIS ACTUALLY IT SEEMS TO WORK EITHER WAY.) Leave off the first 0. Include the last 0. (automatically builds lines from 0 to first given number. But will not automatically return to 0 in the end.)


# Default
* Just picks a random number

# Greedy
Interesting point: you can tell if it is not optimal if there are any lines crossing.
## Testing Greedy
* Set the problem size really small like 5. The solution should generally be the same, so it's easily verifiable.


# Branch and Bound
* Systematically choose paths that will probably be fast in the future.
* Save each current best or BSSF as you find it.
* After 60 seconds kill the loop