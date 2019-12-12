The Polynom class represents a Polynom of shape a_1x^b_1+a_2x^b_2+….+a_nx^b_n and consists of linked list of monoms.

The class have:

1. 3 constructors:
* Defult constractor.
* String constractor.
* Copy constractor.

2. Getters and setters.

3. function:
* **f(x)-** function that calculate the function value at x, return the function value at x.
* **add(monom to polynom)-** addition between polynom and monom
* **add(polynom to polynom)-** addition between two polynoms.
* **substract-** substract polynom from polynom.
* **multiply(monom to polynom)-** multiply monom with polynom.
* **multiply(polynom to polynom)-** multiply polynom with polynom.
* **equal-** check if the excepted polynom is equal to the original polynom, return true for equal, false for not equal.
* **isZero-** check if the polynom is zero, return true for zero, false for not zero.
* **root-** operate the bisection method on the polynom,
        x0 - the x under the x-axis,
        x1 - the x above the x-axis,
        eps - the epsilon step value 
        return the root of the function
* **copy-** create a new polynom that identical to the original polynom, return the new polynom.
* **derivative-** the derivative of the polynom, return the derivative of the polynom.
* **area-** Compute Riemann's Integral over this Polynom starting from x0, till x1 using eps size steps,
	 x0 - the start point of the range,
	 x1 - the end point of the range,
	 eps - the epsilon step value,
	 return the approximated area above the x-axis below this Polynom and between the [x0,x1] range.
* **iterator-** creates a pointer to the polynom's monoms, return an Iterator (of Monoms) over this Polynom.
* **to string-** prints the polynom as a string.
* **sort-** function that sorts the polynom in the correct order.
* **organize-** function that connects monoms with the same power if necessary.

additionally We also have "Unit test" for Polynom.