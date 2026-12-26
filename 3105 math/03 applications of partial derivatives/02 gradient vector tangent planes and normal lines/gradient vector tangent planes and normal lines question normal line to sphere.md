---
type: question
source:
  - final 2023 Q3
  - final 2022 Q6
method: treat the surface as a level surface F(x, y, z) = k, and use the gradient vector at the point as the direction vector of the normal line
---

# Question
Find the normal line to the surface $x^2 + y^2 + z^2 = 9$ at the point $(2, -1, 2)$.

# Method
1. Write the surface in the form $F(x, y, z) = k$.
2. Compute the gradient vector $grad F = <<F_x, F_y, F_z>>$ and evaluate it at $(x_0, y_0, z_0)$.
3. Substitute into the normal line equation:
$$vec r(t) = <<x_0, y_0, z_0>> + t grad F(x_0, y_0, z_0)$$

# Solution

Let $F(x, y, z) = x^2 + y^2 + z^2$, so the surface is the level surface $F(x, y, z) = 9$.

The gradient vector is $grad F(x, y, z) = <<2x, 2y, 2z>>$, so at $(2, -1, 2)$:
$$grad F(2, -1, 2) = <<4, -2, 4>>$$

Substitute into the normal line equation:

$$
vec r(t) &= <<2, -1, 2>> + t<<4, -2, 4>>

&= <<2 + 4t, -1 - 2t, 2 + 4t>>
$$

In parametric form:
$$x = 2 + 4t, quad y = -1 - 2t, quad z = 2 + 4t$$
