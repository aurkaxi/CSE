---
type: question
source:
  - ct mec Q10
method: set curl A = 0 using the curl component formula and solve the resulting equations for a
---

# Question
If $A = (axy - z^3, (a-2)x^2, (1-a)xz^2)$ is irrotational then show that $a = 4$.

# Method
1. Write $vec A = P vec i + Q vec j + R vec k$ with $P = axy - z^3$, $Q = (a - 2)x^2$, and $R = (1 - a)xz^2$.
2. Compute the required first-order partial derivatives of $P$, $Q$, and $R$.
3. Use the irrotational condition $"curl " vec A = grad xx vec A = vec 0$, i.e., $(R_y - Q_z) vec i + (P_z - R_x) vec j + (Q_x - P_y) vec k = vec 0$.
4. Equate each component to $0$ and solve for $a$.

# Solution
Let $vec A = P vec i + Q vec j + R vec k$, where:

$$
P &= axy - z^3

Q &= (a - 2)x^2

R &= (1 - a)xz^2
$$

Since $vec A$ is irrotational, its curl is the zero vector:

$$
"curl " vec A &= grad xx vec A

&= |(vec i, vec j, vec k), ((del)/(del x), (del)/(del y), (del)/(del z)), (P, Q, R)|

&= (R_y - Q_z) vec i + (P_z - R_x) vec j + (Q_x - P_y) vec k = vec 0
$$

Computing the first-order partial derivatives:

$$
R_y = (del R)/(del y) &= 0, & Q_z = (del Q)/(del z) &= 0

P_z = (del P)/(del z) &= -3z^2, & R_x = (del R)/(del x) &= (1 - a)z^2

Q_x = (del Q)/(del x) &= 2(a - 2)x, & P_y = (del P)/(del y) &= ax
$$

Substituting these into $"curl " vec A = vec 0$:

$$
"curl " vec A &= (0 - 0) vec i + (-3z^2 - (1 - a)z^2) vec j + (2(a - 2)x - ax) vec k

&= (a - 4)z^2 vec j + (a - 4)x vec k = 0 vec i + 0 vec j + 0 vec k
$$

Equating the $vec j$- and $vec k$-components to zero (which must hold for all $x, z$):

$$
(a - 4)z^2 = 0 &=> a = 4

(a - 4)x = 0 &=> a = 4
$$

Hence, $a = 4$ (Shown).
