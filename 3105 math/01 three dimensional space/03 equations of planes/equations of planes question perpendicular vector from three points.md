---
type: question
source:
  - final 2022 Q1
method: Form two vectors vec(PQ) and vec(PR) in the plane from the three points, then take their cross product vec(PQ) xx vec(PR) to get a perpendicular vector.
---

# Question
Find a vector perpendicular to the plane that passes through the points $P(1, 4, 6)$, $Q(-2, 5, -1)$ and $R(1, -1, 1)$.

# Method
Form two vectors $vec(PQ)$ and $vec(PR)$ lying in the plane, then compute $vec n = vec(PQ) xx vec(PR)$, which is orthogonal to both vectors and therefore perpendicular to the plane.

# Solution
**Given:**
- $P(1, 4, 6)$, $Q(-2, 5, -1)$, $R(1, -1, 1)$ (three points on the plane)

**Let:**
- $vec(PQ)$ and $vec(PR)$ be two displacement vectors lying in the plane
- $vec n$ be a vector perpendicular (orthogonal) to the plane

Form two vectors in the plane from the given points:
$$vec(PQ) = (: -2 - 1, 5 - 4, -1 - 6 :) = (: -3, 1, -7 :)$$
$$vec(PR) = (: 1 - 1, -1 - 4, 1 - 6 :) = (: 0, -5, -5 :)$$

Since both $vec(PQ)$ and $vec(PR)$ lie in the plane, their cross product is orthogonal to both vectors and hence perpendicular to the plane:
$$vec n = vec(PQ) xx vec(PR) = |(hat i, hat j, hat k), (-3, 1, -7), (0, -5, -5)|$$

Expanding the determinant along the first row:
$$vec n = [(1)(-5) - (-7)(-5)] hat i - [(-3)(-5) - (-7)(0)] hat j + [(-3)(-5) - (1)(0)] hat k$$
$$vec n = (-5 - 35) hat i - (15 - 0) hat j + (15 - 0) hat k$$
$$vec n = -40 hat i - 15 hat j + 15 hat k = (: -40, -15, 15 :)$$

(Note: Any non-zero scalar multiple, such as $-8 hat i - 3 hat j + 3 hat k$ or $8 hat i + 3 hat j - 3 hat k$, is also perpendicular to the plane.)
