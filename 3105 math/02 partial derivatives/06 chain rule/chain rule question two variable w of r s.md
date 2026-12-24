---
type: question
source:
  - ct mec Q26
method: apply Case 2 of the multivariable chain rule (two independent variables r and s) and substitute x = r - s and y = r + s to express the partial derivatives in terms of r and s
---

# Question
Express $(del w)/(del r)$ and $(del w)/(del s)$ in terms of $r$ and $s$ if $w = x^2 + y^2$, $x = r - s$, $y = r + s$.

# Method
1. Since $w$ is a function of $x$ and $y$, and both $x$ and $y$ are functions of $r$ and $s$, apply **Case 2** of the multivariable chain rule:
   $$w_r = (del w)/(del r) = (del w)/(del x) (del x)/(del r) + (del w)/(del y) (del y)/(del r)$$
   $$w_s = (del w)/(del s) = (del w)/(del x) (del x)/(del s) + (del w)/(del y) (del y)/(del s)$$
2. Compute the first-order partial derivatives of $w$ with respect to $x, y$, and of $x, y$ with respect to $r, s$.
3. Substitute these partials into the chain rule formulas, then replace $x = r - s$ and $y = r + s$ to express both answers purely in terms of $r$ and $s$.

# Solution

## 1. First-Order Partial Derivatives

Differentiate $w = x^2 + y^2$ with respect to $x$ and $y$:
$$w_x = (del w)/(del x) = 2x, \qquad w_y = (del w)/(del y) = 2y$$

Differentiate $x = r - s$ and $y = r + s$ with respect to $r$ and $s$:
$$x_r = (del x)/(del r) = 1, \qquad x_s = (del x)/(del s) = -1$$
$$y_r = (del y)/(del r) = 1, \qquad y_s = (del y)/(del s) = 1$$

## 2. Compute $w_r = (del w)/(del r)$

By Case 2 of the chain rule:
$$w_r = (del w)/(del r) = (del w)/(del x) (del x)/(del r) + (del w)/(del y) (del y)/(del r) = (2x)(1) + (2y)(1) = 2x + 2y$$

Substitute $x = r - s$ and $y = r + s$:
$$w_r = (del w)/(del r) = 2(r - s) + 2(r + s) = 2r - 2s + 2r + 2s = 4r$$

## 3. Compute $w_s = (del w)/(del s)$

By Case 2 of the chain rule:
$$w_s = (del w)/(del s) = (del w)/(del x) (del x)/(del s) + (del w)/(del y) (del y)/(del s) = (2x)(-1) + (2y)(1) = -2x + 2y$$

Substitute $x = r - s$ and $y = r + s$:
$$w_s = (del w)/(del s) = -2(r - s) + 2(r + s) = -2r + 2s + 2r + 2s = 4s$$

## 4. Summary

- $w_r = (del w)/(del r) = 4r$
- $w_s = (del w)/(del s) = 4s$

