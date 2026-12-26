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
* [ct mec Q7, final 2024 Q13] Verify Green's theorem in the plane for $oint_C (xy + y^2) dx + x^2 dy$, where $C$ is the closed curve of the region bounded by $y = x$ and $y = x^2$.
* [ct niter Q7] Verify Green's theorem in the plane for $oint_C (xy + x^2) dx + xy^2 dy$, where $C$ is the closed curve of the region bounded by $y = x$ and $y^2 = x$.
* [final 2023 Q17] Verify Green's theorem for $oint_C (2xy - x^2) dx + (x + y^2) dy$, where $C$ is bounded by $y = x^2$ and $x = y^2$.

# Method
1. State Green's theorem and identify $P$ and $Q$.
2. Find the intersection points, and split $C$ counter-clockwise into the lower curve $C_1$ and the upper curve $C_2$. Along a curve $x = y^2$, use $y$ as the variable, with $dx = 2y dy$.
3. Evaluate the line integral.
4. Evaluate the double integral.
5. Show that both are equal.

# Solution
By Green's theorem,

$$
oint_C P dx + Q dy = int int_D ((del Q)/(del x) - (del P)/(del y)) dA
$$

Here $P = xy + y^2$ and $Q = x^2$.

## 1. Region
The curves meet where $x^2 = x$, that is at $(0, 0)$ and $(1, 1)$. So $D$ is given by $0 <= x <= 1$, $x^2 <= y <= x$.

* $C_1$: $y = x^2$, $dy = 2x dx$, with $x$ from $0$ to $1$.
* $C_2$: $y = x$, $dy = dx$, with $x$ from $1$ to $0$.

## 2. Line integral (LHS)

$$
int_(C_1) P dx + Q dy & = int_0^1 (x^3 + x^4 + 2x^3) dx

& = [3/4 x^4 + 1/5 x^5]_0^1

& = 19/20
$$

$$
int_(C_2) P dx + Q dy & = int_1^0 3x^2 dx

& = [x^3]_1^0

& = -1
$$

So

$$
oint_C P dx + Q dy = 19/20 - 1 = -1/20
$$

## 3. Double integral (RHS)

$$
(del Q)/(del x) = 2x, quad (del P)/(del y) = x + 2y
$$

$$
int int_D (x - 2y) dA & = int_0^1 int_(x^2)^x (x - 2y) dy dx

& = int_0^1 [xy - y^2]_(x^2)^x dx

& = int_0^1 (x^4 - x^3) dx

& = 1/5 - 1/4

& = -1/20
$$

## Conclusion
Since LHS $= -1/20 =$ RHS, Green's theorem is verified.