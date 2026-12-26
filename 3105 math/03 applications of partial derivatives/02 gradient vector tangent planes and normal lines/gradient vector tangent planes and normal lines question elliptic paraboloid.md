---
type: question
source:
  - final 2022 Q12
method: compute f_x and f_y at (x_0, y_0) and substitute into z - z_0 = f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0)
---
# Question
Find the tangent plane to the elliptic paraboloid $z = 2x^2 + y^2$ at the point $(1, 1, 3)$.

# Method
1. Write the surface as $F(x, y, z) = k$ and check that the point lies on it.
2. Compute the gradient $grad F = (: F_x, F_y, F_z :)$ and evaluate it at $(x_0, y_0, z_0)$.
3. Substitute into the tangent plane formula:

$$
F_x(x_0, y_0, z_0)(x - x_0) + F_y(x_0, y_0, z_0)(y - y_0) + F_z(x_0, y_0, z_0)(z - z_0) = 0
$$

# Solution

Move $z$ to the other side:

$$
F(x, y, z) = 2x^2 + y^2 - z = 0
$$

At $(1, 1, 3)$: $F(1, 1, 3) = 2 + 1 - 3 = 0$, so the point lies on the surface.

Compute the partial derivatives and evaluate them at $(1, 1, 3)$:

$$
F_x = (del F)/(del x) = 4x & => F_x(1, 1, 3) = 4

F_y = (del F)/(del y) = 2y & => F_y(1, 1, 3) = 2

F_z = (del F)/(del z) = -1 & => F_z(1, 1, 3) = -1
$$

So the gradient, which is normal to the surface, is:

$$
grad F(1, 1, 3) = (: 4, 2, -1 :)
$$

Substitute into the tangent plane formula:

$$
4(x - 1) + 2(y - 1) - (z - 3) & = 0

4x - 4 + 2y - 2 - z + 3 & = 0

4x + 2y - z & = 3
$$