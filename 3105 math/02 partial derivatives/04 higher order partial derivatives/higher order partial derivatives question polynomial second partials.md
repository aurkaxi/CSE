---
type: question
source:
  - final 2022 Q10
  - final 2023 Q10
method: compute first-order partial derivatives f_x and f_y by holding the other variable constant, then differentiate each again with respect to x and y (checking f_xy = f_yx via Clairaut's Theorem)
---

# Question
Find the second partial derivatives of $f(x, y) = x^3 + x^2 y^3 - 2y^2$.

# Method
1. Compute the two **first-order partial derivatives** $f_x$ (treating $y$ as a constant) and $f_y$ (treating $x$ as a constant).
2. Differentiate $f_x$ with respect to $x$ and $y$ to get $f_(x x)$ and $f_(xy)$, and differentiate $f_y$ with respect to $x$ and $y$ to get $f_(yx)$ and $f_(yy)$.
3. Check that the mixed partial derivatives match ($f_(xy) = f_(yx)$), as guaranteed by **Clairaut's Theorem** for continuous mixed partials.

# Solution

## 1. First-Order Partial Derivatives

Differentiate with respect to $x$, treating $y$ as a constant:
$$f_x(x, y) = (del)/(del x) (x^3 + x^2 y^3 - 2y^2) = 3x^2 + 2x y^3$$

Differentiate with respect to $y$, treating $x$ as a constant:
$$f_y(x, y) = (del)/(del y) (x^3 + x^2 y^3 - 2y^2) = 3x^2 y^2 - 4y$$

## 2. Second-Order Partial Derivatives

Differentiate $f_x = 3x^2 + 2x y^3$ with respect to $x$ (holding $y$ constant):
$$f_(x x) = (f_x)_x = (del)/(del x) ((del f)/(del x)) = (del^2 f)/(del x^2) = 6x + 2y^3$$

Differentiate $f_x = 3x^2 + 2x y^3$ with respect to $y$ (holding $x$ constant):
$$f_(xy) = (f_x)_y = (del)/(del y) ((del f)/(del x)) = (del^2 f)/(del y del x) = 6x y^2$$

Differentiate $f_y = 3x^2 y^2 - 4y$ with respect to $x$ (holding $y$ constant):
$$f_(yx) = (f_y)_x = (del)/(del x) ((del f)/(del y)) = (del^2 f)/(del x del y) = 6x y^2$$

Differentiate $f_y = 3x^2 y^2 - 4y$ with respect to $y$ (holding $x$ constant):
$$f_(yy) = (f_y)_y = (del)/(del y) ((del f)/(del y)) = (del^2 f)/(del y^2) = 6x^2 y - 4$$

## 3. Summary

- $f_(x x) = 6x + 2y^3$
- $f_(xy) = f_(yx) = 6x y^2$ (equal everywhere on $RR^2$ by **Clairaut's Theorem**, since both mixed partials are polynomials and thus continuous)
- $f_(yy) = 6x^2 y - 4$

