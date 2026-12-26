---
type: question
source:
  - ct mec Q10
method: set curl A = 0 using the curl component formula and solve the resulting equations for a
---
# Question
If $vec A = (axy - z^3, (a - 2)x^2, (1 - a)xz^2)$ is irrotational, then show that $a = 4$.

# Method
1. Write $vec A = P vec i + Q vec j + R vec k$.
2. Find $"curl " vec A$.
3. Put $"curl " vec A = vec 0$ and compare components to find $a$.

# Solution
Let $vec A = P vec i + Q vec j + R vec k$, where

$$
P = axy - z^3

Q = (a - 2)x^2

R = (1 - a)xz^2
$$

Then

$$
"curl " vec A & = grad xx vec A

& = det[vec i, vec j, vec k; del/(del x), del/(del y), del/(del z); axy - z^3, (a - 2)x^2, (1 - a)xz^2]

& = (0 - 0) vec i + (-3z^2 - (1 - a)z^2) vec j + (2(a - 2)x - ax) vec k

& = (a - 4)z^2 vec j + (a - 4)x vec k
$$

Since $vec A$ is irrotational, $"curl " vec A = vec 0$. So

$$
(a - 4)z^2 vec j + (a - 4)x vec k = vec 0
$$

This holds for all $x$ and $z$ only if each component is zero:

$$
(a - 4)z^2 = 0

(a - 4)x = 0
$$

$$
:. a = 4

"(Shown)"
$$