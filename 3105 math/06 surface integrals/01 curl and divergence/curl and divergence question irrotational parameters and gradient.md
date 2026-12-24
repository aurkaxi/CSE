---
type: question
source:
  - final 2024 Q5
method: set curl V = 0 to solve for a, b, and c, note that V is defined on all of R^3 with continuous first-order partials so it is conservative, and integrate component-by-component to find the scalar potential f such that V = grad f
---

# Question
Determine the constants $a, b, c$ so that $V = (x + 2y + az) hat i + (bx - 3y - z) hat j + (4x + cy + 2z) hat k$ is irrotational and establish that $V$ can be expressed as the gradient of a scalar function.

# Method
1. Identify the components $P$, $Q$, and $R$ of $vec V = P hat i + Q hat j + R hat k$ and compute $curl vec V = grad xx vec V$.
2. Set $curl vec V = vec 0$ and solve for $a$, $b$, and $c$.
3. Since $vec V$ is defined on all of $RR^3$ with continuous first-order partial derivatives and $curl vec V = vec 0$, conclude that $vec V$ is conservative, so a scalar potential $f(x, y, z)$ exists with $vec V = grad f$.
4. Integrate $f_x = (del f)/(del x) = P$, $f_y = (del f)/(del y) = Q$, and $f_z = (del f)/(del z) = R$ step-by-step to explicitly construct $f(x, y, z)$.

# Solution
Let $vec V = P hat i + Q hat j + R hat k$, where:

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

The curl of $vec V$ is:

$$
curl vec V &= grad xx vec V

&= |( hat i, hat j, hat k ), ( del/(del x), del/(del y), del/(del z) ), ( P, Q, R )|

&= (R_y - Q_z) hat i + (P_z - R_x) hat j + (Q_x - P_y) hat k

&= (c + 1) hat i + (a - 4) hat j + (b - 2) hat k
$$

Since $vec V$ is irrotational, $curl vec V = vec 0$, so:

$$
a - 4 &= 0 => a = 4

b - 2 &= 0 => b = 2

c + 1 &= 0 => c = -1
$$

Substituting $a = 4$, $b = 2$, and $c = -1$ gives:

$vec V = (x + 2y + 4z) hat i + (2x - 3y - z) hat j + (4x - y + 2z) hat k$

Since $vec V$ is defined on all of $RR^3$, its components have continuous first-order partial derivatives, and $curl vec V = vec 0$, $vec V$ is a conservative vector field, meaning there exists a scalar function $f(x, y, z)$ such that $vec V = grad f$ [18].

To find $f(x, y, z)$ explicitly, set $grad f = vec V$:

$$
f_x &= (del f)/(del x) = x + 2y + 4z

f_y &= (del f)/(del y) = 2x - 3y - z

f_z &= (del f)/(del z) = 4x - y + 2z
$$

Integrate $f_x$ with respect to $x$:

$f(x, y, z) = int (x + 2y + 4z) dx = 1/2 x^2 + 2xy + 4xz + g(y, z)$

Differentiate with respect to $y$ and equate to $f_y$:

$$
f_y = (del f)/(del y) &= 2x + g_y(y, z) = 2x - 3y - z

g_y = (del g)/(del y) &= -3y - z
$$

Integrate $g_y$ with respect to $y$:

$g(y, z) = int (-3y - z) dy = -3/2 y^2 - yz + h(z)$

Substituting $g(y, z)$ back into $f(x, y, z)$:

$f(x, y, z) = 1/2 x^2 + 2xy + 4xz - 3/2 y^2 - yz + h(z)$

Differentiate with respect to $z$ and equate to $f_z$:

$$
f_z = (del f)/(del z) &= 4x - y + h'(z) = 4x - y + 2z

h'(z) &= 2z => h(z) = z^2 + C
$$

Thus, the scalar potential function is:

$f(x, y, z) = 1/2 x^2 - 3/2 y^2 + z^2 + 2xy + 4xz - yz + C$

Since $grad f = vec V$, $vec V$ is established to be the gradient of the scalar function $f(x, y, z)$.
