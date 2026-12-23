---
type: question
source:
  - ct mec Q20
method: Add r_1 and r_2 to find the resultant vector R, then divide R by its magnitude ||vec R||
---
# Question
Find a unit vector parallel to the resultant of vectors $r_1 = 2 hat i + 4 hat j - 5 hat k, r_2 = hat i + 2 hat j + 3 hat k$.

# Method
Compute $vec R = vec r_1 + vec r_2$, then compute the unit vector $vec u = (vec R)/(||vec R||)$.

# Solution
**Given:**
- $vec r_1 = 2 hat i + 4 hat j - 5 hat k = (: 2, 4, -5 :)$ (first given 3D vector)
- $vec r_2 = hat i + 2 hat j + 3 hat k = (: 1, 2, 3 :)$ (second given 3D vector)

**Let:**
- $vec R = vec r_1 + vec r_2$ be the resultant vector of $vec r_1$ and $vec r_2$
- $vec u$ be a unit vector parallel to $vec R$

Compute the resultant vector $vec R$:
$$vec R = vec r_1 + vec r_2 = (: 2 + 1, 4 + 2, -5 + 3 :) = (: 3, 6, -2 :) = 3 hat i + 6 hat j - 2 hat k$$

Compute the magnitude of $vec R$:
$$||vec R|| = sqrt(3^2 + 6^2 + (-2)^2) = sqrt(9 + 36 + 4) = sqrt(49) = 7$$

A unit vector in the same direction as (and parallel to) $vec R$ is:
$$vec u = (vec R)/(||vec R||) = (3 hat i + 6 hat j - 2 hat k)/7 = 3/7 hat i + 6/7 hat j - 2/7 hat k$$

(Note: $-(3/7 hat i + 6/7 hat j - 2/7 hat k)$ is also a unit vector parallel to $vec R$ in the opposite direction.)
