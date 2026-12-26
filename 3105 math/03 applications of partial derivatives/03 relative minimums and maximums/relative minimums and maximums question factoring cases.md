---
type: question
source: [final 2023 Q12]
method: compute first- and second-order partial derivatives, factor f_y = 0 into two branches (y = 0 and x = 5) to find all four critical points, then classify each with the Second Derivative Test D = f_xx f_yy - (f_xy)^2
---

# Question
Find the extreme values of $f(x, y) = x^3 + 3xy^2 - 15x^2 - 15y^2 + 72x$.

# Method
1. Compute the first-order partial derivatives $f_x = (del f)/(del x)$ and $f_y = (del f)/(del y)$, and the second-order partial derivatives $f_(x x) = (del^2 f)/(del x^2)$, $f_(yy) = (del^2 f)/(del y^2)$, and $f_(xy) = (del^2 f)/(del y del x)$.
2. Find all critical points by solving $f_x = 0$ and $f_y = 0$ simultaneously, factoring $f_y = 0$ into separate cases.
3. Evaluate $D(x, y) = f_(x x) f_(yy) - [f_(xy)]^2$ at each critical point $(a, b)$ and classify using the **Second Derivative Test**:
   - $D > 0$ and $f_(x x)(a, b) > 0 =>$ relative minimum
   - $D > 0$ and $f_(x x)(a, b) < 0 =>$ relative maximum
   - $D < 0 =>$ saddle point
4. Evaluate $f(a, b)$ at each relative extremum.

# Solution

## 1. First- and Second-Order Partial Derivatives

$$
f_x &= (del f)/(del x) = 3x^2 + 3y^2 - 30x + 72

f_y &= (del f)/(del y) = 6xy - 30y

f_(x x) &= (del^2 f)/(del x^2) = 6x - 30

f_(yy) &= (del^2 f)/(del y^2) = 6x - 30

f_(xy) &= (del^2 f)/(del y del x) = 6y
$$

## 2. Critical Points

Set $f_y = 0$:

$$
6y(x - 5) = 0 => y = 0 " or " x = 5
$$

Substitute each case into $f_x = 3x^2 + 3y^2 - 30x + 72 = 0$:

- **Case 1 ($y = 0$):**

$$
3x^2 - 30x + 72 &= 0

x^2 - 10x + 24 &= 0

(x - 4)(x - 6) &= 0
$$

This gives $x = 4$ or $x = 6$, yielding the critical points $(4, 0)$ and $(6, 0)$.

- **Case 2 ($x = 5$):**

$$
3(5)^2 + 3y^2 - 30(5) + 72 &= 0

75 + 3y^2 - 150 + 72 &= 0

3y^2 - 3 &= 0

y^2 &= 1
$$

This gives $y = +- 1$, yielding the critical points $(5, 1)$ and $(5, -1)$.

## 3. Classification Using the Second Derivative Test

Compute $D(x, y)$:

$$
D(x, y) &= f_(x x) f_(yy) - [f_(xy)]^2

&= (6x - 30)(6x - 30) - (6y)^2

&= 36(x - 5)^2 - 36y^2
$$

- At $(4, 0)$: $D(4, 0) = 36(-1)^2 - 0 = 36 > 0$ and $f_(x x)(4, 0) = 6(4) - 30 = -6 < 0$, so $(4, 0)$ is a **relative maximum**.
- At $(6, 0)$: $D(6, 0) = 36(1)^2 - 0 = 36 > 0$ and $f_(x x)(6, 0) = 6(6) - 30 = 6 > 0$, so $(6, 0)$ is a **relative minimum**.
- At $(5, 1)$: $D(5, 1) = 36(0)^2 - 36(1)^2 = -36 < 0$, so $(5, 1)$ is a **saddle point**.
- At $(5, -1)$: $D(5, -1) = 36(0)^2 - 36(-1)^2 = -36 < 0$, so $(5, -1)$ is a **saddle point**.

## 4. Relative Extreme Values

Evaluate $f$ at $(4, 0)$ and $(6, 0)$:

$$
f(4, 0) &= 4^3 + 0 - 15(4)^2 - 0 + 72(4)

&= 64 - 240 + 288

&= 112

f(6, 0) &= 6^3 + 0 - 15(6)^2 - 0 + 72(6)

&= 216 - 540 + 432

&= 108
$$

- **Relative maximum:** $f(4, 0) = 112$ at $(4, 0)$
- **Relative minimum:** $f(6, 0) = 108$ at $(6, 0)$
- **Saddle points:** $(5, 1)$ and $(5, -1)$
