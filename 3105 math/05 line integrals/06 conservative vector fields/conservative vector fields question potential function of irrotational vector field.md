---
type: question
source:
  - final 2024 Q5
method: set curl V = 0 to solve for a, b, and c, note that V is defined on all of R^3 with continuous first-order partials so it is conservative, and integrate component-by-component to find the scalar potential f such that V = grad f
---
# Question
Show that $vec V = (x + 2y + 4z) hat i + (2x - 3y - z) hat j + (4x - y + 2z) hat k$ can be expressed as the gradient of a scalar function, and find that function.

> Follows from [[curl and divergence question irrotational parameters a b c]], where $a = 4$, $b = 2$, $c = -1$.

# Method
1. Use $"curl " vec V = vec 0$ to conclude that $vec V = grad f$.
2. Integrate $f_x$, then use $f_y$ and $f_z$ to find the unknown parts.

# Solution
Since $vec V$ is defined on all of $RR^3$, has continuous first order partial derivatives and $"curl " vec V = vec 0$, it is conservative. So $vec V = grad f$ for some function $f$, that is,

$$
f_x = x + 2y + 4z

f_y = 2x - 3y - z

f_z = 4x - y + 2z
$$

**Step 1.** Integrate $f_x$ with respect to $x$. The constant of integration is a function of $y$ and $z$:

$$
f = 1/2 x^2 + 2xy + 4xz + g(y, z)
$$

**Step 2.** Differentiate this with respect to $y$. It must equal the given $f_y$:

$$
2x + g_y & = 2x - 3y - z

g_y & = -3y - z
$$

Integrate with respect to $y$. The constant is now a function of $z$:

$$
g = -3/2 y^2 - yz + h(z)

f = 1/2 x^2 + 2xy + 4xz - 3/2 y^2 - yz + h(z)
$$

**Step 3.** Differentiate with respect to $z$. It must equal the given $f_z$:

$$
4x - y + h'(z) & = 4x - y + 2z

h'(z) & = 2z

h(z) & = z^2 + C
$$

Therefore,

$$
f = 1/2 x^2 - 3/2 y^2 + z^2 + 2xy + 4xz - yz + C
$$