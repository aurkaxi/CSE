---
type: question
source:
  - final 2024 Q15
method: find the unit vector from theta = pi/3, compute f_x and f_y, and evaluate D_(vec u) f = f_x a + f_y b at (-2, 0)
---

# Question
Find the directional derivative of $f(x, y) = e^(xy)$ at $(-2, 0)$ in the direction of the unit vector that makes an angle of $pi/3$ with the positive $x$-axis.

# Method
1. Find the unit direction vector $vec u = <<a, b>> = <<cos theta, sin theta>>$ for $theta = pi/3$.
2. Compute the first-order partial derivatives $f_x = (del f)/(del x)$ and $f_y = (del f)/(del y)$.
3. Substitute into the 2-D directional derivative formula $D_(vec u) f(x, y) = f_x(x, y) a + f_y(x, y) b$ and evaluate at $(-2, 0)$.

# Solution

## 1. Unit Direction Vector
For the angle $theta = pi/3$ with the positive $x$-axis, the unit vector is:
$$vec u = <<cos(pi/3), sin(pi/3)>> = <<1/2, sqrt(3)/2>>$$
So $a = 1/2$ and $b = sqrt(3)/2$.

## 2. Partial Derivatives
For $f(x, y) = e^(xy)$:
$$f_x(x, y) = (del f)/(del x) = y e^(xy)$$
$$f_y(x, y) = (del f)/(del y) = x e^(xy)$$

## 3. Directional Derivative at $(-2, 0)$
Using $D_(vec u) f(x, y) = f_x(x, y) a + f_y(x, y) b = (del f)/(del x) a + (del f)/(del y) b$:
$$D_(vec u) f(x, y) = (1/2) y e^(xy) + (sqrt(3)/2) x e^(xy)$$

Evaluating at $(x, y) = (-2, 0)$:
$$D_(vec u) f(-2, 0) = (1/2)(0) e^0 + (sqrt(3)/2)(-2) e^0 = 0 - sqrt(3) = -sqrt(3)$$

