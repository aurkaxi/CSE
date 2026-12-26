---
type: question
source:
  - final 2023 Q7
method: expand curl A = grad xx A in Cartesian components, apply div = grad . to the result, and use Clairaut's Theorem to cancel all mixed second-order partial derivatives
---
# Question
Prove that $grad . (grad xx vec A) = 0$.

# Method
1. Write $vec A$ in component form.
2. Find $grad xx vec A$ using a determinant.
3. Take the divergence of the result.
4. Use Clairaut's theorem to cancel the mixed derivatives in pairs.

# Solution
Let $vec A = A_1 vec i + A_2 vec j + A_3 vec k$, where $A_1, A_2, A_3$ have continuous second order partial derivatives, and let

$$
grad = del/(del x) vec i + del/(del y) vec j + del/(del z) vec k
$$

Now,

$$
grad xx vec A & = det[vec i, vec j, vec k; del/(del x), del/(del y), del/(del z); A_1, A_2, A_3]

& = ((del A_3)/(del y) - (del A_2)/(del z)) vec i + ((del A_1)/(del z) - (del A_3)/(del x)) vec j + ((del A_2)/(del x) - (del A_1)/(del y)) vec k
$$

Taking the divergence:

$$
grad . (grad xx vec A) & = del/(del x) ((del A_3)/(del y) - (del A_2)/(del z)) + del/(del y) ((del A_1)/(del z) - (del A_3)/(del x)) + del/(del z) ((del A_2)/(del x) - (del A_1)/(del y))

& = (del^2 A_3)/(del x del y) - (del^2 A_2)/(del x del z) + (del^2 A_1)/(del y del z) - (del^2 A_3)/(del y del x) + (del^2 A_2)/(del z del x) - (del^2 A_1)/(del z del y)

& = ((del^2 A_1)/(del y del z) - (del^2 A_1)/(del z del y)) + ((del^2 A_2)/(del z del x) - (del^2 A_2)/(del x del z)) + ((del^2 A_3)/(del x del y) - (del^2 A_3)/(del y del x))
$$

By Clairaut's theorem, the two mixed derivatives in each bracket are equal. So

$$
grad . (grad xx vec A) = 0 + 0 + 0 = 0

"(Proved)"
$$