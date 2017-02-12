Objective: _Truncate a string (first argument) if it is longer than the given maximum string length (second argument). Return the truncated string with a ... ending._

_Note that inserting the three dots to the end will add to the string length._

_However, if the given maximum string length num is less than or equal to 3, then **the addition of the three dots does not add to the string length in determining the truncated string**._ (I found this last part of the problem to be the most difficult to understand). 

For this problem, you'll need to understand the **[str.slice() method](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/slice)**.

slice() extracts up to but not including endIndex (optional). str.slice(1, 4) extracts the second character through the fourth character (characters indexed 1, 2, and 3).

Syntax: str.slice(beginIndex,[endIndex])
As an example, str.slice(2, -1) extracts the third character through the second to last character in the string.

Here's one way to solve:

    `function truncateString(str, num) {`

     `// Clear out that junk in your trunk`

    `if (str.length > num && num > 3) {`

    `return str.slice(0, (num - 3)) + '...';`

    `} else if (str.length > num && num <= 3) {`

    `return str.slice(0, num) + '...';`

    `} else {`

    `return str;`

    `}`

    `}`

-------

Here's another way:

    function truncateString(str, num) {

    if (str.length <= num) {

    return str;

    } else {

    return str.slice(0, **num > 3 ?** _num - 3_ : _num_) + '...';

    }

    }

the function first checks to see if the string's length is less than or equal to num. If yes, then just return the string. If not, then it's gonna return a "sliced string", but will first check to see if num is > 3.

If num is > 3, then (num - 3) will be the Ending Index. Otherwise, ending index will = num. (num>3?) is an example of a ternary operator. the colon separates 2 possible outcomes. If condition is true, the operator returns the value of expr1; otherwise, it returns the value of expr2.