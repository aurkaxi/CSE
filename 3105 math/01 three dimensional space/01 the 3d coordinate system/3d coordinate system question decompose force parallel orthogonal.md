---
type: question
source:
  - ct mec Q11
method: Express the parallel part as a scalar multiple cv of v, and find c using the orthogonal dot product condition (F - cv) · v = 0.
---

# Question
A force $F = 2 \hat{i} + \hat{j} + 3k$ is applied to a spacecraft with velocity vector $v = 3 \hat{i} - j$. Express $F$ as a sum of a vector parallel to $v$ and a vector orthogonal to $v$.

# Method
Write $\vec{F} = \vec{F}_{\parallel} + \vec{F}_{\perp}$ where $\vec{F}_{\parallel} = c\vec{v}$ and $\vec{F}_{\perp} \cdot \vec{v} = 0$, giving $c = \frac{\vec{F} \cdot \vec{v}}{\|\vec{v}\|^2}$.
# Solution
**Given:**
- $\vec{F} = 2\hat{i} + \hat{j} + 3\hat{k} = \langle 2, 1, 3 \rangle$ (applied force vector)
- $\vec{v} = 3\hat{i} - \hat{j} = \langle 3, -1, 0 \rangle$ (velocity vector of the spacecraft)

**Let:**
- $\vec{F}_{\parallel} = c\vec{v}$ be the vector component of $\vec{F}$ parallel to $\vec{v}$, where $c$ is a scalar constant.
- $\vec{F}_{\perp} = \vec{F} - \vec{F}_{\parallel} = \vec{F} - c\vec{v}$ be the vector component of $\vec{F}$ orthogonal to $\vec{v}$.

Since $\vec{F}_{\perp}$ is orthogonal to $\vec{v}$, their dot product is zero:
$$\vec{F}_{\perp} \cdot \vec{v} = 0$$
$$(\vec{F} - c\vec{v}) \cdot \vec{v} = 0$$
$$\vec{F} \cdot \vec{v} - c(\vec{v} \cdot \vec{v}) = 0$$
$$c = \frac{\vec{F} \cdot \vec{v}}{\vec{v} \cdot \vec{v}} = \frac{\vec{F} \cdot \vec{v}}{\|\vec{v}\|^2}$$

Compute $\vec{F} \cdot \vec{v}$ and $\|\vec{v}\|^2$:
$$\vec{F} \cdot \vec{v} = (2)(3) + (1)(-1) + (3)(0) = 6 - 1 + 0 = 5$$
$$\|\vec{v}\|^2 = 3^2 + (-1)^2 + 0^2 = 9 + 1 = 10$$

Therefore:
$$c = \frac{5}{10} = \frac{1}{2}$$

Find $\vec{F}_{\parallel}$ and $\vec{F}_{\perp}$:
$$\vec{F}_{\parallel} = \frac{1}{2}(3\hat{i} - \hat{j}) = \frac{3}{2}\hat{i} - \frac{1}{2}\hat{j}$$

$$\vec{F}_{\perp} = \vec{F} - \vec{F}_{\parallel} = (2\hat{i} + \hat{j} + 3\hat{k}) - \left(\frac{3}{2}\hat{i} - \frac{1}{2}\hat{j}\right) = \frac{1}{2}\hat{i} + \frac{3}{2}\hat{j} + 3\hat{k}$$

**Answer:**
$$\vec{F} = \left(\frac{3}{2}\hat{i} - \frac{1}{2}\hat{j}\right) + \left(\frac{1}{2}\hat{i} + \frac{3}{2}\hat{j} + 3\hat{k}\right)$$
where $\frac{3}{2}\hat{i} - \frac{1}{2}\hat{j}$ is parallel to $\vec{v}$ and $\frac{1}{2}\hat{i} + \frac{3}{2}\hat{j} + 3\hat{k}$ is orthogonal to $\vec{v}$.
