---
type: question
source:
  - ct mec Q13
  - final 2024 Q21
method: evaluate the boundary line integral along the unit circle in the xy-plane and the surface integral of curl A over the upper hemisphere in spherical coordinates, then confirm both equal pi
---

# Question
Verify Stokes' theorem for $A = (2x - y) hat i - yz^2 hat j - y^2 z hat k$, where $S$ is the upper half surface of the sphere $x^2 + y^2 + z^2 = 1$, and $C$ is its boundary.

# Method
1. State **Stokes' Theorem**: $oint_C vec A cdot d vec r = int int_S curl vec A cdot d vec S$.
2. **Line integral (LHS):** Parameterize the boundary circle $C$ ($x^2 + y^2 = 1$, $z = 0$) counterclockwise (consistent with the upward/outward orientation of $S$) and evaluate $oint_C vec A cdot d vec r$.
3. **Surface integral (RHS):** Compute $curl vec A = grad xx vec A$, parameterize the upper hemisphere $S$ in spherical coordinates, find the upward/outward normal $vec r_varphi xx vec r_theta$, and evaluate $int int_S curl vec A cdot d vec S$.
4. Confirm that both sides give the same value.

# Solution

To verify Stokes' Theorem, we evaluate both sides of $oint_C vec A cdot d vec r = int int_S curl vec A cdot d vec S$.

---

### 1. Line Integral (LHS)

The surface $S$ is the upper hemisphere $x^2 + y^2 + z^2 = 1$ ($z >= 0$) with upward/outward orientation. Its boundary $C$ is the unit circle $x^2 + y^2 = 1$ in the $xy$-plane ($z = 0$), oriented counterclockwise so that $S$ stays on the left when walking along $C$ with head pointing in the normal direction.

Parameterize $C$ by:

$vec r(t) = cos t hat i + sin t hat j + 0 hat k$, $0 <= t <= 2pi$

Then $x = cos t$, $y = sin t$, $z = 0$, and:

$vec r'(t) = -sin t hat i + cos t hat j$

Evaluating $vec A$ along $C$ (where $z = 0$):

$vec A(vec r(t)) = (2cos t - sin t) hat i - (sin t)(0)^2 hat j - (sin^2 t)(0) hat k = (2cos t - sin t) hat i$

Taking the dot product:

$$
vec A(vec r(t)) cdot vec r'(t) &= (2cos t - sin t)(-sin t)

&= -2sin t cos t + sin^2 t

&= -sin(2t) + (1 - cos(2t))/2
$$

Integrating from $0$ to $2pi$:

$$
oint_C vec A cdot d vec r &= int_0^(2pi) (-sin(2t) + 1/2 - 1/2 cos(2t)) dt

&= [ 1/2 cos(2t) + 1/2 t - 1/4 sin(2t) ]_0^(2pi)

&= (1/2 + pi - 0) - (1/2 + 0 - 0)

&= pi
$$

---

### 2. Surface Integral (RHS)

Let $vec A = P hat i + Q hat j + R hat k$, where $P = 2x - y$, $Q = -yz^2$, and $R = -y^2 z$. Compute the required partial derivatives:

$$
R_y = (del R)/(del y) = -2yz, & Q_z = (del Q)/(del z) = -2yz

P_z = (del P)/(del z) = 0, & R_x = (del R)/(del x) = 0

Q_x = (del Q)/(del x) = 0, & P_y = (del P)/(del y) = -1
$$

The curl of $vec A$ is:

$$
curl vec A &= grad xx vec A

&= |( hat i, hat j, hat k ), ( (del)/(del x), (del)/(del y), (del)/(del z) ), ( 2x - y, -yz^2, -y^2 z )|

&= (R_y - Q_z) hat i + (P_z - R_x) hat j + (Q_x - P_y) hat k

&= (-2yz - (-2yz)) hat i + (0 - 0) hat j + (0 - (-1)) hat k

&= hat k
$$

Parameterize the upper hemisphere $S$ ($x^2 + y^2 + z^2 = 1$, $z >= 0$) in spherical coordinates:

$vec r(theta, varphi) = sin varphi cos theta hat i + sin varphi sin theta hat j + cos varphi hat k$, $0 <= theta <= 2pi$, $0 <= varphi <= pi/2$

Compute the partial derivatives $vec r_varphi = (del vec r)/(del varphi)$ and $vec r_theta = (del vec r)/(del theta)$:

$$
vec r_varphi = (del vec r)/(del varphi) &= cos varphi cos theta hat i + cos varphi sin theta hat j - sin varphi hat k

vec r_theta = (del vec r)/(del theta) &= -sin varphi sin theta hat i + sin varphi cos theta hat j
$$

Their cross product is:

$$
vec r_varphi xx vec r_theta &= |( hat i, hat j, hat k ), ( cos varphi cos theta, cos varphi sin theta, -sin varphi ), ( -sin varphi sin theta, sin varphi cos theta, 0 )|

&= sin^2 varphi cos theta hat i + sin^2 varphi sin theta hat j + (sin varphi cos varphi cos^2 theta + sin varphi cos varphi sin^2 theta) hat k

&= sin^2 varphi cos theta hat i + sin^2 varphi sin theta hat j + sin varphi cos varphi hat k
$$

For $0 <= varphi <= pi/2$, the $hat k$-component $sin varphi cos varphi >= 0$, so $vec r_varphi xx vec r_theta$ points upward/outward, matching the orientation of $S$.

Evaluating the surface integral:

$$
int int_S curl vec A cdot d vec S &= int int_D hat k cdot (vec r_varphi xx vec r_theta) dA

&= int_0^(2pi) int_0^(pi/2) sin varphi cos varphi d varphi d theta

&= int_0^(2pi) [ 1/2 sin^2 varphi ]_0^(pi/2) d theta

&= int_0^(2pi) 1/2 d theta

&= pi
$$

---

### Conclusion

Since $oint_C vec A cdot d vec r = pi$ and $int int_S curl vec A cdot d vec S = pi$, Stokes' Theorem is verified.

