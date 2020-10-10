Welcome to the problem_solvers wiki!
# Combinations.py
This program computes the many ways to get to a destination depending on the increments available.
Here is a visual of all the combinations if the distance from A to B is 4, and if increments can be either 1 or 2.
[[/combinations.png]]
In the first iteration, we have 2 choices (1 or 2 forward), in the next iteration, it is like starting over (again 2 choices), and so on.  It is a recursive pattern.  With each call we need to keep track of where we are in the path to B, so we know when to stop.
