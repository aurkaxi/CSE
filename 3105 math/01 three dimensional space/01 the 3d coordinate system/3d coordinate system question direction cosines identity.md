---
type: question
source:
  - final 2024 Q1
method: Use the alternate dot product formula with the standard basis unit vectors i, j, k to find cos(alpha), cos(beta), cos(gamma), then square and sum them.
---

# Question
Determine the angle $\alpha, \beta$ and $\gamma$ which the vector $r = x \hat{i} + y \hat{j} + z \hat{k}$ makes with the positive directions of the coordinate axes and show that $\cos^2 \alpha + \cos^2 \beta + \cos^2 \gamma = 1$.

# Method
Compute $\cos\alpha = \frac{\vec{r}\cdot\hat{i}}{\|\vec{r}\|\|\hat{i}\|}$, $\cos\beta = \frac{\vec{r}\cdot\hat{j}}{\|\vec{r}\|\|\hat{j}\|}$, $\cos\gamma = \frac{\vec{r}\cdot\hat{k}}{\|\vec{r}\|\|\hat{k}\|}$, and sum their squares.
# Solution
**Given:**
- $\vec{r} = x\hat{i} + y\hat{j} + z\hat{k} = \langle x, y, z \rangle$ (given 3D vector, assumed $\vec{r} \neq \vec{0}$)
- $\alpha, \beta, \gamma$ (angles that $\vec{r}$ makes with the positive $x$-, $y$-, and $z$-axes, respectively)

**Let:**
- $\hat{i} = \langle 1, 0, 0 \rangle$ be the standard basis unit vector along the positive $x$-axis ($\|\hat{i}\| = 1$)
- $\hat{j} = \langle 0, 1, 0 \rangle$ be the standard basis unit vector along the positive $y$-axis ($\|\hat{j}\| = 1$)
- $\hat{k} = \langle 0, 0, 1 \rangle$ be the standard basis unit vector along the positive $z$-axis ($\|\hat{k}\| = 1$)
- $\|\vec{r}\| = \sqrt{x^2 + y^2 + z^2}$ be the magnitude of $\vec{r}$

### 1. Angles $\alpha, \beta, \gamma$
Using the alternate dot product formula $\vec{a} \cdot \vec{b} = \|\vec{a}\|\|\vec{b}\|\cos\theta$:

- **Angle $\alpha$ (with positive $x$-axis):**
  $$\cos\alpha = \frac{\vec{r} \cdot \hat{i}}{\|\vec{r}\| \, \|\hat{i}\|} = \frac{x(1) + y(0) + z(0)}{\|\vec{r}\|(1)} = \frac{x}{\|\vec{r}\|}$$
  $$\alpha = \cos^{-1}\!\left(\frac{x}{\sqrt{x^2 + y^2 + z^2}}\right)$$

- **Angle $\beta$ (with positive $y$-axis):**
  $$\cos\beta = \frac{\vec{r} \cdot \hat{j}}{\|\vec{r}\| \, \|\hat{j}\|} = \frac{x(0) + y(1) + z(0)}{\|\vec{r}\|(1)} = \frac{y}{\|\vec{r}\|}$$
  $$\beta = \cos^{-1}\!\left(\frac{y}{\sqrt{x^2 + y^2 + z^2}}\right)$$

- **Angle $\gamma$ (with positive $z$-axis):**
  $$\cos\gamma = \frac{\vec{r} \cdot \hat{k}}{\|\vec{r}\| \, \|\hat{k}\|} = \frac{x(0) + y(0) + z(1)}{\|\vec{r}\|(1)} = \frac{z}{\|\vec{r}\|}$$
  $$\gamma = \cos^{-1}\!\left(\frac{z}{\sqrt{x^2 + y^2 + z^2}}\right)$$

### 2. Show that $\cos^2\alpha + \cos^2\beta + \cos^2\gamma = 1$
Squaring and adding the direction cosines:
$$\cos^2\alpha + \cos^2\beta + \cos^2\gamma = \left(\frac{x}{\|\vec{r}\|}\right)^2 + \left(\frac{y}{\|\vec{r}\|}\right)^2 + \left(\frac{z}{\|\vec{r}\|}\right)^2$$
$$= \frac{x^2 + y^2 + z^2}{\|\vec{r}\|^2}$$
Since $\|\vec{r}\|^2 = x^2 + y^2 + z^2$:
$$= \frac{x^2 + y^2 + z^2}{x^2 + y^2 + z^2} = 1 \quad \text{(Shown)}$$
