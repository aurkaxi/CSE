---
type: question
source:
  - final 2022 Q9
  - final 2023 Q9
method: verify curl vec F = vec 0 on RR^3 to show vec F is conservative, then integrate grad varphi = vec F component-by-component to find the scalar potential varphi
---

# Question
Show that $vec F = (x^2 - yz) hat i + (y^2 - zx) hat j + (z^2 - xy) hat k$ is a conservative force field. Find scalar potential $varphi$ of $vec F$.

# Method
1. Write $vec F = P hat i + Q hat j + R hat k$ and check that $P, Q, R$ are defined on all of $RR^3$ with continuous first-order partial derivatives.
2. Compute $"curl " vec F = grad xx vec F = (R_y - Q_z) hat i + (P_z - R_x) hat j + (Q_x - P_y) hat k$. If $"curl " vec F = vec 0$, then $vec F$ is conservative.
3. Set $grad varphi = vec F$, i.e. $varphi_x = (del varphi)/(del x) = P$, $varphi_y = (del varphi)/(del y) = Q$, and $varphi_z = (del varphi)/(del z) = R$.
4. Integrate $varphi_x$ with respect to $x$ (adding an arbitrary function $g(y, z)$), differentiate with respect to $y$ to find $g(y, z)$ up to $h(z)$, and differentiate with respect to $z$ to find $h(z)$.

# Solution

## 1. Show that $vec F$ is Conservative

Let $vec F = P hat i + Q hat j + R hat k$, where:

$$
P &= x^2 - yz

Q &= y^2 - zx

R &= z^2 - xy
$$

The components $P, Q, R$ are polynomials, so $vec F$ is defined on all of $RR^3$ and has continuous first-order partial derivatives on $RR^3$.

Compute the partial derivatives needed for $"curl " vec F$:

$$
R_y &= (del R)/(del y) = -x

Q_z &= (del Q)/(del z) = -x

P_z &= (del P)/(del z) = -y

R_x &= (del R)/(del x) = -y

Q_x &= (del Q)/(del x) = -z

P_y &= (del P)/(del y) = -z
$$

Substitute into $"curl " vec F = grad xx vec F$:

$$
"curl " vec F &= grad xx vec F = |[hat i, hat j, hat k], [(del)/(del x), (del)/(del y), (del)/(del z)], [x^2 - yz, y^2 - zx, z^2 - xy]|

&= (R_y - Q_z) hat i + (P_z - R_x) hat j + (Q_x - P_y) hat k

&= (-x - (-x)) hat i + (-y - (-y)) hat j + (-z - (-z)) hat k

&= 0 hat i + 0 hat j + 0 hat k = vec 0
$$

Since $vec F$ is defined on all of $RR^3$ with continuous first-order partial derivatives and $"curl " vec F = vec 0$, $vec F$ is a **conservative force field**.

## 2. Find the Scalar Potential $varphi$

Since $vec F$ is conservative, there exists a scalar potential $varphi(x, y, z)$ such that $grad varphi = vec F$:

$$
varphi_x &= (del varphi)/(del x) = x^2 - yz

varphi_y &= (del varphi)/(del y) = y^2 - zx

varphi_z &= (del varphi)/(del z) = z^2 - xy
$$

Integrate $varphi_x$ with respect to $x$:

$$
varphi(x, y, z) &= int (x^2 - yz) dx

&= 1/3 x^3 - xyz + g(y, z)
$$

Differentiate with respect to $y$ and equate to $varphi_y$:

$$
varphi_y &= (del varphi)/(del y) = -xz + g_y(y, z) = y^2 - zx

g_y(y, z) &= (del g)/(del y) = y^2
$$

Integrate with respect to $y$:

$$
g(y, z) &= int y^2 dy

&= 1/3 y^3 + h(z)
$$

Substituting $g(y, z)$ back into $varphi(x, y, z)$ gives:

$$
varphi(x, y, z) &= 1/3 x^3 + 1/3 y^3 - xyz + h(z)
$$

Differentiate with respect to $z$ and equate to $varphi_z$:

$$
varphi_z &= (del varphi)/(del z) = -xy + h'(z) = z^2 - xy

h'(z) &= (dh)/(dz) = z^2
$$

Integrate with respect to $z$:

$$
h(z) &= int z^2 dz

&= 1/3 z^3 + C
$$

Therefore, the scalar potential is:

$$
varphi(x, y, z) &= 1/3(x^3 + y^3 + z^3) - xyz + C
$$

