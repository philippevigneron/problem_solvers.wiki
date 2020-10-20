# Combinations.py
This program computes the many ways to get to a destination depending on the increments available.
Here is a visual of all the combinations if the distance from A to B is 4, and if increments can be either 1 or 2.
[[/combinations.png]]
In the first iteration, we have 2 choices (1 or 2 forward), in the next iteration, it is like starting over (again 2 choices), and so on.  It is a recursive pattern.  With each call we need to keep track of where we are in the path to B, so we know when to stop.
# Logic
```
iterate(past_iterations)
   if we are not at B yet
      for each option
         iterate(clone of past_iterations + 1 of the moves) !!!don't iterate if an option goes beyond B
   if we are save the past_iterations as an option
```
# Results
|N|Solutions|Compute time|
|---|---|---|
|2|2|0|
|5|8|0|
|10|89|0|
|15|987|5ms|
|20|10,946|55ms|
|25|121393|632ms|
|30|1,346,269|7,683ms|
|31|2,178,309|12,511ms|
# Code
Code is available [here](https://github.com/philippevigneron/problem_solvers/blob/main/combinations.py)