---
type: question
source:
  - final 2023 Q1
method: compute curl F = grad xx F in Cartesian components, set each component equal to zero using the irrotational condition, and solve for a, b, and c
---

# Question
If the vector $F = (x + 2y + az)i + (bx - 3y - z)j + (4x + cy + 2z)k$ is irrotational, find $a, b, c$.

# Method
1. Identify the components $P$, $Q$, and $R$ of $vec F = P hat i + Q hat j + R hat k$.
2. Compute $curl vec F = grad xx vec F$ using the partial derivative formula.
3. Since $vec F$ is irrotational, set $curl vec F = vec 0$ and equate each component to zero to solve for $a$, $b$, and $c$.

# Solution
Let $vec F = P hat i + Q hat j + R hat k$, where:

$$
P &= x + 2y + az

Q &= bx - 3y - z

R &= 4x + cy + 2z
$$

Compute the required first-order partial derivatives:

$$
R_y &= (del R)/(del y) = c, & Q_z &= (del Q)/(del z) = -1

P_z &= (del P)/(del z) = a, & R_x &= (del R)/(del x) = 4

Q_x &= (del Q)/(del x) = b, & P_y &= (del P)/(del y) = 2
$$

The curl of $vec F$ is:

$$
curl vec F &= grad xx vec F

&= |( hat i, hat j, hat k ), ( del/(del x), del/(del y), del/(del z) ), ( P, Q, R )|

&= (R_y - Q_z) hat i + (P_z - R_x) hat j + (Q_x - P_y) hat k

&= (c - (-1)) hat i + (a - 4) hat j + (b - 2) hat k

&= (c + 1) hat i + (a - 4) hat j + (b - 2) hat k
$$

Since $vec F$ is irrotational, $curl vec F = vec 0$:

$(c + 1) hat i + (a - 4) hat j + (b - 2) hat k = 0 hat i + 0 hat j + 0 hat k$

Equating the components to zero gives:

$$
a - 4 &= 0 => a = 4

b - 2 &= 0 => b = 2

c + 1 &= 0 => c = -1
$$

Therefore, $a = 4$, $b = 2$, and $c = -1$.
