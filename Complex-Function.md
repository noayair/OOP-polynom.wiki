The ComplexFunction class represents a complex function of type y=g(f1(x), f2(x)), where both f1, f2 are functions (or complex functions), y and x are real numbers and g is an Operation: plus, mul, div, max, min, comp (f1(f2(x))). for example: "plus(mul(2x,-4+5x-x^5),3.2x)".

The class have:

1. 3 constructor:
* ComplexFunction(function f).
* ComplexFunction(String s, function f1, function f2).
* ComplexFunction(Operation op, function f1, function f2).

2. Getters and setters.

3.function:
* **f(x)-** Function that calculate the function value at x, return the function value at x.
* **initFromString-** this method returns a function from a given string, return function.
* **tostring-** Function that prints the complex_function as a string.
* **copy-** create a new complex_function that identical to the original complex_function, return the new 
            complex_function.
* **equal-** Check if the excepted complex_function is equal to the original complex_function.
             obj - the object(complex_function) we check if is equal to the original complex_function.
             return true for equal, false for not equal.
* **Operations functions-** plus, mul, div, max, min, comp.

additionally We also have "Unit test" for Complex Function.