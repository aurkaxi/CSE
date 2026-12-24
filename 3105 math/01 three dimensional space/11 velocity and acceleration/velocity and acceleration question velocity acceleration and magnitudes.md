---
type: question
source:
  - ct mec Q12
  - ct niter Q1
  - final 2023 Q19
method: write position vector r(t) from the parametric equations, differentiate once for velocity v(t) = r'(t) and twice for acceleration a(t) = r''(t), then evaluate at t = 0 and compute magnitudes ||v(0)|| and ||a(0)||.
---

# Question
- [ct mec Q12, final 2023 Q19] a particle moves along a curve whose parametric equations are $x = e^(-t)$, $y = 2 cos 3t$, $z = 2 sin 3t$, where $t$ is the time.
	1. determine its velocity and acceleration at any time.
	2. find the magnitudes of the velocity and acceleration at $t = 0$.
- [ct niter Q1] $x = 40t^2 + 8t$, y and z are same as previous.

# Method
express the position as a vector function $vec r(t) = x(t) hat i + y(t) hat j + z(t) hat k$. differentiate component-by-component to get velocity $vec v(t) = vec r'(t)$ and acceleration $vec a(t) = vec r''(t)$. substitute $t = 0$ into $vec v(t)$ and $vec a(t)$, then apply $||vec u|| = sqrt(u_1^2 + u_2^2 + u_3^2)$.

# Solution
### 1. velocity and acceleration at any time
write the position vector from the given parametric equations:
$$vec r(t) = e^(-t) hat i + 2 cos(3t) hat j + 2 sin(3t) hat k$$

differentiate $vec r(t)$ with respect to $t$ to find the velocity $vec v(t)$:
$$vec v(t) = vec r'(t) = -e^(-t) hat i - 6 sin(3t) hat j + 6 cos(3t) hat k$$

differentiate $vec v(t)$ with respect to $t$ to find the acceleration $vec a(t)$:
$$vec a(t) = vec v'(t) = vec r''(t) = e^(-t) hat i - 18 cos(3t) hat j - 18 sin(3t) hat k$$

### 2. magnitudes of velocity and acceleration at $t = 0$
evaluate $vec v(t)$ and $vec a(t)$ at $t = 0$:
$$vec v(0) = -e^0 hat i - 6 sin(0) hat j + 6 cos(0) hat k = -hat i + 6 hat k$$
$$vec a(0) = e^0 hat i - 18 cos(0) hat j - 18 sin(0) hat k = hat i - 18 hat j$$

compute the magnitudes:
$$||vec v(0)|| = sqrt((-1)^2 + 0^2 + 6^2) = sqrt(1 + 36) = sqrt(37)$$
$$||vec a(0)|| = sqrt(1^2 + (-18)^2 + 0^2) = sqrt(1 + 324) = sqrt(325) = 5 sqrt(13)$$
