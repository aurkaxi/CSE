---
type: question
source:
  - ct mec Q16
  - final 2024 Q12
method: apply Stokes' Theorem to convert the surface integral of curl F over the upper hemisphere into a line integral around its boundary circle in the xy-plane
---

# Question
If $F = y hat i + (x - 2xz) hat j - xy hat k$, evaluate $int int_S (grad xx F) cdot n dS$ where $S$ is the surface of the sphere $x^2 + y^2 + z^2 = a^2$ above the $xy$ plane.

# Method
1. Identify the boundary curve $C$ of the upper hemisphere $S$ in the $xy$-plane ($z = 0$) and parameterize $C$ with positive (counter-clockwise) orientation.
2. Apply Stokes' Theorem: $int int_S (grad xx vec F) cdot vec n dS = oint_C vec F cdot d vec r$.
3. Evaluate $vec F(vec r(t))$, compute $vec r'(t)$, take their dot product, and integrate over $0 <= t <= 2pi$.

# Solution
The surface $S$ is the upper hemisphere $x^2 + y^2 + z^2 = a^2$ ($z >= 0$) oriented upwards (outwards). Its boundary curve $C$ is the circle in the $xy$-plane ($z = 0$):

$ x^2 + y^2 = a^2 $ with $ z = 0 $

Since $S$ is oriented upwards, the positive orientation of $C$ (keeping $S$ on the left when viewed from above) is counter-clockwise. Parameterize $C$ by:

$ vec r(t) = (a cos t) hat i + (a sin t) hat j + 0 hat k, $ for $ 0 <= t <= 2pi $

Differentiating with respect to $t$ gives:

$ vec r'(t) = (-a sin t) hat i + (a cos t) hat j + 0 hat k $

Along $C$ ($x = a cos t$, $y = a sin t$, $z = 0$), the vector field $vec F = y hat i + (x - 2xz) hat j - xy hat k$ is:

$ vec F(vec r(t)) = (a sin t) hat i + (a cos t) hat j - (a^2 sin t cos t) hat k $

Taking the dot product $vec F(vec r(t)) cdot vec r'(t)$:

$$
vec F(vec r(t)) cdot vec r'(t) &= (a sin t)(-a sin t) + (a cos t)(a cos t) + (-a^2 sin t cos t)(0)

&= -a^2 sin^2 t + a^2 cos^2 t

&= a^2 (cos^2 t - sin^2 t)

&= a^2 cos(2t)
$$

By Stokes' Theorem:

$$
int int_S (grad xx vec F) cdot vec n dS &= oint_C vec F cdot d vec r

&= int_0^(2pi) vec F(vec r(t)) cdot vec r'(t) dt

&= int_0^(2pi) a^2 cos(2t) dt

&= [ (a^2)/2 sin(2t) ]_0^(2pi)

&= (a^2)/2 (sin 4pi - sin 0)

&= 0
$$


