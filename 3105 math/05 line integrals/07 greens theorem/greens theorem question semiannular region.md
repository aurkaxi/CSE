---
type: question
source:
  - final 2022 Q17
method: apply Green's Theorem to convert the line integral into a double integral of (Q_x - P_y) over the semiannular region D, then evaluate in polar coordinates
---

# Question
Evaluate $\int_C x^4 dx + 3xy dy$, where $C$ is the boundary of the semiannular region $D$ in the upper half-plane between the circles $x^2 + y^2 = 1$ and $x^2 + y^2 = 4$ using Green's theorem.

# Method
1. Identify $P(x, y)$ and $Q(x, y)$ from $\int_C P dx + Q dy$, and verify that $P$ and $Q$ have continuous first-order partial derivatives on $D$.
2. Compute $Q_x = (del Q)/(del x)$ and $P_y = (del P)/(del y)$, and apply **Green's Theorem** (assuming $C$ is positively oriented):
   $$\int_C P dx + Q dy = iint_D ((del Q)/(del x) - (del P)/(del y)) dA$$
3. Express the semiannular region $D$ in polar coordinates ($1 <= r <= 2$, $0 <= theta <= pi$) with $y = r sin theta$ and $dA = r dr d theta$, then evaluate the iterated integral.

# Solution

## 1. Identify $P$, $Q$, and Apply Green's Theorem

From $\int_C x^4 dx + 3xy dy$, we have:

$$
P(x, y) &= x^4

Q(x, y) &= 3xy
$$

Both $P$ and $Q$ are polynomials, so they have continuous first-order partial derivatives on $D$. Their partial derivatives are:

$$
Q_x &= (del Q)/(del x) = 3y

P_y &= (del P)/(del y) = 0
$$

Assuming $C$ is positively oriented (counter-clockwise around $D$), Green's Theorem gives:

$$
int_C x^4 dx + 3xy dy &= iint_D ((del Q)/(del x) - (del P)/(del y)) dA

&= iint_D (3y - 0) dA

&= iint_D 3y dA
$$

## 2. Convert to Polar Coordinates and Evaluate

The region $D$ is the upper half of the annulus between $x^2 + y^2 = 1$ and $x^2 + y^2 = 4$, which in polar coordinates is:

$$
1 <= r <= 2

0 <= theta <= pi
$$

Using $y = r sin theta$ and $dA = r dr d theta$:

$$
int_C x^4 dx + 3xy dy &= int_0^pi int_1^2 3(r sin theta) r dr d theta

&= 3 int_0^pi int_1^2 r^2 sin theta dr d theta

&= 3 int_0^pi [ (1)/(3) r^3 sin theta ]_1^2 d theta

&= 3 int_0^pi ((8)/(3) - (1)/(3)) sin theta d theta

&= 7 int_0^pi sin theta d theta

&= 7 [-cos theta]_0^pi

&= 7 (-cos pi + cos 0)

&= 7 (1 + 1)

&= 14
$$
