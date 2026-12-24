---
type: question
source:
  - final 2023 Q8
method: compute curl A to show it equals 0 (irrotational) and compute div A to show it is nonzero (not solenoidal)
---

# Question
Show that vector field $vec A = (z^2 + 2x + 3y) hat i + (3x + 2y + z) hat j + (y + 2zx) hat k$ is irrotational but not solenoidal.

# Method
1. Identify the components $P = z^2 + 2x + 3y$, $Q = 3x + 2y + z$, and $R = y + 2zx$ of $vec A = P hat i + Q hat j + R hat k$.
2. Compute $"curl" vec A = grad xx vec A = (R_y - Q_z) hat i + (P_z - R_x) hat j + (Q_x - P_y) hat k$ and show it equals $vec 0$, proving $vec A$ is irrotational.
3. Compute $"div" vec A = grad cdot vec A = P_x + Q_y + R_z$ and show it is not identically $0$, proving $vec A$ is not solenoidal.

# Solution

Let $vec A = P hat i + Q hat j + R hat k$, where $P = z^2 + 2x + 3y$, $Q = 3x + 2y + z$, and $R = y + 2zx$.

**1. Show that $vec A$ is irrotational ($"curl" vec A = vec 0$):**

Compute the partial derivatives needed for the curl:

$$
R_y &= (del R)/(del y) = 1, & Q_z &= (del Q)/(del z) = 1

P_z &= (del P)/(del z) = 2z, & R_x &= (del R)/(del x) = 2z

Q_x &= (del Q)/(del x) = 3, & P_y &= (del P)/(del y) = 3
$$

Using the curl formula:

$$
"curl" vec A &= grad xx vec A

&= |( hat i, hat j, hat k ), ( (del)/(del x), (del)/(del y), (del)/(del z) ), ( z^2 + 2x + 3y, 3x + 2y + z, y + 2zx )|

&= (R_y - Q_z) hat i + (P_z - R_x) hat j + (Q_x - P_y) hat k

&= (1 - 1) hat i + (2z - 2z) hat j + (3 - 3) hat k

&= 0 hat i + 0 hat j + 0 hat k

&= vec 0
$$

Since $"curl" vec A = vec 0$, the vector field $vec A$ is **irrotational**.

**2. Show that $vec A$ is not solenoidal ($"div" vec A != 0$):**

Compute the partial derivatives needed for the divergence:

$$
P_x &= (del P)/(del x) = 2

Q_y &= (del Q)/(del y) = 2

R_z &= (del R)/(del z) = 2x
$$

Using the divergence formula:

$$
"div" vec A &= grad cdot vec A

&= P_x + Q_y + R_z

&= 2 + 2 + 2x

&= 4 + 2x
$$

Since $"div" vec A = 4 + 2x != 0$ everywhere in its domain, the vector field $vec A$ is **not solenoidal**.
