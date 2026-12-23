---
type: question
source:
  - final 2022 Q2
method: "Find the direction vector vec v = vec(AB) = (: 3 - 2, -1 - 4, 1 - (-3) :), then use point A(2, 4, -3) in the parametric and symmetric line formulas."
---

# Question
Find parametric equations and symmetric equations of the line that passes through the points $A(2, 4, -3)$, $B(3, -1, 1)$.

# Method
Compute the parallel direction vector $vec v = (: a, b, c :)$ from $A$ to $B$, then substitute $(x_0, y_0, z_0) = A(2, 4, -3)$ into $x = x_0 + ta$, $y = y_0 + tb$, $z = z_0 + tc$ and $(x - x_0)/a = (y - y_0)/b = (z - z_0)/c$.

# Solution
**Given:**
- $A(2, 4, -3)$ (first point on the line)
- $B(3, -1, 1)$ (second point on the line)

**Let:**
- $(x_0, y_0, z_0) = (2, 4, -3)$ be the chosen point on the line (with position vector $vec r_0 = (: 2, 4, -3 :)$)
- $vec v = (: a, b, c :)$ be a vector parallel to the line, formed from $A$ to $B$
- $t$ be the real parameter

### 1. Direction Vector
Since both $A$ and $B$ lie on the line, the vector from $A$ to $B$ lies on and is parallel to the line [18]:
$$vec v = (: 3 - 2, -1 - 4, 1 - (-3) :) = (: 1, -5, 4 :)$$
Thus, $a = 1$, $b = -5$, and $c = 4$.

### 2. Parametric Equations
The vector form of the line is [13, 14]:
$$vec r = vec r_0 + t vec v = (: 2, 4, -3 :) + t (: 1, -5, 4 :) = (: 2 + t, 4 - 5t, -3 + 4t :)$$

Equating components gives the **parametric equations** of the line [14, 15]:
$$x = 2 + t$$
$$y = 4 - 5t$$
$$z = -3 + 4t$$

### 3. Symmetric Equations
Since $a = 1 != 0$, $b = -5 != 0$, and $c = 4 != 0$, we solve each parametric equation for $t$ and set them equal [16]:
$$(x - 2)/1 = (y - 4)/(-5) = (z + 3)/4$$

(Note: Using $B(3, -1, 1)$ as $(x_0, y_0, z_0)$ or reversing the direction vector to $vec(BA) = (: -1, 5, -4 :)$ gives an equivalent representation of the same line [19].)
