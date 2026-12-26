---
type: question
source:
  - ct mec Q13
  - final 2024 Q21
method: evaluate the boundary line integral along the unit circle in the xy-plane and the surface integral of curl A over the upper hemisphere in spherical coordinates, then confirm both equal pi
---
# Question
Verify Stokes' theorem for $vec A = (2x - y) hat i - yz^2 hat j - y^2 z hat k$, where $S$ is the upper half surface of the sphere $x^2 + y^2 + z^2 = 1$, and $C$ is its boundary.

# Method
1. State Stokes' theorem.
2. Evaluate the line integral along the boundary $C$, taken counter-clockwise.
3. Evaluate the surface integral of $"curl " vec A$ over $S$.
4. Show that both sides are equal.

# Solution
By Stokes' theorem,

$$
oint_C vec A . d vec r = int int_S ("curl " vec A) . d vec S
$$

## 1. Line integral (LHS)
The boundary $C$ is the circle $x^2 + y^2 = 1$, $z = 0$. So

$$
vec r(t) = cos t hat i + sin t hat j, quad 0 <= t <= 2pi

vec r'(t) = -sin t hat i + cos t hat j
$$

On $C$:

$$
vec A(vec r(t)) = (2 cos t - sin t) hat i
$$

Then

$$
oint_C vec A . d vec r & = int_0^(2pi) (2 cos t - sin t)(-sin t) dt

& = int_0^(2pi) (-sin 2t + 1/2 - 1/2 cos 2t) dt

& = [1/2 cos 2t + t/2 - 1/4 sin 2t]_0^(2pi)

& = (1/2 + pi) - 1/2

& = pi
$$

## 2. Surface integral (RHS)

$$
"curl " vec A & = grad xx vec A

& = det[hat i, hat j, hat k; del/(del x), del/(del y), del/(del z); 2x - y, -yz^2, -y^2 z]

& = (-2yz + 2yz) hat i + (0 - 0) hat j + (0 + 1) hat k

& = hat k
$$

Parameterize $S$ in spherical coordinates:

$$
vec r(varphi, theta) = sin varphi cos theta hat i + sin varphi sin theta hat j + cos varphi hat k

0 <= varphi <= pi/2, quad 0 <= theta <= 2pi
$$

Then

$$
vec r_varphi = cos varphi cos theta hat i + cos varphi sin theta hat j - sin varphi hat k

vec r_theta = -sin varphi sin theta hat i + sin varphi cos theta hat j
$$

$$
vec r_varphi xx vec r_theta & = det[hat i, hat j, hat k; cos varphi cos theta, cos varphi sin theta, -sin varphi; -sin varphi sin theta, sin varphi cos theta, 0]

& = sin^2 varphi cos theta hat i + sin^2 varphi sin theta hat j + sin varphi cos varphi hat k
$$

The $hat k$ component is non-negative, so this normal points outward. Therefore

$$
int int_S ("curl " vec A) . d vec S & = int_0^(2pi) int_0^(pi/2) hat k . (vec r_varphi xx vec r_theta) d varphi d theta

& = int_0^(2pi) int_0^(pi/2) sin varphi cos varphi d varphi d theta

& = int_0^(2pi) [1/2 sin^2 varphi]_0^(pi/2) d theta

& = int_0^(2pi) 1/2 d theta

& = pi
$$

## Conclusion
Since LHS $= pi =$ RHS, Stokes' theorem is verified.