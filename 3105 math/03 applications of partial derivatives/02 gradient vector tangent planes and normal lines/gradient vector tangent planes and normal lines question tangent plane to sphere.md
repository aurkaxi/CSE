---
type: question
source:
  - final 2022 Q6
  - final 2023 Q3
method: treat the surface as a level surface F(x, y, z) = k, compute the gradient vector at the point to get the normal vector, and substitute into the tangent plane equation
---

# Question
Find the tangent plane to the surface $x^2 + y^2 + z^2 = 9$ at the point $(2, -1, 2)$.

# Method
1. Write the surface in the form $F(x, y, z) = k$ and compute the first-order partial derivatives $F_x = (del F)/(del x)$, $F_y = (del F)/(del y)$, and $F_z = (del F)/(del z)$.
2. Evaluate the gradient vector $grad F(x_0, y_0, z_0) = <<F_x(x_0, y_0, z_0), F_y(x_0, y_0, z_0), F_z(x_0, y_0, z_0)>>$ at $(x_0, y_0, z_0) = (2, -1, 2)$.
3. Substitute into the tangent plane equation:
$$F_x(x_0, y_0, z_0)(x - x_0) + F_y(x_0, y_0, z_0)(y - y_0) + F_z(x_0, y_0, z_0)(z - z_0) = 0$$

# Solution

Let $F(x, y, z) = x^2 + y^2 + z^2$, so the surface is the level surface $F(x, y, z) = 9$.

Compute the first-order partial derivatives and evaluate them at $(2, -1, 2)$:

$$
F_x &= (del F)/(del x) = 2x

F_x(2, -1, 2) &= 2(2) = 4

F_y &= (del F)/(del y) = 2y

F_y(2, -1, 2) &= 2(-1) = -2

F_z &= (del F)/(del z) = 2z

F_z(2, -1, 2) &= 2(2) = 4
$$

Thus, the gradient vector at $(2, -1, 2)$ is:
$$grad F(2, -1, 2) = <<4, -2, 4>>$$

Substitute into the tangent plane equation:

$$
4(x - 2) - 2(y + 1) + 4(z - 2) &= 0

4x - 8 - 2y - 2 + 4z - 8 &= 0

4x - 2y + 4z &= 18

2x - y + 2z &= 9
$$

Therefore, the equation of the tangent plane is $2x - y + 2z = 9$.

