---
type: question
source:
  - ct niter Q5
  - final 2024 Q10
method: show curl F = 0 to prove F is conservative on RR^3, integrate F = grad f to find the scalar potential f(x, y, z), then compute work W = f(B) - f(A) by the Fundamental Theorem for Line Integrals
---

# Question
Show that $vec F = (2xy + z^3) hat i + x^2 hat j + 3xz^2 hat k$ is a conservative force field. Find its scalar potential and also the work done in moving a particle from $(1, -2, 1)$ to $(3, 1, 4)$.

# Method
1. Write $vec F = P hat i + Q hat j + R hat k$. Since $P, Q, R$ are defined on all of $RR^3$ with continuous first-order partial derivatives, show $vec F$ is conservative by verifying $"curl " vec F = grad xx vec F = vec 0$.
2. Find the scalar potential $f(x, y, z)$ satisfying $vec F = grad f$ by integrating $f_x = (del f)/(del x) = P$ with respect to $x$, then matching $f_y = (del f)/(del y) = Q$ and $f_z = (del f)/(del z) = R$.
3. Compute the work done from $A(1, -2, 1)$ to $B(3, 1, 4)$ using the **Fundamental Theorem for Line Integrals**: $W = int_C vec F cdot d vec r = f(3, 1, 4) - f(1, -2, 1)$.

# Solution

## 1. Show That $vec F$ Is Conservative

Let $vec F = P hat i + Q hat j + R hat k$, where $P = 2xy + z^3$, $Q = x^2$, and $R = 3xz^2$. These components are defined on all of $RR^3$ and have continuous first-order partial derivatives.

Compute $"curl " vec F = grad xx vec F$:

$$
"curl " vec F &= |(hat i, hat j, hat k), ((del)/(del x), (del)/(del y), (del)/(del z)), (2xy + z^3, x^2, 3xz^2)|

&= ((del R)/(del y) - (del Q)/(del z)) hat i + ((del P)/(del z) - (del R)/(del x)) hat j + ((del Q)/(del x) - (del P)/(del y)) hat k

&= (0 - 0) hat i + (3z^2 - 3z^2) hat j + (2x - 2x) hat k

&= vec 0
$$

Since $"curl " vec F = vec 0$ on all of $RR^3$, $vec F$ is a **conservative force field**.

## 2. Scalar Potential $f(x, y, z)$

Since $vec F = grad f$, we have:

$$
f_x &= (del f)/(del x) = 2xy + z^3

f_y &= (del f)/(del y) = x^2

f_z &= (del f)/(del z) = 3xz^2
$$

Integrate $f_x$ with respect to $x$ (holding $y$ and $z$ constant):

$$
f(x, y, z) &= int (2xy + z^3) dx

&= x^2 y + xz^3 + g(y, z)
$$

Differentiate with respect to $y$ and equate to $f_y$:

$$
f_y = (del f)/(del y) &= x^2 + g_y(y, z) = x^2

g_y(y, z) &= (del g)/(del y) = 0 => g(y, z) = h(z)
$$

Thus, $f(x, y, z) = x^2 y + xz^3 + h(z)$. Differentiate with respect to $z$ and equate to $f_z$:

$$
f_z = (del f)/(del z) &= 3xz^2 + h'(z) = 3xz^2

h'(z) &= (dh)/(dz) = 0 => h(z) = C
$$

Therefore, the scalar potential is:

$$
f(x, y, z) = x^2 y + xz^3 + C
$$

## 3. Work Done from $(1, -2, 1)$ to $(3, 1, 4)$

By the Fundamental Theorem for Line Integrals:

$$
W &= int_C vec F cdot d vec r = int_C grad f cdot d vec r = f(3, 1, 4) - f(1, -2, 1)

f(3, 1, 4) &= (3)^2(1) + (3)(4)^3 + C = 9 + 192 + C = 201 + C

f(1, -2, 1) &= (1)^2(-2) + (1)(1)^3 + C = -2 + 1 + C = -1 + C

W &= (201 + C) - (-1 + C) = 202
$$

- **Scalar potential:** $f(x, y, z) = x^2 y + xz^3 + C$
- **Work done:** $202$
