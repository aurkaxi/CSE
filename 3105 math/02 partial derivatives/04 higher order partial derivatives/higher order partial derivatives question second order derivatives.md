---
type: question
source:
  - ct mec Q27
  - final 2024 Q9
method: compute first-order partial derivatives by holding the other variable constant, then differentiate each again with respect to x and y (matching mixed partials via Clairaut's Theorem)
---

# Question
- [ct mec Q27] If $f(x, y) = x cos y + y e^x$, find the second order derivatives $(del^2 f)/(del x^2), (del^2 f)/(del y del x), (del^2 f)/(del y^2), (del^2 f)/(del x del y)$.
- [final 2024 Q9] Find the second-order partial derivatives of $f(x, y) = x^2 y^3 + x^4 y$.

# Method
1. Compute the two **first-order partial derivatives** $f_x = (del f)/(del x)$ (treating $y$ as a constant) and $f_y = (del f)/(del y)$ (treating $x$ as a constant).
2. Differentiate $f_x = (del f)/(del x)$ with respect to $x$ and $y$ to get $f_(x x) = (del^2 f)/(del x^2)$ and $f_(xy) = (del^2 f)/(del y del x)$ (remembering that subscript notation differentiates from **left to right**, while fractional notation differentiates along the denominator from **right to left**).
3. Differentiate $f_y = (del f)/(del y)$ with respect to $y$ and $x$ to get $f_(yy) = (del^2 f)/(del y^2)$ and $f_(yx) = (del^2 f)/(del x del y)$.
4. Verify that the mixed partial derivatives match ($f_(xy) = (del^2 f)/(del y del x) = f_(yx) = (del^2 f)/(del x del y)$), as guaranteed by **Clairaut's Theorem** when both mixed partials are continuous.

# Solution

## 1. First-Order Partial Derivatives

Differentiate with respect to $x$, treating $y$ as a constant:
$$f_x = (del f)/(del x) = (del)/(del x)(x cos y + y e^x) = cos y + y e^x$$

Differentiate with respect to $y$, treating $x$ as a constant:
$$f_y = (del f)/(del y) = (del)/(del y)(x cos y + y e^x) = -x sin y + e^x$$

## 2. Second-Order Partial Derivatives

Differentiate $f_x = (del f)/(del x) = cos y + y e^x$ with respect to $x$ (holding $y$ constant):
$$f_(x x) = (del^2 f)/(del x^2) = (del)/(del x)((del f)/(del x)) = (del)/(del x)(cos y + y e^x) = y e^x$$

Differentiate $f_x = (del f)/(del x) = cos y + y e^x$ with respect to $y$ (holding $x$ constant):
$$f_(xy) = (del^2 f)/(del y del x) = (del)/(del y)((del f)/(del x)) = (del)/(del y)(cos y + y e^x) = -sin y + e^x$$

Differentiate $f_y = (del f)/(del y) = -x sin y + e^x$ with respect to $y$ (holding $x$ constant):
$$f_(yy) = (del^2 f)/(del y^2) = (del)/(del y)((del f)/(del y)) = (del)/(del y)(-x sin y + e^x) = -x cos y$$

Differentiate $f_y = (del f)/(del y) = -x sin y + e^x$ with respect to $x$ (holding $y$ constant):
$$f_(yx) = (del^2 f)/(del x del y) = (del)/(del x)((del f)/(del y)) = (del)/(del x)(-x sin y + e^x) = -sin y + e^x$$

## 3. Summary

- $f_(x x) = (del^2 f)/(del x^2) = y e^x$
- $f_(yy) = (del^2 f)/(del y^2) = -x cos y$
- $f_(xy) = (del^2 f)/(del y del x) = f_(yx) = (del^2 f)/(del x del y) = e^x - sin y$ (equal everywhere on $RR^2$ by **Clairaut's Theorem**, since both mixed partials are continuous)
