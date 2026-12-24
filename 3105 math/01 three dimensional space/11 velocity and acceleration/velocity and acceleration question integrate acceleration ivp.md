---
type: question
source:
  - final 2024 Q6
method: Integrate the acceleration vector component-by-component to get velocity, apply v(0) = 0 to find the constant vector, then integrate velocity and apply r(0) = 0 to get displacement.
---

# Question
The acceleration of a particle at any time $t >= 0$ is given by $vec a = (d vec v)/(dt) = 12 cos 2t hat i - 8 sin 2t hat j + 16t hat k$. If the velocity $vec v$ and displacement $vec r$ are zero at $t = 0$, find $vec v$ and $vec r$ at any time.

# Method
1. Integrate $vec a(t)$ with respect to $t$ to obtain $vec v(t) + vec c$, and use the initial condition $vec v(0) = vec 0$ to solve for the constant integration vector $vec c$.
2. Integrate $vec v(t)$ with respect to $t$ to obtain $vec r(t) + vec c$, and use the initial condition $vec r(0) = vec 0$ to solve for the new constant integration vector $vec c$.

# Solution
### 1. Find the velocity $vec v(t)$
Integrate the acceleration vector $vec a(t)$ component-by-component with respect to $t$:
$$vec v(t) = int vec a(t) dt = int (12 cos 2t hat i - 8 sin 2t hat j + 16t hat k) dt$$
$$vec v(t) = 6 sin 2t hat i + 4 cos 2t hat j + 8t^2 hat k + vec c$$

Apply the initial velocity condition $vec v(0) = vec 0$ to find the constant vector $vec c$:
$$vec 0 = vec v(0) = 6 sin(0) hat i + 4 cos(0) hat j + 8(0)^2 hat k + vec c$$
$$vec 0 = 4 hat j + vec c => vec c = -4 hat j$$

Substitute $vec c = -4 hat j$ back into $vec v(t)$:
$$vec v(t) = 6 sin 2t hat i + (4 cos 2t - 4) hat j + 8t^2 hat k$$

### 2. Find the displacement $vec r(t)$
Integrate the velocity vector $vec v(t)$ component-by-component with respect to $t$:
$$vec r(t) = int vec v(t) dt = int (6 sin 2t hat i + (4 cos 2t - 4) hat j + 8t^2 hat k) dt$$
$$vec r(t) = -3 cos 2t hat i + (2 sin 2t - 4t) hat j + 8/3 t^3 hat k + vec c$$

Apply the initial displacement condition $vec r(0) = vec 0$ to find the constant vector $vec c$:
$$vec 0 = vec r(0) = -3 cos(0) hat i + (2 sin(0) - 4(0)) hat j + 8/3 (0)^3 hat k + vec c$$
$$vec 0 = -3 hat i + vec c => vec c = 3 hat i$$

Substitute $vec c = 3 hat i$ back into $vec r(t)$:
$$vec r(t) = (3 - 3 cos 2t) hat i + (2 sin 2t - 4t) hat j + 8/3 t^3 hat k$$
