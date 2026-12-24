---
type: question
source:
  - ct mec Q7
  - ct niter Q7
  - final 2023 Q17
  - final 2024 Q13
method: find the intersection points of the bounding curves, evaluate the counterclockwise line integral along C = C_1 + C_2, evaluate the double integral of (Q_x - P_y) over D, and show both sides are equal
---

# Question
- [ct mec Q7, final 2024 Q13] Verify Green's Theorem in the plane for $oint_C (xy + y^2) dx + x^2 dy$ where $C$ is the closed curve of the region bounded by $y = x$ and $y = x^2$.
- [ct niter Q7] Verify Green's theorem in the plane for $oint_C (xy + x^2) dx + xy^2 dy$ where $C$ is the closed curve of the region bounded by $y = x$ and $y^2 = x$.
- [final 2023 Q17] Verify Green's theorem for $oint_C ((2xy - x^2) dx + (x + y^2) dy)$ which is bounded by $y = x^2$ and $x = y^2$.

# Method
1. State Green's Theorem: $oint_C P dx + Q dy = iint_D ((del Q)/(del x) - (del P)/(del y)) dA$, and identify $P(x, y)$ and $Q(x, y)$.
2. Find the intersection points of the bounding curves to determine the region $D$ and split the positively oriented (counterclockwise) boundary $C$ into $C_1$ (lower curve) and $C_2$ (upper curve).
3. Evaluate the line integral $oint_C P dx + Q dy = int_(C_1) P dx + Q dy + int_(C_2) P dx + Q dy$ directly.
4. Compute $Q_x = (del Q)/(del x)$ and $P_y = (del P)/(del y)$, then evaluate the double integral $iint_D ((del Q)/(del x) - (del P)/(del y)) dA$.
5. Conclude that both sides are equal, verifying Green's Theorem.

# Solution

By Green's Theorem, for a positively oriented, piecewise smooth, simple, closed curve $C$ enclosing a region $D$:

$$
oint_C P dx + Q dy &= iint_D ((del Q)/(del x) - (del P)/(del y)) dA
$$

Here, $P(x, y) = xy + y^2$ and $Q(x, y) = x^2$.

## 1. Region $D$ and Boundary $C$

To find the intersection points of $y = x$ and $y = x^2$, set them equal:

$$
x^2 &= x

x^2 - x &= 0

x(x - 1) &= 0
$$

This gives $x = 0$ and $x = 1$, so the curves intersect at $(0, 0)$ and $(1, 1)$. On $[0, 1]$, we have $x^2 <= x$, so the region $D$ is:

$$
D = {(x, y) | 0 <= x <= 1, x^2 <= y <= x}
$$

Tracing $C$ with positive (counterclockwise) orientation splits $C$ into two curves, $C = C_1 + C_2$:
- $C_1$: along $y = x^2$ from $(0, 0)$ to $(1, 1)$, so $dy = 2x dx$ with $x$ from $0$ to $1$.
- $C_2$: along $y = x$ from $(1, 1)$ to $(0, 0)$, so $dy = dx$ with $x$ from $1$ to $0$.

## 2. Left-Hand Side: Line Integral

Along $C_1$ ($y = x^2$, $dy = 2x dx$, $0 <= x <= 1$):

$$
int_(C_1) (xy + y^2) dx + x^2 dy &= int_0^1 (x(x^2) + (x^2)^2) dx + x^2 (2x dx)

&= int_0^1 (x^3 + x^4 + 2x^3) dx

&= int_0^1 (3x^3 + x^4) dx

&= [(3/4)x^4 + (1/5)x^5]_0^1

&= 3/4 + 1/5

&= 19/20
$$

Along $C_2$ ($y = x$, $dy = dx$, $x$ from $1$ to $0$):

$$
int_(C_2) (xy + y^2) dx + x^2 dy &= int_1^0 (x(x) + x^2) dx + x^2 dx

&= int_1^0 3x^2 dx

&= [x^3]_1^0

&= 0 - 1

&= -1
$$

Adding the two integrals gives the left-hand side:

$$
oint_C (xy + y^2) dx + x^2 dy &= int_(C_1) (xy + y^2) dx + x^2 dy + int_(C_2) (xy + y^2) dx + x^2 dy

&= 19/20 - 1

&= -1/20
$$

## 3. Right-Hand Side: Double Integral

Compute the partial derivatives of $P$ and $Q$:

$$
Q_x = (del Q)/(del x) &= 2x

P_y = (del P)/(del y) &= x + 2y
$$

Evaluating the double integral over $D$:

$$
iint_D ((del Q)/(del x) - (del P)/(del y)) dA &= int_0^1 int_(x^2)^x (2x - (x + 2y)) dy dx

&= int_0^1 int_(x^2)^x (x - 2y) dy dx

&= int_0^1 [xy - y^2]_(y=x^2)^(y=x) dx

&= int_0^1 ((x^2 - x^2) - (x^3 - x^4)) dx

&= int_0^1 (x^4 - x^3) dx

&= [(1/5)x^5 - (1/4)x^4]_0^1

&= 1/5 - 1/4

&= -1/20
$$

## Conclusion

Since both the line integral and the double integral equal $-1/20$:

$$
oint_C (xy + y^2) dx + x^2 dy &= iint_D ((del Q)/(del x) - (del P)/(del y)) dA = -1/20
$$

Green's Theorem is verified.
