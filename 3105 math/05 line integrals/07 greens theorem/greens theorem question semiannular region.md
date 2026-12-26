---
type: question
source:
  - final 2022 Q17
method: apply Green's Theorem to convert the line integral into a double integral of (Q_x - P_y) over the semiannular region D, then evaluate in polar coordinates
---
# Question
Evaluate $oint_C x^4 dx + 3xy dy$ using Green's theorem, where $C$ is the boundary of the semiannular region $D$ in the upper half plane between the circles $x^2 + y^2 = 1$ and $x^2 + y^2 = 4$.

# Method
1. Identify $P$ and $Q$, and check their first order partial derivatives.
2. Apply Green's theorem, with $C$ positively oriented:

$$
oint_C P dx + Q dy = int int_D ((del Q)/(del x) - (del P)/(del y)) dA
$$

3. Evaluate the double integral in polar coordinates.

# Solution
Here

$$
P = x^4, quad Q = 3xy
$$

Their first order partial derivatives are:

$$
P_x = 4x^3, quad P_y = 0

Q_x = 3y, quad Q_y = 3x
$$

All of these are polynomials, so they are continuous on $D$ and its boundary. Taking $C$ counter-clockwise, by Green's theorem,

$$
oint_C x^4 dx + 3xy dy & = int int_D (Q_x - P_y) dA

& = int int_D 3y dA
$$

In polar coordinates, $D$ is given by $1 <= r <= 2$, $0 <= theta <= pi$, with $y = r sin theta$ and $dA = r dr d theta$. So

$$
oint_C x^4 dx + 3xy dy & = int_0^pi int_1^2 3r sin theta r dr d theta

& = int_0^pi int_1^2 3r^2 sin theta dr d theta

& = int_0^pi [r^3]_1^2 sin theta d theta

& = 7 int_0^pi sin theta d theta

& = 7 [-cos theta]_0^pi

& = 7 (1 + 1)

& = 14
$$