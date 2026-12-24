---
type: question
source:
  - final 2022 Q6
  - final 2023 Q2
method: rewrite both surfaces as level surfaces F(x, y, z) = k and G(x, y, z) = c, evaluate their gradients at the point to get normal vectors, and use the dot product formula for the angle between them
---

# Question
- [final 2022 Q6] Find the angle between the two surfaces $x^2 + y^2 + z^2 = 9$ and $z = x^2 + y^2 - 3$ at the point $(2, -1, 2)$.
- [final 2023 Q2] Find the angle at point $(1, -2, 1)$ between the surfaces $xy^2z = 3x + z^2$ and $3x^2 - y^2 + 2z = 1$.

# Method
1. Write each surface in level-surface form $F(x, y, z) = k$ and $G(x, y, z) = c$.
2. Compute the gradient vectors $grad F = <<F_x, F_y, F_z>> = <<(del F)/(del x), (del F)/(del y), (del F)/(del z)>>$ and $grad G = <<G_x, G_y, G_z>> = <<(del G)/(del x), (del G)/(del y), (del G)/(del z)>>$, and evaluate both at the given point $P_0$ to obtain normal vectors $vec n_1$ and $vec n_2$ to the two surfaces.
3. Find the angle $theta$ between the surfaces (the angle between their normal vectors) using the dot product formula:
$$cos theta = (vec n_1 * vec n_2)/(||vec n_1|| ||vec n_2||)$$

# Solution

## 1. Level-Surface Forms and Normal Vectors

For the first surface $x^2 + y^2 + z^2 = 9$, let $F(x, y, z) = x^2 + y^2 + z^2 = 9$. Its partial derivatives and gradient at $(2, -1, 2)$ are:
$$F_x = (del F)/(del x) = 2x, quad F_y = (del F)/(del y) = 2y, quad F_z = (del F)/(del z) = 2z


vec n_1 = grad F(2, -1, 2) = <<2(2), 2(-1), 2(2)>> = <<4, -2, 4>>$$

For the second surface $z = x^2 + y^2 - 3$, rewrite it as $G(x, y, z) = x^2 + y^2 - z = 3$. Its partial derivatives and gradient at $(2, -1, 2)$ are:
$$
G_x = (del G)/(del x) = 2x, G_y = (del G)/(del y) = 2y, G_z = (del G)/(del z) = -1

vec n_2 = grad G(2, -1, 2) = <<2(2), 2(-1), -1>> = <<4, -2, -1>>
$$

## 2. Dot Product and Magnitudes

Compute $vec n_1 * vec n_2$, $||vec n_1||$, and $||vec n_2||$:
$$
vec n_1 * vec n_2 &= (4)(4) + (-2)(-2) + (4)(-1) = 16 + 4 - 4 = 16

||vec n_1|| &= sqrt(4^2 + (-2)^2 + 4^2) = sqrt(16 + 4 + 16) = sqrt(36) = 6

||vec n_2|| &= sqrt(4^2 + (-2)^2 + (-1)^2) = sqrt(16 + 4 + 1) = sqrt(21)
$$

## 3. Angle Between the Surfaces

Substitute into the dot product angle formula:
$$
cos theta = (vec n_1 * vec n_2)/(||vec n_1|| ||vec n_2||) = 16/(6 sqrt(21)) = 8/(3 sqrt(21))
theta = cos^(-1)(8/(3 sqrt(21)))
$$
