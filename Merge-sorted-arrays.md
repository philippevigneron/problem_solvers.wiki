This program compares 2 methods of merging 2 sorted arrays.  The first one is brute force, repeating the same process for each element of array 2.  The second one introduces a smart: after inserting an element of array 2, we will start iterating array 1 from the point of insertion (we can do this because array 1 and 2 are both sorted ascending).
[[/mergesortedlists.png]]
# Logic
```
logic here
```
# Results
|Method|N=5|N=500|N=5000|N=10000|
|---|---|---|---|---|
|1|0|67ms|6606ms|29555ms|
|2|0|1ms|15ms|38ms|
|3|0|0|0|0|
# Code
Code is available [here](https://github.com/philippevigneron/problem_solvers/blob/main/arraysmergesort.py)