---
type: question
source:
  - final 2023 Q5
method: take the unit vector along the x-axis as vec u = <<1, 0, 0>>, compute the partial derivatives f_x, f_y, f_z (with f_z = 0 since z is absent), evaluate at (1, 2, 3), and apply D_(vec u) f = f_x a + f_y b + f_z c
---

# Question
Determine directional derivative of $x^3 + 1/2 y^2$ at the point $(1, 2, 3)$ in the direction of unit vector of X-axis.

# Method
1. Write the unit vector in the direction of the positive $x$-axis in 3-D: $vec u = vec i = <<1, 0, 0>>$.
2. Let $f(x, y, z) = x^3 + 1/2 y^2$ and compute $f_x = (del f)/(del x)$, $f_y = (del f)/(del y)$, and $f_z = (del f)/(del z)$ (treating $f$ as a function of $x, y, z$ at $(1, 2, 3)$, where $f_z = 0$).
3. Evaluate the partial derivatives at $(1, 2, 3)$ and substitute into $D_(vec u) f(x, y, z) = f_x(x, y, z) a + f_y(x, y, z) b + f_z(x, y, z) c$.

# Solution

Let $f(x, y, z) = x^3 + 1/2 y^2$.

## 1. Unit Direction Vector
The unit vector along the positive $x$-axis is the standard basis vector:
$$vec u = vec i = <<1, 0, 0>>$$
so $a = 1$, $b = 0$, and $c = 0$.

## 2. Partial Derivatives at $(1, 2, 3)$
Compute the first-order partial derivatives:
$$f_x = (del f)/(del x) = 3x^2$$
$$f_y = (del f)/(del y) = y$$
$$f_z = (del f)/(del z) = 0$$

Evaluating at $(1, 2, 3)$:
$$f_x(1, 2, 3) = (del f)/(del x)|_((1, 2, 3)) = 3(1)^2 = 3$$
$$f_y(1, 2, 3) = (del f)/(del y)|_((1, 2, 3)) = 2$$
$$f_z(1, 2, 3) = (del f)/(del z)|_((1, 2, 3)) = 0$$

## 3. Directional Derivative
Using $D_(vec u) f(x, y, z) = f_x(x, y, z) a + f_y(x, y, z) b + f_z(x, y, z) c$:
$$D_(vec u) f(1, 2, 3) = (3)(1) + (2)(0) + (0)(0) = 3$$
