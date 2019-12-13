### ComplexFunction class
this class represent A collection of functions and operations on the functions.
The Complex Function consists of an ArrayList of functions and an ArrayList of operations.
In the ArrayList of operations the class saves the operation of both functions. The functions are saves in their ArrayList.
the operations is: Plus, Times, Divid, Max, Min, Comp , None, Error. 




Functions between operations when We know the value of x:
- **initfromstring:** Gets String and makes it a function. (To insert operation: Plus=plus, Times=mul, Divid=div, Min=min, Max=max, Comp=comp).
- **plus:** calculate the value of adding between the two functions.
- **mul:** calculate the value of multiplication between the two functions.
- **div:** calculate the value of division between the two functions.
- **max:** returns the value of the larger function between the two functions.
- **min:** returns the value of the smaller function between the two functions.
- **comp:** Calculate the value on the left and calculate it in the function on the right.
- **left:** returns without the last function and last operation.
- **right:** returns the last function.
- **getop:** returns the last operation.

Examples of exercises that can be solved in class:
- **(1)**  plus(div(1+x,mul(mul(3.0+x,-2.0+x),-4.0+x)),2.0)
- **(2)**  div(1+x,mul(mul(3.0+x,-2.0+x),-4.0+x))
- **(3)**  max(1+x,right(plus(1.0+x,-2.0+x),-4.0+x))