Objective: Return the remaining elements of an array after chopping off n elements from the head.

The head means the beginning of the array, or the zeroth index.
_slasher([1, 2, 3], 2) should return [3]._
_slasher([1, 2, 3], 0) should return [1, 2, 3]._

Basic Solution

    function slasher(arr, howMany) {
    // remove the head
    arr.splice(0, howMany);
    //because of the 0, the function will remove howMany starting at index 0
    // return the remaining or the tail
    return arr;
    }

Code Explanation:

This solution uses the splice() function.
First argument, arr is the array to be modified.
Second argument, howMany is the number of elements to be removed starting with arr[0].
Modify the array with splice() and return it.

[Intermediate and Advanced solutions](https://forum.freecodecamp.com/t/freecodecamp-algorithm-challenge-guide-slasher-flick/16047)