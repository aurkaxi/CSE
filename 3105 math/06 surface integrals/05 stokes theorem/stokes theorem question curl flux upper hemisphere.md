---
type: question
source:
  - ct mec Q16
  - final 2024 Q12
method: apply Stokes' Theorem to convert the surface integral of curl F over the upper hemisphere into a line integral around its boundary circle in the xy-plane
---
# Question
If $vec F = y hat i + (x - 2xz) hat j - xy hat k$, evaluate $int int_S (grad xx vec F) . hat n dS$, where $S$ is the surface of the sphere $x^2 + y^2 + z^2 = a^2$ above the $xy$ plane.

# Method
1. Find the boundary curve $C$ of $S$ and parameterize it counter-clockwise.
2. Apply Stokes' theorem:

$$
int int_S (grad xx vec F) . hat n dS = oint_C vec F . d vec r
$$

3. Evaluate the line integral.

# Solution
The boundary $C$ of the upper hemisphere is the circle $x^2 + y^2 = a^2$, $z = 0$, taken counter-clockwise. So

$$
vec r(t) = a cos t hat i + a sin t hat j, quad 0 <= t <= 2pi

vec r'(t) = -a sin t hat i + a cos t hat j
$$

On $C$:

$$
vec F(vec r(t)) = a sin t hat i + a cos t hat j - a^2 sin t cos t hat k
$$

Then

$$
vec F . vec r'(t) & = -a^2 sin^2 t + a^2 cos^2 t

& = a^2 cos 2t
$$

By Stokes' theorem,

$$
int int_S (grad xx vec F) . hat n dS & = oint_C vec F . d vec r

& = int_0^(2pi) a^2 cos 2t dt

& = a^2/2 [sin 2t]_0^(2pi)

& = a^2/2 (sin 4pi - sin 0)

& = 0
$$