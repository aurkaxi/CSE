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

### 3. Sketch
```desmos-graph
left=7; right=13
bottom=7; top=13
width=500; height=500
grid=false
---
x=10|black|7.2<y<12.8
y=10+0.3(x-10)|black|7.8<x<12.2
y=10-0.3(x-10)|black|7.8<x<12.2
y=10-0.3\sqrt{1-(x-10)^2}|red
y=10+0.3\sqrt{1-(x-10)^2}|red|dashed
y=12-0.3\sqrt{2-(x-10)^2}|blue
y=12+0.3\sqrt{2-(x-10)^2}|blue
y=8-0.3\sqrt{2-(x-10)^2}|blue
y=8+0.3\sqrt{2-(x-10)^2}|blue|dashed
x=10+\sqrt{1+\frac{(y-10)^2}{4}}|purple|8<y<12
x=10-\sqrt{1+\frac{(y-10)^2}{4}}|purple|8<y<12
(7.8,9.34)|black|label:x
(12.2,9.34)|black|label:y
(10,12.8)|black|label:z
(9.293,9.788)|red|label:(1,0,0)
(10.707,9.788)|red|label:(0,1,0)
(10.707,10.212)|red|label:(-1,0,0)
(9.293,10.212)|red|label:(0,-1,0)
y=12|blue|dashed|10<x<11.414
y=8|blue|dashed|10<x<11.414
(10,12)|blue|label:z = 2
(10,8)|blue|label:z = -2
(10.707,12)|blue|label:r = √2
(10.707,8)|blue|label:r = √2
```

