---
type: question
source:
  - ct mec Q25
method: set up the volume as a double integral over the rectangle R = [0, 1] x [0, 2] and evaluate as an iterated integral using Fubini's Theorem
---

# Question
Find the volume of the region bounded above by the elliptical paraboloid $z = 10 + x^2 + 3y^2$ and below by the rectangle $R: 0 <= x <= 1, 0 <= y <= 2$.

# Method
1. Since $f(x, y) = 10 + x^2 + 3y^2 >= 0$ on $R = [0, 1] xx [0, 2]$, express the volume as $V = iint_R f(x, y) dA$.
2. Convert the double integral to an iterated integral using **Fubini's Theorem** with matching limits and differentials.
3. Evaluate the inner integral with respect to $y$ (holding $x$ constant), then evaluate the outer integral with respect to $x$.

# Solution

## 1. Set Up the Iterated Integral
The volume under $z = 10 + x^2 + 3y^2$ and above $R = [0, 1] xx [0, 2]$ is:

$$
V &= iint_R (10 + x^2 + 3y^2) dA

&= int_0^1 int_0^2 (10 + x^2 + 3y^2) dy dx
$$

## 2. Evaluate the Inner Integral
Holding $x$ constant and integrating with respect to $y$:

$$
int_0^2 (10 + x^2 + 3y^2) dy &= (10y + x^2 y + y^3)|_0^2

&= (10(2) + x^2(2) + 2^3) - 0

&= 2x^2 + 28
$$

## 3. Evaluate the Outer Integral
Substituting the inner result back into the outer integral and integrating with respect to $x$:

$$
V &= int_0^1 (2x^2 + 28) dx

&= (2/3 x^3 + 28x)|_0^1

&= (2/3(1)^3 + 28(1)) - 0

&= 2/3 + 28

&= 86/3
$$

The volume of the region is $86/3$.

