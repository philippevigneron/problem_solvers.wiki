This program compares 2 methods of merging 2 sorted arrays.  The first one is brute force, repeating the same process for each element of array 2.  The second one introduces a smart: after inserting an element of array 2, we will start iterating array 1 from the point of insertion (we can do this because array 1 and 2 are both sorted ascending).
[[/mergesortedlists.png]]
# Logic
```
METHOD 1:
use array 1 as final result
for each item in array 2:
  iterate through array 1, starting at position 0, and find where to insert

METHOD 2:
use array 1 as final result
for each item in array 2:
  iterate through array 1, starting at the last insertion position, and find where to insert
  ***this is possible because both arrays are sorted***

METHOD 3:
use a new array as final result
iterate through array 1 and 2 simultaneously, comparing element by element and storing the smaller
once an element is stored, increment to the next for its array (not the other)
if an array rans out of elements, store the remaining of the other array into the final resulting array
```
# Results
|Method|N=5|N=500|N=5000|N=10000|
|---|---|---|---|---|
|1|0|67ms|6606ms|29555ms|
|2|0|1ms|15ms|38ms|
|3|0|1ms|6ms|14ms|
# Code
Code is available [here](https://github.com/philippevigneron/problem_solvers/blob/main/arraysmergesort.py)