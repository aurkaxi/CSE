---
type: question
source:
  - final 2022 Q9
  - final 2023 Q9
  - final 2024 Q10
  - ct niter Q5
method: verify curl vec F = vec 0 on RR^3 to show vec F is conservative, then integrate grad varphi = vec F component-by-component to find the scalar potential varphi
---
# Question
- [final 2022 Q9, final 2023 Q9] Find the scalar potential $varphi$ of the conservative field $vec F = (x^2 - yz) hat i + (y^2 - zx) hat j + (z^2 - xy) hat k$.
* [final 2024 Q10, ct niter Q5] Find the scalar potential of $vec F = (2xy + z^3) hat i + x^2 hat j + 3xz^2 hat k$.

# Method
1. Put $grad varphi = vec F$.
2. Integrate $varphi_x$, then use $varphi_y$ and $varphi_z$ to find the unknown parts.

# Solution

$$
varphi_x = x^2 - yz

varphi_y = y^2 - zx

varphi_z = z^2 - xy
$$

Integrate $varphi_x$ with respect to $x$:

$$
varphi = 1/3 x^3 - xyz + g(y, z)
$$

Differentiate with respect to $y$ and compare with $varphi_y$:

$$
-xz + g_y & = y^2 - zx

g_y & = y^2

g & = 1/3 y^3 + h(z)
$$

So $varphi = 1/3 x^3 + 1/3 y^3 - xyz + h(z)$. Differentiate with respect to $z$ and compare with $varphi_z$:

$$
-xy + h'(z) & = z^2 - xy

h'(z) & = z^2

h(z) & = 1/3 z^3 + C
$$

Therefore,

$$
varphi = 1/3 (x^3 + y^3 + z^3) - xyz + C
$$

Related: [[curl and divergence question show vector field is conservative]]