---
type: question
source:
  - ct mec Q15
method: Pick a point P_1 on the first plane and a point P_2 on the second plane, then project the vector P_1 P_2 onto their common normal vector n.
---
# Question
The planes $x + 2y - 2z = 3$ and $2x + 4y - 4z = 7$ are parallel since their normals, $(1, 2, -2)$ and $(2, 4, -4)$, are parallel vectors. Find the distance between these planes.

# Method
Find a point $P_1$ on plane 1 and a point $P_2$ on plane 2, form $vec(P_1 P_2)$, and compute its scalar projection onto the normal vector $vec n = (: 1, 2, -2 :)$: $D = abs(vec(P_1 P_2) . vec n) / ||vec n||$.

# Solution
**Given:**
- Plane 1: $x + 2y - 2z = 3$, with normal vector $vec n_1 = (: 1, 2, -2 :)$
- Plane 2: $2x + 4y - 4z = 7$, with normal vector $vec n_2 = (: 2, 4, -4 :) = 2 vec n_1$

**Let:**
- $vec n = (: 1, 2, -2 :)$ be a common normal vector to both planes
- $P_1$ be a point on Plane 1 and $P_2$ be a point on Plane 2
- $D$ be the perpendicular distance between the two planes

### 1. Find a Point on Each Plane
- For Plane 1 ($x + 2y - 2z = 3$), set $y = 0$ and $z = 0$ to get $x = 3$:
  $$P_1 = (3, 0, 0)$$
- For Plane 2 ($2x + 4y - 4z = 7$), set $y = 0$ and $z = 0$ to get $2x = 7 => x = 7/2$:
  $$P_2 = (7/2, 0, 0)$$

### 2. Form the Vector Between $P_1$ and $P_2$
$$vec(P_1 P_2) = (: 7/2 - 3, 0 - 0, 0 - 0 :) = (: 1/2, 0, 0 :)$$

### 3. Project $vec(P_1 P_2)$ onto the Normal Vector $vec n$
Compute the dot product $vec(P_1 P_2) . vec n$:
$$vec(P_1 P_2) . vec n = (1/2)(1) + (0)(2) + (0)(-2) = 1/2$$

Compute the magnitude of $vec n$:
$$||vec n|| = sqrt(1^2 + 2^2 + (-2)^2) = sqrt(1 + 4 + 4) = sqrt(9) = 3$$

The distance $D$ between the two parallel planes is the absolute value of the scalar component of $vec(P_1 P_2)$ along $vec n$:
$$D = abs(vec(P_1 P_2) . vec n) / ||vec n|| = abs(1/2) / 3 = (1/2) / 3 = 1/6$$
