---
type: question
source:
  - final 2023 Q4
method: define the tangent vector r'(t) with r'(t) != 0 and describe the tangent line at a point P as the line through P parallel to r'(t), along with its vector equation and unit tangent vector.
---

# Question
Explain Tangent line.

# Method
state the definition of the tangent vector $vec r'(t)$ (requiring $vec r'(t) != vec 0$), define the tangent line to a space curve $vec r(t)$ at a point $P$ as the line passing through $P$ parallel to $vec r'(t_0)$, and write its vector equation and the related unit tangent vector $vec T(t)$.

# Solution
### 1. tangent vector
for a smooth curve defined by a vector function $vec r(t) = (: f(t), g(t), h(t) :)$, the derivative $vec r'(t)$ is called the **tangent vector** to the curve at $t$, provided that $vec r'(t)$ exists and $vec r'(t) != vec 0$.

- the condition $vec r'(t) != vec 0$ is required because the zero vector has no magnitude and therefore cannot define a direction for the tangent.

### 2. tangent line to a curve
let $P$ be a point on the curve corresponding to $t = t_0$, with position vector $vec r_0 = vec r(t_0)$. the **tangent line** to $vec r(t)$ at $P$ is the line that:
1. passes through the point $P$ (position $vec r(t_0)$), and
2. is parallel to the tangent vector $vec r'(t_0)$.

using the vector form of the equation of a line ($vec r = vec r_0 + t vec v$), the vector equation of the tangent line at $t = t_0$ is:
$$vec L(t) = vec r(t_0) + t vec r'(t_0)$$
*(note: $vec r(t)$ is also commonly reused to denote the tangent line, just as $y$ is reused in single-variable calculus.)*

### 3. unit tangent vector
when a unit direction vector is needed instead of $vec r'(t)$, the **unit tangent vector** (provided $vec r'(t) != vec 0$) is:
$$vec T(t) = (vec r'(t))/(||vec r'(t)||)$$
$vec T(t_0)$ is parallel to $vec r'(t_0)$ and could also be used as the direction vector of the tangent line, though $vec r'(t_0)$ is usually simpler.
