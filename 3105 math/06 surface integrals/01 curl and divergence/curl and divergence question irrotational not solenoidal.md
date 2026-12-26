---
type: question
source:
  - final 2023 Q8
method: compute curl A to show it equals 0 (irrotational) and compute div A to show it is nonzero (not solenoidal)
---
# Question
Show that the vector field $vec A = (z^2 + 2x + 3y) hat i + (3x + 2y + z) hat j + (y + 2zx) hat k$ is irrotational but not solenoidal.

# Method
1. Identify the components $P$, $Q$ and $R$ of $vec A$.
2. Show that $"curl " vec A = vec 0$.
3. Show that $"div " vec A$ is not identically zero.

# Solution
Let $vec A = P hat i + Q hat j + R hat k$, where

$$
P = z^2 + 2x + 3y

Q = 3x + 2y + z

R = y + 2zx
$$

## 1. $vec A$ is irrotational

$$
"curl " vec A & = grad xx vec A

& = det[hat i, hat j, hat k; del/(del x), del/(del y), del/(del z); z^2 + 2x + 3y, 3x + 2y + z, y + 2zx]

& = (1 - 1) hat i + (2z - 2z) hat j + (3 - 3) hat k

& = vec 0
$$

Since $"curl " vec A = vec 0$, the vector field $vec A$ is irrotational.

## 2. $vec A$ is not solenoidal

$$
"div " vec A & = grad . vec A

& = (del P)/(del x) + (del Q)/(del y) + (del R)/(del z)

& = 2 + 2 + 2x

& = 4 + 2x
$$

Since $"div " vec A = 4 + 2x$ is not identically zero (it vanishes only on the plane $x = -2$), the vector field $vec A$ is not solenoidal.