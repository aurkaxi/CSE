---
type: question
source:
  - final 2023 Q3
  - final 2022 Q6
method: write the surface as F(x, y, z) = k, evaluate the gradient grad F at the point to get the normal vector, then plug into the tangent plane and normal line formulas
---

# Question
Find the equation of tangent plane & normal of the surface $x^2 + y^2 + z^2 = 9$ at point $(2, -1, 2)$.

# Method
1. Write the surface in the level-surface form $F(x, y, z) = k$.
2. Compute the gradient vector $grad F = <<F_x, F_y, F_z>> = <<(del F)/(del x), (del F)/(del y), (del F)/(del z)>>$ and evaluate it at $(x_0, y_0, z_0)$.
3. Write the **tangent plane** using $F_x(x_0, y_0, z_0)(x - x_0) + F_y(x_0, y_0, z_0)(y - y_0) + F_z(x_0, y_0, z_0)(z - z_0) = 0$.
4. Write the **normal line** using $vec r(t) = <<x_0, y_0, z_0>> + t grad F(x_0, y_0, z_0)$.

# Solution

Let $F(x, y, z) = x^2 + y^2 + z^2 = 9$.

## 1. Gradient Vector at $(2, -1, 2)$

Compute the first-order partial derivatives of $F$:

$$
F_x = (del F)/(del x) &= 2x

F_y = (del F)/(del y) &= 2y

F_z = (del F)/(del z) &= 2z
$$

So $grad F(x, y, z) = <<2x, 2y, 2z>>$. Evaluating at $(2, -1, 2)$:

$$
grad F(2, -1, 2) &= <<2(2), 2(-1), 2(2)>>

&= <<4, -2, 4>>
$$

## 2. Equation of the Tangent Plane

Using $F_x(x_0, y_0, z_0)(x - x_0) + F_y(x_0, y_0, z_0)(y - y_0) + F_z(x_0, y_0, z_0)(z - z_0) = 0$:

$$
4(x - 2) - 2(y + 1) + 4(z - 2) &= 0

4x - 8 - 2y - 2 + 4z - 8 &= 0

4x - 2y + 4z &= 18

2x - y + 2z &= 9
$$

## 3. Equation of the Normal Line

Using $vec r(t) = <<x_0, y_0, z_0>> + t grad F(x_0, y_0, z_0)$:

$$
vec r(t) &= <<2, -1, 2>> + t<<4, -2, 4>>

&= <<2 + 4t, -1 - 2t, 2 + 4t>>
$$

In parametric form: $x = 2 + 4t$, $y = -1 - 2t$, $z = 2 + 4t$.
