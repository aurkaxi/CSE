---
type: question
source:
  - final 2022 Q19
method: evaluate r(1/3) for a point on the line and r'(1/3) for the parallel tangent vector, then write the parametric equations x = x_0 + at, y = y_0 + bt, z = z_0 + ct.
---
# Question
Find the parametric equation of the tangent line to the vector valued function $vec r(t) = 2 cos(pi t) hat i + 2 sin(pi t) hat j + 3t hat k$ at $t = 1/3$.

# Method
find the position vector $vec r(t_0)$ at $t_0 = 1/3$ to get a point on the line, differentiate to find the tangent vector $vec r'(t)$ and evaluate $vec r'(1/3) != vec 0$ to get the parallel direction vector, then convert $vec L(t) = vec r(1/3) + t vec r'(1/3)$ into parametric equations.

# Solution
**given:**
- $vec r(t) = 2 cos(pi t) hat i + 2 sin(pi t) hat j + 3t hat k$
- $t_0 = 1/3$

**let:**
- $(x_0, y_0, z_0)$ be the point on the curve at $t_0 = 1/3$
- $vec v = (: a, b, c :) = vec r'(1/3)$ be the tangent (direction) vector at $t_0 = 1/3$

### 1. find the point on the tangent line
evaluate $vec r(t)$ at $t = 1/3$:
$$vec r(1/3) = 2 cos(pi/3) hat i + 2 sin(pi/3) hat j + 3(1/3) hat k$$
$$= 2(1/2) hat i + 2(sqrt(3)/2) hat j + 1 hat k = hat i + sqrt(3) hat j + hat k = (: 1, sqrt(3), 1 :)$$
so the tangent line passes through the point $(1, sqrt(3), 1)$.

### 2. find the tangent vector
differentiate $vec r(t)$ component-wise:
$$vec r'(t) = -2 pi sin(pi t) hat i + 2 pi cos(pi t) hat j + 3 hat k$$

evaluate $vec r'(t)$ at $t = 1/3$:
$$vec r'(1/3) = -2 pi sin(pi/3) hat i + 2 pi cos(pi/3) hat j + 3 hat k$$
$$= -2 pi (sqrt(3)/2) hat i + 2 pi (1/2) hat j + 3 hat k = -sqrt(3) pi hat i + pi hat j + 3 hat k = (: -sqrt(3) pi, pi, 3 :)$$
since $vec r'(1/3) != vec 0$, this gives the direction vector parallel to the tangent line.

### 3. write the parametric equations
the vector equation of the tangent line is:
$$vec L(t) = vec r(1/3) + t vec r'(1/3) = (: 1, sqrt(3), 1 :) + t(: -sqrt(3) pi, pi, 3 :)$$
$$= (: 1 - sqrt(3) pi t, sqrt(3) + pi t, 1 + 3t :)$$

equating components gives the parametric equations of the tangent line:
$$x = 1 - sqrt(3) pi t, quad y = sqrt(3) + pi t, quad z = 1 + 3t$$
