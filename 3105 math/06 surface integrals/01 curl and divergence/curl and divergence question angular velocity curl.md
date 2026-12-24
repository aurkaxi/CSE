---
type: question
source:
  - ct mec Q6
method: write omega and r in component form, compute v = omega xx r via cross product, then compute curl v = nabla xx v to show curl v = 2 omega
---

# Question
If $v = omega xx r$ prove $omega = 1/2 curl{v}$ where $omega$ is a constant vector.

# Method
1. Express the constant vector $vec omega = omega_1 vec i + omega_2 vec j + omega_3 vec k$ and position vector $vec r = x vec i + y vec j + z vec k$ in component form.
2. Compute $vec v = vec omega xx vec r = P vec i + Q vec j + R vec k$ using the cross product determinant.
3. Compute $"curl " vec v = nabla xx vec v = (R_y - Q_z) vec i + (P_z - R_x) vec j + (Q_x - P_y) vec k$ using the partial derivatives of $P$, $Q$, and $R$, and divide by $2$ to obtain $vec omega = 1/2 "curl " vec v$.

# Solution

Let $vec omega = omega_1 vec i + omega_2 vec j + omega_3 vec k$, where $omega_1$, $omega_2$, and $omega_3$ are constants, and let $vec r = x vec i + y vec j + z vec k$.

Computing the cross product $vec v = vec omega xx vec r$:

$$
vec v &= vec omega xx vec r

&= |(vec i, vec j, vec k), (omega_1, omega_2, omega_3), (x, y, z)|

&= (omega_2 z - omega_3 y) vec i - (omega_1 z - omega_3 x) vec j + (omega_1 y - omega_2 x) vec k

&= (omega_2 z - omega_3 y) vec i + (omega_3 x - omega_1 z) vec j + (omega_1 y - omega_2 x) vec k
$$

Thus $vec v = P vec i + Q vec j + R vec k$ with components:
- $P = omega_2 z - omega_3 y$
- $Q = omega_3 x - omega_1 z$
- $R = omega_1 y - omega_2 x$

Since $omega_1$, $omega_2$, and $omega_3$ are constants, the partial derivatives of $P$, $Q$, and $R$ are:
- $R_y = (del R)/(del y) = omega_1$ and $Q_z = (del Q)/(del z) = -omega_1$
- $P_z = (del P)/(del z) = omega_2$ and $R_x = (del R)/(del x) = -omega_2$
- $Q_x = (del Q)/(del x) = omega_3$ and $P_y = (del P)/(del y) = -omega_3$

Using the curl formula $"curl " vec v = nabla xx vec v = (R_y - Q_z) vec i + (P_z - R_x) vec j + (Q_x - P_y) vec k$:

$$
"curl " vec v &= (omega_1 - (-omega_1)) vec i + (omega_2 - (-omega_2)) vec j + (omega_3 - (-omega_3)) vec k

&= 2 omega_1 vec i + 2 omega_2 vec j + 2 omega_3 vec k

&= 2 (omega_1 vec i + omega_2 vec j + omega_3 vec k)

&= 2 vec omega
$$

Dividing both sides by $2$ gives:

$$
vec omega &= 1/2 "curl " vec v
$$

