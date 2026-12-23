---
type: question
source:
  - final 2024 Q2
method: Form two vectors in the plane from the three points, take their cross product for the normal vector, and plug one point into the scalar plane equation.
---

# Question
Find an equation for the plane determined by the points $p_1(2, -1, 1)$, $p_2(3, 2, -1)$ and $p_3(-1, 3, 2)$.

# Method
Form two vectors $vec(p_1 p_2)$ and $vec(p_1 p_3)$ lying in the plane, compute the normal vector $vec n = vec(p_1 p_2) xx vec(p_1 p_3)$, and substitute $vec n = (: a, b, c :)$ and $p_1(x_0, y_0, z_0)$ into the scalar equation of a plane $a(x - x_0) + b(y - y_0) + c(z - z_0) = 0$.

# Solution
**Given:**
- $p_1 = (2, -1, 1)$, $p_2 = (3, 2, -1)$, $p_3 = (-1, 3, 2)$ (three points on the plane)

**Let:**
- $vec n = (: a, b, c :)$ be a normal vector perpendicular to the plane

Form two vectors that lie in the plane:
$$vec(p_1 p_2) = (: 3 - 2, 2 - (-1), -1 - 1 :) = (: 1, 3, -2 :)$$
$$vec(p_1 p_3) = (: -1 - 2, 3 - (-1), 2 - 1 :) = (: -3, 4, 1 :)$$

Compute a normal vector $vec n$ using the cross product:
$$vec n = vec(p_1 p_2) xx vec(p_1 p_3) = |(hat i, hat j, hat k), (1, 3, -2), (-3, 4, 1)|$$
$$= ((3)(1) - (-2)(4)) hat i - ((1)(1) - (-2)(-3)) hat j + ((1)(4) - (3)(-3)) hat k$$
$$= (3 + 8) hat i - (1 - 6) hat j + (4 + 9) hat k = 11 hat i + 5 hat j + 13 hat k = (: 11, 5, 13 :)$$

Using $p_1(2, -1, 1)$ and $vec n = (: 11, 5, 13 :)$ in the scalar equation of a plane $a(x - x_0) + b(y - y_0) + c(z - z_0) = 0$:
$$11(x - 2) + 5(y + 1) + 13(z - 1) = 0$$
$$11x - 22 + 5y + 5 + 13z - 13 = 0$$
$$11x + 5y + 13z = 30$$
