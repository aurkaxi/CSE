---
type: question
source:
  - final 2023 Q8
method: state the definition of a solenoidal vector field using zero divergence
---

# Question
Define Solenoidal.

# Method
State the definition of a solenoidal vector field $vec F = P vec i + Q vec j + R vec k$ in terms of its divergence $div vec F = grad cdot vec F = 0$.

# Solution
A vector field $vec F = P vec i + Q vec j + R vec k$ is **solenoidal** (also called **divergence-free** or **incompressible**) if its divergence is zero everywhere in its domain:

$$
div vec F &= grad cdot vec F

&= (del P)/(del x) + (del Q)/(del y) + (del R)/(del z) = 0
$$

Equivalently, by the Divergence Theorem, the net outward flux of a solenoidal vector field across any closed surface $S$ is zero: $oint_S vec F cdot d vec S = 0$.
