---
type: question
source:
  - final 2022 Q21
  - final 2023 Q20
method: apply the Divergence Theorem to convert the surface flux integral into a triple integral of div F, then evaluate using cylindrical coordinates in the yz-plane
---

# Question
Evaluate $int int_S vec F cdot vec n ds$ where $vec F = 2x^2 hat i - y^2 hat j + 4xz hat k$ and $S$ is the region in the first octant bounded by $y^2 + z^2 = 9$, $x = 0$ and $x = 2$.

# Method
1. Apply the **Divergence Theorem** to convert the outward flux integral $int int_S vec F cdot vec n ds$ into the triple integral $int int int_E div vec F dV$ over the solid region $E$ enclosed by $S$.
2. Compute $div vec F = P_x + Q_y + R_z$.
3. Describe $E$ in cylindrical-style coordinates in the $yz$-plane ($y = r cos theta$, $z = r sin theta$) with $0 <= x <= 2$, $0 <= r <= 3$, and $0 <= theta <= pi/2$.
4. Evaluate the resulting iterated triple integral.

# Solution
By the **Divergence Theorem**, since $S$ is the closed boundary surface of the solid region $E$ in the first octant:

$int int_S vec F cdot vec n ds = int int int_E div vec F dV$

Let $vec F = P hat i + Q hat j + R hat k$, where $P = 2x^2$, $Q = -y^2$, and $R = 4xz$. Compute the divergence of $vec F$:

$$
P_x &= (del P)/(del x) = (del)/(del x)(2x^2) = 4x

Q_y &= (del Q)/(del y) = (del)/(del y)(-y^2) = -2y

R_z &= (del R)/(del z) = (del)/(del z)(4xz) = 4x
$$

Thus:

$$
div vec F &= P_x + Q_y + R_z

&= 4x - 2y + 4x

&= 8x - 2y
$$

The region $E$ lies in the first octant ($x >= 0$, $y >= 0$, $z >= 0$) and is bounded by $y^2 + z^2 = 9$, $x = 0$, and $x = 2$. Using polar coordinates in the $yz$-plane, let $y = r cos theta$ and $z = r sin theta$, with $dV = r dx dr d theta$. The limits of $E$ are:

$$
0 &<= x <= 2

0 &<= r <= 3

0 &<= theta <= pi/2
$$

Substituting into the triple integral gives:

$$
int int_S vec F cdot vec n ds &= int int int_E (8x - 2y) dV

&= int_0^(pi/2) int_0^3 int_0^2 (8x - 2r cos theta) r dx dr d theta
$$

Evaluate the inner integral with respect to $x$:

$$
int_0^2 (8x - 2r cos theta) dx &= [4x^2 - 2xr cos theta]_0^2

&= 16 - 4r cos theta
$$

Substitute back and evaluate the middle integral with respect to $r$:

$$
int_0^3 (16 - 4r cos theta) r dr &= int_0^3 (16r - 4r^2 cos theta) dr

&= [8r^2 - (4/3)r^3 cos theta]_0^3

&= 72 - 36 cos theta
$$

Finally, evaluate the outer integral with respect to $theta$:

$$
int_0^(pi/2) (72 - 36 cos theta) d theta &= [72 theta - 36 sin theta]_0^(pi/2)

&= (72(pi/2) - 36 sin(pi/2)) - (0 - 0)

&= 36 pi - 36
$$

Therefore, $int int_S vec F cdot vec n ds = 36 pi - 36$.

