---
type: question
source:
  - final 2022 Q9
  - final 2023 Q9
  - final 2024 Q10
  - ct niter Q5
method: verify curl vec F = vec 0 on RR^3 to show vec F is conservative, then integrate grad varphi = vec F component-by-component to find the scalar potential varphi
---
# Question
- [final 2022 Q9, final 2023 Q9] Show that $vec F = (x^2 - yz) hat i + (y^2 - zx) hat j + (z^2 - xy) hat k$ is a conservative force field.
* [final 2024 Q10, ct niter Q5] Show that $vec F = (2xy + z^3) hat i + x^2 hat j + 3xz^2 hat k$ is a conservative force field.
# Method
1. Find $"curl " vec F$.
2. Show that it is $vec 0$.

# Solution
Let $P = x^2 - yz$, $Q = y^2 - zx$ and $R = z^2 - xy$. Their first order partial derivatives are:

$$
P_x = 2x, quad P_y = -z, quad P_z = -y

Q_x = -z, quad Q_y = 2y, quad Q_z = -x

R_x = -y, quad R_y = -x, quad R_z = 2z
$$

All of these are polynomials, so they are continuous on all of $RR^3$. 
$$
"curl " vec F & = grad xx vec F

& = det[hat i, hat j, hat k; del/(del x), del/(del y), del/(del z); x^2 - yz, y^2 - zx, z^2 - xy]

& = (-x + x) hat i + (-y + y) hat j + (-z + z) hat k

& = vec 0
$$

Since $"curl " vec F = vec 0$, $vec F$ is a conservative force field.

Related: [[conservative vector fields question scalar potential of force field]]