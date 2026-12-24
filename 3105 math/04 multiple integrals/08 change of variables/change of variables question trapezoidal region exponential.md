---
type: question
source:
  - final 2022 Q13
  - final 2023 Q14
method: substitute u = x + y and v = x - y, compute the Jacobian |(del(x, y))/(del(u, v))| = 1/2, transform the trapezoidal region R into 1 <= v <= 2 and -v <= u <= v, then evaluate the iterated integral
---

# Question
Evaluate the integral $iint_R e^((x+y)/(x-y)) dA$, where $R$ is the trapezoidal region with vertices $(1, 0)$, $(2, 0)$, $(0, -2)$, and $(0, -1)$.

# Method
1. Choose the transformation $u = x + y$ and $v = x - y$, and solve for $x$ and $y$ in terms of $u$ and $v$.
2. Compute the Jacobian $(del(x, y))/(del(u, v)) = (del x)/(del u) (del y)/(del v) - (del x)/(del v) (del y)/(del u)$.
3. Find the boundary equations of $R$ from its vertices and transform them into the region $S$ in the $uv$-plane.
4. Apply the change of variables formula $iint_R f(x, y) dA = iint_S f(g(u, v), h(u, v)) |(del(x, y))/(del(u, v))| dA$ and evaluate the resulting iterated integral.

# Solution

## 1. Transformation

Let $u = x + y$ and $v = x - y$. Adding and subtracting these equations gives $x$ and $y$ in terms of $u$ and $v$:

$$
x &= 1/2 (u + v)

y &= 1/2 (u - v)
$$

## 2. Jacobian

Compute the partial derivatives of $x$ and $y$ with respect to $u$ and $v$:

$$
x_u &= (del x)/(del u) = 1/2

x_v &= (del x)/(del v) = 1/2

y_u &= (del y)/(del u) = 1/2

y_v &= (del y)/(del v) = -1/2
$$

Compute the Jacobian:

$$
(del(x, y))/(del(u, v)) &= (del x)/(del u) (del y)/(del v) - (del x)/(del v) (del y)/(del u)

&= (1/2)(-1/2) - (1/2)(1/2)

&= -1/4 - 1/4

&= -1/2
$$

Thus, $|(del(x, y))/(del(u, v))| = |-1/2| = 1/2$.

## 3. Transformed Region $S$

The four boundary segments of the trapezoid $R$ transform as follows:

- From $(1, 0)$ to $(0, -1)$: $x - y = 1 => v = 1$
- From $(2, 0)$ to $(0, -2)$: $x - y = 2 => v = 2$
- From $(1, 0)$ to $(2, 0)$: $y = 0 => 1/2 (u - v) = 0 => u = v$
- From $(0, -2)$ to $(0, -1)$: $x = 0 => 1/2 (u + v) = 0 => u = -v$

Therefore, the transformed region $S$ in the $uv$-plane is:

$$
S = {(u, v) | 1 <= v <= 2, -v <= u <= v}
$$

## 4. Evaluate the Integral

Using the change of variables formula:

$$
iint_R e^((x+y)/(x-y)) dA &= iint_S e^(u/v) |(del(x, y))/(del(u, v))| dA

&= int_1^2 int_(-v)^v e^(u/v) (1/2) du dv
$$

Evaluate the inner integral with respect to $u$ (holding $v$ constant):

$$
int_(-v)^v 1/2 e^(u/v) du &= 1/2 [ v e^(u/v) ]_(u=-v)^(u=v)

&= 1/2 v (e^1 - e^(-1))

&= 1/2 (e - 1/e) v
$$

Evaluate the outer integral with respect to $v$:

$$
int_1^2 1/2 (e - 1/e) v dv &= 1/2 (e - 1/e) [ v^2 / 2 ]_1^2

&= 1/2 (e - 1/e) (4/2 - 1/2)

&= 1/2 (e - 1/e) (3/2)

&= 3/4 (e - 1/e)
$$

