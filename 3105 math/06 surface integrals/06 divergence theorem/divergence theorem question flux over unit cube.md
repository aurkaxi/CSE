---
type: question
source:
  - ct niter Q8
method: apply the Divergence Theorem to convert the closed surface flux integral over the unit cube into a triple integral of div F
---

# Question
Evaluate $\iint_S \vec{F} \cdot n\, ds$ where $\vec{F} = 4xz \hat{i} - y^2 \hat{j} + yz \hat{k}$ and $S$ is the surface of the cube bounded by $x = 0, x = 1, y = 0, y = 1, z = 0, z = 1$.

# Method
1. Identify the solid region $E$ enclosed by the unit cube $S$ and write its Cartesian limits.
2. Compute $div vec F = P_x + Q_y + R_z$.
3. Apply the **Divergence Theorem**, $int int_S vec F cdot vec n ds = int int int_E div vec F dV$, and evaluate the resulting triple integral.

# Solution
The surface $S$ is the closed boundary of the unit cube $E$:

$0 <= x <= 1, \ 0 <= y <= 1, \ 0 <= z <= 1$

Let $vec F = P hat i + Q hat j + R hat k$, where $P = 4xz$, $Q = -y^2$, and $R = yz$. The first-order partial derivatives are:

$$
P_x &= (del P)/(del x) = 4z

Q_y &= (del Q)/(del y) = -2y

R_z &= (del R)/(del z) = y
$$

Thus, the divergence of $vec F$ is:

$div vec F = P_x + Q_y + R_z = 4z - 2y + y = 4z - y$

By the **Divergence Theorem**:

$$
int int_S vec F cdot vec n ds &= int int int_E div vec F dV

&= int_0^1 int_0^1 int_0^1 (4z - y) dx dy dz

&= int_0^1 int_0^1 [ (4z - y) x ]_0^1 dy dz

&= int_0^1 int_0^1 (4z - y) dy dz

&= int_0^1 [ 4zy - 1/2 y^2 ]_0^1 dz

&= int_0^1 (4z - 1/2) dz

&= [ 2z^2 - 1/2 z ]_0^1

&= 2 - 1/2

&= 3/2
$$

