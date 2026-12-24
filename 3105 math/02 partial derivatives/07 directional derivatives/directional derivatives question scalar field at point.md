---
type: question
source:
  - ct mec Q14
  - ct niter Q3
  - final 2024 Q8
method: normalize the direction vector to a unit vector u, compute the first-order partial derivatives (or grad varphi) at the given point, and evaluate D_u varphi = grad varphi * u
---

# Question
- [ct mec Q14, final 2024 Q8] Find the directional derivative of $\varphi = x^2 yz + 4xz^2$ at $(1, -2, -1)$ in the direction $2 \hat{i} - \hat{j} - 2 \hat{k}$.
- [ct niter Q3] If $\phi = x^2 yz - 4xyz^2$, find the directional derivative of $\phi$ at $P(1, 3, 1)$ in the direction of $2 \hat{i} - \hat{j} - 2 \hat{k}$.

# Method
1. Normalize the direction vector $vec v = 2 hat i - hat j - 2 hat k$ to obtain the unit direction vector $vec u = (vec v)/(||vec v||)$.
2. Compute the first-order partial derivatives $varphi_x = (del varphi)/(del x)$, $varphi_y = (del varphi)/(del y)$, and $varphi_z = (del varphi)/(del z)$ and evaluate them at $(1, -2, -1)$ to form $grad varphi(1, -2, -1)$.
3. Compute $D_(vec u) varphi(1, -2, -1) = grad varphi(1, -2, -1) * vec u$.

# Solution

**1. Unit direction vector:**
For $vec v = <<2, -1, -2>>$:
$$||vec v|| = sqrt(2^2 + (-1)^2 + (-2)^2) = sqrt(4 + 1 + 4) = sqrt(9) = 3$$
$$vec u = (vec v)/(||vec v||) = <<2/3, -1/3, -2/3>>$$

**2. Gradient at $(1, -2, -1)$:**
$$varphi_x = (del varphi)/(del x) = 2xyz + 4z^2$$
$$varphi_y = (del varphi)/(del y) = x^2 z$$
$$varphi_z = (del varphi)/(del z) = x^2 y + 8xz$$

Evaluating at $(1, -2, -1)$:
$$varphi_x(1, -2, -1) = (del varphi)/(del x)|_((1, -2, -1)) = 2(1)(-2)(-1) + 4(-1)^2 = 4 + 4 = 8$$
$$varphi_y(1, -2, -1) = (del varphi)/(del y)|_((1, -2, -1)) = (1)^2(-1) = -1$$
$$varphi_z(1, -2, -1) = (del varphi)/(del z)|_((1, -2, -1)) = (1)^2(-2) + 8(1)(-1) = -2 - 8 = -10$$

Thus:
$$grad varphi(1, -2, -1) = <<8, -1, -10>>$$

**3. Directional derivative:**
$$D_(vec u) varphi(1, -2, -1) = grad varphi(1, -2, -1) * vec u = (8)(2/3) + (-1)(-1/3) + (-10)(-2/3) = (16 + 1 + 20)/3 = 37/3$$
