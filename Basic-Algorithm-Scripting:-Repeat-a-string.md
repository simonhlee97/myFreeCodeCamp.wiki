Objective: Repeat a given string (first argument) num times (second argument). Return an empty string if num is not a positive number.  

    function repeat(str, num) {
    var accumulatedStr = "";
    if num < 0 {
     accumulatedStr = "";
    }
    while (num > 0) {
        accumulatedStr += str;
        num--;
    }
    return accumulatedStr;
    }

you'll need 2 arguments (inputs) to test this function, str and num. Start with a blank string, and name it with the variable "accumulatedStr". The function adds "str" to the variable, and repeats until num reaches 0.  
What about the "if" part? If num < 0, then the function should return "". 