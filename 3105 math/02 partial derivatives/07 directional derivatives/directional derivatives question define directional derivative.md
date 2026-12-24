---
type: question
source:
  - final 2023 Q5
method: state the formal limit definition of the directional derivative for a unit vector, then state the 2-D and 3-D computational formulas
---

# Question
Define Directional Derivative.

# Method
1. State the meaning and formal limit definition of $D_(vec u) f(x, y)$ in the direction of a unit vector $vec u = <<a, b>>$.
2. State the 2-D and 3-D computational formulas using partial derivatives.

# Solution

The **directional derivative** of $f(x, y)$ in the direction of the unit vector $vec u = <<a, b>>$ ($||vec u|| = 1$) is the rate of change of $f(x, y)$ in that direction, denoted $D_(vec u) f(x, y)$ and defined by:

$$D_(vec u) f(x, y) = lim_(h -> 0) (f(x + a h, y + b h) - f(x, y))/h$$

In practice, it is computed using partial derivatives:

- **2-D formula** (for unit vector $vec u = <<a, b>>$):
$$D_(vec u) f(x, y) = f_x(x, y) a + f_y(x, y) b = (del f)/(del x) a + (del f)/(del y) b$$

- **3-D formula** (for $f(x, y, z)$ in the direction of unit vector $vec u = <<a, b, c>>$):
$$D_(vec u) f(x, y, z) = f_x(x, y, z) a + f_y(x, y, z) b + f_z(x, y, z) c = (del f)/(del x) a + (del f)/(del y) b + (del f)/(del z) c$$

