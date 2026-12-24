---
type: question
source:
  - final 2024 Q16
method: apply Case 2 of the multivariable chain rule to w = e^(xy) with x(u, v) and y(u, v), then substitute back in terms of u and v (noting the exam typo asking for del z instead of del w)
---

# Question
Given that $w = e^(xy)$, $x = 3u + v$, $y = 3u - v$, $z = u^2 v$, find $(del z)/(del u)$ and $(del z)/(del v)$ using the chain rule (note: the printed exam asks for $del z$ with $w = e^(xy)$ and $z = u^2 v$, likely a typo on the sheet for $w$).

# Method
1. **Address the exam typo:** Note that $z = u^2 v$ does not depend on $x$, $y$, or $w$, so differentiating $z$ directly requires no chain rule. The chain rule applies to $w = e^(xy)$ with $x = 3u + v$ and $y = 3u - v$ (i.e., finding $w_u = (del w)/(del u)$ and $w_v = (del w)/(del v)$).
2. **Apply Case 2 of the multivariable chain rule:** Since $w$ is a function of $x$ and $y$, and each of $x$ and $y$ is a function of $u$ and $v$:
   $$w_u = (del w)/(del u) = (del w)/(del x)(del x)/(del u) + (del w)/(del y)(del y)/(del u)$$
   $$w_v = (del w)/(del v) = (del w)/(del x)(del x)/(del v) + (del w)/(del y)(del y)/(del v)$$
3. Compute the partial derivatives $w_x = (del w)/(del x)$, $w_y = (del w)/(del y)$, $x_u = (del x)/(del u)$, $x_v = (del x)/(del v)$, $y_u = (del y)/(del u)$, and $y_v = (del y)/(del v)$.
4. Substitute everything into the chain rule formulas and express the final answers in terms of $u$ and $v$.

# Solution

## 1. Partial Derivatives of $w$, $x$, and $y$

For $w = e^(xy)$:
$$w_x = (del w)/(del x) = y e^(xy)$$
$$w_y = (del w)/(del y) = x e^(xy)$$

For $x = 3u + v$ and $y = 3u - v$:
$$x_u = (del x)/(del u) = 3, quad x_v = (del x)/(del v) = 1$$
$$y_u = (del y)/(del u) = 3, quad y_v = (del y)/(del v) = -1$$

## 2. Compute $w_u = (del w)/(del u)$

Using Case 2 of the chain rule:
$$w_u = (del w)/(del u) = (del w)/(del x)(del x)/(del u) + (del w)/(del y)(del y)/(del u)$$
$$w_u = (del w)/(del u) = (y e^(xy))(3) + (x e^(xy))(3) = 3(x + y)e^(xy)$$

Substitute $x = 3u + v$ and $y = 3u - v$:
- $x + y = (3u + v) + (3u - v) = 6u$
- $xy = (3u + v)(3u - v) = 9u^2 - v^2$

Therefore:
$$w_u = (del w)/(del u) = 3(6u)e^(9u^2 - v^2) = 18u e^(9u^2 - v^2)$$

## 3. Compute $w_v = (del w)/(del v)$

Using Case 2 of the chain rule:
$$w_v = (del w)/(del v) = (del w)/(del x)(del x)/(del v) + (del w)/(del y)(del y)/(del v)$$
$$w_v = (del w)/(del v) = (y e^(xy))(1) + (x e^(xy))(-1) = (y - x)e^(xy)$$

Substitute $x = 3u + v$ and $y = 3u - v$:
- $y - x = (3u - v) - (3u + v) = -2v$
- $xy = 9u^2 - v^2$

Therefore:
$$w_v = (del w)/(del v) = -2v e^(9u^2 - v^2)$$

## 4. Note on the Literal $z = u^2 v$
If evaluated literally for $z = u^2 v$ (without the chain rule):
$$z_u = (del z)/(del u) = 2uv, quad z_v = (del z)/(del v) = u^2$$
