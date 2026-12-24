---
type: question
source:
  - final 2022 Q15
method: parameterize the unit sphere in spherical coordinates, compute the outward normal vector r_phi xx r_theta, and evaluate int int_D F(r(theta, phi)) cdot (r_phi xx r_theta) dA
---

# Question
Find the flux of the vector field $vec F(x, y, z) = z vec i + y vec j + x vec k$ over the unit sphere $x^2 + y^2 + z^2 = 1$.

# Method
1. Parameterize the unit sphere $x^2 + y^2 + z^2 = 1$ ($rho = 1$) using spherical coordinates $vec r(theta, phi)$ for $0 <= theta <= 2 pi$ and $0 <= phi <= pi$.
2. Compute the partial derivatives $vec r_theta = (del vec r)/(del theta)$ and $vec r_phi = (del vec r)/(del phi)$, and take the cross product $vec r_phi xx vec r_theta$ so that the normal vector points outward.
3. Evaluate $vec F(vec r(theta, phi))$ on the sphere and compute the dot product $vec F(vec r(theta, phi)) cdot (vec r_phi xx vec r_theta)$.
4. Integrate over the parameter domain $D = [0, 2 pi] xx [0, pi]$ using $"Flux" = int int_S vec F cdot d vec S = int int_D vec F cdot (vec r_phi xx vec r_theta) dA$.

# Solution
Assuming the standard **outward** orientation for the closed unit sphere $S$: $x^2 + y^2 + z^2 = 1$, parameterize $S$ in spherical coordinates with $rho = 1$:

$ x = sin phi cos theta $, $ y = sin phi sin theta $, $ z = cos phi $

$ vec r(theta, phi) = sin phi cos theta vec i + sin phi sin theta vec j + cos phi vec k $

where $0 <= theta <= 2 pi$ and $0 <= phi <= pi$.

Compute the tangent vectors $vec r_theta$ and $vec r_phi$:

$$
vec r_theta &= (del vec r)/(del theta) = -sin phi sin theta vec i + sin phi cos theta vec j

vec r_phi &= (del vec r)/(del phi) = cos phi cos theta vec i + cos phi sin theta vec j - sin phi vec k
$$

Compute the cross product $vec r_phi xx vec r_theta$:

$$
vec r_phi xx vec r_theta &= |( vec i, vec j, vec k ), ( cos phi cos theta, cos phi sin theta, -sin phi ), ( -sin phi sin theta, sin phi cos theta, 0 )|

&= (0 - (-sin^2 phi cos theta)) vec i - (0 - sin^2 phi sin theta) vec j + (sin phi cos phi cos^2 theta + sin phi cos phi sin^2 theta) vec k

&= sin^2 phi cos theta vec i + sin^2 phi sin theta vec j + sin phi cos phi (cos^2 theta + sin^2 theta) vec k

&= sin^2 phi cos theta vec i + sin^2 phi sin theta vec j + sin phi cos phi vec k

&= sin phi (sin phi cos theta vec i + sin phi sin theta vec j + cos phi vec k) = sin phi vec r(theta, phi)
$$

Since $sin phi >= 0$ for $0 <= phi <= pi$ and $vec r(theta, phi)$ points radially outward from the origin, $vec r_phi xx vec r_theta$ has the **outward** orientation.

Next, evaluate $vec F(x, y, z) = z vec i + y vec j + x vec k$ on the unit sphere:

$ vec F(vec r(theta, phi)) = cos phi vec i + sin phi sin theta vec j + sin phi cos theta vec k $

Compute the dot product:

$$
vec F(vec r(theta, phi)) cdot (vec r_phi xx vec r_theta) &= (cos phi)(sin^2 phi cos theta) + (sin phi sin theta)(sin^2 phi sin theta) + (sin phi cos theta)(sin phi cos phi)

&= 2 sin^2 phi cos phi cos theta + sin^3 phi sin^2 theta
$$

Now evaluate the flux integral over $D$:

$$
int int_S vec F cdot d vec S &= int int_D vec F(vec r(theta, phi)) cdot (vec r_phi xx vec r_theta) dA

&= int_0^(2 pi) int_0^pi (2 sin^2 phi cos phi cos theta + sin^3 phi sin^2 theta) d phi d theta

&= int_0^(2 pi) cos theta d theta int_0^pi 2 sin^2 phi cos phi d phi + int_0^(2 pi) sin^2 theta d theta int_0^pi sin^3 phi d phi
$$

Since $int_0^(2 pi) cos theta d theta = [sin theta]_0^(2 pi) = 0$, the first term vanishes. For the second term:

$$
int_0^(2 pi) sin^2 theta d theta &= int_0^(2 pi) (1 - cos 2 theta)/2 d theta = [theta/2 - (sin 2 theta)/4]_0^(2 pi) = pi

int_0^pi sin^3 phi d phi &= int_0^pi (1 - cos^2 phi) sin phi d phi = [-cos phi + (cos^3 phi)/3]_0^pi = (1 - 1/3) - (-1 + 1/3) = 4/3
$$

Therefore, the flux of $vec F$ over the unit sphere is:

$int int_S vec F cdot d vec S = 0 + pi (4/3) = (4 pi)/3$

