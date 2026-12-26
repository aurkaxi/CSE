---
type: question
source:
  - final 2023 Q1
  - final 2024 Q5
method: compute curl F = grad xx F in Cartesian components, set each component equal to zero using the irrotational condition, and solve for a, b, and c
---
# Question
If the vector $vec F = (x + 2y + az) hat i + (bx - 3y - z) hat j + (4x + cy + 2z) hat k$ is irrotational, find $a, b, c$.

# Method
1. Identify the components $P$, $Q$ and $R$ of $vec F$.
2. Find $"curl " vec F$.
3. Put $"curl " vec F = vec 0$ and equate each component to zero.

# Solution
Let $vec F = P hat i + Q hat j + R hat k$, where

$$
P = x + 2y + az

Q = bx - 3y - z

R = 4x + cy + 2z
$$

Then

$$
"curl " vec F & = grad xx vec F

& = det[hat i, hat j, hat k; del/(del x), del/(del y), del/(del z); x + 2y + az, bx - 3y - z, 4x + cy + 2z]

& = (c + 1) hat i + (a - 4) hat j + (b - 2) hat k
$$

Since $vec F$ is irrotational, $"curl " vec F = vec 0$. So

$$
(c + 1) hat i + (a - 4) hat j + (b - 2) hat k = vec 0
$$

Equating the components to zero:

$$
a - 4 = 0 & => a = 4

b - 2 = 0 & => b = 2

c + 1 = 0 & => c = -1
$$

Therefore, $a = 4$, $b = 2$ and $c = -1$.