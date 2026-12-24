---
type: question
source:
  - ct mec Q3
  - final 2024 Q17
method: parameterize the curve r(t) = <t, t^2, t^3> for 0 <= t <= 1, evaluate A(r(t)) and r'(t), and integrate A(r(t)) * r'(t) dt
---

# Question
- [ct mec Q3] If $A = (3x^2 + 6y) hat i - 14yz hat j + 20xz^2 hat k$, evaluate $int_C A * d vec r$ from $(0,0,0)$ to $(1,1,1)$ along the following path $C$ for $x = t, y = t^2, z = t^3$.
- [final 2024 Q17] If $A = (3x^2 + 6y) hat i - 14yz hat j + 20x z^2 hat k$, evaluate $int_C A * d vec r$ from $(0, 0, 0)$ to $(1, 1, 1)$ along the path $C$ for $x = t, y = t^2, z = t^3$.

# Method
1. Write the curve $C$ in vector form $vec r(t) = x(t) hat i + y(t) hat j + z(t) hat k$ and determine the parameter interval $a <= t <= b$ from the endpoints.
2. Evaluate the vector field along the curve, $A(vec r(t))$, and compute the derivative $vec r'(t) = x'(t) hat i + y'(t) hat j + z'(t) hat k$.
3. Compute the dot product $A(vec r(t)) * vec r'(t)$ and evaluate the line integral:
   $$int_C A * d vec r = int_a^b A(vec r(t)) * vec r'(t) dt$$

# Solution

## 1. Parameterization and Bounds

The path $C$ is given by $x = t$, $y = t^2$, $z = t^3$, so:

$$vec r(t) = t hat i + t^2 hat j + t^3 hat k$$

At $(0, 0, 0)$, $t = 0$; at $(1, 1, 1)$, $t = 1$. Thus, $0 <= t <= 1$.

## 2. Evaluate $A(vec r(t))$ and $vec r'(t)$

Substitute $x = t$, $y = t^2$, and $z = t^3$ into $A$:

$$
A(vec r(t)) &= (3t^2 + 6t^2) hat i - 14(t^2)(t^3) hat j + 20(t)(t^3)^2 hat k

&= 9t^2 hat i - 14t^5 hat j + 20t^7 hat k
$$

Differentiate $vec r(t)$ with respect to $t$:

$$vec r'(t) = hat i + 2t hat j + 3t^2 hat k$$

## 3. Dot Product and Line Integral

Compute $A(vec r(t)) * vec r'(t)$:

$$
A(vec r(t)) * vec r'(t) &= (9t^2)(1) + (-14t^5)(2t) + (20t^7)(3t^2)

&= 9t^2 - 28t^6 + 60t^9
$$

Evaluate the line integral over $0 <= t <= 1$:

$$
int_C A * d vec r &= int_0^1 (9t^2 - 28t^6 + 60t^9) dt

&= (3t^3 - 4t^7 + 6t^10)|_0^1

&= (3 - 4 + 6) - 0

&= 5
$$
