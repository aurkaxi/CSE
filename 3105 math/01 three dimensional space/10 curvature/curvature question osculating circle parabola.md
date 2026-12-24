---
type: question
source:
  - ct mec Q28
method: Compute the curvature kappa at (0, 0) using the y = f(x) curvature formula, take rho = 1/kappa for the radius, and place the center at (0, 0) + rho * vec N(0) along the inward unit normal.
---

# Question
Find and graph the osculating circle of the parabola $y = x^2$ at the origin.

# Method
For a plane curve $y = f(x)$, compute the curvature using $kappa = (|f''(x)|)/((1 + [f'(x)]^2)^(3/2))$ at $x = 0$, find the radius of curvature $rho = 1/kappa$, and determine the center of curvature by moving a distance $rho$ from $(0, 0)$ in the direction of the unit normal vector $vec N(0)$ (toward the concave side of the parabola).

# Solution
### 1. Curvature and Radius of Curvature at $(0, 0)$
Given $f(x) = x^2$:
$$f'(x) = 2x => f'(0) = 0$$
$$f''(x) = 2 => f''(0) = 2$$

Using the curvature formula for $y = f(x)$:
$$kappa(x) = (|f''(x)|)/((1 + [f'(x)]^2)^(3/2))$$

At $x = 0$:
$$kappa(0) = (|2|)/((1 + 0^2)^(3/2)) = 2/1 = 2$$

The **radius of curvature** is:
$$rho = 1/(kappa(0)) = 1/2$$

### 2. Center of the Osculating Circle
Represent the parabola as a vector function $vec r(x) = x hat i + x^2 hat j$:
$$vec r'(x) = hat i + 2x hat j => vec r'(0) = hat i, quad ||vec r'(0)|| = 1$$

The unit tangent vector is:
$$vec T(x) = (vec r'(x))/(||vec r'(x)||) = (hat i + 2x hat j)/(sqrt(1 + 4x^2))$$

Differentiating $vec T(x)$ with respect to $x$:
$$vec T'(x) = (-4x)/((1 + 4x^2)^(3/2)) hat i + 2/((1 + 4x^2)^(3/2)) hat j$$

At $x = 0$:
$$vec T'(0) = 2 hat j => ||vec T'(0)|| = 2$$
$$vec N(0) = (vec T'(0))/(||vec T'(0)||) = (2 hat j)/2 = hat j = (: 0, 1 :)$$

The center of the osculating circle is located at a distance $rho = 1/2$ from $(0, 0)$ in the direction of $vec N(0)$:
$$(h, k) = (0, 0) + rho vec N(0) = (0, 0) + 1/2 (0, 1) = (0, 1/2)$$

### 3. Equation of the Osculating Circle
Using $(x - h)^2 + (y - k)^2 = rho^2$ with center $(0, 1/2)$ and radius $rho = 1/2$:
$$(x - 0)^2 + (y - 1/2)^2 = (1/2)^2$$
$$x^2 + (y - 1/2)^2 = 1/4$$

### 4. Graph
```desmos-graph

left=-1.5
right=1.5
bottom=-0.5
top=1.5
---
y = x^2
x^2 + (y - 0.5)^2 = 0.25
(0, 0.5)
(0, 0)
```