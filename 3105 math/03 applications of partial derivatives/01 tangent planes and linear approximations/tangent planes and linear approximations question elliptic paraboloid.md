---
type: question
source:
  - final 2022 Q12
method: compute f_x and f_y at (x_0, y_0) and substitute into z - z_0 = f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0)
---

# Question
Find the tangent plane to the elliptic paraboloid $z = 2x^2 + y^2$ at the point $(1, 1, 3)$.

# Method
1. Write the surface as $z = f(x, y)$ and verify $z_0 = f(x_0, y_0)$.
2. Compute the first-order partial derivatives $f_x = (del z)/(del x)$ and $f_y = (del z)/(del y)$ and evaluate them at $(x_0, y_0)$.
3. Substitute into the tangent plane formula:
   $$z - z_0 = f_x(x_0, y_0)(x - x_0) + f_y(x_0, y_0)(y - y_0)$$

# Solution

Let $f(x, y) = 2x^2 + y^2$ with $(x_0, y_0, z_0) = (1, 1, 3)$. Note that $z_0 = f(1, 1) = 2(1)^2 + (1)^2 = 3$.

Compute the first-order partial derivatives and evaluate at $(1, 1)$:
$$f_x(x, y) = (del z)/(del x) = 4x \implies f_x(1, 1) = (del z)/(del x)|_((1,1)) = 4(1) = 4$$
$$f_y(x, y) = (del z)/(del y) = 2y \implies f_y(1, 1) = (del z)/(del y)|_((1,1)) = 2(1) = 2$$

Substitute into the tangent plane equation:
$$z - 3 = 4(x - 1) + 2(y - 1)$$
$$z - 3 = 4x - 4 + 2y - 2$$
$$z = 4x + 2y - 3$$
