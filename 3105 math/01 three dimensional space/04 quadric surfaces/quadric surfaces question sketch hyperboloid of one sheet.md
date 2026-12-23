---
type: question
source:
  - ct mec Q8
method: Match to x^2/a^2 + y^2/b^2 - z^2/c^2 = 1 to identify the z-axis as center, then find z = k circular traces and x = 0, y = 0 hyperbolic traces to sketch.
---

# Question
Sketch the graph of the hyperboloid of one sheet $x^2 + y^2 - z^2/4 = 1$.

# Method
Compare the equation to the standard form $x^2/a^2 + y^2/b^2 - z^2/c^2 = 1$ to identify the central axis ($z$-axis), then compute horizontal traces ($z = k$) and vertical traces ($x = 0$ and $y = 0$) to draw the surface.

# Solution
**Given:**
- Surface equation: $x^2 + y^2 - z^2/4 = 1$

### 1. Identify Standard Form and Axis
Rewrite the equation in the standard form of a hyperboloid of one sheet:
$$x^2/(1^2) + y^2/(1^2) - z^2/(2^2) = 1$$

Here $a = 1$, $b = 1$, and $c = 2$. Since the negative sign is in front of the $z^2$ term, the surface is centered along the $z$-axis.

### 2. Find Traces (Cross-Sections)
- **Horizontal traces ($z = k$):**
  $$x^2 + y^2 = 1 + k^2/4$$
  Every horizontal cross-section is a circle centered on the $z$-axis:
  - At $z = 0$ ($xy$-plane): $x^2 + y^2 = 1$, a circle of radius $1$ (the narrowest waist of the surface).
  - At $z = +-2$: $x^2 + y^2 = 2$, circles of radius $sqrt(2)$ centered at $(0, 0, +-2)$.
  - As $|z|$ increases, the radius $sqrt(1 + k^2/4)$ grows larger, so the surface flares outward symmetrically above and below the $xy$-plane.

- **Vertical trace in the $yz$-plane ($x = 0$):**
  $$y^2 - z^2/4 = 1$$
  This is a hyperbola opening along the $y$-axis with vertices at $(0, +-1, 0)$.

- **Vertical trace in the $xz$-plane ($y = 0$):**
  $$x^2 - z^2/4 = 1$$
  This is a hyperbola opening along the $x$-axis with vertices at $(+-1, 0, 0)$.

- **$z$-intercepts ($x = 0, y = 0$):**
  $$-z^2/4 = 1$$
  No real solution, so the surface never crosses the $z$-axis.

### 3. How to Sketch
1. Draw the unit circle $x^2 + y^2 = 1$ in the $xy$-plane ($z = 0$) passing through $(+-1, 0, 0)$ and $(0, +-1, 0)$.
2. Draw larger circles of radius $sqrt(2)$ parallel to the $xy$-plane at $z = 2$ and $z = -2$.
3. Connect the circles with smooth, outward-curving hyperbolic branches opening away from the $z$-axis in the $xz$- and $yz$-planes to form a single connected hourglass-like surface.
