    `function confirmEnding(str, target) {
      return str.substr(-target.length) === target;
      }
     confirmEnding("simon", "mon");`  

Key Concept: understand the **substr()** method.  

My notes: this code will return _true_ because "str.substr(-3)" means you start at -3rd letter (m) and go to the end of the string.