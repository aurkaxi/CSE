---
type: question
source:
  - ct mec Q18
  - final 2022 Q3
  - final 2024 Q20
method: Substitute the parametric equations x(t), y(t), z(t) of the line into the plane equation, solve for t, then plug t back into the line equations.
---

# Question
- [ct mec Q18, final 2024 Q20] Find the point where the line $x = 8/3 + 2t, y = -2t, z = 1 + t$ intersects the plane $3x + 2y + 6z = 6$.
- [final 2022 Q3] Find the point at which the line with parametric equations $x = 2 + 3t$, $y = -4t$, $z = 5 + t$ intersects the plane $4x + 5y - 2z = 18$.

# Question
Find the point where the line $x = 8/3 + 2t, y = -2t, z = 1 + t$ intersects the plane $3x + 2y + 6z = 6$.

# Method
Substitute the parametric equations of the line into the scalar equation of the plane to find the parameter $t$, then evaluate $(x, y, z)$ at that value of $t$.

# Solution
**Given:**
- $x = 8/3 + 2t$, $y = -2t$, $z = 1 + t$ (parametric equations of the line)
- $3x + 2y + 6z = 6$ (equation of the plane)

**Let:**
- $t$ be the parameter value at the point of intersection
- $P(x, y, z)$ be the intersection point of the line and the plane

Substitute $x$, $y$, and $z$ from the parametric equations of the line into the equation of the plane:
$$3(8/3 + 2t) + 2(-2t) + 6(1 + t) = 6$$

Expand and simplify:
$$8 + 6t - 4t + 6 + 6t = 6$$
$$14 + 8t = 6$$
$$8t = -8$$
$$t = -1$$

Substitute $t = -1$ back into the parametric equations of the line to find the coordinates of $P$:
$$x = 8/3 + 2(-1) = 8/3 - 2 = 2/3$$
$$y = -2(-1) = 2$$
$$z = 1 + (-1) = 0$$

Therefore, the line intersects the plane at the point $(2/3, 2, 0)$.
