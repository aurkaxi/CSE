---
type: question
source: [ct mec Q22]
method: compute first- and second-order partial derivatives, solve f_x = 0 and f_y = 0 via linear substitution x = y to find critical points, then classify each with the Second Derivative Test D = f_xx f_yy - (f_xy)^2
---

# Question
Find the local extreme values of $f(x, y) = 3y^2 - 2y^3 - 3x^2 + 6xy$.

# Method
1. Compute the first-order partial derivatives $f_x = (del f)/(del x)$ and $f_y = (del f)/(del y)$, and the second-order partial derivatives $f_(x x) = (del^2 f)/(del x^2)$, $f_(yy) = (del^2 f)/(del y^2)$, and $f_(xy) = (del^2 f)/(del y del x)$.
2. Find all critical points by solving $grad f(x, y) = vec 0$, i.e. $f_x = 0$ and $f_y = 0$ simultaneously.
3. Evaluate $D(x, y) = f_(x x) f_(yy) - [f_(xy)]^2$ at each critical point $(a, b)$ and classify using the **Second Derivative Test**:
   - $D > 0$ and $f_(x x)(a, b) > 0 =>$ relative (local) minimum
   - $D > 0$ and $f_(x x)(a, b) < 0 =>$ relative (local) maximum
   - $D < 0 =>$ saddle point
4. Evaluate $f(a, b)$ at any local extremum.

# Solution

## 1. First- and Second-Order Partial Derivatives

$$
f_x &= (del f)/(del x) = -6x + 6y

f_y &= (del f)/(del y) = 6y - 6y^2 + 6x

f_(x x) &= (del^2 f)/(del x^2) = -6

f_(yy) &= (del^2 f)/(del y^2) = 6 - 12y

f_(xy) &= (del^2 f)/(del y del x) = 6
$$

## 2. Critical Points

Set $f_x = 0$ and $f_y = 0$:

$$
-6x + 6y &= 0 => x = y

6y - 6y^2 + 6x &= 0
$$

Substitute $x = y$ into the second equation:

$$
6y - 6y^2 + 6y &= 0

12y - 6y^2 &= 0

6y(2 - y) &= 0
$$

This gives $y = 0$ or $y = 2$. Since $x = y$, the critical points are $(0, 0)$ and $(2, 2)$.

## 3. Classification Using the Second Derivative Test

Compute $D(x, y)$:

$$
D(x, y) &= f_(x x) f_(yy) - [f_(xy)]^2

&= (-6)(6 - 12y) - 6^2

&= -36 + 72y - 36

&= 72y - 72
$$

- At $(0, 0)$: $D(0, 0) = 72(0) - 72 = -72 < 0$, so $(0, 0)$ is a **saddle point**.
- At $(2, 2)$: $D(2, 2) = 72(2) - 72 = 72 > 0$ and $f_(x x)(2, 2) = -6 < 0$, so $(2, 2)$ is a **local maximum**.

## 4. Local Extreme Value

Evaluate $f$ at $(2, 2)$:

$$
f(2, 2) &= 3(2)^2 - 2(2)^3 - 3(2)^2 + 6(2)(2)

&= 12 - 16 - 12 + 24

&= 8
$$

- **Local maximum:** $f(2, 2) = 8$ at $(2, 2)$
- **Local minimum:** None
- **Saddle point:** $(0, 0)$
