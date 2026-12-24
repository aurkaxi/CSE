---
type: question
source:
  - final 2022 Q14
method: identify P and Q in F = P i + Q j, verify continuity on R^2, and check whether (del P)/(del y) = (del Q)/(del x)
---

# Question
Determine whether or not the vector field $vec F(x, y) = (3 + 2xy) vec i + (x^2 - 3y^2) vec j$ is conservative.

# Method
1. Write $vec F(x, y) = P(x, y) vec i + Q(x, y) vec j$ and identify $P$ and $Q$.
2. Note that $P$ and $Q$ have continuous first-order partial derivatives on the open, simply-connected region $RR^2$.
3. Compute $P_y = (del P)/(del y)$ and $Q_x = (del Q)/(del x)$.
4. By the **2D Test for a Conservative Vector Field**, $vec F$ is conservative if $(del P)/(del y) = (del Q)/(del x)$.

# Solution

Identify $P$ and $Q$:

$$
P(x, y) &= 3 + 2xy

Q(x, y) &= x^2 - 3y^2
$$

Since $P$ and $Q$ are polynomials, they are defined on all of $RR^2$ (an open and simply-connected region) and have continuous first-order partial derivatives everywhere.

Compute the partial derivatives:

$$
P_y &= (del P)/(del y) = 2x

Q_x &= (del Q)/(del x) = 2x
$$

Since $(del P)/(del y) = (del Q)/(del x) = 2x$, the vector field $vec F$ is **conservative**.
