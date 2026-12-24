---
type: question
source:
  - final 2023 Q4
method: Define arc length of a vector function r(t) = <f(t), g(t), h(t)> over [a, b] as the integral of ||r'(t)||, and introduce the arc length function s(t) used to reparametrize a curve by arc length.
---

# Question
Explain Arc-length.

# Method
Extend the parametric arc length formula to a 3D vector function $vec r(t) = (: f(t), g(t), h(t) :)$ by recognizing the integrand as the magnitude of the tangent vector $||vec r'(t)||$, and define the arc length function $s(t)$ along with its role in reparametrization.

# Solution
### 1. Arc Length of a Vector Function
Consider a curve traced by a vector function in three-dimensional space:
$$vec r(t) = (: f(t), g(t), h(t) :)$$
on the interval $a <= t <= b$, written in parametric form as $x = f(t)$, $y = g(t)$, $z = h(t)$.

Extending the two-dimensional parametric arc length formula to three dimensions, the length $L$ of the curve $vec r(t)$ on $a <= t <= b$ is:
$$L = int_a^b sqrt([f'(t)]^2 + [g'(t)]^2 + [h'(t)]^2) dt$$

Notice that the integrand is the magnitude of the tangent vector $vec r'(t)$:
$$||vec r'(t)|| = sqrt([f'(t)]^2 + [g'(t)]^2 + [h'(t)]^2)$$

Therefore, the arc length of a vector function is:
$$L = int_a^b ||vec r'(t)|| dt$$


### 2. The Arc Length Function
Instead of finding the total length over a fixed interval $[a, b]$, we can measure the distance traveled along the curve from $t = 0$ to any parameter value $t$ using the **arc length function**:
$$s(t) = int_0^t ||vec r'(u)|| du$$

**Why it is useful:** Solving $s(t)$ for $t$ in terms of $s$ (giving $t(s)$) and substituting back into $vec r(t)$ **reparametrizes** the curve in terms of arc length, $vec r(t(s))$. This form is used in definitions such as curvature ($kappa = ||(d vec T)/(ds)||$), where $s$ represents distance along the curve.
