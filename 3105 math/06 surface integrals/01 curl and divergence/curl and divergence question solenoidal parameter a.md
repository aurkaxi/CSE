---
type: question
source:
  - ct mec Q14
  - final 2024 Q8
method: compute div V = P_x + Q_y + R_z, set div V = 0 using the solenoidal condition, and solve for a
---

# Question
Determine the constant $a$ so that the vector $V = (x + 3y) hat i + (y - 2z) hat j + (x + az) hat k$ is solenoidal.

# Method
1. Identify the components $P$, $Q$, and $R$ of $vec V = P hat i + Q hat j + R hat k$.
2. Compute $div vec V = grad cdot vec V = (del P)/(del x) + (del Q)/(del y) + (del R)/(del z)$.
3. Since $vec V$ is solenoidal, set $div vec V = 0$ and solve for $a$.

# Solution
Let $vec V = P hat i + Q hat j + R hat k$, where:

$$
P &= x + 3y

Q &= y - 2z

R &= x + az
$$

Compute the first-order partial derivatives:

$$
P_x &= (del P)/(del x) = 1

Q_y &= (del Q)/(del y) = 1

R_z &= (del R)/(del z) = a
$$

The divergence of $vec V$ is:

$$
div vec V &= grad cdot vec V

&= P_x + Q_y + R_z

&= (del P)/(del x) + (del Q)/(del y) + (del R)/(del z)

&= 1 + 1 + a

&= 2 + a
$$

Since $vec V$ is solenoidal, $div vec V = 0$:

$$
2 + a &= 0

a &= -2
$$

Therefore, $a = -2$.
