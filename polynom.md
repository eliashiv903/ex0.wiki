### Polynom class
Use a ploynom from the format of:
```
   a*x1^b + a*x2^b + .... + a*xn^b
   a --> incomplete number
   b --> Integer  
```
The polynom is represented by a array list of monoms.

The class polynom supports some functions like:
- **add:** adds two polynom, or monom to the polynom. 
- **subtract:** this function is substruct the argument polynom from the current polynom.
- **multiply:**  this function is multiply two polynoms by multiplyevery two monoms and setting it in a new polynom.
- **root:** Finds the point of intersection of the polynomial in the given range.
- **area:** Returns the value of the area in the given range.
- **copy:** this function getting a polynom and make a deep copy of it and returns the copy polynom
- **derivative** this function is getting a polynom and derivative it.
- **f** this function is getting an argument x calculate the polynom with that x.
- **is equal:**  true if both polynoms are equal otherwise false.
- **is zero:**  true if the value of the polynom is 0.