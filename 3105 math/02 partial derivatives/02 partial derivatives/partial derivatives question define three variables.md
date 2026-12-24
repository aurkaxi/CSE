---
type: question
source:
  - final 2023 Q10
method: Define the first-order partial derivatives of $w = f(x, y, z)$ as limits obtained by varying one variable while holding the other two fixed, along with their standard subscript and fractional notations.
---

# Question
Define partial derivatives for three variables.

# Method
Extend the two-variable limit definition of partial derivatives to a function of three variables $w = f(x, y, z)$ by differentiating with respect to one variable at a time while treating the other two variables as constants.

# Solution
For a function of three variables $w = f(x, y, z)$, there are three **first-order partial derivatives**—one with respect to each independent variable, obtained by varying that variable while holding the other two variables fixed.

### 1. Formal Limit Definitions
$$f_x(x, y, z) = lim_(h->0) (f(x + h, y, z) - f(x, y, z))/h$$
$$f_y(x, y, z) = lim_(h->0) (f(x, y + h, z) - f(x, y, z))/h$$
$$f_z(x, y, z) = lim_(h->0) (f(x, y, z + h) - f(x, y, z))/h$$
provided each limit exists.

### 2. Interpretation & Computation
- **With respect to $x$ ($f_x$):** measures the rate of change of $f$ as $x$ varies while $y$ and $z$ are held fixed (treated as constants).
- **With respect to $y$ ($f_y$):** measures the rate of change of $f$ as $y$ varies while $x$ and $z$ are held fixed (treated as constants).
- **With respect to $z$ ($f_z$):** measures the rate of change of $f$ as $z$ varies while $x$ and $y$ are held fixed (treated as constants).

### 3. Standard Notations
For $w = f(x, y, z)$, equivalent notations are:
- $f_x(x, y, z) = f_x = (del f)/(del x) = del/(del x)(f(x, y, z)) = w_x = (del w)/(del x) = D_x f$
- $f_y(x, y, z) = f_y = (del f)/(del y) = del/(del y)(f(x, y, z)) = w_y = (del w)/(del y) = D_y f$
- $f_z(x, y, z) = f_z = (del f)/(del z) = del/(del z)(f(x, y, z)) = w_z = (del w)/(del z) = D_z f$
