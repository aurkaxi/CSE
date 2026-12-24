---
type: question
source:
  - final 2024 Q18
method: find interior critical points inside R using f_x = 0 and f_y = 0, reduce f to a single-variable function on each of the three boundary edges to find boundary critical points and endpoints, then compare all function values
---

# Question
Find the absolute maximum and minimum values of $f(x, y) = 3xy - 6x - 3y + 7$ on the closed triangular region $R$ with vertices $(0, 0)$, $(3, 0)$, and $(0, 5)$.

# Method
1. Find all critical points of $f$ in the interior of $R$ by solving $f_x = (del f)/(del x) = 0$ and $f_y = (del f)/(del y) = 0$, and verify whether each critical point lies inside $R$.
2. Parameterize each of the three boundary edges of $R$ and find the extrema of $f$ along each edge (critical points of the resulting single-variable function plus the vertices).
3. Compare all function values from Steps 1 and 2; the largest is the absolute maximum and the smallest is the absolute minimum.

# Solution

The triangular region $R$ with vertices $(0, 0)$, $(3, 0)$, and $(0, 5)$ is closed and bounded, defined by $x >= 0$, $y >= 0$, and $y <= 5 - (5)/(3)x$.

## 1. Interior Critical Points

Compute the first-order partial derivatives:

$$
f_x &= (del f)/(del x) = 3y - 6

f_y &= (del f)/(del y) = 3x - 3
$$

Set $f_x = 0$ and $f_y = 0$:

$$
3y - 6 &= 0 => y = 2

3x - 3 &= 0 => x = 1
$$

Check that $(1, 2)$ lies in $R$: $x = 1 >= 0$, $y = 2 >= 0$, and $2 <= 5 - (5)/(3)(1) = (10)/(3)$. Thus $(1, 2)$ is inside $R$, with:

$$
f(1, 2) &= 3(1)(2) - 6(1) - 3(2) + 7

&= 6 - 6 - 6 + 7 = 1
$$

## 2. Boundary Extrema

- **Edge 1 (from $(0, 0)$ to $(3, 0)$):** $y = 0$ with $0 <= x <= 3$.

$$
g_1(x) &= f(x, 0) = -6x + 7

g_1'(x) &= (dg_1)/(dx) = -6 != 0
$$

There are no critical points on the open edge. Evaluate at the endpoints:

$$
f(0, 0) &= -6(0) + 7 = 7

f(3, 0) &= -6(3) + 7 = -11
$$

- **Edge 2 (from $(0, 0)$ to $(0, 5)$):** $x = 0$ with $0 <= y <= 5$.

$$
g_2(y) &= f(0, y) = -3y + 7

g_2'(y) &= (dg_2)/(dy) = -3 != 0
$$

There are no critical points on the open edge. Evaluate at the new endpoint:

$$
f(0, 5) &= -3(5) + 7 = -8
$$

- **Edge 3 (from $(3, 0)$ to $(0, 5)$):** the line through $(3, 0)$ and $(0, 5)$ is $y = 5 - (5)/(3)x$ with $0 <= x <= 3$.

$$
g_3(x) &= f(x, 5 - (5)/(3)x)

&= 3x(5 - (5)/(3)x) - 6x - 3(5 - (5)/(3)x) + 7

&= 15x - 5x^2 - 6x - 15 + 5x + 7

&= -5x^2 + 14x - 8
$$

Differentiate to find critical points on this edge:

$$
g_3'(x) &= (dg_3)/(dx) = -10x + 14 = 0 => x = (7)/(5)
$$

Since $0 <= (7)/(5) <= 3$, this point is on Edge 3. Its $y$-coordinate is $y = 5 - (5)/(3)((7)/(5)) = (8)/(3)$, and its function value is:

$$
f((7)/(5), (8)/(3)) &= -5((7)/(5))^2 + 14((7)/(5)) - 8

&= -(49)/(5) + (98)/(5) - (40)/(5)

&= (9)/(5)
$$

(The endpoints $(3, 0)$ and $(0, 5)$ were already evaluated.)

## 3. Comparison of Values

- $f(1, 2) = 1$
- $f(0, 0) = 7$
- $f(3, 0) = -11$
- $f(0, 5) = -8$
- $f((7)/(5), (8)/(3)) = (9)/(5)$

Therefore:
- **Absolute maximum:** $7$ at $(0, 0)$
- **Absolute minimum:** $-11$ at $(3, 0)$
