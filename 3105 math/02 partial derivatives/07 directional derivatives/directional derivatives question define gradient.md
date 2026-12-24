---
type: question
source:
  - ct niter Q2
  - final 2023 Q18
method: define the gradient vector of a scalar function in 2-D and 3-D as the vector of its first-order partial derivatives, written in both component and unit-vector notation
---

# Question
- [ct niter Q2] Define Gradient.
- [final 2023 Q18] Define Gradient of a scalar function.

# Method
1. State the definition of the **gradient** (or **gradient vector**) $grad f$ of a scalar function in terms of its first-order partial derivatives.
2. Give both the **3-D** and **2-D** formulas in component form and $\vec i, \vec j, \vec k$ form, using both subscript and fractional derivative notation.

# Solution

For a differentiable scalar function $f(x, y, z)$, the **gradient** (or **gradient vector**), denoted $grad f$, is the vector whose components are the first-order partial derivatives of $f$:

$$grad f(x, y, z) = <<f_x, f_y, f_z>> = <<(del f)/(del x), (del f)/(del y), (del f)/(del z)>> = f_x vec i + f_y vec j + f_z vec k = (del f)/(del x) vec i + (del f)/(del y) vec j + (del f)/(del z) vec k$$

For a scalar function of two variables $f(x, y)$, drop the $z$-component:

$$grad f(x, y) = <<f_x, f_y>> = <<(del f)/(del x), (del f)/(del y)>> = f_x vec i + f_y vec j = (del f)/(del x) vec i + (del f)/(del y) vec j$$

Using the del operator $grad = (del)/(del x) vec i + (del)/(del y) vec j + (del)/(del z) vec k$, the gradient is obtained by applying $grad$ to the scalar function $f$. In terms of the directional derivative in the direction of a unit vector $vec u$, $D_(vec u) f = grad f * vec u$.
