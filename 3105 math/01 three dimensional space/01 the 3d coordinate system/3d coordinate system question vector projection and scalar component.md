---
type: question
source:
  - final 2024 Q19
method: Compute F . V and ||V||, then use ((F . V)/(||V||^2)) V for the vector projection and (F . V)/||V|| for the scalar component.
---

# Question
Find the vector projection of a force $F = 5 hat i + 2 hat j$ onto $V = hat i - 3 hat j$ and the scalar component of $F$ in the direction of $V$.

# Method
Use the dot product formulas for vector projection $"proj"_(vec V) vec F = ((vec F . vec V)/(||vec V||^2)) vec V$ and scalar component $"comp"_(vec V) vec F = (vec F . vec V)/(||vec V||)$.

# Solution
**Given:**
- $vec F = 5 hat i + 2 hat j = (: 5, 2 :)$ (given force vector)
- $vec V = hat i - 3 hat j = (: 1, -3 :)$ (given direction vector)

**Let:**
- $"proj"_(vec V) vec F$ be the vector projection of $vec F$ onto $vec V$
- $"comp"_(vec V) vec F$ be the scalar component (scalar projection) of $vec F$ in the direction of $vec V$

### 1. Compute the Dot Product and Magnitude
Using the definition of the dot product:
$$vec F . vec V = (5)(1) + (2)(-3) = 5 - 6 = -1$$

Compute the magnitude of $vec V$ and its square:
$$||vec V|| = sqrt(1^2 + (-3)^2) = sqrt(1 + 9) = sqrt(10)$$
$$||vec V||^2 = 10$$

### 2. Vector Projection of $vec F$ onto $vec V$
$$"proj"_(vec V) vec F = ((vec F . vec V)/(||vec V||^2)) vec V = (-1)/10 (hat i - 3 hat j) = -1/10 hat i + 3/10 hat j$$

### 3. Scalar Component of $vec F$ in the Direction of $vec V$
$$"comp"_(vec V) vec F = (vec F . vec V)/(||vec V||) = (-1)/sqrt(10) = -sqrt(10)/10$$
