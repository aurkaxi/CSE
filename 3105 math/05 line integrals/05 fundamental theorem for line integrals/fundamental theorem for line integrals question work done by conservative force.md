---
type: question
source:
  - ct niter Q5
  - final 2024 Q10
method: show curl F = 0 to prove F is conservative on RR^3, integrate F = grad f to find the scalar potential f(x, y, z), then compute work W = f(B) - f(A) by the Fundamental Theorem for Line Integrals
---
# Question
* [final 2024 Q10, ct niter Q5] Find the work done in moving a particle from $(1, -2, 1)$ to $(3, 1, 4)$ in the force field $vec F = (2xy + z^3) hat i + x^2 hat j + 3xz^2 hat k$.

# Method
1. Find the scalar potential $f$ with $vec F = grad f$.
2. Use the fundamental theorem for line integrals.

# Solution
From [[conservative vector fields question scalar potential of force field]], by the same method, the potential is

$$
f(x, y, z) = x^2 y + xz^3 + C
$$

By the fundamental theorem for line integrals,

$$
W & = int_C vec F . d vec r

& = f(3, 1, 4) - f(1, -2, 1)

& = (9 + 192 + C) - (-2 + 1 + C)

& = 202
$$