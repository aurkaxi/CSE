---
type: question
source:
  - ct mec Q23
method: Differentiate the position vector function to find vec r'(t), compute its magnitude ||vec r'(t)|| using sin^2 t + cos^2 t = 1, and integrate from t = 0 to t = 2pi.
---

# question
A glider is soaring upward along the helix $vec r(t) = (cos t) hat i + (sin t) hat j + t hat k$. How long is the glider's path from $t = 0$ to $t = 2pi$?

# method
For a vector function $vec r(t) = (: f(t), g(t), h(t) :)$ on the interval $a <= t <= b$, the arc length $L$ is given by:
$$L = int_a^b ||vec r'(t)|| dt = int_a^b sqrt([f'(t)]^2 + [g'(t)]^2 + [h'(t)]^2) dt$$
Find $vec r'(t)$, compute its magnitude $||vec r'(t)||$, and integrate over $0 <= t <= 2pi$.

# solution
**given:**
- $vec r(t) = (cos t) hat i + (sin t) hat j + t hat k = (: cos t, sin t, t :)$
- interval: $0 <= t <= 2pi$

### 1. find the tangent vector $vec r'(t)$
differentiating component-by-component:
$$vec r'(t) = (-sin t) hat i + (cos t) hat j + hat k = (: -sin t, cos t, 1 :)$$

### 2. find the magnitude $||vec r'(t)||$
$$||vec r'(t)|| = sqrt((-sin t)^2 + (cos t)^2 + 1^2)$$
$$= sqrt(sin^2 t + cos^2 t + 1)$$
using the trigonometric identity $sin^2 t + cos^2 t = 1$:
$$||vec r'(t)|| = sqrt(1 + 1) = sqrt(2)$$

### 3. compute the arc length $L$
$$L = int_0^(2pi) ||vec r'(t)|| dt = int_0^(2pi) sqrt(2) dt$$
$$= [sqrt(2) t]_0^(2pi) = 2pi sqrt(2) - 0 = 2sqrt(2) pi$$

therefore, the length of the glider's path is $2sqrt(2) pi$ (approximately $8.886$ units).
