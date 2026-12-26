---
type: question
source:
  - final 2023 Q6
method: expand grad xx (grad Phi) using the curl determinant formula, and apply Clairaut's Theorem
---
# Question
Prove that $grad xx (grad Phi) = vec 0$.

# Method
1. Write $grad Phi$ in component form.
2. Find $grad xx (grad Phi)$ using a determinant.
3. Use Clairaut's theorem to show that every component is zero.

# Solution
Let $Phi(x, y, z)$ be a scalar function with continuous second order partial derivatives. Then

$$
grad Phi = (del Phi)/(del x) vec i + (del Phi)/(del y) vec j + (del Phi)/(del z) vec k
$$

Taking the curl:

$$
grad xx (grad Phi) & = det[vec i, vec j, vec k; del/(del x), del/(del y), del/(del z); (del Phi)/(del x), (del Phi)/(del y), (del Phi)/(del z)]

& = ((del^2 Phi)/(del y del z) - (del^2 Phi)/(del z del y)) vec i + ((del^2 Phi)/(del z del x) - (del^2 Phi)/(del x del z)) vec j + ((del^2 Phi)/(del x del y) - (del^2 Phi)/(del y del x)) vec k
$$

By Clairaut's theorem:

$$
(del^2 Phi)/(del y del z) = (del^2 Phi)/(del z del y)

(del^2 Phi)/(del z del x) = (del^2 Phi)/(del x del z)

(del^2 Phi)/(del x del y) = (del^2 Phi)/(del y del x)
$$

Therefore,

$$
grad xx (grad Phi) = 0 vec i + 0 vec j + 0 vec k = vec 0

"(Proved)"
$$