---
type: question
source:
  - final 2023 Q7
method: expand curl A = grad xx A in Cartesian components, apply div = grad . to the result, and use Clairaut's Theorem to cancel all mixed second-order partial derivatives
---

# Question
Prove $\nabla \cdot (\nabla \times A) = 0$.

# Method
1. Let $vec A = A_1 vec i + A_2 vec j + A_3 vec k$ be a vector field whose components have continuous second-order partial derivatives.
2. Compute $curl vec A = grad xx vec A$ using the determinant formula.
3. Apply $div = grad cdot$ to $grad xx vec A$ and expand the partial derivatives.
4. Apply Clairaut's Theorem ($f_(xy) = f_(yx)$, etc.) so that the mixed second-order partial derivatives cancel in pairs to give $0$.

# Solution
Let $vec A = A_1 vec i + A_2 vec j + A_3 vec k$, where $A_1, A_2, A_3$ have continuous second-order partial derivatives, and let

$ grad = (del)/(del x) vec i + (del)/(del y) vec j + (del)/(del z) vec k $

First, compute $grad xx vec A$:

$$
grad xx vec A &= |( vec i, vec j, vec k ), ( (del)/(del x), (del)/(del y), (del)/(del z) ), ( A_1, A_2, A_3 )|

&= ((del A_3)/(del y) - (del A_2)/(del z)) vec i + ((del A_1)/(del z) - (del A_3)/(del x)) vec j + ((del A_2)/(del x) - (del A_1)/(del y)) vec k
$$

Now apply $grad cdot$ (divergence) to $grad xx vec A$:

$$
grad cdot (grad xx vec A) &= (del)/(del x)((del A_3)/(del y) - (del A_2)/(del z)) + (del)/(del y)((del A_1)/(del z) - (del A_3)/(del x)) + (del)/(del z)((del A_2)/(del x) - (del A_1)/(del y))

&= (del^2 A_3)/(del x del y) - (del^2 A_2)/(del x del z) + (del^2 A_1)/(del y del z) - (del^2 A_3)/(del y del x) + (del^2 A_2)/(del z del x) - (del^2 A_1)/(del z del y)
$$

Since $A_1, A_2, A_3$ have continuous second-order partial derivatives, Clairaut's Theorem gives:

$$
(del^2 A_1)/(del y del z) &= (del^2 A_1)/(del z del y)

(del^2 A_2)/(del z del x) &= (del^2 A_2)/(del x del z)

(del^2 A_3)/(del x del y) &= (del^2 A_3)/(del y del x)
$$

Regrouping the terms:

$$
grad cdot (grad xx vec A) &= ((del^2 A_1)/(del y del z) - (del^2 A_1)/(del z del y)) + ((del^2 A_2)/(del z del x) - (del^2 A_2)/(del x del z)) + ((del^2 A_3)/(del x del y) - (del^2 A_3)/(del y del x))

&= 0 + 0 + 0

&= 0
$$

Hence, $\nabla \cdot (\nabla \times A) = 0$ (Proved).

